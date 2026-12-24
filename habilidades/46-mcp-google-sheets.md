# 46. MCP Google Sheets

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Sheets y Excel — planillas, dashboards y automatización
- **Fuente original:** https://github.com/xing5/mcp-google-sheets
- **Estrellas en GitHub:** 1.030 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Servidor MCP en Python que conecta clientes compatibles con MCP a las APIs de Google Sheets y Google Drive, para crear, leer y modificar hojas de cálculo con instrucciones en lenguaje natural.

## Qué incluye

- Crear hojas de cálculo, leer y escribir rangos, agregar filas y gestionar pestañas.
- Operaciones en Drive, como listar o buscar hojas.
- Autenticación recomendada con **cuenta de servicio**; también admite otras credenciales configuradas por variables de entorno.
- Se ejecuta con `uvx mcp-google-sheets@latest`.
- Requiere configurar Google Cloud: habilitar las APIs y compartir las hojas con la cuenta de servicio.

## Cuándo usarla

Cuando Maiko quiere que un agente con MCP lea o actualice sus Google Sheets (registros del CNR Brás, reportes, planillas de clientes) de forma controlada.

## Requisitos y configuración

- Proyecto de Google Cloud con las APIs de Sheets y Drive habilitadas, credenciales (cuenta de servicio o equivalente) y cliente MCP. Las credenciales no se suben al repositorio. Última actualización del repositorio: mayo de 2026.

## Flujo de trabajo

1. Configurar credenciales y compartir las hojas necesarias.
2. Leer la estructura de la hoja.
3. Proponer los cambios antes de escribir.
4. Escribir y volver a leer para verificar.
5. Registrar qué se modificó.

## Reglas de calidad

- Dar a la cuenta de servicio acceso solo a las hojas necesarias.
- Confirmar antes de sobrescribir o borrar datos.
- No guardar claves en el repositorio.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "MCP Google Sheets".
Fuente de referencia: https://github.com/xing5/mcp-google-sheets
Objetivo: Servidor MCP en Python que conecta clientes compatibles con MCP a las APIs de Google Sheets y Google Drive, para crear, leer y modificar hojas de cálculo con instrucciones en lenguaje natural.
Qué debes tener en cuenta:
- Si tienes acceso a Google Sheets, lee primero la estructura y los datos antes de cambiar nada.
- Propón los cambios y espera mi confirmación antes de sobrescribir o borrar.
- Después de escribir, vuelve a leer y verifica.
Flujo que debes seguir:
1. Configurar credenciales y compartir las hojas necesarias.
2. Leer la estructura de la hoja.
3. Proponer los cambios antes de escribir.
4. Escribir y volver a leer para verificar.
5. Registrar qué se modificó.
Reglas de calidad:
- Dar a la cuenta de servicio acceso solo a las hojas necesarias.
- Confirmar antes de sobrescribir o borrar datos.
- No guardar claves en el repositorio.
Antes de empezar, pregúntame: qué hoja es, qué cambio necesitas y si puedo modificar datos existentes. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Lee la hoja de registros y dime cuántas filas tienen datos incompletos."
- "Agrega una columna de estado con fórmula a esta hoja."

## Crédito

Fuente original: https://github.com/xing5/mcp-google-sheets · Licencia: MIT.
