# 75. Astryx — tokens de diseño (referencia completa)


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Diseño de interfaces (tokens, color y tipografía)

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


La referencia completa de tokens de Astryx: color, visualización de datos, sintaxis, espaciado, tamaño, borde, foco, radio, sombra, movimiento y tipografía, con la forma de consumirlos en StyleX y desde las props de los componentes.


## Qué incluye


- La guía `astryx docs tokens` íntegra: qué tokens existen, cómo importarlos (`colorVars`, `spacingVars`, `sizeVars`, `radiusVars`, `dataVars`) y la regla de nunca codificar a mano un valor que un token nombra.


## Cuándo usarla


Al definir o ajustar cualquier valor visual en un proyecto Astryx (colores, espaciados, radios, sombras, tipografía) y al crear o extender un tema.


## Requisitos y configuración


Proyecto Astryx (habilidad 73). Para el detalle vivo: `npx astryx docs tokens`.


## Flujo de trabajo


1. Identificar el token correcto para cada valor (color, spacing, size, radius, shadow, motion, typography).
2. En StyleX, importar las vars desde `@astryxdesign/core/theme/tokens.stylex` (y `dataTokens.stylex` para datos).
3. En props de componentes, usar los pasos de espaciado (`gap={4}` equivale a `--spacing-4`).
4. Revisar que no quede ningún valor crudo (hex, px, sombras escritas a mano) en el código entregado.


## Reglas de calidad


- Nunca hard-codear un color, tamaño, radio o sombra que un token nombre.
- Los tokens semánticos (superficie, texto, borde, estado) mandan sobre los valores crudos de paleta.


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx — tokens de diseño (referencia completa)".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: La referencia completa de tokens de Astryx: color, visualización de datos, sintaxis, espaciado, tamaño, borde, foco, radio, sombra, movimiento y tipografía, con la forma de consumirlos en StyleX y desde las props de los componentes.

Qué debes tener en cuenta:

- Todo valor visual sale de un token; si crees que falta uno, pregúntame antes de inventar un valor.
- En StyleX se importan las vars de tokens; en props se usan los pasos (`gap={4}` = `--spacing-4`).

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Reescribe estos estilos usando tokens de Astryx y dime qué token reemplaza a cada valor."
- "Qué token uso para el fondo de una tarjeta y para su radio, según la referencia de Astryx."


## Referencia completa (contenido íntegro de la fuente)


### Referencia completa de tokens

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs tokens`.

All Tokens
Complete reference for color, data visualization, syntax, spacing, size, border, focus, radius, shadow, motion, and
typography tokens.

package: @astryxdesign/cli

Use tokens in StyleX code by importing their vars; component props take spacing steps instead (`gap={4}` is
`--spacing-4`). Never hard-code a color, size, radius, or shadow that a token names.

Token vars in StyleX:
```tsx
import * as stylex from '@stylexjs/stylex';
import {colorVars, spacingVars, sizeVars, radiusVars} from '@astryxdesign/core/theme/tokens.stylex';
import {dataVars} from '@astryxdesign/core/theme/dataTokens.stylex';

const styles = stylex.create({
  card: {
    padding: spacingVars['--spacing-4'],
    backgroundColor: colorVars['--color-background-surface'],
    borderRadius: radiusVars['--radius-container'],
  },
  series: {
    color: dataVars['--color-data-categorical-blue'],
  },
  button: {
    height: sizeVars['--size-element-md'],
  },
});
```

- Spacing: --spacing-0 to --spacing-12, plus --spacing-0-5 and --spacing-1-5
- Text color: --color-text-primary, --color-text-secondary, --color-text-accent; status text --color-text-<status>
- Surfaces: --color-background-body, --color-background-surface, --color-background-card, --color-background-muted
- Borders: --color-border, --color-border-emphasized, --color-border-control (the edge of fields and checkbox and radio boxes), --border-width
- Accent and status fills: --color-accent with --color-on-accent; --color-<status> with --color-on-<status>, where <status> is info, success, warning, or error
- Radius: --radius-inner, --radius-element, --radius-container, --radius-page, --radius-full
- Control heights: --size-element-sm, --size-element-md, --size-element-lg
- Shadow: --shadow-low, --shadow-med, --shadow-high
- Type: --text-heading-1-size to --text-heading-6-size, --text-body-size, --font-weight-semibold
- Charts: --color-data-categorical-<color> for each series, where <color> is blue, orange, purple, green, pink, cyan, red, teal, brown, or indigo, from dataVars in @astryxdesign/core/theme/dataTokens.stylex; --color-data-neutral for labels and reference lines
- Ordered scales and heatmaps: --color-data-<ramp>-1 (lightest) to --color-data-<ramp>-5 (darkest), where <ramp> is blue, shamrock, orange, pink, purple, red, teal, yellow, or gray

Each category below has every token with its default value.

Token Categories

tokens-color        Semantic colors for consistent theming. All colors use light-dark() for automatic mode switching.
tokens-data         Colors for charts and graphs: one categorical accent per series, a neutral for labels and reference
                    lines, and sequential ramps from 5 (darkest) to 1 (lightest) for ordered scales and heatmaps. Import
                    dataVars from @astryxdesign/core/theme/dataTokens.stylex for CSS-capable code. Source compilation
                    emits the complete 56-variable group when any member is retained and none for an unused graph.
                    Prebuilt CSS consumers load @astryxdesign/core/astryx.css, which defines the complete group for the
                    already-compiled dataVars entry.
tokens-syntax       Code highlighting colors used by `CodeBlock`. Each defaults to a palette token, so syntax colors
                    follow the theme; defineTheme({syntax}) sets a syntax theme instead.
tokens-spacing      Spacing scale used for padding, gap, and margin. Component gap props map spacing steps to these
                    tokens.
tokens-size         Control heights for consistent sizing across buttons, inputs, and selectors.
tokens-border       Border width for card and input borders.
tokens-focus        The keyboard focus ring, shared by every component that draws one. Override these to restyle focus
                    across the system.
tokens-radius       Numeric scale based on a 4dp base unit. Tokens scale with the theme's radius multiplier;
                    --radius-none and --radius-full are fixed.
tokens-shadow       Elevation shadows (low to med to high) and inset shadows for input state rings.
tokens-duration     Motion duration primitives. Three bands: fast (micro-interactions), medium (entrance/exit), slow
                    (continuous). Min/max variants derive from base × ratio. Of a theme's two `motion` knobs, `tempo`
                    (0.75-1.5) scales every duration here; `character` leaves durations alone. A duration scale beats
                    `tempo` for the bands it sets, and explicit `tokens` beat both. `tempo` leaves these unscaled:
                    finger tracking, momentum, the rubber band, the on-screen keyboard, the press's onset delay, cancel
                    distance and tap flash, hover-intent delays, gesture thresholds, `Spinner`'s and `Skeleton`'s loops,
                    and the 200 ms Reduce Motion cap.
tokens-ease         Easing curves for animations and transitions. Of a theme's two `motion` knobs, `character` sets
                    `--ease-entrance` and `--ease-move`: `crisp` decelerates without overshoot, `expressive` overshoots
                    slightly, and at `standard` both equal `--ease-standard`; `--ease-exit` keeps its own curve at every
                    character. `tempo` leaves curves alone. A duration scale's own fields win over the knobs, and
                    explicit `tokens` win over everything. No curve here shapes motion that follows a finger or the
                    system (dragging, momentum, the rubber band, the on-screen keyboard), and the press's clocks,
                    hover-intent delays and gesture thresholds keep their timing whatever the character.
tokens-typography   Font family stacks for body, code, and heading text.
tokens-text-size    Geometric type scale: round(14 × 1.2^step). Base is 14px (--font-size-base).
tokens-font-weight  Font weight values for body, emphasis, and headings.
tokens-type-scale   Semantic tokens for headings, body, labels, code, supporting text, and display text. References font
                    size and weight tokens. Override via typography.scale in defineTheme.
tokens-usage        How to import and use token variables in StyleX styles.

Open one: npx astryx docs tokens/<name>
Up: npx astryx docs



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
