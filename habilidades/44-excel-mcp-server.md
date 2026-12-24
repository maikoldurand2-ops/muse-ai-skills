# 44. Excel MCP Server (haris-musa)

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Sheets y Excel — planillas, dashboards y automatización
- **Fuente original:** https://github.com/haris-musa/excel-mcp-server
- **Estrellas en GitHub:** 4.437 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Servidor MCP de código abierto que permite a clientes de IA crear, leer y editar archivos de Excel con gráficos, tablas dinámicas, segmentadores y fórmulas, sin tener Microsoft Excel instalado. Funciona en Windows, macOS y Linux.

## Qué incluye

- Basado en `openpyxl`.
- Gráficos de columna, barra, línea, área, torta, dispersión y otros, incluidos los tipos de Excel 2016 (cascada, histograma, Pareto, mapa de árbol, embudo).
- Tablas dinámicas reales, segmentadores (slicers), líneas de tiempo y minigráficos (sparklines).
- Motor de cálculo propio (479 funciones) para obtener valores sin abrir Excel; arreglos dinámicos (`FILTER`, `SORT`, `UNIQUE`, `SEQUENCE`, `LET`).
- Rastrear precedentes y dependientes, evaluar una fórmula paso a paso y Goal Seek.
- Formato condicional, validación de datos, tablas, ordenar, filtrar, buscar y reemplazar.
- VBA: puede leer el código; escribirlo está desactivado salvo que se inicie con `--allow-vba-write`, y nunca ejecuta macros.

## Cuándo usarla

Cuando un agente con MCP tiene que crear o modificar archivos .xlsx con gráficos y tablas dinámicas, por ejemplo dashboards o reportes para clientes de Ingenia.co_work, sin depender de Excel instalado.

## Requisitos y configuración

- Un cliente compatible con MCP y Python/`uvx`. No requiere Microsoft Excel.

## Flujo de trabajo

1. Conectar el servidor al cliente MCP.
2. Leer el archivo y entender su estructura.
3. Aplicar cambios: datos, fórmulas, formato, gráficos o tablas dinámicas.
4. Revisar valores calculados y errores.
5. Guardar una copia y entregar.

## Reglas de calidad

- Trabajar sobre una copia del archivo original.
- Verificar los resultados calculados.
- No activar la escritura de VBA salvo necesidad explícita.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Excel MCP Server (haris-musa)".
Fuente de referencia: https://github.com/haris-musa/excel-mcp-server
Objetivo: Servidor MCP de código abierto que permite a clientes de IA crear, leer y editar archivos de Excel con gráficos, tablas dinámicas, segmentadores y fórmulas, sin tener Microsoft Excel instalado. Funciona en Windows, macOS y Linux.
Qué debes tener en cuenta:
- Si tienes acceso a herramientas de Excel, crea o edita el archivo con fórmulas, formato, gráficos o tablas dinámicas según te pida.
- Trabaja sobre una copia y verifica los valores calculados.
- Dime qué cambiaste y qué verificaste.
Flujo que debes seguir:
1. Conectar el servidor al cliente MCP.
2. Leer el archivo y entender su estructura.
3. Aplicar cambios: datos, fórmulas, formato, gráficos o tablas dinámicas.
4. Revisar valores calculados y errores.
5. Guardar una copia y entregar.
Reglas de calidad:
- Trabajar sobre una copia del archivo original.
- Verificar los resultados calculados.
- No activar la escritura de VBA salvo necesidad explícita.
Antes de empezar, pregúntame: qué archivo es, qué quieres obtener (tabla, gráfico, dashboard) y qué datos contiene. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Crea un dashboard en Excel con gráfico de barras y tabla dinámica a partir de esta planilla."
- "Agrega formato condicional y minigráficos a este reporte."

## Crédito

Fuente original: https://github.com/haris-musa/excel-mcp-server · Licencia: MIT.
