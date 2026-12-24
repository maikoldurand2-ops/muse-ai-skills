# 47. Google Workspace MCP

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Sheets y Excel — planillas, dashboards y automatización
- **Fuente original:** https://github.com/taylorwilsdon/google_workspace_mcp
- **Estrellas en GitHub:** 3.690 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Servidor MCP y CLI que da control por lenguaje natural sobre Google Calendar, Drive, Gmail, Docs, Sheets, Slides, Forms, Tasks, Contacts y Chat, con herramientas de edición detalladas.

## Qué incluye

- Cobertura amplia de Google Workspace en un solo servidor.
- Incluye CLI y un modo de código para agentes de programación.
- Autenticación OAuth 2.1, opción de despliegue propio y soporte multiusuario.
- Funciona con cuentas gratuitas de Google y planes de Google Workspace.

## Cuándo usarla

Cuando Maiko quiere automatizar flujos que cruzan varias herramientas de Google (por ejemplo, leer respuestas de Forms, actualizar Sheets, generar Docs o Slides y avisar por Gmail), como en el trabajo administrativo de Ingenia.co_work o del CNR Brás.

## Requisitos y configuración

- Credenciales OAuth de Google Cloud y un cliente MCP. Autorizar solo los permisos necesarios. Enviar correos o modificar datos compartidos requiere confirmación.

## Flujo de trabajo

1. Conectar el servidor con los permisos mínimos.
2. Identificar los archivos y servicios implicados.
3. Proponer el flujo y pedir confirmación para acciones que envían o borran.
4. Ejecutar y verificar resultados.
5. Informar lo realizado.

## Reglas de calidad

- Permisos mínimos necesarios.
- No enviar correos ni compartir archivos sin confirmación explícita.
- No guardar credenciales en el repositorio.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Google Workspace MCP".
Fuente de referencia: https://github.com/taylorwilsdon/google_workspace_mcp
Objetivo: Servidor MCP y CLI que da control por lenguaje natural sobre Google Calendar, Drive, Gmail, Docs, Sheets, Slides, Forms, Tasks, Contacts y Chat, con herramientas de edición detalladas.
Qué debes tener en cuenta:
- Si tienes acceso a Google Workspace, identifica los archivos y servicios implicados.
- Antes de enviar, compartir o borrar, pídeme confirmación.
- Verifica el resultado y dime qué hiciste.
Flujo que debes seguir:
1. Conectar el servidor con los permisos mínimos.
2. Identificar los archivos y servicios implicados.
3. Proponer el flujo y pedir confirmación para acciones que envían o borran.
4. Ejecutar y verificar resultados.
5. Informar lo realizado.
Reglas de calidad:
- Permisos mínimos necesarios.
- No enviar correos ni compartir archivos sin confirmación explícita.
- No guardar credenciales en el repositorio.
Antes de empezar, pregúntame: qué flujo quieres automatizar, qué servicios de Google intervienen y qué acciones requieren mi confirmación. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Toma las respuestas del formulario y arma un resumen en una hoja nueva."
- "Genera un documento con el reporte semanal a partir de esta planilla."

## Crédito

Fuente original: https://github.com/taylorwilsdon/google_workspace_mcp · Licencia: MIT.
