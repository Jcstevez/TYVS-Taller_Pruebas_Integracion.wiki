# Tipos de Pruebas

## Pruebas Unitarias
Verifican una clase o función de forma **aislada**, sin dependencias externas
reales (BD, red, archivos). En este proyecto, la clase `Registry` se prueba
así usando un **mock** del repositorio (`RegistryRepositoryPort`).

- **Convención de nombres:** `*Test.java`
- **Quién las ejecuta:** Surefire, con `mvn test`
- **Ejemplo:** `RegistryWithMockTest.java`

## Pruebas de Integración
Verifican que **dos o más componentes reales trabajen juntos correctamente**
(ej: el caso de uso `Registry` + el repositorio `RegistryRepository` + una
base de datos real H2 o PostgreSQL).

- **Convención de nombres:** `*IT.java`
- **Quién las ejecuta:** Failsafe, con `mvn verify` (⚠️ NO con `mvn test`)
- **Ejemplo:** `RegistryIT.java` (con H2), `RegistryRepositoryPostgresIT.java` (con Testcontainers)

## Pruebas de Sistema
Verifican el comportamiento del software **como caja negra**, a través de su
interfaz pública (endpoints HTTP), sin importar la implementación interna.

- **Ejemplo:** `RegistryControllerIT.java` — hace un `POST /register` real y
  valida la respuesta HTTP.

## Contract Testing (Pact)
Verifica que un **consumidor** (ej: `CertificadoService`) y un **proveedor**
(ej: la API de la Registraduría) cumplan un contrato acordado, sin necesidad
de desplegar ambos sistemas juntos para probarlo.

## Tabla comparativa

| Tipo | Aísla dependencias | Usa BD/red real | Vela por | Velocidad |
|------|--------------------|--------------------|----------|-----------|
| Unitaria (mock) | Sí | No | Lógica de negocio | Muy rápida |
| Integración | No | Sí (H2 o Testcontainers) | Interacción entre capas | Media |
| Sistema (HTTP) | No | Sí | Comportamiento extremo a extremo | Lenta |
| Contract (Pact) | Parcial | No (simula el otro lado) | Compatibilidad de contrato | Rápida |

## Por qué importa la convención de nombres
`*Test.java` lo ejecuta Surefire en el ciclo rápido (`mvn test`). `*IT.java` lo
ejecuta Failsafe en el ciclo más lento (`mvn verify`). Si una prueba que toca
BD se llamara `*Test`, se volvería parte del ciclo rápido y lo haría lento y
frágil — por eso la convención no es cosmética.