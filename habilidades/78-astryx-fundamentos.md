# 78. Astryx — fundamentos visuales (color, espacio, forma, movimiento…)


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Diseño de interfaces (fundamentos visuales)

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


Los fundamentos visuales sobre los que se construye todo componente de Astryx: color semántico, elevación, iconos, movimiento, forma (radios), espaciado y tipografía — cada tema con sus tokens y reglas, reproducidos íntegros.


## Qué incluye


- El índice oficial de fundamentos y las guías íntegras de: color, spacing, shape, motion, elevation, typography e icons.


## Cuándo usarla


Como consulta base al diseñar cualquier pantalla Astryx: elegir colores semánticos, la escala de espaciado, radios, sombras de elevación, duraciones de animación y la escala tipográfica.


## Requisitos y configuración


Proyecto Astryx (habilidad 73). Lectura viva por tema: `npx astryx docs <color|spacing|shape|motion|elevation|typography|icons>`.


## Flujo de trabajo


1. Identificar el fundamento que gobierna la decisión (color, espacio, forma, movimiento, elevación, tipografía).
2. Aplicar sus tokens semánticos, no valores sueltos.
3. Comprobar el resultado contra las reglas del propio tema (contraste, ritmo, consistencia).


## Reglas de calidad


- Los colores se usan por significado (superficie, texto, borde, estado), no por su valor hex.
- El espaciado sigue la escala de tokens: es el ritmo de todo el layout.


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx — fundamentos visuales (color, espacio, forma, movimiento…)".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: Los fundamentos visuales sobre los que se construye todo componente de Astryx: color semántico, elevación, iconos, movimiento, forma (radios), espaciado y tipografía — cada tema con sus tokens y reglas, reproducidos íntegros.

Qué debes tener en cuenta:

- Ante cualquier duda visual, esta es la referencia: color semántico, escala de spacing, radios por tipo de contenedor, motion con tokens de duración/easing.

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Qué tokens de color uso para una superficie, su texto y su borde de error, según Astryx."
- "Revisa el espaciado de esta pantalla contra la escala de Astryx."


## Referencia completa (contenido íntegro de la fuente)


### Índice de fundamentos

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs foundations`.

Foundations
Color, elevation, icons, illustrations, motion, shape, and spacing: the visual foundations every component builds on.
Each topic keeps its own name; open one by it.

package: @astryxdesign/cli

Topics

color          Semantic color tokens for surfaces, text, icons, borders, and status indicators.
elevation      Shadow tokens for visual elevation and inset state rings.
icons          Built-in meanings available in the design system. These adapt to the active theme's icons.
illustrations  Illustration guidelines for empty states, onboarding flows, and feature highlights.
motion         Duration and easing tokens for animations and transitions.
shape          Border radius tokens for consistent component rounding, from sharp corners to full pills.
spacing        Spacing scale tokens for padding, gap, and margin: the rhythmic foundation of design system layouts.

Open one: npx astryx docs <name>
Up: npx astryx docs


### docs color

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs color`.

package: @astryxdesign/cli

# Color

Semantic color tokens for surfaces, text, icons, borders, and status indicators.

## Overview

Colors are semantic: tokens describe purpose, not appearance. Every color adapts automatically between light and dark modes via CSS light-dark(). Themes override the resolved values, so your code never references raw hex colors. Each theme defines its own values: `npx astryx theme list` shows the themes that are available.

## Color Tokens

Layered surface hierarchy: body → surface → card → popover. Each level sits visually above the previous one.

Semantic colors for consistent theming. All colors use light-dark() for automatic mode switching.

Status roles: pick the token by the surface. `<status>` is info, success, warning, or error.

Status role               | Use it for                                                                                        | Pairs with               
------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------
--color-text-<status>     | Status text on the page or a card (4.5:1 or more).                                                | —                        
--color-icon-<status>     | Status icons and marks on the page or a card, such as a `StatusDot`. Defaults to the text colour. | —                        
--color-border-<status>   | Status borders on the page or a card, such as an invalid field. Defaults to the text colour.      | —                        
--color-<status>          | Strong status fill, such as a `Badge`.                                                            | --color-on-<status>      
--color-on-<status>       | Text and icons on the strong fill (4.5:1 or more).                                                | --color-<status>         
--color-<status>-muted    | Pale status fill, such as a `Banner`.                                                             | --color-on-<status>-muted
--color-on-<status>-muted | Text and icons on the pale fill (4.5:1 or more).                                                  | --color-<status>-muted   

Token                             | Core default (light)      | Core default (dark)      
--------------------------------- | ------------------------- | -------------------------
--color-accent                    | #0064E0                   | #0171E3                  
--color-accent-muted              | #0082FB33                 | #0082FB3F                
--color-on-accent                 | #FFFFFF                   | #FFFFFF                  
--color-neutral                   | rgba(5, 54, 89, 0.1)      | rgba(223, 226, 229, 0.2) 
--color-background-surface        | #FFFFFF                   | #1F1F22                  
--color-background-body           | #F1F4F7                   | #111112                  
--color-overlay                   | #01122866                 | #11111299                
--color-overlay-hover             | #0536590C                 | #FFFFFF0C                
--color-overlay-pressed           | #05365919                 | #FFFFFF19                
--color-background-muted          | #0536590C                 | #1111127F                
--color-text-primary              | #0A1317                   | #DFE2E5                  
--color-text-secondary            | #445564                   | #B0B5BB                  
--color-text-disabled             | #A4B0BC                   | #6F747C                  
--color-text-accent               | #0064E0                   | #3E9EFB                  
--color-on-dark                   | #FFFFFF                   | #FFFFFF                  
--color-on-light                  | #000000                   | #000000                  
--color-icon-accent               | #0064E0                   | #2694FE                  
--color-icon-primary              | #0A1317                   | #DFE2E5                  
--color-icon-secondary            | #4E606F                   | #AAAFB5                  
--color-icon-disabled             | #A4B0BC                   | #6F747C                  
--color-background-card           | #FFFFFF                   | #1F1F22                  
--color-background-popover        | #FFFFFF                   | #28292C                  
--color-background-inverted       | #0A1317                   | #FFFFFF                  
--color-background-error-inverted | #AA071E                   | #E3193B                  
--color-info                      | #0064E0                   | #0064E0                  
--color-info-muted                | #0082FB33                 | #0082FB3F                
--color-on-info                   | #FFFFFF                   | #FFFFFF                  
--color-success                   | #0D8626                   | #0D8626                  
--color-success-muted             | #0B991F33                 | #0B991F3F                
--color-on-success                | #FFFFFF                   | #FFFFFF                  
--color-error                     | #E3193B                   | #F5394F                  
--color-error-muted               | #E3193B33                 | #F5394F3F                
--color-on-error                  | #FFFFFF                   | #0A1317                  
--color-warning                   | #E9AF08                   | #F2C00B                  
--color-warning-muted             | #E2A40033                 | #E2A4003F                
--color-on-warning                | #0A1317                   | #0A1317                  
--color-text-info                 | var(--color-text-blue)    | var(--color-text-blue)   
--color-text-success              | var(--color-text-green)   | var(--color-text-green)  
--color-text-warning              | var(--color-text-yellow)  | var(--color-text-yellow) 
--color-text-error                | var(--color-text-red)     | var(--color-text-red)    
--color-icon-info                 | var(--color-text-info)    | var(--color-text-info)   
--color-icon-success              | var(--color-text-success) | var(--color-text-success)
--color-icon-warning              | var(--color-text-warning) | var(--color-text-warning)
--color-icon-error                | var(--color-text-error)   | var(--color-text-error)  
--color-border-info               | var(--color-text-info)    | var(--color-text-info)   
--color-border-success            | var(--color-text-success) | var(--color-text-success)
--color-border-warning            | var(--color-text-warning) | var(--color-text-warning)
--color-border-error              | var(--color-text-error)   | var(--color-text-error)  
--color-on-info-muted             | var(--color-text-blue)    | var(--color-text-blue)   
--color-on-success-muted          | var(--color-text-green)   | var(--color-text-green)  
--color-on-warning-muted          | var(--color-text-yellow)  | var(--color-text-yellow) 
--color-on-error-muted            | var(--color-text-red)     | var(--color-text-red)    
--color-border                    | #05365919                 | #F2F4F619                
--color-border-emphasized         | #CCD3DB                   | #494D53                  
--color-border-control            | #878D95                   | #666A70                  
--color-skeleton                  | #CCD3DB                   | #5A5E66                  
--color-track                     | #CCD3DB                   | #5A5E66                  
--color-shadow                    | rgba(5, 54, 89, 0.1)      | rgba(0, 0, 0, 0.3)       
--color-tint-hover                | black                     | white                    
--color-background-blue           | #0171E333                 | #0171E333                
--color-border-blue               | #0064E0                   | #2694FE                  
--color-icon-blue                 | #0064E0                   | #2694FE                  
--color-text-blue                 | #042F97                   | #AFD7FF                  
--color-background-cyan           | #03A7D733                 | #03A7D733                
--color-border-cyan               | #089DD0                   | #0171A4                  
--color-icon-cyan                 | #00ACC1                   | #26C6DA                  
--color-text-cyan                 | #014975                   | #A1EEF9                  
--color-background-gray           | #0A131733                 | #666A724C                
--color-border-gray               | #647685                   | #748695                  
--color-icon-gray                 | #4E606F                   | #AAAFB5                  
--color-text-gray                 | #0A1317                   | #E7EAED                  
--color-background-green          | #24BB5E33                 | #24BB5E33                
--color-border-green              | #0D8626                   | #0B991F                  
--color-icon-green                | #0D8626                   | #26A756                  
--color-text-green                | #09441F                   | #A5F690                  
--color-background-orange         | #F2790233                 | #F2790233                
--color-border-orange             | #EB6E00                   | #B34A01                  
--color-icon-orange               | #E9690B                   | #FB8C00                  
--color-text-orange               | #6B2203                   | #FDB876                  
--color-background-pink           | #E638B333                 | #E638B333                
--color-border-pink               | #F351C0                   | #C02294                  
--color-icon-pink                 | #C2185B                   | #EC407A                  
--color-text-pink                 | #650053                   | #FEADE3                  
--color-background-purple         | #7952FF33                 | #7952FF33                
--color-border-purple             | #9081FF                   | #7340FE                  
--color-icon-purple               | #5B08D8                   | #7952FF                  
--color-text-purple               | #3E0697                   | #B3B0FE                  
--color-background-red            | #E3193B33                 | #E3193B33                
--color-border-red                | #E3193B                   | #F5394F                  
--color-icon-red                  | #D31130                   | #E3193B                  
--color-text-red                  | #7B0210                   | #FFB2B8                  
--color-background-teal           | #0DB7AF33                 | #0DB7AF33                
--color-border-teal               | #08A3A3                   | #08767D                  
--color-icon-teal                 | #009688                   | #26A69A                  
--color-text-teal                 | #083943                   | #40DCCD                  
--color-background-yellow         | #E2A40033                 | #E2A40033                
--color-border-yellow             | #C58600                   | #B47700                  
--color-icon-yellow               | #FBC02D                   | #FFEE58                  
--color-text-yellow               | #753F07                   | #FBCE03                  

## Use color tokens in StyleX

Import the typed color tokens and use them in `stylex.create()`; they resolve to the active theme and color mode.

Applying color tokens:
```tsx
import * as stylex from '@stylexjs/stylex';
import {colorVars} from '@astryxdesign/core/theme/tokens.stylex';

const styles = stylex.create({
  container: {
    backgroundColor: colorVars['--color-background-surface'],
    color: colorVars['--color-text-primary'],
    borderColor: colorVars['--color-border'],
  },
  accent: {
    color: colorVars['--color-text-accent'],
  },
});
```

## Best Practices

+ Use semantic tokens (--color-text-primary) instead of raw hex values.
+ Rely on the surface hierarchy (body → surface → card → popover) for layering.
+ Use status colors (success, error, warning) only for their semantic meaning.

x Hardcode hex values, since they won't adapt to dark mode or custom themes.
x Mix accent colors with status colors in the same context.
x Use --color-on-accent on non-accent backgrounds.

Read one section: npx astryx docs color <section>
List its sections: npx astryx docs color --index
Up: npx astryx docs foundations
Next: npx astryx docs elevation


### docs spacing

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs spacing`.

package: @astryxdesign/cli

# Spacing

Spacing scale tokens for padding, gap, and margin: the rhythmic foundation of design system layouts.

## Overview

The design system uses a 4px base-unit spacing scale, written in rem so gaps and padding grow with the reader's browser font size the way text does: each step is 0.25rem, which is 4px at the default 16px root. Component gap props accept step values that map to these tokens. The scale provides fine-grained control at the small end (2px, 4px, 6px) and consistent rhythm at larger sizes (multiples of 4px).

## Scale

Fifteen spacing tokens, from 0 to 3rem (0px to 48px at the default 16px root).

Spacing scale used for padding, gap, and margin. Component gap props map spacing steps to these tokens.

Token         | Core default
------------- | ------------
--spacing-0   | 0rem        
--spacing-0-5 | 0.125rem    
--spacing-1   | 0.25rem     
--spacing-1-5 | 0.375rem    
--spacing-2   | 0.5rem      
--spacing-3   | 0.75rem     
--spacing-4   | 1rem        
--spacing-5   | 1.25rem     
--spacing-6   | 1.5rem      
--spacing-7   | 1.75rem     
--spacing-8   | 2rem        
--spacing-9   | 2.25rem     
--spacing-10  | 2.5rem      
--spacing-11  | 2.75rem     
--spacing-12  | 3rem        

## Usage

`Stack`, `HStack`, `VStack`, `Grid`, `Toolbar`, `OverflowList`, and `ChatMessageList` take a `gap` step: 0, 0.5, 1, 1.5, 2, 3, 4, 5, 6, 8, or 10 (×4px). `Carousel` takes the steps from 0 to 4. For custom layouts, use the spacing tokens in StyleX.

Spacing via component props vs StyleX:
```tsx
// Via component props (preferred)
<Stack gap={4}>{/* 16px gap */}</Stack>

// Via StyleX tokens (custom layouts)
import {spacingVars} from '@astryxdesign/core/theme/tokens.stylex';

const styles = stylex.create({
  custom: {
    padding: spacingVars['--spacing-4'],
    gap: spacingVars['--spacing-3'],
  },
});
```

## Best Practices

+ Use component gap props when available; they handle automatic spacing compensation.
+ Stick to the scale for consistency. If a value isn't on the scale, reconsider the design.
+ Use smaller steps (0.5–2) for tight internal spacing and larger steps (4–8) for section gaps.

x Use arbitrary pixel values outside the scale.
x Mix spacing tokens with raw px/rem values in the same component.

Read one section: npx astryx docs spacing <section>
List its sections: npx astryx docs spacing --index
Up: npx astryx docs foundations
Previous: npx astryx docs shape


### docs shape

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs shape`.

package: @astryxdesign/cli

# Shape

Border radius tokens for consistent component rounding, from sharp corners to full pills.

## Overview

The radius scale uses a semantic naming system: inner → element → container → page. Each level fits a specific context. Themes can multiply the entire scale via a radius multiplier, with --radius-none and --radius-full as fixed anchors.

## Radius Scale

Seven radius tokens, from 0px to 9999px.

Numeric scale based on a 4dp base unit. Tokens scale with the theme's radius multiplier; --radius-none and --radius-full are fixed.

Token              | Core default           
------------------ | -----------------------
--radius-none      | 0px                    
--radius-inner     | 4px                    
--radius-element   | 8px                    
--radius-container | 12px                   
--radius-page      | 28px                   
--radius-chat      | var(--radius-container)
--radius-full      | 9999px                 

## Concentric Radius

Inside a padded, rounded container, give nested elements a radius of outer radius minus padding so the curves stay concentric. `Card` does not do this for your content.

Concentric radius formula:
```css
.inner {
  border-radius: max(0px, calc(var(--radius-container) - var(--spacing-4)));
}
```

## Best Practices

+ Use --radius-element for interactive controls (buttons, inputs, selectors).
+ Use --radius-container for content containers (cards, panels, dialogs).
+ Use --radius-full for pill shapes (badges, tags, avatar status dots).

x Use --radius-page for small elements; it's meant for page-level containers.
x Hardcode radius values; they won't scale with theme radius multipliers.

Read one section: npx astryx docs shape <section>
List its sections: npx astryx docs shape --index
Up: npx astryx docs foundations
Previous: npx astryx docs motion
Next: npx astryx docs spacing


### docs motion

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs motion`.

package: @astryxdesign/cli

# Motion

Duration and easing tokens for animations and transitions.

## Overview

Motion serves two purposes: it makes interfaces easier to understand, and it makes them more pleasant to use. A panel animating open helps the eye track what changed and where new content sits in the layout. These moments reduce cognitive load and make the interface feel responsive.

At the same time, well-tuned motion gives an application a sense of craft and polish that users notice, even if they can't name it.

The design system provides duration and easing tokens that keep these moments consistent across your application.

## Duration

Nine duration tokens in fast, medium, and slow bands, and `--duration-exit`, the standard dismissal duration, which follows `--duration-fast`.

Motion duration primitives. Three bands: fast (micro-interactions), medium (entrance/exit), slow (continuous). Min/max variants derive from base × ratio. Of a theme's two `motion` knobs, `tempo` (0.75–1.5) scales every duration here; `character` leaves durations alone. A duration scale beats `tempo` for the bands it sets, and explicit `tokens` beat both. `tempo` leaves these unscaled: finger tracking, momentum, the rubber band, the on-screen keyboard, the press's onset delay, cancel distance and tap flash, hover-intent delays, gesture thresholds, `Spinner`'s and `Skeleton`'s loops, and the 200 ms Reduce Motion cap.

Token                 | Core default        
--------------------- | --------------------
--duration-fast-min   | 130ms               
--duration-fast       | 175ms               
--duration-fast-max   | 230ms               
--duration-medium-min | 310ms               
--duration-medium     | 410ms               
--duration-medium-max | 550ms               
--duration-slow-min   | 730ms               
--duration-slow       | 975ms               
--duration-slow-max   | 1300ms              
--duration-exit       | var(--duration-fast)

## Easing

Four easing curves. `--ease-standard` decelerates, for state changes. `--ease-entrance` is for things arriving and `--ease-move` for things moving on screen; a theme's `character` sets both, and at `standard` they equal `--ease-standard`. `--ease-exit` accelerates, for things leaving: it moves off from rest and leaves fast, so the travel stays visible for the whole duration, and it is the same at every `character`.

Easing curves for animations and transitions. Of a theme's two `motion` knobs, `character` sets `--ease-entrance` and `--ease-move`: `crisp` decelerates without overshoot, `expressive` overshoots slightly, and at `standard` both equal `--ease-standard`; `--ease-exit` keeps its own curve at every character. `tempo` leaves curves alone. A duration scale's own fields win over the knobs, and explicit `tokens` win over everything. No curve here shapes motion that follows a finger or the system (dragging, momentum, the rubber band, the on-screen keyboard), and the press's clocks, hover-intent delays and gesture thresholds keep their timing whatever the character.

Token           | Core default                  
--------------- | ------------------------------
--ease-standard | cubic-bezier(0.24, 1, 0.4, 1) 
--ease-entrance | cubic-bezier(0.24, 1, 0.4, 1) 
--ease-move     | cubic-bezier(0.24, 1, 0.4, 1) 
--ease-exit     | cubic-bezier(0.3, 0, 0.6, 0.6)

## Where Motion Helps

Some parts of the interface benefit from animation. Panels, dialogs, and collapsible sections are disorienting when they appear instantly, so animation gives the eye something to follow. Toasts and notifications need just enough entrance to be noticed without startling. State changes like a switch flipping or a selection highlighting feel more intentional with a brief transition.

The common thread is that these are moments where the user needs to understand what happened.

## Where Motion Hurts

`Table` row hovers. `List` item highlights. Anything the user does dozens of times per minute. Adding perceptible duration to these interactions makes the interface feel like it's catching up to the cursor. Keep these fast enough that the user never notices a delay.

Animations that block interaction are worse. If a user has to wait for a panel to finish sliding before they can click something inside it, the animation has become an obstacle. Motion should never stand between the user and their next action.

## Movement Principles

- Not everything needs an animated exit. Elements the user is moving away from, such as tooltips, hover cards, and dropdown menus, can disappear instantly. The user has already shifted their attention. Animate the exit only when it helps orient the user, like a panel closing or a dialog dismissing to reveal what's underneath.
- When you do animate exit, match the entrance. A panel that slides in from the right should slide back out to the right.
- Direction should match the action. Navigating deeper into content should feel like moving forward. Going back should feel like returning. This keeps the user oriented in the structure of the application.
- Contextual UI should feel connected to its trigger. A dropdown should expand from the button that opened it. A popover should appear near the element it describes. This doesn't apply to global UI like command palettes or toasts, which have their own fixed positions.

## Respecting User Preferences

Some users experience motion sensitivity; animation that feels polished to one person can cause discomfort for another. When the OS reduced-motion setting is on, Astryx components cross-fade instead of moving, under every pointer: opacity only, in 200 ms or less. A value that changes in place, such as a progress fill, takes its new value at once. Do the same in your own animations with `@media (prefers-reduced-motion: reduce)`.

## Animate with motion tokens

Set transition durations and easing from the motion tokens, so a theme that retunes motion retunes your animations too. Ease something arriving on `--ease-entrance` and something moving on screen on `--ease-move`, so it follows the theme's `character`, and something leaving on `--ease-exit`, which stays the same at every `character`.

Applying motion tokens:
```tsx
import {durationVars, easeVars} from '@astryxdesign/core/theme/tokens.stylex';

const styles = stylex.create({
  fadeIn: {
    transitionProperty: 'opacity',
    transitionDuration: durationVars['--duration-fast'],
    transitionTimingFunction: easeVars['--ease-standard'],
  },
  slideUp: {
    transitionProperty: 'transform, opacity',
    transitionDuration: durationVars['--duration-medium'],
    transitionTimingFunction: easeVars['--ease-entrance'],
  },
});
```

## Motion tokens in your CSS

The motion tokens are CSS custom properties, so plain CSS reads them with `var()`; for the Web Animations API, read a token's value with `getComputedStyle` first. Time an animation with a `--duration-*` token and ease it with an `--ease-*` token, so it follows the theme's motion. Under Reduce Motion, keep the change but drop the travel: nothing moves, scales or clips. On every pointer it cross-fades, opacity only, in 200 ms or less.

A panel that slides in, with its Reduce Motion fallback:
```css
.panel {
  transition:
    transform var(--duration-medium) var(--ease-entrance),
    opacity var(--duration-medium) var(--ease-entrance);
}
.panel[data-hidden] {
  transform: translateY(16px);
  opacity: 0;
  /* Leaving eases on the exit tokens. */
  transition:
    transform var(--duration-exit) var(--ease-exit),
    opacity var(--duration-exit) var(--ease-exit);
}

@media (prefers-reduced-motion: reduce) {
  /* No travel: a short cross-fade in the final place, both ways. */
  .panel,
  .panel[data-hidden] {
    transform: none;
    transition: opacity 200ms linear;
  }
}
```

## Tune motion from the theme

A theme sets how motion feels with two knobs in `defineTheme`'s `motion`. They drive the CSS motion tokens, and `tempo` also times the springs of touch motion; those springs don't follow `character` yet. Every theme follows each person's Reduce Motion setting; no theme loosens it.

- `tempo` scales every motion duration: 1 is Astryx's own, 0.75 the quickest and 1.5 the slowest (values outside are clamped).
- `character` sets how lively motion is: `'crisp'` decelerates without overshoot, `'standard'` is Astryx's own, and `'expressive'` overshoots slightly on entrances and moves. Exits and fades never overshoot.

A quicker, crisper theme:
```ts
export const brandTheme = defineTheme({
  name: 'brand',
  motion: {tempo: 0.85, character: 'crisp'},
});
```

Some motion never follows the knobs, because it tracks a finger or the system: finger tracking, momentum and the rubber band, the on-screen keyboard, the press model's onset delay, cancel distance and tap flash (its release fade follows tempo), hover-intent delays, gesture thresholds, the loops of busy indicators such as `Spinner` and `Skeleton`, and the 200 ms Reduce Motion cross-fade.

Precedence, lowest to highest: the knobs, then a duration scale (`fast`, `medium`, `slow`, `ratio`) for the durations it sets, then explicit `tokens`. A theme with no `motion` renders exactly as before.

## Best Practices

+ Animate transitions that involve spatial change: panels opening, content expanding, elements entering the screen.
+ Use fast tokens for small, frequent interactions. Use medium tokens for larger transitions that rearrange the layout.
+ Honor reduced motion preferences at the OS level.

x Let hover states or high-frequency interactions feel like they're lagging behind the user.
x Let animation delay when a user can interact with new content. The transition should complete before (or not block) the next action.
x Move elements in ways that contradict where they came from or where they're going.

Read one section: npx astryx docs motion <section>
List its sections: npx astryx docs motion --index
Up: npx astryx docs foundations
Previous: npx astryx docs illustrations
Next: npx astryx docs shape


### docs elevation

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs elevation`.

package: @astryxdesign/cli

# Elevation

Shadow tokens for visual elevation and inset state rings.

## Overview

Elevation tokens create depth through box-shadow. Three levels (low, med, high) establish a visual hierarchy for floating elements. Inset shadows provide focus and selection rings for interactive components.

## Elevation Scale

Each level adds stronger offset and spread. Shadow color adapts to dark mode automatically via light-dark().

Elevation shadows (low to med to high) and inset shadows for input state rings.

Token                   | Core default                                                                                                                   
----------------------- | -------------------------------------------------------------------------------------------------------------------------------
--shadow-low            | 0px 1px 1px light-dark(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.2)), 0px 2px 8px light-dark(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.2)) 
--shadow-med            | 0px 1px 2px light-dark(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.2)), 0px 2px 12px light-dark(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.2))
--shadow-high           | 0px 2px 2px light-dark(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.2)), 0px 8px 24px light-dark(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.3))
--shadow-inset-hover    | inset 0px 0px 0px 2px light-dark(rgba(5, 54, 89, 0.15), rgba(223, 226, 229, 0.2))                                              
--shadow-inset-selected | inset 0px 0px 0px 2px rgba(1, 113, 227, 0.5)                                                                                   
--shadow-inset-success  | inset 0px 0px 0px 2px rgba(38, 167, 86, 0.3)                                                                                   
--shadow-inset-warning  | inset 0px 0px 0px 2px rgba(226, 164, 0, 0.3)                                                                                   
--shadow-inset-error    | inset 0px 0px 0px 2px rgba(227, 25, 59, 0.3)                                                                                   

## Choosing a level

Pick the level by how far the surface sits from the page, not by how much shadow you want. Elevation encodes stacking order: a higher level means the surface is layered over more of the UI. Use exactly one level per surface, and only raise a surface above `none` when it actually sits above other content.

Level | When to use                                                                                                                                                                                                                                      | Examples                                                    
----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------
none  | The component is flat and embedded in the surface; it is part of the page, not layered above it. This is the default for every surface except `ChatComposer`.                                                                                    | A `Card` in a grid, an inline `Banner`, a standard `Button` 
low   | The component is in the normal page flow but should read as distinct from the background. Use for emphasis or to separate the component from the surface behind it; the component still sits on the page, it is not floating over other content. | A raised `Card` that needs emphasis, a `ChatComposer`       
med   | The component sits over other content on the same page; it floats above nearby elements but not the whole screen.                                                                                                                                | A `Popover`, a floating `Banner`, a floating action `Button`
high  | The component is placed over the entire UI; it is the topmost layer and typically has a backdrop or takes focus from everything else.                                                                                                            | A modal `Dialog`, a full-screen overlay surface             

If two surfaces overlap, the one on top takes the higher level. If a surface does not overlap anything, it is `none` or `low`; never `med` or `high`.

## The elevation prop

Configurable surfaces expose a single `elevation` prop instead of asking consumers to hand-write a box-shadow. It takes the graded enum `none | low | med | high`, narrowed per component to the steps that surface needs: `Card`, `ClickableCard`, `SelectableCard`, `Button`, `IconButton`, `ButtonGroup`, `ToggleButton`, and `Banner` expose the full scale, while `ChatComposer` exposes only `none | low`. `none` is a flat literal (`box-shadow: none`); the other levels map to the `--shadow-*` tokens above, so a surface stays theme-agnostic.

Prop defaults preserve current appearance: every surface defaults to `none` except `ChatComposer`, which defaults to `low` to keep its raised look. Set `elevation="none"` to flatten it; the flat composer draws a border with the same rest / hover / focus treatment as a text input.

Raising a surface with the elevation prop:
```tsx
import {Plus} from 'lucide-react';

// Flat by default; raise only when the surface needs to float.
<Card elevation="low">Raised card</Card>

// A floating action button.
<IconButton icon={<Icon icon={Plus} />} label="New" variant="primary" elevation="med" />

// Flatten the composer (defaults to 'low').
<ChatComposer elevation="none" onSubmit={handleSubmit} />
```

Always float; no prop: intrinsic overlays (`Dialog`, `Popover`, `Tooltip`, `Toast`, `HoverCard`, `DropdownMenu`, and the components that compose them) bake their elevation in and never expose the prop. Flow content (inputs, `Text`, layout) is never elevated; input fields use inset rings, which are a separate concept from elevation.

## Usage

When building a custom surface, read elevation from the token scale rather than a hand-rolled shadow; the same tokens the elevation prop resolves to.

Applying elevation:
```tsx
import {shadowVars} from '@astryxdesign/core/theme/tokens.stylex';

const styles = stylex.create({
  dropdown: {
    boxShadow: shadowVars['--shadow-med'],
  },
  dialog: {
    boxShadow: shadowVars['--shadow-high'],
  },
  inputFocused: {
    boxShadow: shadowVars['--shadow-inset-selected'],
  },
});
```

## Best Practices

+ Reach for the `elevation` prop on a configurable surface before writing any custom shadow.
+ Choose the level by how far the surface sits from the page: `none` when flat/embedded, `low` when in-flow but distinct, `med` when over page content, `high` when over the whole UI. See "Choosing a level".
+ Use inset shadows for input focus/selection states; they compose better than outlines.

x Hand-write a `box-shadow` in app code; set the `elevation` prop or read `shadowVars` instead.
x Raise a surface that does not sit above other content; a non-overlapping surface is `none` or `low`, never `med` or `high`.
x Stack multiple elevation levels on the same element.
x Use elevation shadows for decorative borders. Use --color-border tokens instead.

Read one section: npx astryx docs elevation <section>
List its sections: npx astryx docs elevation --index
Up: npx astryx docs foundations
Previous: npx astryx docs color
Next: npx astryx docs icons


### docs typography

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs typography`.

Typography
Font families, geometric type scale, weight, line-height, and semantic text tokens for consistent, accessible text
styling.

package: @astryxdesign/cli

Use `Heading` for headings and `Text` for all other text. Both read the type scale, so never set raw font sizes, line
heights or numeric weights: use `type` and the named `weight` values.

- Choose each heading's `level` from the document outline, never for its size; change how it looks with a visual `type` or `weight`
- Put timestamps, helper text and captions in `type="supporting"`
- Keep display types for a hero or a large data callout, never for body text: `<Heading level={1} type="display-1">` for a page title, `<Text type="display-2">` for a big number
- To make all text denser or roomier, change the base and ratio of the scale in defineTheme (base 12 with ratio 1.125 suits dense screens), not one size token

Text by role:
```tsx
<Heading level={1}>Usage</Heading>
<Text>Requests this week, by team.</Text>
<Text type="supporting">Updated 5 minutes ago</Text>
```

The guides below cover font setup, the full type scale and its tokens, and the rules in detail.

Guides

font-setup                 Font families, custom font loading, geometric font sizes, and semantic font weights.
type-scale                 Line height, semantic type scale tokens, display text, Heading and Text components, custom
                           type scales via defineTheme, and following the reader's text size on iOS.
typography-best-practices  Do/don't rules for using the type scale, headings, display text, and semantic tokens.

Open one: npx astryx docs typography/<name>
Up: npx astryx docs


### docs icons

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs icons`.

package: @astryxdesign/cli

# Icons

Built-in meanings available in the design system. These adapt to the active theme's icons.

## Available Names

`Icon`'s `icon` prop takes a built-in meaning name or a direct SVG component (`IconType`). So do the icon slots that components render through `Icon`, such as `TextInput`'s `startIcon` and a `DropdownMenu` item's `icon`; each component's props say which. `Button` and `IconButton` take an element, such as `<Icon icon="close" />`. The built-in meanings below are resolved through the global icon registry.

Name           | Usage                             
-------------- | ----------------------------------
close          | Dismiss, close dialogs/panels     
chevronDown    | Dropdown triggers, expand/collapse
chevronLeft    | Navigate back, previous           
chevronRight   | Navigate forward, next            
chevronsLeft   | Jump to first, skip to start      
chevronsRight  | Jump to last, skip to end         
check          | Checkbox checked, confirm         
success        | Success status indicator          
error          | Error status indicator            
warning        | Warning status indicator          
info           | Info status indicator, tooltips   
calendar       | Date pickers, scheduling          
clock          | Time pickers, timestamps          
externalLink   | Links opening in new tab          
menu           | Hamburger menu, navigation toggle 
moreHorizontal | Overflow menu, additional actions 
search         | Search inputs, find               
upload         | Upload files or content           
arrowUp        | Sort ascending, move up           
arrowDown      | Sort descending, move down        
arrowsUpDown   | Sortable column indicator         
funnel         | Filter controls                   
eyeSlash       | Hidden/visibility toggle          
viewColumns    | Column visibility settings        
copy           | Copy to clipboard                 
checkDouble    | Copied confirmation               
wrench         | Settings, configuration           
stop           | Stop/cancel action                
microphone     | Voice input, audio recording      
drag           | Drag handles, reorder grips       

## Custom Icons

For icons not in the built-in list, pass an SVG component directly. Any ComponentType<SVGProps<SVGSVGElement>> works; `Icon` applies size and color styling automatically.

Using custom SVG components:
```tsx
import { PhotoIcon } from '@heroicons/react/24/outline';
import { HeartIcon } from 'lucide-react';

<Icon icon={PhotoIcon} size="lg" />
<Icon icon={HeartIcon} color="error" />
```

## Theme Overrides

Themes can replace the default SVGs for any built-in meaning with the `icons` field in `defineTheme()`. This lets you swap the icon set (e.g. heroicons → lucide) without touching component code, and keeps lookup scoped to the active theme instead of mutating global defaults.

Theme-scoped icons:
```tsx
import {defineTheme} from '@astryxdesign/core/theme';
import {XMarkIcon, ChevronDownIcon} from '@heroicons/react/24/outline';

export const brandTheme = defineTheme({
  name: 'brand',
  icons: {
    close: <XMarkIcon />,
    chevronDown: <ChevronDownIcon />,
  },
});
```

An entry can also be a function of the request, so the theme maps `Icon`'s size to its icon library's own props or artwork. `Icon` calls it with `{size, variant}`, where `size` is the size it renders at (`xsm`, `sm`, `md`, or `lg`: an explicit `size`, else the owning component's default, else `md`). Reads that return one node — `getIcon()`, `useIcon()`, `getIconRegistry()`, and the theme's `icons` field — call it with `{size: 'md'}`. The same entry shape works in `registerIcons()`.

A size-aware icon entry:
```tsx
import {defineTheme} from '@astryxdesign/core/theme';
import {Info} from 'lucide-react';

export const brandTheme = defineTheme({
  name: 'brand',
  icons: {
    // A heavier stroke keeps the small size legible.
    info: ({size}) => <Info strokeWidth={size === 'sm' || size === 'xsm' ? 2.5 : 2} />,
  },
});
```

Keep the function pure and synchronous: it computes its result from the request only, with no hooks, DOM or SVG measurement, browser globals, network access, mutable module state, or side effects. Its result is final. Returning `null` draws no glyph instead of falling back to a registered or built-in icon, while a `null` or `undefined` node entry still falls back. A child theme that sets an entry for a key replaces the inherited entry for that key.

## Icon Variants

A theme lists the icon variant names it supports once, with `iconVariants` in `defineTheme()`. The list belongs to the whole theme, never to one icon, and Astryx defines no names of its own. Inside `defineTheme`, an entry function receives `variant` typed as the listed names, or `undefined`, so a misspelled name is a type error. An entry that receives `undefined` draws its normal artwork.

Listing variants and mapping them to artwork:
```tsx
import {defineTheme} from '@astryxdesign/core/theme';
import {InfoFilledIcon, InfoIcon} from './brand-icons';

export const brandTheme = defineTheme({
  name: 'brand',
  iconVariants: ['outline', 'filled'],
  icons: {
    info: ({size, variant}) =>
      variant === 'filled' ? <InfoFilledIcon /> : <InfoIcon bold={size === 'sm'} />,
  },
});

brandTheme.iconVariants; // ['outline', 'filled']
```

A theme that `extends` another inherits its list unless it sets its own; a list it sets replaces the inherited one instead of merging with it.

Request a variant with `Icon`'s `variant` prop. The entry receives it only when the active theme lists it; an entry the theme inherited also needs the theme that defined it to list it. Otherwise the entry receives `undefined` and draws its normal artwork, so an unlisted variant never breaks rendering. A `registerIcons()` entry receives the variants the active theme lists, and a node entry draws the same node for every variant. An icon component passed directly to `Icon` never receives `variant`, and `variant` is never written to the DOM: it selects artwork, so there is no theming selector for it.

Requesting a variant:
```tsx
<Icon icon="info" variant="filled" />  // brandTheme: the filled artwork
<Icon icon="info" />                    // the normal artwork
```

An application declares the variant names it uses by augmenting `IconVariantMap` from `@astryxdesign/core/Icon`. `IconVariant` is those names, and an entry passed to `registerIcons()` receives `variant` typed as `IconVariant`. `npx astryx theme build` writes this augmentation for a built theme's list.

Declaring the variant names an application uses:
```ts
declare module '@astryxdesign/core/Icon' {
  interface IconVariantMap {
    outline: true;
    filled: true;
  }
}
```

## Component and Library Icons

A glyph that belongs to one component or library gets a namespaced key (`numberInput:stepperDown`, `richtext:bold`) instead of a new built-in meaning. It resolves through the same registry and a theme overrides it the same way, but the shared IconName list stays reserved for glyphs the whole system uses, so adding one does not make every downstream theme's icons grow a key.

Owning and theming a namespaced icon:
```tsx
// The component renders it like any other name, keeping size and color.
<Icon icon="numberInput:stepperDown" size="xsm" />

// A theme maps it independently of the shared chevron.
export const brandTheme = defineTheme({
  name: 'brand',
  icons: {
    chevronDown: <ChevronDownIcon />,
    'numberInput:stepperDown': <CaretDownFilledIcon />,
  },
});
```

Outside core, pass a fallback to `getExtendedIcon(key, fallback)` so the glyph renders with no theme.

## Component Icon Slots

A component icon slot names why an icon appears in one component, such as `code-block-copy` for `CodeBlock`'s copy button. `defineTheme({componentIcons})` maps a slot to one of the shared icon names. A theme can then change the icon one component uses without changing that name's artwork everywhere; `icons` still chooses the artwork for each name. Each component's docs list its slots, their state, and their fallbacks (`npx astryx component CodeBlock`).

Mapping a slot, with its state:
```tsx
export const brandTheme = defineTheme({
  name: 'brand',
  componentIcons: {
    'code-block-copy': ({copied}) => ({icon: copied ? 'checkDouble' : 'copy'}),
  },
});
```

A slot value is a shared icon name, `null` to hide the icon, or a partial request of `icon`, `variant`, and `size`. A field the request leaves out keeps the component's own value. A slot with state also accepts a pure, synchronous function of that state that returns a request: returning `null` hides the icon, and returning `undefined` changes nothing. A request `size` changes only the icon, never the control around it. Icon content a component's caller passes wins over the slot.

An unknown icon name, a variant the theme does not list, or a size other than `xsm`, `sm`, `md`, or `lg` is ignored for that field, with one development warning. A theme that extends another merges `componentIcons` by slot (`npx astryx docs author-a-theme`). `theme.componentIcons` reads back names, `null` values, and static requests, and leaves out the slots a function resolves.

Read one section: npx astryx docs icons <section>
List its sections: npx astryx docs icons --index
Up: npx astryx docs foundations
Previous: npx astryx docs elevation
Next: npx astryx docs illustrations



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
