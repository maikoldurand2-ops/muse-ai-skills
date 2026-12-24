# 71. Scrolltide Components Skill: componentes interactivos con física

> Guía técnica propia en español para **Muse AI**, basada en el repositorio gratuito y MIT `scrolltide/components-skill`. No es una copia de su código ni de sus archivos de skill, y **no incluye código ni diseños de la biblioteca de pago** `scrolltide.co/components`.

- **Categoría:** Shaders, flujo de diseño y referencias SaaS (post 7 de @0xjackkk, 23/12/2026)
- **Fuente de referencia (gratuita, MIT):** https://github.com/scrolltide/components-skill
- **Estrellas en GitHub:** 11 (verificado el 24/12/2026)
- **Licencia:** MIT (archivo `LICENSE`, "Copyright (c) 2026 Scrolltide").
- **Último commit:** `2f869be`, 03/12/2026, 09:18 (hora de São Paulo). No archivado.
- **Origen en el post:** el post enlaza la biblioteca de pago `scrolltide.co/components` (175 componentes el 24/12/2026; el post dice 165). Esta habilidad usa la alternativa gratuita MIT del mismo autor en GitHub.
- **Stack de la fuente:** React + Vite (TypeScript y Tailwind v4 en parte), sin librería de animación obligatoria; script de revisión `componentcheck` (Node + Playwright).
- **¿Sirve en Google Apps Script?** No directo (React). Sus patrones (resortes, puntero, arrastrar y encajar, accesibilidad, aislamiento de estilos) se aplican en **JavaScript y CSS puros** dentro de `HtmlService`.

## Qué hace

Enseña a construir **componentes que responden cuando los tocas**: tarjetas que se inclinan hacia el cursor, botones con efecto líquido, carruseles que se arrastran y encajan, campos de partículas, titulares que aparecen letra a letra. La idea: **una interacción, hecha con física** (resortes, inercia, luz que sigue al puntero), y todo lo demás sobrio para que el componente encaje en cualquier página.

Antes de construir, la interacción se resume en una frase: *"la tarjeta se inclina hacia el cursor y su brillo lo sigue"*. Si hacen falta dos frases, son dos componentes.

## Qué incluye el repositorio MIT

- `SKILL.md`: flujo (nombrar la interacción y sus estados, elegir la técnica más ligera, construir para insertar en cualquier página, revisar cada estado con script, entregar).
- `house-style.md`: estilo medido sobre 134 componentes publicados (57 tarjetas, 23 piezas 3D, 19 botones, 10 campos de entrada, 10 fondos, 6 de navegación, 5 de texto, 4 cargadores).
- `patterns/`: bucle de animación que se duerme, resortes, puntero y táctil, WebGL2 con recuperación de contexto, canvas 2D, arrastrar-lanzar-encajar, texto dividido accesible, contrato de inserción, teclado y lectores de pantalla.
- Cinco componentes de ejemplo: tarjeta inclinable, botón líquido WebGL, campo de polvo, riel con encaje y titular ascendente.
- `checks.md` y `scripts/componentcheck.mjs`: fotografía cada estado (reposo, hover, pulsado, arrastre, foco de teclado, toque en móvil, movimiento reducido, pérdida de contexto WebGL) y avisa de errores, foco invisible, selectores globales, bucles fuera de pantalla, áreas táctiles pequeñas y movimiento bajo movimiento reducido.

## Elegir la técnica más ligera

Según la fuente, en su colección: 43 % DOM + CSS, 43 % WebGL2 puro, 9 % canvas 2D, 2 % three.js.

1. **DOM + CSS (+ poco JS):** tarjetas, interruptores, menús, la mayoría de controles y textos. Los resortes pueden escribir variables CSS.
2. **Canvas 2D:** muchas partículas o trazos pequeños, sin iluminación.
3. **WebGL2 con un fragment shader:** superficies líquidas o de vidrio, distorsión, luz.
4. **three.js:** solo para geometría real (modelos, texto 3D, mallas que se pliegan).

Un componente, una técnica: no pongas dos capas pesadas de GPU para un solo efecto.

## Movimiento

Valores que describe la fuente (medidos por sus autores):

- **Resorte base:** rigidez 170, amortiguación 20, masa 1. Para controles pequeños, más firme (p. ej. 320/32); para superficies grandes, más suave (p. ej. 90/18).
- **Curvas temporizadas** para color y opacidad: salidas rápidas que frenan suave, p. ej. `cubic-bezier(0.22, 1, 0.36, 1)`; un pequeño rebote solo para "pops".
- **Duraciones:** 200–300 ms para cambios de estado; alrededor de 700 ms para apariciones.
- **Limitar el paso de tiempo (`dt`)** a un máximo (p. ej. 1/20 s) para que un tirón de la pestaña no haga saltar el resorte.

### Receta propia: resorte en JavaScript puro

```js
// Resorte simple sin librerías, apto para Apps Script (HtmlService)
function crearResorte(valorInicial, rigidez, amortiguacion) {
  return { x: valorInicial, v: 0, destino: valorInicial, k: rigidez || 170, c: amortiguacion || 20 };
}
function pasoResorte(s, dt) {
  dt = Math.min(dt, 1 / 20);
  var a = -s.k * (s.x - s.destino) - s.c * s.v; // masa = 1
  s.v += a * dt;
  s.x += s.v * dt;
  return s.x;
}
function resorteQuieto(s) {
  return Math.abs(s.x - s.destino) < 0.001 && Math.abs(s.v) < 0.001;
}
// En el bucle: si todos los resortes están quietos, detener requestAnimationFrame (el bucle "duerme").
```

## Componente que se puede insertar en cualquier página

- **Un prefijo corto de clase por componente** (estilo BEM: `.ti`, `.ti__cara`, `.ti--plana`). Las variables CSS y los `@keyframes` también llevan el prefijo.
- **Nada de selectores globales** (`button`, `h2`, `*`, `:root`) en el CSS del componente.
- **Variables en la raíz del componente**, nunca en `:root`, para que la página anfitriona pueda cambiar colores desde un solo lugar.
- **Llenar el contenedor, no dimensionar la página:** nada de `100vw` (genera scroll horizontal).
- **Apilado local** con `isolation: isolate`.
- Si un canvas o brillo sobresale de la caja, dejarle espacio a propósito y anotarlo.

## Accesibilidad (mínimo obligatorio)

- Elemento correcto: un `<button>` real para acciones, un `<a>` para enlaces. Si hay un canvas decorativo, debajo hay un control real con su nombre accesible.
- Foco visible con `:focus-visible`; nunca `outline: none` sin reemplazo.
- Todo lo que se puede hacer con el puntero se puede hacer con teclado (flechas en carruseles, Enter/Espacio en botones).
- Áreas táctiles cómodas (al menos 24 × 24 px; mejor 44 × 44 px en móvil).
- `touch-action` definido en lo que se arrastra.
- Efectos hover desactivados en pantallas táctiles (`@media (hover: hover)`), para que no se queden "pegados" tras un toque.
- Con `prefers-reduced-motion`: sin inclinaciones, parallax ni partículas; el estado final se muestra igual.
- Pausar bucles fuera de pantalla (`IntersectionObserver`) y en pestañas ocultas; en WebGL, recuperarse de la pérdida de contexto.

## Relación con otras habilidades (sin duplicar)

- **37 shadcn/ui:** es la base de componentes accesibles y personalizables para React (botones, diálogos, formularios, menús). **71 no la reemplaza**: 37 da la estructura y la accesibilidad; 71 aporta la capa de "física" (resortes, inclinación, arrastre) sobre uno o dos componentes destacados. En un proyecto React conviene construir con 37 y añadir física de 71 solo donde suma.
- **62-69 (botones y micro-interacciones UI):** se centran en botones concretos y efectos hover/press. 71 es más general (tarjetas, carruseles, texto, partículas) y pone el foco en resortes, puntero, aislamiento de estilos y revisión de estados. Para un botón, primero mira 62-69; para una tarjeta inclinable o un carrusel arrastrable, 71.
  - Tarjeta inclinable / cursor: relacionado con **67 Codrops Magnetic Buttons**.
  - Estados tras el clic (cargando, guardado): **64 Interior**.
- **27-29 y 40-41:** microinteracciones y pulido de animaciones de interfaz.
- **70 Scrolltide Shaders Skill:** fondos del Hero. No combines un componente WebGL pesado con un shader de fondo pesado en la misma vista.
- **72 Flujo de referencias de diseño SaaS:** 71 se usa en el paso de componentes, después de fijar el sistema de diseño.

## Reglas de calidad

- Una interacción por componente, descrita en una frase.
- La técnica más ligera que pueda dibujarla.
- Resortes en vez de transiciones cuando algo "sigue" al usuario; limitar `dt`; el bucle se duerme.
- Prefijo de clases; sin selectores globales.
- Teclado, foco visible, táctil sin hover pegado, movimiento reducido.
- No copiar ni imitar componentes de pago de `scrolltide.co/components` (su política del 22/12/2026 prohíbe copiar o imitar sus diseños pagos con IA).

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Indica qué componente quieres, la marca y el stack (React/Next.js/Tailwind, shadcn/ui o HTML puro / Apps Script).
4. Pide la revisión de todos los estados en escritorio y móvil, y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Scrolltide Components Skill: componentes interactivos con física".
Fuente de referencia gratuita: https://github.com/scrolltide/components-skill (licencia MIT)
Objetivo: construir componentes que respondan al tacto con física creíble (resortes, inercia, luz que sigue al puntero), accesibles y fáciles de insertar en cualquier página.
Qué debes tener en cuenta:
- Resume la interacción en una frase antes de construir; si son dos, son dos componentes.
- Usa la técnica más ligera: DOM + CSS primero; canvas 2D para muchas partículas; WebGL2 solo para efectos por píxel; three.js solo para geometría real.
- Pregúntame el stack. Si es Google Apps Script o HTML puro, entrega JavaScript y CSS sin React ni build, y usa google.script.run para el servidor.
- Si el proyecto ya usa shadcn/ui (habilidad 37), parte de sus componentes y añade física solo donde aporte.
- Resortes para movimientos que siguen al usuario; limita dt; detén el bucle cuando todo esté quieto y fuera de pantalla.
- Usa un prefijo de clases propio, sin selectores globales ni variables en :root.
- Garantiza botón o enlace real, foco visible, teclado, áreas táctiles cómodas, sin hover pegado en táctil y respeto a prefers-reduced-motion.
- No copies ni imites componentes de la biblioteca de pago scrolltide.co/components; escribe código propio.
Flujo:
1. Confirmar componente, marca y stack.
2. Describir la interacción y sus estados (reposo, hover, pulsado, foco, arrastre).
3. Elegir técnica y construir aislado con prefijo.
4. Añadir accesibilidad, táctil y movimiento reducido.
5. Revisar cada estado en escritorio y móvil; decir qué se verificó y qué no.
Antes de empezar, pregúntame: qué componente necesitas, qué debe hacer al tocarlo, el stack y la paleta de marca. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz una tarjeta de servicio para Ingenia.co_work que se incline hacia el cursor y tenga brillo, pero que en celular solo tenga estado pulsado."
- "Quiero un carrusel de casos que se pueda arrastrar con el dedo y mover con flechas del teclado en mi web app."

## Crédito

Fuente de referencia: https://github.com/scrolltide/components-skill · Licencia: MIT · Origen: post de @0xjackkk https://x.com/0xjackkk/status/2135705301579899037
