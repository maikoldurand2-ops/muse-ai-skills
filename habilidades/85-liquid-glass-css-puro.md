# 85. Liquid Glass en CSS puro — recrear el lenguaje sin React/WebGL

> Playbook de **Muse AI** (síntesis propia, no es documentación oficial): cómo llevar el lenguaje de Liquid Glass UI (habilidades **83** y **84**) a las apps de **un solo archivo HTML** de Maiko — Apps Script (Cinara, App Agentes Sociais, Painel do Dia) y páginas estáticas — donde no se puede copiar el kit React ni su motor WebGL2.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuentes:** Liquid Glass UI (https://liquidglass.onemorethink.dev/docs) + práctica verificada en los proyectos de Maiko

## La idea

El motor WebGL logra tres cosas: (1) el fondo se **difumina y se dobla** detrás del vidrio, sobre todo en el borde; (2) un **borde luminoso** (rim) separa la superficie de lo que hay detrás; (3) el vidrio **reacciona** (se hincha al presionar, gotas que se funden). En CSS puro se recrea el 90% del aspecto con `backdrop-filter` + bordes con gradiente + sombras internas; el movimiento se recrea con transiciones de `transform`/`opacity` (60 fps). Lo que NO se recrea: la refracción real del borde y la fusión viscosa entre elementos — no fingirlas con trucos pesados.

## Receta base (superficie `frosted`/`hybrid`)

```css
.glass{
  background: linear-gradient(135deg, rgba(255,255,255,.55), rgba(255,255,255,.28));
  -webkit-backdrop-filter: blur(14px) saturate(160%);
  backdrop-filter: blur(14px) saturate(160%);
  border: 1px solid rgba(255,255,255,.55);           /* el rim */
  box-shadow:
    inset 0 1px 0 rgba(255,255,255,.65),              /* luz en el borde superior */
    inset 0 -1px 0 rgba(255,255,255,.18),
    0 8px 24px -12px rgba(15,23,42,.25);              /* sombra suave, nunca dura */
  border-radius: 20px;
}
```

- **Sobre fondo oscuro:** invertir — `background: linear-gradient(135deg, rgba(255,255,255,.14), rgba(255,255,255,.06))`, borde `rgba(255,255,255,.22)`, luz interna superior `rgba(255,255,255,.25)`.
- **Vidrio claro (`liquid`):** menos blur (3–6 px) y más tinte cuando hay texto encima: el kit cubre 0,85 (claro) / 0,62 (oscuro) **para que la etiqueta se lea** — en CSS: subir la opacidad del fondo hasta que el contraste del texto sea ≥ 4,5:1 sobre el peor fondo posible.
- **Tinted:** tomar el color de la acción (`background: color-mix(in srgb, var(--teal) 82%, transparent)` sobre la receta base) en vez de vidrio neutro.
- **El fondo manda:** el vidrio solo se luce sobre algo con color o imagen detrás. Sobre fondo plano y liso, usar vidrio solo en el encabezado flotante y en la tarjeta principal; el resto, superficies sólidas.

## Movimiento (sin WebGL)

- Presión: `transform: scale(.97)` con `transition: transform .18s cubic-bezier(.22,.8,.2,1)` — el «swell» del kit se aproxima con `scale(1.02)` al éxito durante ~300 ms.
- Estados de un botón-acción (idle → pending → success) se resuelven con clases y el patrón del kit: spinner donde estaba el ícono, etiqueta que cambia, check SVG que se dibuja (`stroke-dashoffset`), y **sin segundo toque** mientras está pending.
- **Un solo efecto especial por pantalla** (la regla de la gota del kit): elegir UNA microinteracción protagonista y mantener el resto quieto.

## Rendimiento y campo (reglas de Maiko)

- `backdrop-filter` es caro en GPUs modestas: pocas superficies de vidrio por pantalla (encabezado + tarjetas clave), nada de vidrio sobre listas largas que scrolean, y `will-change` solo durante la animación.
- **Legibilidad al sol:** en apps de campo (CnR), el vidrio es un toque — encabezado, tarjetas de estado, botón principal — nunca el fondo de datos que hay que leer rápido en la calle. Texto siempre sobre la zona más opaca del vidrio.
- **Fallbacks obligatorios** (el kit nunca deja una caja vacía; nosotros tampoco):
  - `@supports not (backdrop-filter: blur(1px))` → fondo sólido equivalente.
  - `@media (prefers-reduced-motion: reduce)` → sin transiciones ni animaciones.
  - Tema oscuro del sistema (Auto Dark de Chrome/Android) → probar la pantalla en ambos temas; el vidrio se define en variables para poder invertirlo.

## Dónde se aplicó / se aplica

- **Piloto (24/12/2026):** Painel do Dia — CnR Brás: encabezado y tarjetas de cena en vidrio `hybrid` sobre degradado teal, lógica y datos intactos.
- Candidatos: encabezados y tarjetas de Cinara y App Agentes Sociais; en Pontes da Vida TB (React) se evalúa copiar el kit original (habilidad 83) en vez de esta recreación.
