# Testcontainers y Contract Testing (Pact)

## Testcontainers — Bases de datos reales

### Qué se prueba
`RegistryRepositoryPostgresIT.java` valida el mismo caso de uso `Registry`
pero contra un **PostgreSQL real** levantado en Docker (no H2 en memoria),
usando Testcontainers.

### Por qué no basta con H2
H2 es rápido y no requiere Docker, pero **no es PostgreSQL**: difiere en
dialecto SQL, tipos de datos, manejo de mayúsculas en identificadores y
comportamiento transaccional. Una prueba en verde contra H2 puede ocultar
un fallo que solo aparece contra la base de datos real de producción.

### Diseño defensivo de la prueba
```java
@Testcontainers
@EnabledIf("hayDocker")
class RegistryRepositoryPostgresIT {
    @Container
    private static final PostgreSQLContainer<?> POSTGRES =
            new PostgreSQLContainer<>("postgres:16-alpine")...;

    static boolean hayDocker() {
        try {
            return DockerClientFactory.instance().isDockerAvailable();
        } catch (Throwable t) {
            return false;
        }
    }
}
```
Si Docker no está disponible, la clase entera se **salta** (no falla) — un
compañero de equipo sin Docker no debería ver el build en rojo por eso.

### ⚠️ Limitación de entorno encontrada
Durante el desarrollo de este taller enfrentamos un problema real y
persistente de compatibilidad entre **Docker Desktop 4.x en Windows/WSL2** y
la librería `docker-java` que usa Testcontainers 1.19.8/1.20.4:

- El proxy interno de Docker Desktop (`docker-desktop.address`) intercepta
  las llamadas a la API de Docker y responde con un objeto JSON vacío en vez
  de reenviar la petición real, sin importar si se accede por named pipe
  (Windows) o por socket Unix (WSL).
- Instalar un motor Docker nativo dentro de WSL (`get-docker.sh`) resolvió el
  problema de proxy, pero expuso un segundo problema: la versión de API que
  `docker-java` solicita por defecto (`/v1.32/info`) es más vieja que la
  mínima que acepta Docker 29.x (`1.40+`), y la variable de entorno
  `DOCKER_API_VERSION` no tuvo efecto en esta combinación de versiones.
- Como resultado, `RegistryRepositoryPostgresIT` se **saltó** (`Skipped`) en
  nuestro entorno de desarrollo en vez de ejecutarse, por diseño de la propia
  prueba (`@EnabledIf("hayDocker")`).

**Aprendizaje:** el diseño de "saltar si Docker no está disponible" en vez de
fallar demostró su valor exactamente para este escenario — el resto del
build (`mvn verify`) siguió corriendo y reportando `BUILD SUCCESS` en las
demás pruebas, en vez de bloquear todo el pipeline por un problema de
infraestructura local ajeno a la lógica de negocio.

---

## Contract Testing con Pact

### Qué se prueba
Verifica que un **consumidor** (`CertificadoService`, que llama a la
Registraduría para emitir certificados) y el **proveedor** (la propia API de
Registraduría) cumplan un contrato acordado — sin necesidad de desplegar
ambos sistemas juntos.

### Lado consumidor — `CertificadoServicePactTest`
Define las interacciones esperadas y las verifica contra un servidor mock
que Pact genera automáticamente.

| Método | Escenario | Respuesta del contrato |
|--------|-----------|--------------------------|
| `emiteCertificadoCuandoElVotanteEsValido` | Votante válido | `VALID` |
| `noEmiteCertificadoCuandoElVotanteEstaDuplicado` | Votante duplicado | `DUPLICATED` |

Al correr, genera el archivo de contrato: `target/pacts/certificados-registraduria.json`

### Lado proveedor — `RegistraduriaProviderPactIT`
Levanta la Registraduría real y reproduce, una por una, las interacciones
declaradas en el pacto generado por el consumidor.

```java
@Provider("registraduria")
@PactFolder("target/pacts")
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class RegistraduriaProviderPactIT { ... }
```

Si alguien cambia el endpoint, el formato del cuerpo o el código de
respuesta del lado proveedor, esta prueba falla **antes** de que se rompa el
consumidor en producción. Lo valioso: el consumidor real nunca se levanta,
solo se lee su contrato.

### Evidencia de ejecución

```
[INFO] Running edu.unisabana.tyvs.certificados.CertificadoServicePactTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0

[INFO] Running edu.unisabana.tyvs.registry.delivery.rest.RegistraduriaProviderPactIT
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
```