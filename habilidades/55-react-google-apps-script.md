# 55. React Google Apps Script

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Apps Script — arquitectura profesional y web apps
- **Fuente original:** https://github.com/enuchi/React-Google-Apps-Script
- **Estrellas en GitHub:** 1.534 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Plantilla para desarrollar apps con React dentro de proyectos de Google Sheets, Docs, Forms y Slides, pensada para proyectos personales y para complementos que se publican en Google Workspace Marketplace.

## Qué incluye

- React 18 con Vite para el frontend.
- Soporte de TypeScript y estilos con Tailwind CSS.
- Comunicación entre el frontend y las funciones del servidor con google.script.run.
- Configuración de scopes del manifiesto.
- `vite-plugin-singlefile` para reunir el frontend en un solo archivo HTML que Apps Script puede servir, y subida con clasp.
- Desarrollo local con herramientas de React.

## Cuándo usarla

Cuando Maiko quiere interfaces más ricas (diálogos, barras laterales o web apps) sobre sus planillas, por ejemplo formularios de registro con validación o paneles para equipos.

## Requisitos y configuración

- Node.js, clasp y un proyecto de Apps Script.

## Flujo de trabajo

1. Crear el proyecto a partir de la plantilla.
2. Configurar el ID del script y los scopes.
3. Desarrollar el frontend en React y las funciones del servidor.
4. Compilar y subir.
5. Probar en el documento o como web app.

## Reglas de calidad

- Manejar errores y estados de carga en las llamadas al servidor.
- Pedir solo los scopes necesarios.
- No exponer datos sensibles en el frontend.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "React Google Apps Script".
Fuente de referencia: https://github.com/enuchi/React-Google-Apps-Script
Objetivo: Plantilla para desarrollar apps con React dentro de proyectos de Google Sheets, Docs, Forms y Slides, pensada para proyectos personales y para complementos que se publican en Google Workspace Marketplace.
Qué debes tener en cuenta:
- Estructura la app con React en el frontend y Apps Script en el servidor, comunicados con google.script.run.
- Incluye estados de carga y manejo de errores.
- Indica cómo compilar y subir con clasp.
Flujo que debes seguir:
1. Crear el proyecto a partir de la plantilla.
2. Configurar el ID del script y los scopes.
3. Desarrollar el frontend en React y las funciones del servidor.
4. Compilar y subir.
5. Probar en el documento o como web app.
Reglas de calidad:
- Manejar errores y estados de carga en las llamadas al servidor.
- Pedir solo los scopes necesarios.
- No exponer datos sensibles en el frontend.
Antes de empezar, pregúntame: qué interfaz necesitas, si va dentro de Sheets o Docs o como web app, y qué datos maneja. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Crea una barra lateral en React para registrar atenciones en mi hoja."
- "Convierte este formulario HTML en una interfaz React dentro de Apps Script."

## Crédito

Fuente original: https://github.com/enuchi/React-Google-Apps-Script · Licencia: MIT.
