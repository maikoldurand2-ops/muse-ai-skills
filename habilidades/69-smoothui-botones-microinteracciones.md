# 69. SmoothUI: botones y micro-interacciones suaves con React, Tailwind y Motion

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su código. Para los detalles completos, consulta la fuente.

- **Categoría:** Botones y micro-interacciones UI (post de @edgrows, 23/12/2026)
- **Fuente original:** https://github.com/educlopez/smoothui (web: https://smoothui.dev)
- **Estrellas en GitHub:** 1.165 (verificado el 24/12/2026)
- **Licencia:** MIT.
- **Último commit:** 21/12/2026, 10:19 (hora de São Paulo). Versión 4.6.0. No archivado.
- **Stack:** React + Next.js + Tailwind CSS + shadcn/ui + Motion. CLI propia (`npx smoothui-cli add …`), registro shadcn (`@smoothui/...`) y soporte MCP.
- **¿Sirve directo en Google Apps Script?** No (React). Sus patrones (magnético con resorte, mantener presionado con anillo, copiar con confirmación) se pueden recrear en JS/CSS puro.

## Qué hace

Colección amplia de componentes con animaciones suaves: más de 300 componentes documentados y un conjunto de primitivas estilo shadcn. Busca micro-interacciones "agradables" con modo oscuro, accesibilidad y TypeScript.

## Botones e interruptores que incluye

Según la documentación del repositorio (`apps/docs/content/docs/`):

- **Botones:** `smooth-button` (primitiva), `button-copy`, `clip-corners-button`, `dot-morph-button`, `hold-ring-button`, `magnetic-button`.
- **Interruptores y toggles:** `switch`, `toggle`, `toggle-group`, `morph-toggle`, `motion-switch`, `music-toggle`, `rocker-switch`, `theme-toggle`, `width-switch`, `switchboard-card`.
- Otros relacionados: `border-beam`, `number-flow`, `morph-icon`, `undo-row`, `action-lift`.

## Patrones clave

- **Magnetic button:** sigue el cursor con física de resorte; fuerza y radio configurables; se desactiva en táctil, si el botón está deshabilitado y con movimiento reducido (usa `useReducedMotion`); usa transformaciones aceleradas por GPU.
- **Hold ring button:** mantener presionado mientras un anillo alrededor del icono se llena (o se vacía con `countDown`); soltar antes cancela. Con teclado: mantener Espacio o Enter; cancelar con Escape o al salir del botón. Con movimiento reducido se mantiene la duración, pero sin animar el progreso.
- **Copy button:** copia y muestra confirmación breve con cambio de icono.

## Solapamiento con otras habilidades

- El botón magnético se relaciona con **67 Codrops Magnetic Buttons** (misma idea; 67 es JavaScript sin React).
- "Mantener presionado para confirmar" se relaciona con **64 Interior** (`hold-to-confirm`).
- Las primitivas estilo shadcn se relacionan con **37 shadcn/ui**.

## Reglas de calidad

- Resortes suaves, sin rebotes exagerados en botones.
- Alternativa de teclado para gestos de mantener presionado.
- Desactivar efectos de cursor en táctil.
- Respetar `prefers-reduced-motion`.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido e indica el stack: web app de Google Apps Script (HTML puro con `HtmlService`) o proyecto React/Next.js/Tailwind.
4. Pide la revisión final en navegador (escritorio y móvil) y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "SmoothUI: botones y micro-interacciones suaves".
Fuente de referencia: https://github.com/educlopez/smoothui
Licencia de la fuente: MIT
Objetivo: diseñar botones y micro-interacciones de interfaz con buen feedback, accesibles y fieles a la marca.
Qué debes tener en cuenta:
- Pregúntame primero el stack. Si es Google Apps Script, entrega HTML + CSS + JavaScript sin build, sin React ni Tailwind, y usa google.script.run para el servidor.
- Inspírate en los patrones de la fuente, pero escribe código propio; no copies archivos completos de repositorios con licencia restringida.
- Anima solo transform y opacity cuando sea posible y respeta prefers-reduced-motion.
Flujo que debes seguir:
1. Confirmar stack y componente.
2. Elegir el patrón (magnético, hold ring, copiar, toggle).
3. Implementar con Motion en React o con JS/CSS puro en Apps Script.
4. Agregar teclado, foco y movimiento reducido.
5. Probar en escritorio y móvil.
Reglas de calidad:
- Resortes moderados.
- Teclado para mantener presionado.
- Sin efectos de cursor en táctil.
- Respetar prefers-reduced-motion.
Antes de empezar, pregúntame: qué botón o interruptor necesitas, el stack (React/Tailwind o Apps Script), y si hay acciones que requieran mantener presionado. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Agrega un botón de copiar enlace con confirmación suave a mi landing."
- "Quiero un botón de mantener presionado con anillo para confirmar una eliminación en mi web app."

## Crédito

Fuente original: https://github.com/educlopez/smoothui · Licencia: MIT
