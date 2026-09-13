# CI/CD con GitHub Actions

## Por qué existe esta página
Durante el desarrollo del taller, Testcontainers no lograba conectarse a
Docker en los computadores Windows del equipo (ver el detalle completo en
[[Testcontainers y Pact]]). La causa raíz era una incompatibilidad entre
Docker Desktop y la librería `docker-java`, no un error de configuración
que se pudiera arreglar indefinidamente probando combinaciones distintas.

En vez de seguir peleando con el entorno local, movimos la ejecución de
todas las pruebas a un entorno reproducible y limpio: **GitHub Actions**.

## Qué hace el workflow
El archivo `.github/workflows/tests.yml` define un pipeline que se dispara
automáticamente en cada `push` o `pull request` a `master`:

```yaml
name: Pruebas de Integración y Sistema

on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout del código
        uses: actions/checkout@v4

      - name: Configurar JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
          cache: 'maven'

      - name: Ejecutar pruebas (unitarias + integración + sistema)
        working-directory: ./registraduria
        run: mvn clean verify

      - name: Publicar reporte de cobertura JaCoCo (combinado)
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report-combinado
          path: registraduria/target/site/jacoco-merged/

      - name: Publicar resultados de pruebas
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: surefire-failsafe-reports
          path: |
            registraduria/target/surefire-reports/
            registraduria/target/failsafe-reports/
```

## Por qué funciona aquí y no en Windows
El runner de GitHub Actions es una máquina Ubuntu limpia con Docker
instalado de fábrica, sin el proxy de Docker Desktop que causaba el
problema de versión de API en Windows. `mvn clean verify` corre exactamente
igual que en local, pero Testcontainers sí encuentra un Docker compatible
de inmediato.

## Resultado
Con el workflow corriendo en CI, las 5 pruebas de
`RegistryRepositoryPostgresIT` (Testcontainers/PostgreSQL) pasan sin
omisiones por primera vez en todo el desarrollo del taller:

[INFO] Running edu.unisabana.tyvs.registry.infrastructure.persistence.RegistryRepositoryPostgresIT
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 7.130 s

[INFO] Results:
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0

[INFO] BUILD SUCCESS


El workflow también publica dos artefactos descargables en cada corrida:
- `jacoco-report-combinado`: el reporte de cobertura fusionado (unitarias +
  integración + sistema)
- `surefire-failsafe-reports`: los resultados detallados de cada prueba

## Aprendizaje
Un pipeline de CI no es solo una conveniencia de automatización — en este
caso fue la diferencia entre poder ejecutar una técnica de prueba completa
(Testcontainers) o no. Verificar la integración contra una base de datos
real depende de tener Docker funcionando de forma consistente, algo que un
entorno de desarrollo local (con sus años de configuraciones acumuladas,
versiones de herramientas, y particularidades de cada máquina) no siempre
garantiza. Un entorno de CI, reconstruido desde cero en cada corrida,
elimina esa variable por completo.

## Código relacionado
- [tests.yml](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/.github/workflows/tests.yml)
- [pom.xml](https://github.com/Jcstevez/TYVS-Taller_Pruebas_Integracion/blob/master/registraduria/pom.xml)