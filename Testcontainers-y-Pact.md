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

### Actualización — resuelto vía CI/CD
Durante el desarrollo enfrentamos un problema real y persistente de
compatibilidad entre **Docker Desktop 4.90/Docker Engine 29.x en
Windows/WSL2** y la librería `docker-java` que usa Testcontainers: la
llamada inicial de verificación (`GET /v1.32/info`) usa una versión de API
demasiado vieja para lo que exige el motor de Docker moderno (mínimo 1.40).

Agotamos las alternativas locales: named pipes distintos (`docker_cli`,
`docker_engine`, `dockerDesktopLinuxEngine`), exposición por TCP, un motor
Docker nativo instalado dentro de WSL (evitando el proxy de Docker Desktop),
dos versiones de Testcontainers (1.20.4 y 1.21.3), y la variable
`DOCKER_API_VERSION` en tres formas distintas (export de sesión, `setx`
permanente, y como parámetro `-D` de Maven) — todo probado en dos máquinas
Windows distintas con el mismo resultado exacto.

La solución fue dejar de pelear con el entorno local y mover la ejecución de
pruebas a **GitHub Actions** (ver [[CI-CD con GitHub Actions]]), donde un
runner Ubuntu limpio con Docker nativo no tiene ninguno de estos problemas.
Ahí, `RegistryRepositoryPostgresIT` corre sus 5 pruebas contra PostgreSQL
real sin ningún ajuste adicional:

**Aprendizaje real del taller:** el diseño defensivo de la prueba
(`@EnabledIf("hayDocker")`, saltar en vez de fallar) sí cumplió su propósito
mientras se investigaba el problema — permitió seguir entregando valor
(`BUILD SUCCESS` en el resto del proyecto) mientras el entorno local estaba
roto. Pero la solución de fondo no fue "arreglar Windows", sino **eliminar la
dependencia del entorno local por completo** llevando la ejecución a un
entorno reproducible (CI). Esa es, en la práctica, la razón por la que los
equipos reales corren Testcontainers en pipelines y no solo en la máquina de
cada desarrollador.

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

[INFO] Running edu.unisabana.tyvs.certificados.CertificadoServicePactTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0

[INFO] Running edu.unisabana.tyvs.registry.delivery.rest.RegistraduriaProviderPactIT
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0

## Código relacionado
- [RegistryRepositoryPostgresIT.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepositoryPostgresIT.java)
- [CertificadoService.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/certificados/CertificadoService.java)
- [CertificadoServicePactTest.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/certificados/CertificadoServicePactTest.java)
- [RegistraduriaProviderPactIT.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistraduriaProviderPactIT.java)