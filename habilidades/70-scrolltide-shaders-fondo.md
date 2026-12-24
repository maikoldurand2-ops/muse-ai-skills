# 70. Scrolltide Shaders Skill: fondos shader animados para el Hero

> Guía técnica propia en español para **Muse AI**, basada en el repositorio gratuito y MIT `scrolltide/shaders-skill`. No es una copia de su código ni de sus archivos de skill, y **no incluye shaders ni material de la biblioteca de pago** `scrolltide.co/shaders`.

- **Categoría:** Shaders, flujo de diseño y referencias SaaS (post 7 de @0xjackkk, 23/12/2026)
- **Fuente de referencia (gratuita, MIT):** https://github.com/scrolltide/shaders-skill
- **Estrellas en GitHub:** 12 (verificado el 24/12/2026)
- **Licencia:** MIT (archivo `LICENSE`, "Copyright (c) 2026 Scrolltide").
- **Último commit:** `280da4d`, 03/12/2026, 09:18 (hora de São Paulo). No archivado.
- **Origen en el post:** el post enlaza la biblioteca de pago `scrolltide.co/shaders` (277 shaders). Esta habilidad usa la alternativa gratuita MIT del mismo autor en GitHub.
- **Stack de la fuente:** componentes React de un solo archivo con WebGL2 puro, sin más dependencias que React; script de revisión `shadercheck` (Node + Playwright).
- **¿Sirve en Google Apps Script?** El runtime original es React, así que no va directo. Los mismos principios se aplican con **WebGL2 en JavaScript puro** dentro de `HtmlService`, y siempre con un **fondo CSS estático de respaldo**.

## Qué es un shader de fondo y por qué importa

Un shader de fragmentos es un pequeño programa que la GPU ejecuta **para cada píxel y cada fotograma**. Sirve para fondos animados del Hero (gradientes tipo seda, orbes luminosos, líneas de contorno, trama de puntos, celdas, formas 3D por *raymarching*) que con CSS serían difíciles o pesados.

La idea central que propone la fuente: **un fondo es una imagen, no un efecto**. Paleta tranquila, profundidad suave, grano fino y movimiento lento que no compita con el titular. Si el fondo se puede congelar y sigue viéndose bien como foto, va bien.

## Qué incluye el repositorio MIT

- `SKILL.md`: flujo en 5 pasos (definir el pedido, elegir punto de partida, construir, revisar en ejecución, entregar).
- `house-style.md`: estilo medido sobre 177 shaders publicados por Scrolltide (familias, periodos de bucle, paletas de cinco tonos, grano, viñeta).
- `patterns/`: runtime WebGL2 + componente React, biblioteca GLSL (ruido con hash entero, ruido que se repite solo, fbm en bucle, rampa de color en luz lineal, grano y *dither*), seis recetas, notas sobre bucles, acabado, captura en video y rendimiento.
- `checks.md` y `scripts/shadercheck.mjs`: revisión automática de la costura del bucle, bandas de color, movimiento reducido, fotogramas fuera de pantalla, límite de densidad de píxeles y pérdida de contexto.

Datos de estilo que describe la fuente (medidos por sus autores):

- **Bucle:** 10 s es lo más común, luego 12 s, 8 s y 20–30 s. Siempre sin costura visible.
- **Color:** paleta de cinco tonos (fondo, sombra, cuerpo, acento, luz), mezclados en luz lineal; un solo tono de acento por shader.
- **Acabado:** grano suave y un *dither* de un paso para evitar bandas en degradados oscuros.
- **Robustez:** pausar fuera de pantalla, un fotograma fijo con movimiento reducido, densidad de píxeles limitada y redimensionado con `ResizeObserver`.

## Familias de fondos

| Familia | Aspecto | Costo típico en móvil |
|---|---|---|
| Gradiente / seda | Mallas de color deformadas, suaves | Bajo-medio (se puede bajar la resolución) |
| Grano / orbes | Orbes y campos suaves con grano de película | Bajo |
| Luz / aurora | Resplandores, cortinas de luz | Bajo-medio |
| Líneas | Contornos topográficos, isolíneas | Medio (necesita bordes nítidos → más resolución) |
| Trama de puntos (halftone) | Puntos de imprenta sobre un campo en movimiento | Medio-alto (bordes nítidos) |
| Celdas (Voronoi) | Mosaico de celdas | Bajo |
| 3D (*raymarching*) | Un objeto con volumen dibujado solo con el fragment shader | **Alto** (muchos pasos por píxel) |

## Reglas técnicas para un bucle sin salto

1. **Nada se mueve con el tiempo sin límite.** Todo movimiento depende de un progreso de 0 a 1 que vuelve a empezar; al llegar a 1 la imagen debe ser idéntica a la de 0.
2. **Los giros dan vueltas completas por bucle** (múltiplos enteros de una vuelta).
3. **Ruido con hash de enteros**, no hashes con `sin()` de números grandes, que fallan en algunas GPU móviles y producen patrones repetidos.
4. **Precisión alta (`highp`)** en móviles cuando esté disponible.
5. **Nunca tapar la costura con un fundido cruzado**: se nota como un "latido".
6. **Revisar la costura** comparando el salto entre el último y el primer fotograma con el salto normal entre dos fotogramas seguidos. Si no puedes ejecutar un navegador, dilo; no afirmes que lo revisaste.

## Rendimiento en móvil (lo más importante)

El costo es **trabajo por píxel × cantidad de píxeles**. Un Hero de 1440 × 900 a densidad 2 son unos 5 millones de píxeles, 60 veces por segundo.

### 1. Limitar densidad y resolución

- Limitar `devicePixelRatio` a **máximo 2** (en pantallas 3x no se nota en fondos suaves).
- En fondos suaves (gradientes, orbes, aurora, con grano) bajar a **1 o incluso 0,75**: la mitad o la cuarta parte del trabajo, casi sin diferencia visible.
- Mantener 2 solo en líneas, puntos, ASCII o bordes nítidos.
- Dimensionar el canvas **al área visible del Hero**, no a toda la página.

### 2. Reducir trabajo por píxel

- Contar las evaluaciones de ruido: son la unidad de costo. Menos octavas de fbm y menos niveles de deformación = menos costo.
- Evitar *raymarching* en móvil o reducir sus pasos.
- Si va lento en el equipo más modesto: **primero bajar la resolución**, luego los niveles de deformación, luego las octavas.

### 3. No dibujar fotogramas que nadie ve

- `IntersectionObserver`: pausar cuando el Hero sale de pantalla y reanudar al volver.
- `document.visibilitychange`: pausar cuando la pestaña está oculta.
- Compilar el shader solo cuando el canvas aparece por primera vez.

### 4. Accesibilidad

- `prefers-reduced-motion: reduce`: mostrar **un fotograma fijo** bonito (por ejemplo, el progreso 0,3 del bucle), sin animación.
- El texto nunca va dentro del shader: el titular y los botones van encima, en HTML, con contraste suficiente (añadir una capa oscura o clara semitransparente si hace falta).

### 5. Robustez

- Si `getContext('webgl2')` devuelve `null`, mostrar el respaldo.
- Escuchar `webglcontextlost` (evitar el comportamiento por defecto para poder recuperar) y `webglcontextrestored` para recompilar.
- Redimensionar con `ResizeObserver` sobre el contenedor.

## Receta propia: envoltorio ligero en JavaScript puro (sin React)

Esqueleto original para controlar cualquier fragment shader de fondo. No reproduce el runtime de la fuente.

```html
<div class="hero-fondo" aria-hidden="true">
  <canvas id="hero-shader"></canvas>
</div>
```

```css
.hero-fondo {
  position: absolute; inset: 0; z-index: -1; overflow: hidden;
  /* Respaldo estático: se ve si no hay WebGL2, en equipos modestos o antes de compilar */
  background:
    radial-gradient(60% 50% at 20% 30%, #2a4d7a 0%, transparent 70%),
    radial-gradient(50% 60% at 80% 70%, #17304f 0%, transparent 70%),
    #0b1626;
}
#hero-shader { width: 100%; height: 100%; display: block; }
```

```js
(function () {
  var canvas = document.getElementById('hero-shader');
  var gl = canvas.getContext('webgl2', { antialias: false, depth: false, powerPreference: 'low-power' });
  if (!gl) return; // se queda el fondo CSS

  var reducido = window.matchMedia('(prefers-reduced-motion: reduce)');
  var esMovil = window.matchMedia('(max-width: 768px)').matches;
  var MAX_DPR = esMovil ? 1 : 1.5;     // fondos suaves: 1 en móvil
  var PERIODO = 10;                   // segundos por bucle

  // ... compilar vértice (triángulo a pantalla completa) y fragmento aquí ...
  // El fragmento recibe u_progreso (0..1) y mueve todo en función de él.

  var visible = true, enPantalla = true, inicio = performance.now(), idAnim = 0;

  function ajustarTamano() {
    var dpr = Math.min(window.devicePixelRatio || 1, MAX_DPR);
    var w = Math.round(canvas.clientWidth * dpr), h = Math.round(canvas.clientHeight * dpr);
    if (canvas.width !== w || canvas.height !== h) { canvas.width = w; canvas.height = h; }
    gl.viewport(0, 0, canvas.width, canvas.height);
  }
  new ResizeObserver(function () { ajustarTamano(); dibujar(0.3); }).observe(canvas);

  function dibujar(progreso) {
    // ... pasar uniforms (resolución, progreso) y gl.drawArrays(gl.TRIANGLES, 0, 3) ...
  }

  function bucle(ahora) {
    idAnim = 0;
    var t = ((ahora - inicio) / 1000) / PERIODO;
    dibujar(t - Math.floor(t));
    programar();
  }
  function programar() {
    var debeCorrer = visible && enPantalla && !reducido.matches && !gl.isContextLost();
    if (debeCorrer && !idAnim) idAnim = requestAnimationFrame(bucle);
    if (!debeCorrer && idAnim) { cancelAnimationFrame(idAnim); idAnim = 0; }
    if (!debeCorrer) dibujar(0.3); // fotograma fijo
  }

  new IntersectionObserver(function (e) { enPantalla = e[0].isIntersecting; programar(); }).observe(canvas);
  document.addEventListener('visibilitychange', function () { visible = !document.hidden; programar(); });
  reducido.addEventListener('change', programar);
  canvas.addEventListener('webglcontextlost', function (e) { e.preventDefault(); if (idAnim) cancelAnimationFrame(idAnim); idAnim = 0; });
  canvas.addEventListener('webglcontextrestored', function () { /* recompilar */ ajustarTamano(); programar(); });

  ajustarTamano();
  programar();
})();
```

Para el fragment shader, escribe uno propio y sencillo (por ejemplo, dos o tres manchas de color que se desplazan siguiendo un círculo con `sin`/`cos` del progreso × 2π). No copies shaders de la biblioteca de pago.

## Google Apps Script y equipos modestos

- En `HtmlService` el JavaScript corre en el navegador, así que WebGL2 funciona, pero las web apps se abren mucho desde celulares modestos. **El fondo por defecto debe ser el CSS estático**; el shader es una mejora.
- Activar el shader solo si se cumplen condiciones simples: hay WebGL2, no hay movimiento reducido, la pantalla no es muy pequeña o el dispositivo no declara poca memoria (`navigator.deviceMemory`, cuando exista).
- Si el Hero tiene formularios o tablas (típico en apps internas de CNR o de clientes), prioriza legibilidad y velocidad: un degradado CSS suele bastar.
- Para sitios de Ingenia.co_work o landings de marca, un shader suave puede aportar, siempre con respaldo y pausa fuera de pantalla.

## Relación con otras habilidades

- **21-26** (normas de diseño de grandes empresas): definen layout y espaciado; el shader solo va detrás.
- **30-36** (estilo, paleta, dirección artística): definen la paleta de la marca que debe usar el fondo.
- **38-39** (calidad, rendimiento): revisión final de velocidad.
- **62** Magic UI incluye un botón con shader; es un detalle de botón, no un fondo de Hero.
- **72** Flujo de referencias de diseño SaaS: el shader es el **último** paso y se usa **uno solo**.

## Reglas de calidad

- Un solo shader por página, en el Hero.
- Movimiento lento; paleta de la marca; un acento.
- DPR limitado; pausa fuera de pantalla y en pestaña oculta.
- Fotograma fijo con movimiento reducido; respaldo CSS si no hay WebGL2.
- Texto legible encima, en HTML.
- No copiar ni imitar shaders de pago de `scrolltide.co/shaders`.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Indica la marca, la paleta, dónde va el fondo y el stack (React/Next.js o HTML puro / Apps Script).
4. Pide la revisión en escritorio y en un móvil modesto, y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Scrolltide Shaders Skill: fondos shader animados para el Hero".
Fuente de referencia gratuita: https://github.com/scrolltide/shaders-skill (licencia MIT)
Objetivo: crear un fondo animado suave y elegante detrás del Hero, rápido en móvil y accesible.
Qué debes tener en cuenta:
- Usa un solo shader por página. Trátalo como una imagen: paleta tranquila de la marca, un acento, grano fino, movimiento lento.
- Pregúntame el stack. Si es Google Apps Script o HTML puro, usa WebGL2 en JavaScript sin React ni build.
- Todo movimiento depende de un progreso de 0 a 1 que cierra el bucle sin salto; nada de tiempo sin límite ni fundidos para tapar la costura.
- Limita la densidad de píxeles (máx. 2; 1 o 0,75 en fondos suaves y en móvil) y dimensiona el canvas al Hero.
- Pausa con IntersectionObserver fuera de pantalla y con visibilitychange en pestaña oculta.
- Con prefers-reduced-motion muestra un fotograma fijo. Si no hay WebGL2, muestra un fondo CSS estático.
- El texto va en HTML encima del fondo, con buen contraste.
- No copies ni imites shaders de la biblioteca de pago scrolltide.co/shaders; escribe código propio.
Flujo:
1. Confirmar marca, paleta, lugar del fondo y stack.
2. Elegir la familia (gradiente, orbes, luz, líneas, puntos, celdas, 3D) según el mensaje y el costo en móvil.
3. Escribir el respaldo CSS primero y luego el shader.
4. Añadir pausas, movimiento reducido, recuperación de contexto y redimensionado.
5. Revisar la costura del bucle y el rendimiento en móvil; decir qué se verificó y qué no.
Antes de empezar, pregúntame: qué sitio o Hero es, la paleta de marca, el stack y si se verá sobre todo en móvil. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Pon un fondo azul profundo y lento detrás del Hero de la landing de Ingenia.co_work, que no pese en celular."
- "Quiero un degradado suave con grano para la portada de mi web, con versión fija si el usuario pide menos movimiento."

## Crédito

Fuente de referencia: https://github.com/scrolltide/shaders-skill · Licencia: MIT · Origen: post de @0xjackkk https://x.com/0xjackkk/status/2135705301579899037
