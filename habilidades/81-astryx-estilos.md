# 81. Astryx — estilos: CSS, Tailwind, StyleX y personalización


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


Cómo se estila con Astryx: el setup exacto de CSS para tres caminos (plano, Tailwind y StyleX) y la hoja de estilos que trae cada paquete, más la guía de personalización de componentes (xstyle, Tailwind, className, rest props, componentes compuestos, selectores por data-attributes, tokens y setup de StyleX).


## Qué incluye


- La guía `astryx docs styling-overview` íntegra (setup de CSS paso a paso).
- La guía `astryx docs styling` íntegra (personalización de la apariencia de componentes).


## Cuándo usarla


Al configurar los estilos de un proyecto Astryx nuevo y cada vez que haya que personalizar la apariencia de un componente sin salir del sistema.


## Requisitos y configuración


Proyecto Astryx (habilidad 73). Lectura viva: `npx astryx docs styling-overview` y `npx astryx docs styling`. Para integrar otras librerías de estilos (Panda, Chakra, MUI, CSS Modules…), el CLI tiene el tema aparte `styling-libraries`.


## Flujo de trabajo


1. Elegir el camino de CSS (plano, Tailwind o StyleX) y aplicar los imports exactos de la guía.
2. Personalizar con props del componente primero; después tokens; y solo entonces los mecanismos de la guía de styling.
3. Verificar que ningún estilo personalizado rompa los tokens del tema activo.


## Reglas de calidad


- Estilar con props del componente primero y tokens después; nada de hex/px sueltos.
- Sin compilador StyleX/Tailwind en el proyecto, no se usan xstyle ni clases utilitarias directamente (lo advierte la propia skill oficial).


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx — estilos: CSS, Tailwind, StyleX y personalización".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: Cómo se estila con Astryx: el setup exacto de CSS para tres caminos (plano, Tailwind y StyleX) y la hoja de estilos que trae cada paquete, más la guía de personalización de componentes (xstyle, Tailwind, className, rest props, componentes compuestos, selectores por data-attributes, tokens y setup de StyleX).

Qué debes tener en cuenta:

- El setup de CSS es exacto: copia los imports de la guía según el camino elegido.
- La personalización profunda va por el tema (habilidad 77), no por overrides sueltos.

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Configura el CSS de este proyecto Astryx por el camino Tailwind siguiendo la guía oficial."
- "Cómo personalizo la apariencia de este componente sin salir del sistema Astryx."


## Referencia completa (contenido íntegro de la fuente)


### Setup de CSS (styling-overview)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs styling-overview`.

package: @astryxdesign/cli

# Styling overview

How to set up CSS — exact imports for three paths: plain, Tailwind, and StyleX for your own code — plus the stylesheet each Astryx package ships.

## Pick a path

Path                     | Good for                                                                                           | Build step?                             
------------------------ | -------------------------------------------------------------------------------------------------- | ----------------------------------------
Plain CSS                | Most apps. Style with className, xstyle, or any CSS library.                                       | None.                                   
Tailwind                 | Apps on Tailwind v4. A CSS bridge maps utility classes to design tokens.                           | None beyond Tailwind's own.             
StyleX for your own code | Your own `stylex.create()` styles and swizzled (ejected) components. Astryx itself stays prebuilt. | Yes — a StyleX plugin for your own code.

All three load the same prebuilt Astryx stylesheets, resolve to the same design tokens, and support theming and dark mode. None of them compiles Astryx package source. You can mix them in one app.

## Plain CSS

Install:
```bash
npm install @astryxdesign/core@0.7.34 @stylexjs/stylex @astryxdesign/theme-neutral@0.7.34
```

globals.css:
```css
@import "@astryxdesign/core/reset.css";
@import "@astryxdesign/core/astryx.css";
@import "@astryxdesign/theme-neutral/theme.css";
@import "@astryxdesign/theme-neutral/fonts.css";
```

Wrap the app in its theme:
```tsx
import {Theme} from '@astryxdesign/core/theme';
import {neutralTheme} from '@astryxdesign/theme-neutral/built';

export function Providers({children}: {children: React.ReactNode}) {
  return <Theme theme={neutralTheme}>{children}</Theme>;
}
```

The theme's CSS applies only inside `<Theme>`: the token, component and adaptation rules in `theme.css` are scoped to the `data-astryx-theme` attribute that `<Theme>` sets. `fonts.css` loads the theme's webfonts. Done. Components work out of the box — style them with `className`, `xstyle`, or `style`. To use another theme package (`npx astryx theme list` shows what's available), swap `theme-neutral` in both the CSS imports and the `<Theme>` import.

## Tailwind

Install:
```bash
npm install @astryxdesign/core@0.7.34 @stylexjs/stylex @astryxdesign/theme-neutral@0.7.34
```

globals.css:
```css
@layer reset, theme, base, astryx-base, astryx-theme, components, utilities;

@import "tailwindcss/theme.css" layer(theme);
@import "tailwindcss/preflight.css" layer(base);
@import "@astryxdesign/core/reset.css";
@import "@astryxdesign/core/astryx.css";
@import "@astryxdesign/theme-neutral/theme.css";
@import "@astryxdesign/theme-neutral/fonts.css";
@import "@astryxdesign/core/tailwind-theme.css";
@import "tailwindcss/utilities.css" layer(utilities);
```

The `@layer` declaration is critical — without it, component styles outrank Tailwind utilities and `className` overrides stop working. The bridge (`tailwind-theme.css`) maps classes like `text-primary`, `bg-surface`, and `rounded-lg` to design tokens with no JS. Wrap the app in `<Theme theme={neutralTheme}>`, as the Plain CSS path shows.

A project with Tailwind already set up needs a smaller change, which `npx astryx docs styling-libraries/tailwind` shows. For Tailwind v3, see the layer workaround in `npx astryx docs migration/migration-setup`.

## StyleX for your own code

Only needed when you write your own StyleX (`stylex.create()`) or swizzle a component (`npx astryx swizzle <Component>`), which copies its StyleX source into your app. The plain path already supports `xstyle` overrides — this path is for your own StyleX code. Some built-in page templates also use StyleX for layout; if you scaffold one and see "Unexpected stylex.create call at runtime", add the compiler plugin for your bundler below.

Install:
```bash
npm install @astryxdesign/core@0.7.34 @stylexjs/stylex @astryxdesign/theme-neutral@0.7.34
```

globals.css:
```css
@import "@astryxdesign/core/reset.css";
@import "@astryxdesign/core/astryx.css";
@import "@astryxdesign/theme-neutral/theme.css";
@import "@astryxdesign/theme-neutral/fonts.css";
```

Wrap the app in `<Theme theme={neutralTheme}>`, as the Plain CSS path shows. Keep `astryx.css`: Astryx component styles always come from the prebuilt stylesheets. Point the StyleX compiler at your own source only, never at `node_modules/@astryxdesign`. Add the plugin for your bundler:

Bundler                  | Plugin                                                                                                                   
------------------------ | -------------------------------------------------------------------------------------------------------------------------
Webpack                  | @stylexjs/webpack-plugin                                                                                                 
Vite                     | @stylexjs/unplugin: `stylex.vite()` in `vite.config`. Not @stylexjs/rollup-plugin, which fails on `astryx.css` under Vite
Rollup                   | @stylexjs/rollup-plugin                                                                                                  
Babel (any)              | @stylexjs/babel-plugin + @stylexjs/postcss-plugin                                                                        
Next.js (keep next/font) | @stylexswc/nextjs-plugin                                                                                                 

If a swizzled component fails at runtime with a `stylex.create` error, the app is missing a StyleX compiler: see the StyleX Build Setup section of `npx astryx docs styling/tokens-and-setup`.

`npx astryx swizzle <Component>` writes an `astryx-swizzle.json` marker into an output folder it owns (one the copy creates, an empty one, or one it marked before); every module under that folder then compiles as Astryx source, so keep copies in a folder of their own, such as the default `components/astryx`. For a folder that already holds other files it writes no marker and says how to add one by hand. With `@astryxdesign/build`'s Babel, PostCSS and Vite integrations, or `withAstryx()` under webpack, a copy under that folder compiles into `astryx-base`, below `astryx-theme`, so theme component overrides reach it as they reach the package component. Under Turbopack, and with the stock StyleX plugins above, a copy's rules land in your own styles, above `astryx-theme`, and theme component overrides do not reach it.

## Other Astryx packages

Every Astryx package whose components carry styles ships its own prebuilt stylesheet. Import it after `astryx.css` for each package you use. All of them place their rules in the same `astryx-base` layer, so your theme overrides win over every package.

globals.css:
```css
@import "@astryxdesign/core/reset.css";
@import "@astryxdesign/core/astryx.css";
@import "@astryxdesign/richtext/richtext.css"; /* Rich Text */
@import "@astryxdesign/lab/lab.css"; /* Lab */
@import "@astryxdesign/charts/charts.css"; /* Charts */
@import "@astryxdesign/theme-neutral/theme.css";
@import "@astryxdesign/theme-neutral/fonts.css";
```

Package                | Stylesheet                         
---------------------- | -----------------------------------
@astryxdesign/core     | @astryxdesign/core/astryx.css      
@astryxdesign/richtext | @astryxdesign/richtext/richtext.css
@astryxdesign/lab      | @astryxdesign/lab/lab.css          
@astryxdesign/charts   | @astryxdesign/charts/charts.css    

## What each import does

Import                            | Layer        | Purpose                                                                                                                                                                                                
--------------------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
reset.css                         | reset        | Cross-browser reset (box-sizing, margins, color-scheme). Zero specificity via :where().                                                                                                                
astryx.css                        | astryx-base  | Prebuilt component styles. Required on every path.                                                                                                                                                     
richtext.css, lab.css, charts.css | astryx-base  | Prebuilt styles for each other Astryx package you use. Load after astryx.css.                                                                                                                          
theme.css                         | astryx-theme | Design tokens (colors, spacing, radius, typography) as CSS custom properties, scoped to the `<Theme>` that renders the theme. Swap the package, and the theme `<Theme>` renders, for a different theme.
fonts.css                         | —            | The theme's `@font-face` rules. Without it, text falls back to system fonts.                                                                                                                           
tailwind-theme.css                | —            | Tailwind v4 bridge. Maps utility classes to design tokens. Pure CSS, no JS. Tailwind path only.                                                                                                        

## Further reading

- `npx astryx docs styling` — xstyle, className, data-attribute selectors, design tokens in code.
- `npx astryx docs styling-libraries` — Tailwind bridge details, Panda, Chakra, MUI, CSS Modules, and non-CSS token resolution.
- `npx astryx docs use-a-theme` — applying themes, dark mode, nested themes. `npx astryx docs author-a-theme` — defineTheme, overrides, production builds.
- `npx astryx docs migration` — cascade layer audit, Tailwind v3 coexistence, and foundation smoke test.

Read one section: npx astryx docs styling-overview <section>
List its sections: npx astryx docs styling-overview --index
Up: npx astryx docs guides
Previous: npx astryx docs principles
Next: npx astryx docs theme


### Personalización de componentes (styling)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs styling`.

Styling components
Customize component appearance: xstyle, Tailwind, className, rest props, compound components, data attribute selectors,
tokens, and StyleX setup.

package: @astryxdesign/cli

Style a component with `xstyle` for StyleX, or with `className` for Tailwind and your own CSS. Every approach reads the
same tokens, so themes and dark mode keep working.

- `xstyle` takes only styles made with `stylex.create()`: never an inline object or a class string
- Put every hover style behind `@media (hover: hover)`, so a touch screen does not keep it after a tap
- Take spacing, color, radius and shadow values from token vars, never from raw px or hex
- Style a state with a conditional style, `xstyle={[styles.tile, isActive && styles.active]}`, not by toggling class names; external CSS targets a component by its class and data attributes, such as `.astryx-button[data-variant="primary"]`
- To restyle a component everywhere, use component overrides in defineTheme instead of page-level selectors

A token-based override:
```tsx
import * as stylex from '@stylexjs/stylex';
import {spacingVars, colorVars} from '@astryxdesign/core/theme/tokens.stylex';

const styles = stylex.create({
  tile: {
    padding: spacingVars['--spacing-4'],
    backgroundColor: colorVars['--color-background-muted'],
  },
});

<Card xstyle={styles.tile} />
```

The guides below cover each approach and Tailwind, styling the parts of compound components, and tokens with StyleX
setup.

Guides

styling-basics    Overview of styling approaches, xstyle prop, Tailwind integration, className/style props, and rest
                  props.
styling-advanced  Compound component styling, data-attribute selectors, migrating removed theme compatibility selectors,
                  and common anti-patterns.
tokens-and-setup  Using design tokens in custom styles, configuring a StyleX compiler for swizzled components, and
                  keeping Next.js webpack builds small.

Open one: npx astryx docs styling/<name>
Up: npx astryx docs



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
