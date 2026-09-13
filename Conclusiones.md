# Conclusiones — Reflexión Final del Taller

## Qué aprendimos sobre cada tipo de prueba

**Pruebas unitarias con mocks** ([[Pruebas con Mockito]]) nos permitieron
validar toda la lógica de negocio de `Registry` (validación de edad, estado
vital, duplicados, nulos) de forma rápida y aislada, sin depender de
infraestructura. Fueron las más rápidas de escribir y correr, pero por
diseño no garantizan nada sobre cómo se comporta el sistema contra una base
de datos real.

**Pruebas de integración con H2** ([[Pruebas de Integración]]) cerraron esa
brecha parcialmente: nos dieron confianza de que `Registry` y la capa de
persistencia trabajan bien juntas, incluyendo el caso central de que la
base de datos (no un mock) detecta los duplicados de verdad. Sin embargo,
H2 no es PostgreSQL, y esa diferencia de dialecto SQL, tipos y
comportamiento transaccional es exactamente el problema que resuelven las
pruebas con Testcontainers ([[Testcontainers y Pact]]).

**Pruebas de sistema (HTTP)** ([[Pruebas de Sistema]]) verificaron el
comportamiento del proyecto como caja negra, incluyendo un caso que ninguna
de las otras técnicas cubre: el manejo de errores del cliente (un `gender`
inválido) a través del `RestControllerAdvice`, que traduce lo que sería un
error 500 en un 400 correcto.

**Contract Testing con Pact** ([[Testcontainers y Pact]]) nos enseñó una
forma distinta de pensar la integración entre servicios: en vez de levantar
el consumidor y el proveedor juntos, cada uno verifica por separado que
cumple su parte del contrato. Esto es valioso en un escenario real donde
`CertificadoService` y la Registraduría podrían desplegarse y evolucionar
de forma independiente.

## ¿Qué capas fueron más difíciles de probar y por qué?

La capa de infraestructura (`RegistryRepository` contra PostgreSQL real)
fue, por lejos, la más difícil — no por la lógica de la prueba en sí, sino
por el entorno necesario para ejecutarla (ver sección siguiente). La capa de
dominio y aplicación fue la más sencilla de cubrir con mocks, precisamente
porque la arquitectura limpia del proyecto la mantiene aislada de
dependencias externas.

## ¿Qué beneficios observamos en usar mocks frente a H2 o base real?

Los mocks nos dieron velocidad y control total sobre los escenarios
(simular un `SQLException`, forzar un `existsById` en `true` o `false` sin
preparar datos reales). Pero H2 y, sobre todo, PostgreSQL vía Testcontainers
nos dieron algo que ningún mock puede: la certeza de que la restricción de
unicidad y el esquema de la base de datos realmente se comportan como se
espera, no como asumimos que se comportan.

## ¿Cómo mejoraríamos el diseño de `RegistryController` o `RegistryRepository`?

Para `RegistryRepository`, una mejora clara sería exponer las excepciones de
persistencia con tipos más específicos (por ejemplo, distinguir un error de
conexión de un error de restricción violada), en vez de envolver todo bajo
una `SQLException` genérica — eso permitiría pruebas más precisas y un
manejo de errores más claro en capas superiores. Para `RegistryController`,
valdría la pena centralizar aún más la validación de entrada en el
`@RestControllerAdvice`, para que cualquier campo inválido del DTO (no solo
`gender`) devuelva automáticamente un `400` sin necesitar manejo repetido.

## ¿Qué aprendimos sobre integración continua (CI) al ejecutar las pruebas con Maven y JaCoCo?

Esto terminó siendo el aprendizaje más importante del taller. Pasamos gran
parte de dos sesiones de trabajo intentando que Testcontainers se conectara
a Docker en Windows, probando named pipes, TCP, un motor Docker nativo
instalado dentro de WSL, distintas versiones de la librería, y la variable
de entorno diseñada específicamente para este problema
(`DOCKER_API_VERSION`) — en tres formas distintas y en dos máquinas
diferentes, siempre con el mismo resultado: un error de versión de API
(`client version 1.32 is too old`) que ni la propia librería lograba
resolver automáticamente.

La solución no fue seguir ajustando el entorno local, sino reconocer que el
problema *era* el entorno local, y moverlo a un lugar donde esa variable no
existiera: un pipeline de **GitHub Actions** ([[CI‐CD con GitHub Actions]])
corriendo sobre un runner Ubuntu limpio. Ahí, sin ningún ajuste adicional,
las 5 pruebas de Testcontainers pasaron a la primera.

Este fue, para nosotros, el aprendizaje más transferible del taller:
verificar la integración contra infraestructura real (bases de datos,
contenedores) depende de tener un entorno de ejecución consistente. Un
entorno de desarrollo local acumula configuraciones y particularidades
propias de cada máquina que un pipeline de CI, reconstruido desde cero en
cada corrida, elimina por completo. Por eso los equipos de desarrollo reales
no dependen de que Testcontainers funcione en la laptop de cada persona:
dependen de que funcione en CI.

En cuanto a JaCoCo, aprendimos que el reporte de cobertura no se combina
automáticamente entre Surefire (pruebas unitarias) y Failsafe (pruebas de
integración) — hubo que agregar explícitamente una ejecución de `merge` en
el `pom.xml` para fusionar `jacoco.exec` y `jacoco-it.exec` antes de generar
el reporte final. Sin ese paso, cualquier clase cubierta solo por pruebas
unitarias (como el consumidor de Pact) aparecía incorrectamente en 0% de
cobertura, distorsionando el número real.

## Sobre la cobertura obtenida

Con las seis técnicas de prueba funcionando (unitarias, mocks, integración
H2, integración Testcontainers, sistema HTTP, y contract testing en ambos
lados) alcanzamos un **91% de cobertura de instrucciones** y **70% de
cobertura de branches**, combinando los reportes de Surefire y Failsafe.
Ver [[Resultados y Cobertura]] para el detalle completo. El punto más débil
quedó en el manejo de excepciones SQL poco comunes dentro de la capa de
persistencia, que representaría el siguiente paso lógico de cobertura si se
continuara este proyecto.

## Conclusión

Lo más valioso del taller no fue aprender la sintaxis de cada framework de
pruebas (JUnit, Mockito, Testcontainers, Pact), sino entender *cuándo* usar
cada una y qué riesgo específico cierra cada una que las demás no cubren.
Un sistema bien probado no depende de un solo tipo de prueba, sino de la
combinación deliberada de varias, cada una respondiendo una pregunta
distinta: ¿funciona la lógica sola? ¿funciona con la base de datos real?
¿funciona a través de HTTP? ¿sigue cumpliendo su contrato con quien lo
consume? Y, algo que no esperábamos aprender: ¿el problema está en el
código, o está en el entorno donde se ejecuta?