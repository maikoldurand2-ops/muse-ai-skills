# 65. Uiverse Galaxy: miles de botones y elementos UI en CSS o Tailwind

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español; no se copian elementos de la colección. Para ver los diseños, consulta la fuente.

- **Categoría:** Botones y micro-interacciones UI (post de @edgrows, 23/12/2026)
- **Fuente original:** https://github.com/uiverse-io/galaxy (plataforma: https://uiverse.io)
- **Estrellas en GitHub:** 15.743 (verificado el 24/12/2026)
- **Licencia:** MIT (el README pide, sin obligar, dar crédito al autor original y a Uiverse.io).
- **Último commit:** 02/09/2024, 11:32 (hora de São Paulo). No archivado, pero el repositorio no recibe actualizaciones desde entonces; la plataforma uiverse.io sigue siendo el lugar para explorar.
- **Stack:** HTML + CSS (la mayoría) o Tailwind CSS. Sin framework obligatorio.
- **¿Sirve directo en Google Apps Script?** **Sí**, los elementos en CSS puro se pegan tal cual en el HTML de `HtmlService` (los de Tailwind requieren cargar Tailwind, poco práctico en Apps Script).

## Qué hace

Archivo abierto de más de 3.000 elementos de interfaz creados por la comunidad de Uiverse.io y subidos automáticamente al repositorio.

## Qué incluye

Conteo de archivos por carpeta (24/12/2026):

| Carpeta | Archivos |
|---|---|
| Buttons | 1.231 |
| Cards | 726 |
| loaders | 718 |
| Toggle-switches | 260 |
| Inputs | 226 |
| Forms | 180 |
| Checkboxes | 171 |
| Patterns | 103 |
| Radio-buttons | 102 |
| Tooltips | 62 |
| Notifications | 23 |

En una muestra de 50 botones del repositorio, ninguno cargaba Tailwind: casi todos son HTML + `<style>` con CSS puro, lo que los hace fáciles de llevar a Apps Script.

## Cómo aprovecharlo con Muse AI

1. Explorar visualmente en uiverse.io (botones, loaders, toggles) y elegir 1–3 referencias.
2. Pedir a Muse que **adapte la idea** (forma, animación, colores) a la marca, no que copie el diseño exacto sin revisar calidad.
3. Revisar accesibilidad: muchos elementos de la comunidad no tienen foco visible, etiquetas ni movimiento reducido.
4. Unificar estilos: si se mezclan botones de distintos autores, definir antes tokens de color, radio y tipografía.

## Patrones frecuentes en botones de la colección

- Flechas o iconos que se deslizan al hacer hover.
- Fondos que se rellenan desde un lado con pseudo-elementos.
- Botones "3D" con sombra inferior que se hunden al presionar.
- Bordes animados con degradados.
- Loaders que reemplazan el texto mientras se procesa.

## Reglas de calidad

- Revisar cada elemento antes de usarlo: contraste, foco, tamaño táctil mínimo (~44 px de alto recomendable en móvil).
- Dar crédito al autor y a Uiverse.io cuando se use un diseño tal cual.
- Mantener coherencia visual con el resto de la interfaz.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido e indica el stack: web app de Google Apps Script (HTML puro con `HtmlService`) o proyecto React/Next.js/Tailwind.
4. Pide la revisión final en navegador (escritorio y móvil) y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Uiverse Galaxy: botones y elementos UI en CSS".
Fuente de referencia: https://github.com/uiverse-io/galaxy
Licencia de la fuente: MIT (atribución apreciada)
Objetivo: diseñar botones y micro-interacciones de interfaz con buen feedback, accesibles y fieles a la marca.
Qué debes tener en cuenta:
- Pregúntame primero el stack. Si es Google Apps Script, entrega HTML + CSS + JavaScript sin build, sin React ni Tailwind, y usa google.script.run para el servidor.
- Inspírate en los patrones de la fuente, pero escribe código propio; no copies archivos completos de repositorios con licencia restringida.
- Anima solo transform y opacity cuando sea posible y respeta prefers-reduced-motion.
Flujo que debes seguir:
1. Definir el elemento y el contexto.
2. Elegir referencias de la colección.
3. Adaptar a los colores y tipografía del proyecto.
4. Corregir accesibilidad (foco, etiquetas, contraste, movimiento reducido).
5. Probar en escritorio y móvil.
Reglas de calidad:
- Revisar accesibilidad de cada elemento comunitario.
- Coherencia con el sistema visual.
- Dar crédito cuando se use un diseño tal cual.
- Preferir CSS puro en Apps Script.
Antes de empezar, pregúntame: qué tipo de elemento buscas (botón, loader, toggle), para qué proyecto y stack, y los colores de marca. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Busca ideas de botones con flecha animada para la web de bompar-odonto y adáptalas a CSS puro."
- "Quiero un loader para el botón de enviar de mi formulario de Apps Script."

## Crédito

Fuente original: https://github.com/uiverse-io/galaxy · Licencia: MIT (atribución apreciada)
