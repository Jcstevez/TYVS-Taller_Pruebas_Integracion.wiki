# Pruebas con Mockito

## Qué se prueba
`RegistryWithMockTest.java` prueba la lógica de `Registry` de forma **aislada**,
simulando el repositorio (`RegistryRepositoryPort`) con Mockito en lugar de
usar una base de datos real. Son pruebas unitarias puras, rápidas y sin
infraestructura.

## Setup

```java
@Before
public void setUp() {
    repo = mock(RegistryRepositoryPort.class);  // doble de prueba
    registry = new Registry(repo);
}
```

## Ejemplos de uso de Mockito

### `when(...).thenReturn(...)` — simular una respuesta
```java
when(repo.existsById(7)).thenReturn(true);
```
Le decimos al mock: "cuando te pregunten si existe el id 7, di que sí" —
sin tocar ninguna base de datos.

### `when(...).thenThrow(...)` — simular una falla
```java
when(repo.existsById(9)).thenThrow(new java.sql.SQLException("conexion perdida"));
```
Simula que el repositorio real falló (ej: se cayó la conexión), para probar
que `Registry` envuelve el error correctamente (`shouldWrapPersistenceFailure`).

### `verify(..., never())` — comprobar que NO se llamó algo
```java
verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());
```
Confirma que si la persona es duplicada, **nunca** se intenta guardar.

### `verifyNoInteractions(repo)` — comprobar cero interacción
```java
verifyNoInteractions(repo);
```
Usado en `shouldReturnInvalidWhenPersonIsNull` y
`shouldRejectUnderageWithoutTouchingRepository`: si la persona es `null` o
menor de edad, el repositorio **no debería ni consultarse**. La validación
ocurre antes de llegar a la capa de persistencia.

## Los 11 casos de prueba (resumen)

| Método | Qué valida |
|--------|-----------|
| `shouldReturnDuplicatedWhenRepoSaysExists` | Duplicado → `DUPLICATED`, sin `save()` |
| `shouldSaveWhenPersonIsValid` | Persona válida → `VALID`, sí llama `save()` |
| `shouldWrapPersistenceFailure` | Falla de BD simulada → excepción envuelta |
| `shouldRejectUnderageWithoutTouchingRepository` | Menor de edad → `UNDERAGE`, sin tocar el repo |
| `shouldReturnInvalidWhenPersonIsNull` | `null` → `INVALID`, cero interacciones |
| `shouldReturnInvalidWhenIdIsNotPositive` | `id=0` → `INVALID` |
| `shouldReturnDeadWhenPersonIsNotAlive` | `alive=false` → `DEAD` |
| `shouldReturnInvalidAgeWhenAgeIsNegative` | `edad=-1` → `INVALID_AGE` (valor límite) |
| `shouldReturnInvalidAgeWhenAgeExceedsMaximum` | `edad=MAX_AGE+1` → `INVALID_AGE` |
| `shouldReturnUnderageWhenAgeIsZero` | `edad=0` → `UNDERAGE` (frontera) |
| `shouldAcceptTheMaximumAge` | `edad=MAX_AGE` → `VALID` (frontera superior) |

## Por qué usar mocks aquí
Aislar `Registry` de la infraestructura permite probar **todas las reglas de
negocio** (edad, estado vital, duplicados, nulos) de forma rápida y
determinista, sin depender de que una base de datos esté disponible. Ver
[[Pruebas de Integración]] para el complemento: la misma lógica probada
contra una BD real.

## Evidencia de ejecución

```
[INFO] Running edu.unisabana.tyvs.registry.application.usecase.RegistryWithMockTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.425 s
```

## Código relacionado
- [Registry.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/usecase/Registry.java)
- [RegistryRepositoryPort.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/registry/application/port/out/RegistryRepositoryPort.java)
- [RegistryWithMockTest.java](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)