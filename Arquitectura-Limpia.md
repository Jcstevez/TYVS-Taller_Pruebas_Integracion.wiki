# Arquitectura Limpia

El proyecto Registraduría organiza el código en capas separadas por
responsabilidad, siguiendo los principios de Clean Architecture (Robert C. Martin).

## Diagrama de capas

┌─────────────────────────────────────────────┐
│ delivery/rest │
│ RegistryController, RegistryExceptionHandler│ ← expone el sistema vía HTTP
└───────────────────┬───────────────────────────┘
│
┌───────────────────▼───────────────────────────┐
│ application │
│ usecase/Registry │ ← coordina la lógica de negocio
│ port/out/RegistryRepositoryPort │ ← interfaz (puerto) hacia afuera
└───────────────────┬───────────────────────────┘
│
┌───────────────────▼───────────────────────────┐
│ domain/model │
│ Person, Gender, RegisterResult │ ← reglas de negocio puras
└─────────────────────────────────────────────────┘
▲
┌───────────────────┴───────────────────────────┐
│ infrastructure/persistence │
│ RegistryRepository, RegistryRecord │ ← implementación real (JDBC)
└─────────────────────────────────────────────────┘


## Explicación de cada capa

- **`domain`**: contiene las reglas del negocio puras (`Person`, `Gender`,
  `RegisterResult`). No depende de Spring, JDBC ni nada externo.
- **`application`**: coordina el caso de uso (`Registry.registerVoter`) y
  define el **puerto** `RegistryRepositoryPort` — una interfaz que el dominio
  usa para pedir persistencia sin saber cómo se implementa.
- **`infrastructure`**: implementa el puerto con una tecnología concreta
  (`RegistryRepository` usa JDBC contra H2 o PostgreSQL).
- **`delivery`**: expone el caso de uso al mundo exterior vía REST
  (`RegistryController`).

## Por qué esto facilita las pruebas

Como `Registry` depende de la **interfaz** `RegistryRepositoryPort` y no de
una implementación concreta, se puede:

1. Inyectar un **mock** de esa interfaz → pruebas unitarias rápidas y aisladas
   (`RegistryWithMockTest`).
2. Inyectar la **implementación real** con H2 → pruebas de integración
   (`RegistryIT`).
3. Inyectar la implementación real contra **PostgreSQL en Docker** →
   pruebas de integración más realistas (`RegistryRepositoryPostgresIT`).

El mismo caso de uso, tres formas de probarlo, sin cambiar una línea de
`Registry.java`. Ese es el beneficio central de la arquitectura limpia para
testing.

## Código relacionado
- [RegistryApplication.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/RegistryApplication.java)
- [RegistryConfig.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/config/RegistryConfig.java)
- [Person.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/domain/model/Person.java)