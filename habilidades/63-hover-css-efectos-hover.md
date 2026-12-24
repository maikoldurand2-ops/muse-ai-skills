# 63. Hover.css: efectos hover en CSS puro

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es una guía propia en español, no una copia de su CSS. Por la licencia restringida, **no se incluye código de Hover.css**.

- **Categoría:** Botones y micro-interacciones UI (post de @edgrows, 23/12/2026)
- **Fuente original:** https://github.com/IanLunn/Hover (demo: http://ianlunn.github.io/Hover/)
- **Estrellas en GitHub:** 29.414 (verificado el 24/12/2026)
- **Licencia:** **restringida (doble licencia)**. GitHub la marca como "Other" (`license.txt`). Desde la v2.2.0 (24/03/2017): MIT **solo para uso personal/open source** (la aplicación no puede venderse y las modificaciones siguen open source); el **uso comercial requiere licencia de pago** (comercial, comercial extendida u OEM). Solo versiones anteriores a v2.2.0 eran MIT para uso comercial.
- **Último commit:** 11/10/2022, 17:18 (hora de São Paulo). Última versión publicada: 2.3.1 (16/04/2018). No archivado, pero sin mantenimiento reciente.
- **Stack:** CSS puro (también Sass y LESS). Sin JavaScript.
- **¿Sirve directo en Google Apps Script?** Técnicamente sí (es solo CSS), **pero** para webs de clientes o negocios (Ingenia.co_work, Dona Dulce Mordida) su licencia exige comprar la comercial. Recomendación: usar los efectos como **inspiración** y pedir a Muse CSS propio equivalente.

## Qué hace

Colección de efectos al pasar el cursor sobre enlaces, botones, logos, SVG e imágenes. Se aplican agregando una clase (prefijo `hvr-`) al elemento.

## Qué incluye

En la página de demostración del repositorio se cuentan **111 clases `hvr-`**, agrupadas así:

- **Transiciones 2D:** crecer, encoger, pulsar, rebotar hacia un lado, flotar, hundir, rotar, inclinar, "buzz", "wobble", etc.
- **Transiciones de fondo:** barridos (sweep), rellenos radiales, rectangulares, "shutter", ripple, hollow, underline/overline desde un lado o el centro.
- **Iconos:** mover, girar, rebotar, caer, crecer o desvanecer un icono dentro del botón.
- **Bordes:** fade, outline, round corners, trim, ripple in/out.
- **Sombras y brillo:** shadow, grow-shadow, float-shadow, glow, shadow radial.
- **Globos de diálogo** (speech bubbles) y **esquinas dobladas** (curls).

## Patrones clave y parámetros

- Duración típica de los efectos: **0,3 s** (transición CSS); algunos usan keyframes.
- Técnica base: `display: inline-block`, `transform: perspective(1px) translateZ(0)` para suavizar en GPU y `box-shadow: 0 0 1px rgba(0,0,0,0)` como truco de renderizado.
- Muchos efectos usan pseudo-elementos `::before`/`::after` que se desplazan o escalan detrás del texto.
- Limitación: el hover no existe en pantallas táctiles; en móvil el efecto debe tener equivalente en `:active` o `:focus-visible`.

## Receta CSS propia para Apps Script (relleno desde la izquierda)

```html
<button class="btn-relleno">Ver informe</button>
<style>
  .btn-relleno{position:relative;overflow:hidden;z-index:0;padding:10px 20px;border:2px solid #0f766e;
    background:transparent;color:#0f766e;border-radius:8px;cursor:pointer;
    transition:color .3s ease}
  .btn-relleno::before{content:"";position:absolute;inset:0;background:#0f766e;
    transform:scaleX(0);transform-origin:left;transition:transform .3s ease;z-index:-1}
  .btn-relleno:hover,.btn-relleno:focus-visible{color:#fff}
  .btn-relleno:hover::before,.btn-relleno:focus-visible::before{transform:scaleX(1)}
  @media (prefers-reduced-motion:reduce){.btn-relleno,.btn-relleno::before{transition:none}}
</style>
```

## Reglas de calidad

- **No copiar archivos de Hover.css** a proyectos comerciales sin licencia comercial; escribir efectos propios inspirados en la idea.
- Efectos cortos (0,2–0,3 s) y sutiles en apps de trabajo.
- Agregar `:focus-visible` para teclado y respetar `prefers-reduced-motion`.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido e indica el stack: web app de Google Apps Script (HTML puro con `HtmlService`) o proyecto React/Next.js/Tailwind.
4. Pide la revisión final en navegador (escritorio y móvil) y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Hover.css: efectos hover en CSS puro".
Fuente de referencia: https://github.com/IanLunn/Hover
Licencia de la fuente: doble licencia: MIT solo uso personal/open source; uso comercial de pago
Objetivo: diseñar botones y micro-interacciones de interfaz con buen feedback, accesibles y fieles a la marca.
Qué debes tener en cuenta:
- Pregúntame primero el stack. Si es Google Apps Script, entrega HTML + CSS + JavaScript sin build, sin React ni Tailwind, y usa google.script.run para el servidor.
- Inspírate en los patrones de la fuente, pero escribe código propio; no copies archivos completos de repositorios con licencia restringida.
- Anima solo transform y opacity cuando sea posible y respeta prefers-reduced-motion.
Flujo que debes seguir:
1. Confirmar si el uso es personal o comercial.
2. Elegir el tipo de efecto (2D, fondo, borde, sombra, icono).
3. Escribir CSS propio con transición de ~0,3 s.
4. Agregar estados focus-visible y active para táctil.
5. Agregar movimiento reducido y probar.
Reglas de calidad:
- No copiar CSS de Hover.css en proyectos comerciales.
- Efectos cortos y sutiles.
- Equivalente para teclado y pantallas táctiles.
- Respetar prefers-reduced-motion.
Antes de empezar, pregúntame: qué botón o enlace quieres animar, si el proyecto es personal o comercial/de cliente, y el stack. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Dame 3 ideas de hover sutiles en CSS propio para los botones de mi panel en Apps Script."
- "Quiero un efecto de relleno y una sombra al pasar el cursor, sin usar código de Hover.css."

## Crédito

Fuente original: https://github.com/IanLunn/Hover · Licencia: doble licencia: MIT solo uso personal/open source; uso comercial de pago
