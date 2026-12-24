# 45. ExcelMcp (sbroenne): automatizar Microsoft Excel real

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Sheets y Excel — planillas, dashboards y automatización
- **Fuente original:** https://github.com/sbroenne/mcp-server-excel
- **Estrellas en GitHub:** 1.003 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Servidor MCP y CLI que controla la aplicación Microsoft Excel real mediante su API COM oficial. Permite automatizar Power Query, recalcular fórmulas, evaluar DAX, ejecutar VBA y Python en Excel, y conservar tablas dinámicas, gráficos, macros y el modelo de datos.

## Qué incluye

- Controla Excel real, a diferencia de las herramientas que solo leen el archivo.
- **64 herramientas MCP en 33 áreas, con 437 operaciones.**
- Power Query, DAX, Power Pivot, tablas, tablas dinámicas y conexiones de datos.
- Gráficos, segmentadores, formato condicional, capturas, minigráficos.
- VBA, Python en Excel, Goal Seek, escenarios y tablas de datos.
- **Requisitos:** Windows, Microsoft Excel 2016 o posterior y un escritorio interactivo. No está pensado para Linux, macOS ni procesos por lotes en servidor.

## Cuándo usarla

Solo si Maiko trabaja en una PC con Windows y Excel instalado y necesita automatizar funciones que solo Excel real ofrece (Power Query, DAX, macros). En otros casos conviene 44.

## Requisitos y configuración

- Windows, Microsoft Excel 2016 o posterior, escritorio interactivo y un cliente MCP o el CLI.

## Flujo de trabajo

1. Confirmar que el entorno es Windows con Excel.
2. Abrir o adjuntar el libro.
3. Ejecutar las operaciones pedidas.
4. Recalcular y revisar resultados.
5. Guardar y cerrar correctamente.

## Reglas de calidad

- Guardar una copia antes de modificar libros importantes.
- No ejecutar macros de origen desconocido.
- Cuidar que Excel no quede con archivos abiertos o bloqueados.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "ExcelMcp (sbroenne): automatizar Microsoft Excel real".
Fuente de referencia: https://github.com/sbroenne/mcp-server-excel
Objetivo: Servidor MCP y CLI que controla la aplicación Microsoft Excel real mediante su API COM oficial. Permite automatizar Power Query, recalcular fórmulas, evaluar DAX, ejecutar VBA y Python en Excel, y conservar tablas dinámicas, gráficos, macros y el modelo de datos.
Qué debes tener en cuenta:
- Si el entorno es Windows con Excel y hay acceso a esta automatización, úsala para Power Query, DAX, tablas dinámicas o macros.
- Haz una copia de respaldo antes de modificar.
- Informa qué operaciones hiciste y el resultado.
Flujo que debes seguir:
1. Confirmar que el entorno es Windows con Excel.
2. Abrir o adjuntar el libro.
3. Ejecutar las operaciones pedidas.
4. Recalcular y revisar resultados.
5. Guardar y cerrar correctamente.
Reglas de calidad:
- Guardar una copia antes de modificar libros importantes.
- No ejecutar macros de origen desconocido.
- Cuidar que Excel no quede con archivos abiertos o bloqueados.
Antes de empezar, pregúntame: si usas Windows con Excel instalado, qué libro es y qué automatización necesitas. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Actualiza las consultas de Power Query de este libro y recalcula."
- "Crea una tabla dinámica con segmentadores en Excel."

## Crédito

Fuente original: https://github.com/sbroenne/mcp-server-excel · Licencia: MIT.
