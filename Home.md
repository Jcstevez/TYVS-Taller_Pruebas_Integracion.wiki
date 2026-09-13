# Taller de Pruebas de Integración y Sistema — Registraduría

## Descripción del dominio
Este proyecto simula el proceso de registro de votantes de una registraduría.
El caso de uso principal (`Registry.registerVoter`) valida reglas de negocio
(edad, estado vital, duplicados) y persiste el registro a través de un puerto
de repositorio (arquitectura limpia).

## Propósito del taller
Aplicar y comprender distintas estrategias de pruebas — integración, mocks,
Testcontainers, contract testing (Pact) y pruebas de sistema HTTP — sobre una
aplicación con arquitectura limpia (`domain`, `application`, `infrastructure`, `delivery`).

## Equipo
- Juan Camilo Estevez — Pruebas de Integración (H2), Pruebas con Mocks, Matriz de pruebas, Gestión de defectos
- Sofy Alejandra Prada Murillo — Testcontainers, Contract Testing (Pact), Pruebas de Sistema (HTTP), Cobertura JaCoCo, CI/CD

## Páginas de este Wiki
- [[Tipos de Pruebas]]
- [[Arquitectura Limpia]]
- [[Pruebas de Integración]]
- [[Pruebas con Mockito]]
- [[Pruebas de Sistema]] *(Sofy)*
- [[Testcontainers y Pact]] *(Sofy)*
- [[CI‐CD con GitHub Actions]] *(Sofy)*
- [[Conclusiones]]
- [[Resultados y Cobertura]]

## Otros entregables
- `matriz_pruebas.md` — matriz combinada de los 27 casos de prueba de ambos integrantes
- `defectos.md` — defectos analizados durante el desarrollo
- `reflexion_final.md` — reflexión y conclusiones del taller