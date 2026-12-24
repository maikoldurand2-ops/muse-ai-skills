# 48. Anthropic Knowledge Work Plugins

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Sheets y Excel — planillas, dashboards y automatización
- **Fuente original:** https://github.com/anthropics/knowledge-work-plugins
- **Estrellas en GitHub:** 38.577 (verificado el 24/12/2026)
- **Licencia:** Apache-2.0.

## Qué hace

Plugins de Anthropic para trabajo de oficina, pensados para Claude Cowork y compatibles con Claude Code. Cada plugin agrupa skills, conectores y comandos para un rol; para planillas destacan los de finanzas, datos y pequeñas empresas.

## Qué incluye

- **Finanzas:** `financial-statements`, `variance-analysis`, `reconciliation`, `journal-entry`, `close-management`, `audit-support`.
- **Datos:** `analyze`, `build-dashboard`, `create-viz`, `validate-data`, `explore-data`, `sql-queries`.
- **Pequeñas empresas:** `cash-flow-snapshot`, `inventory-planner`, `proposal-builder`, `invoice-chase`, `business-pulse`, `month-end-prep`, entre muchas otras.
- Otros plugins: productividad, ventas, soporte, producto, marketing, operaciones, recursos humanos, legal y diseño.
- Están pensados para personalizarse con las herramientas y procesos de cada empresa.

## Cuándo usarla

Para tareas administrativas y financieras de Ingenia.co_work y de sus clientes: flujo de caja, inventario, propuestas, cobro de facturas pendientes, conciliaciones y dashboards.

## Requisitos y configuración

- Ninguno para aplicar los criterios. Los plugins originales están pensados para Claude Cowork o Claude Code.

## Flujo de trabajo

1. Definir la tarea de negocio y los datos disponibles.
2. Validar los datos antes de calcular.
3. Aplicar el análisis o documento correspondiente.
4. Revisar cifras, conciliaciones y supuestos.
5. Entregar con explicación de los resultados.

## Reglas de calidad

- Validar los datos antes de analizar.
- No inventar cifras; separar datos reales de estimaciones.
- Explicar diferencias y supuestos.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Anthropic Knowledge Work Plugins".
Fuente de referencia: https://github.com/anthropics/knowledge-work-plugins
Objetivo: Plugins de Anthropic para trabajo de oficina, pensados para Claude Cowork y compatibles con Claude Code. Cada plugin agrupa skills, conectores y comandos para un rol; para planillas destacan los de finanzas, datos y pequeñas empresas.
Qué debes tener en cuenta:
- Ayúdame con tareas administrativas y financieras: flujo de caja, inventario, propuestas, cobros, conciliaciones, análisis de variaciones o dashboards.
- Valida los datos antes de calcular y dime si encuentras inconsistencias.
- Separa datos reales de estimaciones y explica los supuestos.
Flujo que debes seguir:
1. Definir la tarea de negocio y los datos disponibles.
2. Validar los datos antes de calcular.
3. Aplicar el análisis o documento correspondiente.
4. Revisar cifras, conciliaciones y supuestos.
5. Entregar con explicación de los resultados.
Reglas de calidad:
- Validar los datos antes de analizar.
- No inventar cifras; separar datos reales de estimaciones.
- Explicar diferencias y supuestos.
Antes de empezar, pregúntame: qué tarea de negocio es, qué datos tienes y qué formato de entrega necesitas. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Arma un resumen de flujo de caja del mes con esta planilla."
- "Prepara una propuesta comercial para un cliente de video."

## Crédito

Fuente original: https://github.com/anthropics/knowledge-work-plugins · Licencia: Apache-2.0.
