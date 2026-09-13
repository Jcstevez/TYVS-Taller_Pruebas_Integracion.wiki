# Pruebas de Sistema (HTTP)

## Qué se prueba
`RegistryControllerIT.java` levanta la aplicación **Spring Boot completa** en un
puerto aleatorio y la ejercita como lo haría un cliente real, vía HTTP, sin
conocer ni importar la implementación interna. Es una prueba de caja negra.

## Configuración

```java
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@TestPropertySource(properties = "registry.jdbc-url=jdbc:h2:mem:regdb_ctrl_it;DB_CLOSE_DELAY=-1")
public class RegistryControllerIT {
    @Autowired
    private TestRestTemplate rest;
    ...
}
```

- **`RANDOM_PORT`**: evita que la prueba falle si algo más ya está usando el
  puerto 8080.
- **BD propia** (`regdb_ctrl_it`): para no compartir estado con otras clases
  de prueba que reutilizan la misma JVM.
- **No define beans propios**: usa el cableado real de `RegistryConfig`, para
  probar exactamente la configuración de producción.

## Casos de prueba

| Método | Entrada | Código HTTP | Body esperado |
|--------|---------|--------------|----------------|
| `shouldRegisterValidPerson` | Persona válida | `200 OK` | `"VALID"` |
| `shouldReturnDuplicatedWhenIdAlreadyRegistered` | Mismo `id` dos veces | `200 OK` | `"DUPLICATED"` |
| `shouldReturnUnderageWhenPersonIsMinor` | `age=17` | `200 OK` | `"UNDERAGE"` |
| `shouldReturnDeadWhenPersonIsNotAlive` | `alive=false` | `200 OK` | `"DEAD"` |
| `shouldReturnBadRequestWhenGenderIsNotValid` | `gender="X"` (no existe en el enum) | `400 BAD REQUEST` | — |

## Punto clave: manejo de errores del cliente
El caso `shouldReturnBadRequestWhenGenderIsNotValid` es el único que no
devuelve `200 OK`. Sin manejo explícito, un valor de `gender` inválido
lanzaría una excepción de deserialización que Spring convertiría en un
`500 Internal Server Error` (como si la culpa fuera del servidor). El
`RegistryExceptionHandler` (`@RestControllerAdvice`) intercepta ese caso y
responde `400 Bad Request`, que es el código correcto cuando el problema
es un dato mal formado que envió el cliente.

## Evidencia de ejecución

```
[INFO] Running edu.unisabana.tyvs.registry.delivery.rest.RegistryControllerIT
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 19.29 s
```

## Código relacionado
- [RegistryController.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryController.java)
- [RegistryExceptionHandler.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryExceptionHandler.java)
- [RegistryControllerIT.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java)