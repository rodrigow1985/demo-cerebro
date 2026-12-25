# Flujo de trabajo

Cómo recorre un pedido el equipo, desde que entra hasta que llega a producción.

## Estados de una funcionalidad en Jira

| Estado | Qué pasa | Firma para salir |
|---|---|---|
| Solicitada | El requirente cargó la ficha | |
| En análisis | La IA redacta el análisis funcional | Firma 1 para entrar: responsable de producto |
| Análisis en aprobación | Requirente y líder técnico revisan el análisis | Firma 2: líder técnico y requirente |
| Lista para desarrollar | Hay tareas creadas, esperando turno | |
| En desarrollo | Las tareas están en curso | Firma 3 en cada pull request: otra persona |
| En test | El tester verifica en el ambiente de test | Firma 4: tester |
| Lista para producción | Espera la publicación | Firma 5: líder técnico |
| En producción | Disponible para los usuarios | |

## Tareas en Jira

Cada funcionalidad se construye con una o más tareas. Cada tarea es una tarjeta propia, unida a su funcionalidad con el vínculo "Relates", con una etiqueta de área (`desarrollo`, `prueba`, `infraestructura` o `documentacion`). La primera línea de su descripción dice `Implementa a <clave-funcionalidad>`.

La tarea usa las mismas columnas que la funcionalidad y sigue al código:

| Estado | Cuándo |
|---|---|
| Lista para desarrollar | Al crearla |
| En desarrollo | Cuando empieza la programación |
| En test | Cuando su pull request se integró y el código se publicó en test |
| En producción | Cuando la versión se publicó en producción |

Las ramas, commits y pull requests que llevan la clave de la tarea aparecen solos en su tarjeta.

## Ramas

- `main` está protegida: solo se integra por pull request, con una aprobación de otra persona y todos los controles en verde.
- Rama por tarea: `<tipo>/<clave-jira>-<descripcion-corta>`. Tipos: `feature`, `fix`, `chore`, `docs`.

## Commits

Formato Conventional Commits, en español:

```
<tipo>(<modulo>): <descripción en imperativo y minúsculas>

<por qué se hizo, opcional>

Refs: <clave-jira>
```

## Controles en cada pull request

Estilo, tipos, pruebas con cobertura mínima del 80%, construcción, formato de commits, búsqueda de secretos, revisión de dependencias, análisis de seguridad del código y revisión de IA. La revisión de IA comenta; no aprueba.

## Despliegue

Al integrar en `main` se construye un solo paquete, que se publica en test, se verifica y espera la Firma 5 para publicarse en producción.

## Definición de terminado

Una funcionalidad está terminada cuando está en producción, la tarjeta de Jira tiene la evidencia de la entrega y el cerebro está actualizado.
