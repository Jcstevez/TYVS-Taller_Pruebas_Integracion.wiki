# Resultados y Cobertura

## Cómo se generó este reporte
La cobertura se mide con JaCoCo, combinando dos fuentes de datos de
ejecución:

- `jacoco.exec`: generado por Surefire al correr las pruebas `*Test.java`
  (unitarias, mocks, y el consumidor Pact).
- `jacoco-it.exec`: generado por Failsafe al correr las pruebas `*IT.java`
  (integración con H2, Testcontainers/PostgreSQL, sistema HTTP, y el
  proveedor Pact).

Ambos archivos se fusionan (`jacoco:merge`) en `jacoco-merged.exec`, y de ahí
se genera el reporte final combinado — sin esto, cualquier clase cubierta
solo por pruebas unitarias (como el consumidor Pact) aparecería
incorrectamente en 0%.

## Dónde corre
Este reporte se genera automáticamente en **GitHub Actions** en cada push a
`master`, usando un runner Ubuntu limpio con Docker nativo — ver
[[CI-CD con GitHub Actions]] para el porqué de esa decisión.

## Resultado final

| Paquete | Cobertura (instrucciones) | Cobertura (branches) |
|---|---|---|
| `certificados` (Pact) | 100% | 100% |
| `application.usecase` | 100% | 100% |
| `config` | 100% | n/a |
| `domain.model` | 96% | n/a |
| `infrastructure.persistence` (Testcontainers) | 91% | 12% |
| `delivery.rest` (Sistema HTTP) | 80% | n/a |
| `domain.model.rq` | 67% | n/a |
| `registry` (raíz) | 37% | n/a |
| **Total** | **91%** (51 de 578 instrucciones sin cubrir) | **70%** (7 de 24 ramas sin cubrir) |

<img width="1919" height="429" alt="image" src="https://github.com/user-attachments/assets/080151cd-0094-4851-9008-b66557757bb4" />


## Qué clases no se pudieron cubrir al 100% y por qué

- **`registry` (raíz, 37%)**: corresponde a la clase de arranque
  (`main`/`@SpringBootApplication`), que no se ejecuta dentro de las
  pruebas — es normal y esperado no cubrirla, ya que su única función es
  levantar el contexto de Spring.
- **`domain.model.rq` (67%)**: algunos getters/setters o constructores de
  DTOs auxiliares no son ejercitados directamente por ningún escenario de
  prueba, aunque sí se usan indirectamente a través de la serialización JSON
  en las pruebas de sistema.
- **`infrastructure.persistence` (91% instrucciones, pero solo 12% en
  branches)**: la mayoría de las ramas no cubiertas corresponden a manejo
  de excepciones SQL poco comunes (por ejemplo, fallos de conexión a mitad
  de una transacción), que requerirían simular fallos de infraestructura
  reales para cubrir — un candidato razonable para una siguiente iteración
  de pruebas.

## Interpretación
Un 91% de cobertura de instrucciones combinando las cinco técnicas de
prueba del taller (unitarias con mocks, integración con H2, integración con
Testcontainers/PostgreSQL, contract testing con Pact, y sistema vía HTTP)
demuestra que la lógica de negocio central (`Registry`, validaciones,
persistencia) está sólidamente cubierta. El 9% restante corresponde
mayoritariamente a código de arranque y manejo de errores excepcionales,
no a lógica de negocio sin probar.