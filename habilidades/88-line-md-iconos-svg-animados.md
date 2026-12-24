# 88. line-md: iconos SVG animados sin JavaScript + recetas propias en SVG/CSS

> Guía técnica propia en español para **Muse AI**, basada en el repositorio MIT `cyberalien/line-md` (Material Line Icons, de Vjacheslav Trushkin, autor de Iconify). No copia sus archivos: las recetas de abajo son código propio.

- **Categoría:** iconos animados para apps y sitios web (post 9 de @awe0_io, 24/12/2026)
- **Fuente de referencia:** https://github.com/cyberalien/line-md · Catálogo: https://icon-sets.iconify.design/line-md/
- **Estrellas en GitHub:** 387 (verificado el 24/12/2026)
- **Licencia:** MIT (`license.txt`, `package.json` y metadatos de `line-md.json`). Uso comercial permitido.
- **Último commit:** `2ed2255`, 03/03/2026, 04:14 (hora de São Paulo). No archivado. Es un set de iconos terminado (versión 3.0.5): lleva meses sin cambios, pero no está abandonado ni archivado.
- **Origen en el post:** punto 7 de "点赞会跳、铃铛会晃，8 个动态图标库" ("El like salta, la campana se balancea: 8 librerías de iconos animados").
- **Qué es:** 1.218 iconos (según `line-md.json`) con estilo de línea de Material Design, **animados sin JavaScript**. La mayoría usa una animación de "dibujado": las formas del icono aparecen una por una. Hay variantes con sufijo `-loop` (166, en bucle) y `-transition` (54, que pasan de un icono a otro).
- **Formatos:** `svg/` (animación SVG dentro del propio archivo, funciona en todos los navegadores), `svg-style/` (animación CSS dentro del SVG, respeta `prefers-reduced-motion`), `css-json/` (SVG y CSS separados, para herramientas de compilación), `svg-static/` (sin animación) y `svg-frames-120fps/` (un SVG por fotograma).
- **¿Sirve en Google Apps Script?** Sí, es la opción más directa: se inserta el SVG en el HTML o se usa como `<img>`, sin librerías. Los archivos del CDN de jsDelivr responden con CORS abierto, así que también se pueden traer con `fetch` e insertarlos en línea.

## Por qué esta librería

Es la única del post que anima **sin JavaScript** y funciona en cualquier stack (HTML puro, Apps Script, React, Next). Su filosofía coincide con la buena UX: la animación de dibujado llama la atención solo un momento, cuando el icono aparece, y dura poco. El propio README desaconseja los rebotes y los bucles porque distraen y gastan batería en móvil.

**Salvedad de Safari:** según el README (escrito a fines de 2025), la versión CSS (`svg-style/`) no funcionaba en Safari porque no soportaba la función `path()` para el atributo `d`. No pude probar Safari. Por eso, para producción, usar la carpeta `svg/` (animación SVG) y resolver el movimiento reducido como se explica abajo.

## Cuándo usarla

- Confirmaciones: check que se dibuja al guardar o enviar un formulario.
- Iconos que aparecen al cargar una sección o al mostrar un mensaje de éxito o error.
- Indicador de carga (`loading-loop`) mientras dura una espera.
- Transiciones de estado: menú que pasa a X (`menu-to-close-transition`), reproducir/pausar, etc.
- Web apps de Apps Script donde no se quiere añadir librerías.

## Uso

### Como imagen (lo más simple)

```html
<img src="https://cdn.jsdelivr.net/npm/line-md@3/svg/confirm-circle.svg" width="28" height="28" alt="Guardado">
```

La animación se reproduce al cargar la imagen. Limitación: dentro de `<img>` el icono **no toma `currentColor`** (se ve negro) y no se puede reiniciar desde la página.

### En línea (recomendado: hereda el color y se puede reiniciar)

```html
<span id="icono-ok" style="color:#16a34a"></span>
<script>
  // Inserta el SVG en línea para que herede currentColor
  async function ponerIconoLineMd(contenedor, nombre) {
    const r = await fetch("https://cdn.jsdelivr.net/npm/line-md@3/svg/" + nombre + ".svg");
    contenedor.innerHTML = await r.text();
  }
  // Reinicia la animación, por ejemplo cada vez que se confirma un guardado
  function repetirAnimacion(contenedor) {
    contenedor.querySelectorAll("animate, animateTransform").forEach(a => a.beginElement());
  }
</script>
```

Si la política del cliente no permite CDN, descargar los pocos SVG necesarios de la carpeta `svg/` y pegarlos directamente en el HTML.

### Con Iconify (web component)

```html
<script src="https://code.iconify.design/iconify-icon/3.0.0/iconify-icon.min.js"></script>
<iconify-icon icon="line-md:confirm-circle" width="28"></iconify-icon>
```

Verificado en Chrome: el componente pide el icono a `api.iconify.design` y la animación se reproduce. En React también existe `@iconify/react`.

### Cuidados

- **Movimiento reducido:** la versión `svg/` usa animación SVG, que **no** responde a `prefers-reduced-motion` (comprobado en Chrome: con esa preferencia activada la animación igual avanza). Si el usuario pide movimiento reducido, mostrar la versión estática de `svg-static/` o una receta propia.
- **IDs repetidos:** algunos iconos (por ejemplo `check-all`) usan una máscara con un ID fijo. Si se inserta el mismo icono dos veces en línea, el ID se repite (comprobado). Usar cada icono con máscara una sola vez por página o cambiar el ID de la copia.
- **Bucles:** usar los iconos `-loop` solo para cargas en curso y detenerlos al terminar.

## Recetas propias en SVG/CSS (sin librerías, sirven en Apps Script)

Para uno o pocos iconos, estas recetas pesan mucho menos que cualquier librería y dan control total sobre cuándo se anima. Probadas en Chrome headless el 24/12/2026, con y sin movimiento reducido.

```html
<!-- 1. Campana: vibra UNA vez cuando llega un aviso nuevo -->
<button id="btn-avisos" aria-label="Notificaciones">
  <svg class="ico campana" viewBox="0 0 24 24" aria-hidden="true">
    <g class="cuerpo" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.94 1.94 0 0 0 3.4 0"/>
    </g>
    <circle class="punto" cx="18.5" cy="5" r="3.2" fill="#e0245e"/>
  </svg>
</button>

<!-- 2. Corazón / like con salto -->
<button id="btn-like" aria-pressed="false" aria-label="Me gusta">
  <span class="corazon"><svg class="ico" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 21s-7.5-4.6-9.6-9.2C1 8.6 3 5 6.5 5c2 0 3.4 1.1 4.1 2.3l1.4 2 1.4-2C14.1 6.1 15.5 5 17.5 5 21 5 23 8.6 21.6 11.8 19.5 16.4 12 21 12 21z" stroke-width="2" stroke-linejoin="round"/></svg></span>
</button>

<!-- 3. Check que se dibuja al confirmar -->
<svg id="ico-check" class="ico check" viewBox="0 0 24 24" role="img" aria-label="Pendiente">
  <circle cx="12" cy="12" r="9.5"/><path d="M8 12l3 3 5-5"/>
</svg>

<!-- 4. Menú hamburguesa que pasa a X -->
<button id="btn-menu" aria-expanded="false" aria-label="Abrir menú">
  <svg class="ico menu-x" viewBox="0 0 24 24" aria-hidden="true">
    <line class="l1" x1="4" y1="6" x2="20" y2="6"/><line class="l2" x1="4" y1="12" x2="20" y2="12"/><line class="l3" x1="4" y1="18" x2="20" y2="18"/>
  </svg>
</button>
```

```css
.ico { width: 28px; height: 28px; display: inline-block; vertical-align: middle; overflow: visible; }
.ico * { transform-box: fill-box; }

/* 1. Campana */
@keyframes campana-vibrar {
  0%, 100% { transform: rotate(0); }
  15% { transform: rotate(16deg); }
  30% { transform: rotate(-13deg); }
  45% { transform: rotate(9deg); }
  60% { transform: rotate(-6deg); }
  75% { transform: rotate(3deg); }
}
.campana .cuerpo { transform-origin: 50% 8%; }
.campana.vibrar .cuerpo { animation: campana-vibrar 0.8s ease-in-out 1; }
.campana .punto { opacity: 0; transform: scale(0); transition: opacity .2s, transform .2s; transform-origin: center; }
.campana.nueva .punto { opacity: 1; transform: scale(1); }

/* 2. Corazón */
@keyframes corazon-salto {
  0% { transform: scale(1); }
  30% { transform: scale(0.8); }
  60% { transform: scale(1.25); }
  100% { transform: scale(1); }
}
.corazon path { fill: transparent; stroke: currentColor; transition: fill .2s; }
.corazon.activo path { fill: #e0245e; stroke: #e0245e; }
.corazon.saltar svg { animation: corazon-salto 0.45s ease-out 1; }

/* 3. Check dibujado */
.check circle, .check path { fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
.check circle { stroke-dasharray: 60; stroke-dashoffset: 60; }
.check path { stroke-dasharray: 16; stroke-dashoffset: 16; }
.check.ok circle { animation: trazo 0.5s ease-out forwards; }
.check.ok path { animation: trazo 0.25s ease-out 0.45s forwards; }
@keyframes trazo { to { stroke-dashoffset: 0; } }

/* 4. Menú ↔ X */
.menu-x line { stroke: currentColor; stroke-width: 2; stroke-linecap: round; transition: transform .25s ease, opacity .2s; transform-origin: center; transform-box: view-box; }
.menu-x.abierto .l1 { transform: translateY(6px) rotate(45deg); }
.menu-x.abierto .l2 { opacity: 0; }
.menu-x.abierto .l3 { transform: translateY(-6px) rotate(-45deg); }

/* Accesibilidad */
@media (prefers-reduced-motion: reduce) {
  .campana.vibrar .cuerpo, .corazon.saltar svg { animation: none; }
  .check.ok circle, .check.ok path { animation: none; stroke-dashoffset: 0; }
  .menu-x line, .campana .punto, .corazon path { transition: none; }
}
```

```js
// Reproduce una animación de clase una sola vez y la limpia al terminar
function animarUnaVez(el, clase) {
  el.classList.remove(clase);
  if (matchMedia("(prefers-reduced-motion: reduce)").matches) return; // sin animación: no deja clases colgadas
  void el.offsetWidth; // reinicia la animación aunque se repita el evento
  el.classList.add(clase);
  const fin = () => { el.classList.remove(clase); el.removeEventListener("animationend", fin); };
  el.addEventListener("animationend", fin);
}

// Campana: vibra solo cuando llega un aviso nuevo; el punto queda hasta que se lee
const campana = document.querySelector(".campana");
function avisoNuevo() {
  campana.classList.add("nueva");
  animarUnaVez(campana, "vibrar");
}

// Corazón: alterna estado y salta solo al marcar
const btnLike = document.getElementById("btn-like");
const corazon = btnLike.querySelector(".corazon");
btnLike.addEventListener("click", () => {
  const activo = corazon.classList.toggle("activo");
  btnLike.setAttribute("aria-pressed", String(activo));
  if (activo) animarUnaVez(corazon, "saltar");
});

// Check: se dibuja cuando el guardado se confirma
const check = document.getElementById("ico-check");
function guardadoConfirmado() {
  check.classList.remove("ok"); void check.getBoundingClientRect();
  check.classList.add("ok");
  check.setAttribute("aria-label", "Guardado");
}

// Menú ↔ X
const btnMenu = document.getElementById("btn-menu");
btnMenu.addEventListener("click", () => {
  const abierto = btnMenu.querySelector(".menu-x").classList.toggle("abierto");
  btnMenu.setAttribute("aria-expanded", String(abierto));
  btnMenu.setAttribute("aria-label", abierto ? "Cerrar menú" : "Abrir menú");
});
```

En Apps Script, si el guardado se hace con `google.script.run`, llamar a `guardadoConfirmado()` dentro de `withSuccessHandler`, no al pulsar el botón, para que el check solo aparezca si realmente se guardó.

## Buenas prácticas UX para iconos animados

1. **La campana solo vibra cuando llega una notificación nueva.** Una animación constante hace pensar que siempre hay algo sin leer (regla señalada por @ai_haibara8 en el hilo del post). Para "sin leer", dejar el punto o contador estático.
2. **Animar al interactuar o ante un evento**, nunca por decoración continua.
3. **Nada de bucles infinitos** salvo indicadores de carga mientras dura la espera.
4. **Respetar `prefers-reduced-motion`**: en CSS propio con `@media`; con line-md `svg/`, mostrando la versión estática.
5. **Botones de solo icono con `aria-label`**; iconos decorativos con `aria-hidden="true"`; estados con `aria-pressed` o `aria-expanded`.
6. **Duración corta** (menos de ~1 s) y animar `transform`, `opacity` o el trazo, no propiedades que recalculan el layout.

## Relación con otras habilidades

- **87 AnimateIcons:** iconos que reaccionan al hover o al clic, en React o con web component; line-md es mejor para dibujados sin JavaScript.
- **62-69 botones y micro-interacciones:** para animar el botón completo.
- **52-61 Google Apps Script:** estructura y buenas prácticas de las web apps donde se insertan estos iconos.
- **40 Emil Kowalski Skills:** criterio general de movimiento en interfaces.

## Reglas de calidad

1. Pocos iconos animados por pantalla.
2. Un solo estilo de iconos por proyecto.
3. Revisar en escritorio, en móvil y con movimiento reducido; si no se pudo probar en Safari, decirlo.
4. No usar iconos `-loop` como adorno.

## Cómo usarla en Muse AI

1. Adjunta este archivo o pega el bloque de activación.
2. Indica el proyecto, el stack, qué iconos animar y qué evento dispara cada animación.
3. Pide la revisión en navegador, en móvil y con movimiento reducido.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "line-md: iconos SVG animados sin JavaScript + recetas propias en SVG/CSS".
Fuente de referencia: https://github.com/cyberalien/line-md (licencia MIT)
Objetivo: añadir iconos animados livianos a apps, web apps de Google Apps Script y sitios web, sin librerías pesadas.
Qué debes tener en cuenta:
- Para confirmaciones y apariciones usa line-md de la carpeta svg (animación SVG, sin JavaScript). Insértalo en línea si debe heredar el color del texto; como <img> se ve negro y no se puede reiniciar.
- Para uno o pocos iconos con comportamiento propio (campana, like, check, menú), usa las recetas propias en SVG/CSS de esta habilidad.
- La campana de notificaciones solo vibra cuando llega un aviso nuevo; nunca en bucle. Para "sin leer", usa un punto o contador estático.
- Usa iconos en bucle (-loop) solo como indicador de carga mientras dura la espera.
- Respeta prefers-reduced-motion. La versión svg de line-md no lo respeta sola: en ese caso muestra la versión estática (svg-static).
- Evita la versión svg-style de line-md en producción salvo que se haya comprobado en Safari.
- No repitas en la misma página un icono de line-md que use máscara con ID fijo.
- Botones de solo icono con aria-label; estados con aria-pressed o aria-expanded.
- En Apps Script, muestra el check de confirmación solo cuando el servidor responde bien (withSuccessHandler).
Flujo:
1. Confirmar proyecto, stack e iconos.
2. Elegir entre line-md y receta propia.
3. Definir el evento que dispara cada animación.
4. Añadir accesibilidad y movimiento reducido.
5. Probar en escritorio y móvil y decir qué se verificó y qué no.
Antes de empezar, pregúntame: qué proyecto es, qué stack usa y qué iconos quieres animar. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Cuando se guarde el formulario de mi web app de Apps Script, muestra un check que se dibuje."
- "Quiero un botón de me gusta con corazón que salte al marcarlo, en HTML puro."

## Crédito

Fuente de referencia: https://github.com/cyberalien/line-md · Licencia: MIT · Origen: post de @awe0_io https://x.com/awe0_io/status/2135983423227658336 · Regla de la campana: comentario de @ai_haibara8 en ese hilo. Código de ejemplo propio.
