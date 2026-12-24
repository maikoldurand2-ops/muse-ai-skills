# 51. Univer Skills

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Sheets y Excel — planillas, dashboards y automatización
- **Fuente original:** https://github.com/dream-num/skills
- **Estrellas en GitHub:** 84 (verificado el 24/12/2026)
- **Licencia:** Apache-2.0.

## Qué hace

Skills de Univer para que agentes de IA trabajen con hojas de cálculo, libros de Excel y CSV. El repositorio describe un flujo con diferencias, revisiones, aprobaciones y reversión al estilo Git para que la colaboración entre personas e IA sea revisable y segura, apoyado en Univer CLI.

## Qué incluye

- `build-with-univer`: indica qué SDK de Univer usar: Web SDK para editores incrustados, Server SDK para colaboración en tiempo real e importación/exportación de Office, AI SDK para CLI o herramientas de agentes, y Binding SDK para páginas HTML ligadas a datos de hoja.
- `univer-cli`: trabajo en terminal con archivos `.univer`, con líneas principales revisadas (`trunk`) y espacios aislados (worktrees) para cambios de agentes.
- Principio del CLI: que un comando termine bien no prueba que el resultado sea correcto; hay que releer el modelo, verificar y revisar la salida visual.
- La fusión a la línea principal es una decisión explícita de revisión.
- Requiere Node.js y acceso a la documentación y al registro npm.

## Cuándo usarla

Cuando Maiko quiere construir aplicaciones con hojas de cálculo incrustadas, o un flujo donde los cambios hechos por IA en una planilla se revisan y aprueban antes de aplicarse.

## Requisitos y configuración

- Node.js y npm para las herramientas originales.

## Flujo de trabajo

1. Definir qué se quiere construir o modificar.
2. Hacer los cambios en un espacio aislado o en una copia.
3. Revisar las diferencias.
4. Aprobar o revertir.
5. Verificar el resultado leyendo los datos y revisando la vista.

## Reglas de calidad

- No aplicar cambios de IA sin revisión.
- Verificar el resultado, no solo que el proceso terminó.
- Mantener la posibilidad de revertir.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Univer Skills".
Fuente de referencia: https://github.com/dream-num/skills
Objetivo: Skills de Univer para que agentes de IA trabajen con hojas de cálculo, libros de Excel y CSV. El repositorio describe un flujo con diferencias, revisiones, aprobaciones y reversión al estilo Git para que la colaboración entre personas e IA sea revisable y segura, apoyado en Univer CLI.
Qué debes tener en cuenta:
- Propón los cambios a la planilla como una lista de diferencias antes de aplicarlos.
- Aplica cambios solo después de mi aprobación y conserva una forma de revertir.
- Después, relee los datos y verifica el resultado.
Flujo que debes seguir:
1. Definir qué se quiere construir o modificar.
2. Hacer los cambios en un espacio aislado o en una copia.
3. Revisar las diferencias.
4. Aprobar o revertir.
5. Verificar el resultado leyendo los datos y revisando la vista.
Reglas de calidad:
- No aplicar cambios de IA sin revisión.
- Verificar el resultado, no solo que el proceso terminó.
- Mantener la posibilidad de revertir.
Antes de empezar, pregúntame: qué planilla o aplicación es, qué cambios quieres y cómo quieres revisar y aprobar. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Muéstrame las diferencias antes de actualizar esta hoja."
- "Quiero incrustar un editor de hojas de cálculo en mi web app."

## Crédito

Fuente original: https://github.com/dream-num/skills · Licencia: Apache-2.0.
