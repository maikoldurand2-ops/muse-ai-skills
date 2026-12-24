# 56. Apps Script Starter (Digital Inspiration)

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Apps Script — arquitectura profesional y web apps
- **Fuente original:** https://github.com/labnol/apps-script-starter
- **Estrellas en GitHub:** 1.256 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Kit inicial de Digital Inspiration para escribir Apps Script en VS Code con JavaScript moderno, módulos ES, pruebas y lint. Vite empaqueta el código en un solo archivo y clasp lo sube al proyecto.

## Qué incluye

- Usado por Digital Inspiration para complementos publicados como Mail Merge, Form Notifications y Document Studio.
- Módulos ES: las exportaciones de src/index.js se exponen como funciones globales, porque Apps Script solo puede llamar funciones globales de primer nivel.
- Funciones personalizadas de Sheets en functions/*.js, HTML en src/html/ y el manifiesto appsscript.json se copian sin empaquetar.
- Requiere Node.js 20.19+ o 22.12+ y la API de Apps Script activada.
- Ejemplo incluido: un menú que abre una barra lateral.

## Cuándo usarla

Para proyectos profesionales de Apps Script de Maiko que necesitan código modular, pruebas y despliegue repetible con clasp.

## Requisitos y configuración

- Node.js 20.19+ o 22.12+, clasp y la API de Apps Script habilitada.

## Flujo de trabajo

1. Crear el proyecto desde el kit.
2. Iniciar sesión en clasp y vincular o crear el script.
3. Escribir módulos y exportar las funciones públicas.
4. Compilar y desplegar.
5. Probar en Google.

## Reglas de calidad

- Exportar en src/index.js toda función que Apps Script deba llamar (triggers, doGet, funciones de menú).
- Mantener pruebas y lint al día.
- No subir credenciales.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Apps Script Starter (Digital Inspiration)".
Fuente de referencia: https://github.com/labnol/apps-script-starter
Objetivo: Kit inicial de Digital Inspiration para escribir Apps Script en VS Code con JavaScript moderno, módulos ES, pruebas y lint. Vite empaqueta el código en un solo archivo y clasp lo sube al proyecto.
Qué debes tener en cuenta:
- Organiza el código de Apps Script en módulos ES, con las funciones públicas exportadas para que Apps Script pueda llamarlas.
- Incluye lint y pruebas cuando sea posible.
- Explica cómo compilar y desplegar con clasp.
Flujo que debes seguir:
1. Crear el proyecto desde el kit.
2. Iniciar sesión en clasp y vincular o crear el script.
3. Escribir módulos y exportar las funciones públicas.
4. Compilar y desplegar.
5. Probar en Google.
Reglas de calidad:
- Exportar en src/index.js toda función que Apps Script deba llamar (triggers, doGet, funciones de menú).
- Mantener pruebas y lint al día.
- No subir credenciales.
Antes de empezar, pregúntame: qué proyecto es, si es nuevo o existente y si quieres pruebas. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Pasa mi proyecto de Apps Script a una estructura modular con Vite y clasp."
- "Agrega pruebas a las funciones de cálculo de mi hoja."

## Crédito

Fuente original: https://github.com/labnol/apps-script-starter · Licencia: MIT.
