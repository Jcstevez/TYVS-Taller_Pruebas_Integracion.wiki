# Pruebas de Integración (H2)

## Qué se prueba
`RegistryIT.java` verifica que el caso de uso `Registry` funcione
correctamente **junto con una base de datos H2 real** (en memoria), en lugar
de un mock. Esto valida que la persistencia realmente funcione: inserciones,
consultas de existencia y restricciones de unicidad.

## Cómo se conectan las capas y la base de datos

```java
private static final String JDBC_URL = "jdbc:h2:mem:regdb_usecase_it;DB_CLOSE_DELAY=-1";

@Before
public void setup() throws Exception {
    RegistryRepository repository = new RegistryRepository(JDBC_URL);
    repository.initSchema();   // crea la tabla
    repository.deleteAll();    // estado limpio para cada prueba

    repo = repository;
    registry = new Registry(repo); // se inyecta la implementación REAL
}
```

A diferencia del test con mock, aquí `Registry` recibe una instancia real de
`RegistryRepository`, que sí ejecuta SQL contra la base H2 en memoria.

## Casos de prueba

### 1. `shouldRegisterValidPerson`
- **Arrange:** persona válida nueva (`id=100`)
- **Act:** `registry.registerVoter(p1)`
- **Assert:** resultado `VALID` **y** `repo.existsById(100)` es `true` — se
  verifica tanto el resultado devuelto como el efecto real en la BD.

### 2. `shouldPersistValidVoterAndRejectDuplicates`
- **Arrange:** dos personas con el mismo `id=100`
- **Act:** se registra la primera, luego la segunda
- **Assert:** primera → `VALID`; segunda → `DUPLICATED`
- **Punto clave:** la unicidad la garantiza la **base de datos real**, no una
  simulación. Esto es lo que distingue esta prueba de su equivalente con mock.

## H2 vs PostgreSQL (nota para la sección de Sofy)
H2 es útil por ser rápido y no requerir Docker, pero no es 100% compatible
con PostgreSQL (ej: plegado de identificadores, tipos de datos). Por eso el
taller también incluye pruebas con Testcontainers contra PostgreSQL real
(ver [[Testcontainers y Pact]]).

## Evidencia de ejecución

```
[INFO] Running edu.unisabana.tyvs.registry.application.usecase.RegistryIT
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.911 s
```

## Código relacionado
- [Registry.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/Registry.java)
- [RegistryRepository.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/infrastructure/persistence/RegistryRepository.java)
- [RegistryIT.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java)