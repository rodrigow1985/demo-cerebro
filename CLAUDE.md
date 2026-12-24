# demo-cerebro - Instrucciones para Claude

Este repositorio es el cerebro de la plataforma de "Empresa Demo": la fuente de verdad del producto y del equipo. Datos ficticios.

## Qué leer según la tarea

| Tarea | Qué leer |
|---|---|
| Analizar una funcionalidad | `producto/glosario.md`, `producto/modulos/<modulo>/modulo.md`, los análisis previos del módulo y `plantillas/analisis-funcional.md` |
| Programar | `estandares/estandar-de-codigo.md`, el análisis aprobado y `decisiones/` |
| Entender el proceso | `procesos/flujo-de-trabajo.md` |

## Reglas

- Español, lenguaje de negocio en `producto/`. Fechas `YYYY-MM-DD`. Guión común `-`, sin rayas largas.
- Todo cambio por pull request, en una rama `docs/<clave-jira>-<descripcion>`. Commits `docs(<modulo>): ...` con `Refs: <clave-jira>`.
- No se inventan reglas del negocio: lo que no se sabe va a "Preguntas abiertas".
- El análisis funcional pasa por los estados Borrador, En aprobación, Aprobado e Implementado.
- Sin secretos ni datos de clientes.
