# 77. Astryx — temas: usar, crear y personalizar


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


Todo el sistema de temas de Astryx: aplicar un tema a la app (instalar, importar con el CLI, conectar el módulo generado, modo oscuro, temas anidados, runtime o compilado), y crear o personalizar temas con `defineTheme`, generación de paletas, overrides de tokens y de componentes, variantes y builds de producción.


## Qué incluye


- La guía general `astryx docs theme` íntegra.
- La guía `astryx docs use-a-theme` íntegra (aplicar un tema).
- La guía `astryx docs author-a-theme` íntegra (crear y personalizar temas).
- La lista de temas disponibles que devuelve `astryx theme list`.


## Cuándo usarla


Al dar identidad visual a un proyecto Astryx (marca de Ingenia o de un cliente), al cambiar paleta, densidad o modo oscuro, y al personalizar el aspecto de componentes para toda la app.


## Requisitos y configuración


Proyecto Astryx (habilidad 73). Comandos: `npx astryx theme add <slug>`, `npx astryx theme template <path>`, `npx astryx theme build <file>`, `npx astryx doctor`.


## Flujo de trabajo


1. Para usar un tema: instalarlo, importarlo con `theme add`, conectar el módulo `astryx-themes` en la raíz y elegir runtime o compilado.
2. Para personalizar: extender el tema instalado con `extends` en `defineTheme`; la plantilla anotada sale de `theme template`.
3. Tras cada cambio de tema: recompilar (`theme build`) y mirar la app en ambos modos de color, incluidos los estados no escritos.
4. Verificar con `npx astryx doctor` que cada ajuste del tema local quedó como se escribió.


## Reglas de calidad


- Un tema se cambia en su archivo de tema, nunca en el código de las páginas.
- Una app más densa o más amplia también es un cambio de tema (tokens `--spacing-*` y `--size-element-*`), no retoques página por página.
- Para cambiar un tema instalado se extiende; `theme eject` (forkar la fuente) es el último recurso.


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx — temas: usar, crear y personalizar".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: Todo el sistema de temas de Astryx: aplicar un tema a la app (instalar, importar con el CLI, conectar el módulo generado, modo oscuro, temas anidados, runtime o compilado), y crear o personalizar temas con `defineTheme`, generación de paletas, overrides de tokens y de componentes, variantes y builds de producción.

Qué debes tener en cuenta:

- Paletas y colores personalizados pasan por el tema, jamás por overrides en `:root` ni por página.
- Después de cada cambio de tema, recompila y mira ambos modos de color antes de darlo por hecho.

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Crea un tema Astryx con la paleta de Ingenia.co_work extendiendo el tema neutral."
- "Haz esta app más densa cambiando los tokens del tema, no las páginas."


## Referencia completa (contenido íntegro de la fuente)


### Guía general de temas

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs theme`.

package: @astryxdesign/cli

# Theming

How to use and create themes: see Use a theme for applying themes, and Author a theme for creating and customizing them.

## Make or change a theme

Make or change a theme in its theme file, never in page code. To change an installed theme, extend it (`extends` in `defineTheme`); to start a new one, `npx astryx theme template <path>` writes an annotated theme file that explains every field. Build it with `npx astryx theme build <file>` after every edit. Steps: `npx astryx docs author-a-theme`.

## Look after each change

After each change, rebuild and look at the app in both color modes, including the states you did not write: a theme change is not done until you have looked. `npx astryx doctor` checks that every setting of an added local theme shows as written.

## A denser or roomier app

A denser or roomier app is a theme change too, not page code: change the spacing and control-height tokens in the theme (`--spacing-*`, `--size-element-*` in `tokens`), or `padding` on a container in `components`, then rebuild and look again. See `npx astryx docs layout/layout-spacing`.

## One kind of part

A change to one kind of part (the sidebar, its selected item, the gaps in a form) is a theme change too, not props or styles on one page: style that component in the theme's `components` block (`base`, a `variant:<value>`, a state such as `:hover`), then rebuild. `npx astryx component <Name> --detail full` lists the public CSS vars a component reads.

## No app yet

A theme shows only inside an app. Make a React app, run `npx astryx init` in it, scaffold a page with `npx astryx template <name> <path>`, and wrap the page in the theme. How to use and create themes: see Use a theme for applying themes, and Author a theme for creating and customizing them.

## Share a theme with other teams

To publish a theme so other teams can use it, ship it in a package: the package holds the theme in its themes folder, builds it with `npx astryx theme build`, and is published like any package. Another team installs the package and runs `npx astryx theme add <name> --package <package>`. See `npx astryx docs authoring/building-blocks/themes/add-a-theme`.

## Wrap your app in a theme

Install a theme, import it with the CLI, and wire the generated module once. For the full guide — available themes, integration themes, dark mode, nested themes, and production builds — see `npx astryx docs use-a-theme`.

Wire the generated module once:
```tsx
import {Theme} from '@astryxdesign/core/theme';
import {themes, defaultThemeSlug} from './astryx-themes';

function App() {
  return (
    <Theme theme={themes[defaultThemeSlug]}>
      <YourApp />
    </Theme>
  );
}
```

## Create a custom theme

Use `defineTheme` with token overrides, scale configs, and component style overrides. For the full guide — palette generation, extending themes, adaptations, custom variants, and production builds — see `npx astryx docs author-a-theme`.

Quick start:
```bash
npx astryx theme add stone   # use an existing theme
npx astryx theme eject stone # fork its source to customize
npx astryx theme build src/themes/stone/stoneTheme.ts
```

For a new coordinated color system, run `npx astryx theme palette generate palette.config.json --out palette.generated.ts`. Review and commit the generated palette module and receipt, import its `palette` export, then reference stable stops from semantic tokens. Regenerating an accepted palette updates every mapped token that keeps those references; generation does not rewrite the theme.

Map semantic tokens to generated palette stops:
```tsx
import {defineTheme} from '@astryxdesign/core/theme';
import {palette} from './palette.generated';

const myTheme = defineTheme({
  name: 'my-theme',
  tokens: {
    '--color-background-surface': [
      palette.neutral.light[100],
      palette.neutral.dark[15],
    ],
  },
});
```

## Icon sizes

A theme sets the dimension of each `Icon` size in its stylesheet: `width` and `height` on `components.icon['size:sm']` (or `xsm`, `md`, `lg`) resize that size's glyph, for semantic icon names and SVG components passed to `Icon` alike. Give the dimension in `px` or `rem`: a semantic icon takes its font size from it, so an `em` value would also grow its box. A size the theme leaves alone stays 12, 16, 20, or 24px at a 16px root (`xsm`, `sm`, `md`, `lg`) and scales with the root font size; `rem` keeps that scaling. The four size names are fixed.

Set Icon size dimensions:
```tsx
const brandTheme = defineTheme({
  name: 'brand',
  components: {
    icon: {
      'size:sm': {width: '1.125rem', height: '1.125rem'},
      'size:lg': {width: '1.75rem', height: '1.75rem'},
    },
  },
});
```

## Dark mode

Light, dark, and system modes: `npx astryx docs use-a-theme`.

Light/dark tuple:
```tsx
'--color-accent': ['#0064E0', '#2694FE'],
//                   ^light     ^dark
```

## Integration themes

Install an integration and Astryx discovers its themes automatically. Import one with `npx astryx theme add <name> --package <integration>`. Use `theme eject` only for an independent source fork. For the full walkthrough, see `npx astryx docs use-a-theme`.

Read one section: npx astryx docs theme <section>
List its sections: npx astryx docs theme --index
Up: npx astryx docs guides
Previous: npx astryx docs styling-overview
Next: npx astryx docs use-a-theme


### Usar un tema (use-a-theme)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs use-a-theme`.

package: @astryxdesign/cli

# Use a theme

Apply a theme to your app: install, import with the CLI, wire the generated module, switch dark mode, nest themes, and choose runtime or built for production.

## Wrap your app in a theme

Install and add a theme:
```bash
npm install @astryxdesign/theme-neutral@0.7.34
npx astryx theme add neutral
```

Wire the generated module once:
```tsx
import {Theme} from '@astryxdesign/core/theme';
import {themes, defaultThemeSlug} from './astryx-themes';

function App() {
  return (
    <Theme theme={themes[defaultThemeSlug]}>
      <YourApp />
    </Theme>
  );
}
```

Switch among added themes:
```tsx
import {useState} from 'react';
import {Theme} from '@astryxdesign/core/theme';
import {themes, type ThemeSlug} from './astryx-themes';

const [slug, setSlug] = useState<ThemeSlug>('neutral');
const app = <Theme theme={themes[slug]}><YourApp /></Theme>;
```

`theme add` records an installed package theme and regenerates `src/astryx-themes.ts` or `.js` with its built module, production CSS, and optional font CSS. In a project without `src`, the module is at the project root. The first imported theme becomes the default. `theme use <slug>` changes that default, and `theme remove <slug>` removes a theme other than the default. Removing the only added theme removes the module file and prints the lines the app root must drop.

Your theme's page color, `--color-background-body`, shows inside `AppShell`; `Theme` sets the tokens but paints no page of its own. Wrap the page in `AppShell`; if you can't, add `body { background: var(--color-background-body) }` to global CSS (doctor's purity check flags any stylesheet, so prefer `AppShell`). An Astryx area embedded in a page another app owns adds no body rule: that page is not its own. A theme with one mode draws its text for its own page, so the page needs that color in every OS mode.

Customize a package theme with `defineTheme({extends: importedTheme, ...})`, then build and add that local theme. Use `theme eject` only when you want an independent source fork that no longer receives the package owner's updates. For the full authoring guide, see `npx astryx docs author-a-theme`.

## Migrating Earlier Theme Copies

A theme copied by the released `theme add` stays app source. The upgrade does not move, delete, or rewrite it. It only writes the missing same-stem descriptor with `maintained: false`, so the copy becomes a local theme.

Add descriptors to earlier copies:
```bash
npx astryx upgrade --from 0.6.4 --path . --apply
```

Before the upgrade runs, theme commands skip a descriptor-less copy in `src/themes`. `theme list` and doctor name it as unmigrated and show the upgrade command. A script that meant to copy source now runs `theme eject` with the same arguments. A script that meant to make the app use a theme runs `theme add`.

`ASTRYX_THEME` is no longer read. Run `theme add <slug>` and `theme use <slug>` to choose the default in a generated app theme module. When that module exists, component metadata reads its recorded default theme. Without the module, the released `package.json#astryx.theme` lookup keeps its meaning.

## Available Themes

Install the theme package you want with `npm install @astryxdesign/theme-<name>@0.7.34`, then import its slug with `theme add <slug>`. The CLI imports the package's built outputs for you.

Theme     | Add command                    | Description                                                                   
--------- | ------------------------------ | ------------------------------------------------------------------------------
Neutral   | `npx astryx theme add neutral` | Muted, minimal aesthetic with Figtree typography. A good starting point.      
Butter    | npx astryx theme add butter    | Golden, buttery surfaces with blue accents; Sarina + Outfit type.             
Chocolate | npx astryx theme add chocolate | Warm brown tones and cozy beige; Fraunces + Albert Sans type.                 
Gothic    | npx astryx theme add gothic    | Dark-only atmospheric theme; deep blue-gray surfaces, distressed display type.
Matcha    | npx astryx theme add matcha    | Earthy greens; DM Sans + Playwrite US Trad type.                              
Stone     | npx astryx theme add stone     | Warm stone and slate tones; Montserrat + Figtree type.                        
Y2K       | npx astryx theme add y2k       | Playful Y2K pop; periwinkle body, holographic accents, Poppins + Crimson Text.

Every first-party package exports its built theme at `@astryxdesign/theme-{name}/built`, production CSS at `/theme.css`, and font loading CSS at `/fonts.css`. `theme add` writes those imports into the generated app module. An app imports them itself only when it wires the theme by hand, or when its toolchain cannot import CSS from a JavaScript module; never both, because two imports register each font face twice.

## Theme Props

`<Theme>` takes `theme` (required), `mode` (`'system'` by default, or `'light'`/`'dark'`), and `children`. For every prop, run `npx astryx component Theme`.

## Using a Theme from an Integration

Install the integration as a direct dependency. Astryx discovers its themes and guides without an `astryx.config` entry. A theme can be added only when the installed package exports its built module and production stylesheet.

Install, inspect, and add:
```bash
npm install @astryxdesign/core@0.7.34 @acme/brand-integration
npx astryx theme list --package @acme/brand-integration
npx astryx docs brand-theme
npx astryx theme add ocean --package @acme/brand-integration
```

`theme add` keeps the owner package in the app record and imports its built module, stylesheet, and optional font stylesheet. Package updates continue to reach the app. Run `theme eject ocean --package @acme/brand-integration` only to copy the source and descriptor into `src/themes/ocean` as an independent local fork.

## Dark mode

Use [light, dark] tuples in token values for automatic mode switching. Use mode='system' (default) on `Theme` to follow OS preference. A theme with one color mode (its built module exports `colorModes`) is listed in the generated module's `themeModes`, and the wiring `theme add` prints passes `mode={themeModes[defaultThemeSlug] ?? 'system'}`, so the selected theme shows its own mode.

Light/dark tuple:
```tsx
'--color-accent': ['#0064E0', '#2694FE'],
//                   ^light     ^dark
```

Toggle with a button:
```tsx
const [mode, setMode] = useState<'light' | 'dark'>('light');

<Theme theme={myTheme} mode={mode}>
  <Button
    label={mode === 'light' ? 'Switch to Dark' : 'Switch to Light'}
    onClick={() => setMode(m => (m === 'light' ? 'dark' : 'light'))}
  />
</Theme>;
```

To create a theme with custom dark mode colors, see `npx astryx docs author-a-theme`.

To make dark mode the default, pass `mode="dark"` to the root `Theme`. A server-rendered app also sets `<html data-theme="dark">` in its root layout, so the first paint is dark before the app runs.

## Nested themes

Wrap different sections in separate `<Theme>` providers.

Dark sidebar with light content:
```tsx
<Theme theme={lightTheme} mode="light">
  <Layout
    header={<LayoutHeader>...</LayoutHeader>}
    start={
      <Theme theme={darkTheme} mode="dark">
        <LayoutPanel>{/* Dark sidebar */}</LayoutPanel>
      </Theme>
    }
    content={<LayoutContent>{/* Light content */}</LayoutContent>}
  />
</Theme>
```

## Runtime vs Built Themes

Themes work in two modes:

                         | Runtime (source)                                   | Built                                         
------------------------ | -------------------------------------------------- | ----------------------------------------------
Import (published theme) | @astryxdesign/theme-{name}                         | @astryxdesign/theme-{name}/built + theme.css  
Import (custom theme)    | defineTheme() directly                             | Built .js + .css from `npx astryx theme build`
How it works             | useInsertionEffect injects <style> at hydration    | Pre-compiled .css file loaded with the page   
Component overrides      | Injected client-only                               | In static CSS: present during SSR             
SSR safe                 | Tokens yes, component overrides flash on hydration | Fully SSR safe: no flash                      
Best for                 | Authoring input for `npx astryx theme build`       | App wiring, in development and production     

+ Use `theme add` for production apps; it wires the built module and CSS.
+ Import `themes` and `defaultThemeSlug` from the generated module once, and keep that wiring in development too.
+ While you edit a local theme, run `npx astryx theme build --watch` so its built files stay current.
+ Run `npx astryx theme build` for custom themes to get the built artifacts.

x Use runtime themes in production SSR apps; component overrides will flash on hydration.
x Import /built without the CSS file; component overrides won't apply.
x Import package theme source into app runtime code.
x Hand-edit the generated theme module; `theme add`, `theme remove`, and `theme use` regenerate it.

To build a custom theme for production, see the Build section of `npx astryx docs author-a-theme`.

Read one section: npx astryx docs use-a-theme <section>
List its sections: npx astryx docs use-a-theme --index
Up: npx astryx docs guides
Previous: npx astryx docs theme
Next: npx astryx docs use-integrations


### Crear un tema (author-a-theme)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs author-a-theme`.

Author a theme
Create, customize, and build a theme: defineTheme, palette generation, token overrides, component style overrides,
custom variants, responsive adaptations, and production builds.

package: @astryxdesign/cli

creating-a-custom-theme         Custom themes - Use an installed built theme as the base for ordinary customization.
                                Import it into your source and pass it as `extends` to `defineTheme({extends:
                                importedTheme, ...})`. Build the result, then add the local slug. Only eject when you
                                need...
palette                         Generate a palette - Name a few seed colors and generate every shade a theme needs,
                                light and dark; `npx astryx docs authoring/building-blocks/themes/generate-a-palette`
                                explains what a palette holds.
definetheme                     defineTheme - defineTheme creates a theme from explicit token overrides and optional
                                scale configs. Existing themes may use `color` to expand an accent seed into neutral,
                                surface, text, border, and related values; it is not an accent-only edit. Keep...
extending-a-theme               Extending a Theme - `extends` lets you derive a new theme from an existing one,
                                inheriting its tokens, component overrides, icons, and fonts. Only specify what you want
                                to change; everything else carries over from the base theme.
component-style-overrides       Component Style Overrides - The `components` field in defineTheme uses semantic
                                component keys and style keys, not raw CSS selectors. Use `base` for all instances,
                                `variant:value` or `stateName` for specific props/states, and let the theme pipeline
                                choose the...
custom-variants                 Custom Variants - Themes can add new prop values to any component. Any `prop:value` key
                                where the value isn't a built-in gets treated as a new variant. Use `npx astryx theme
                                build` to generate TypeScript augmentations for type safety.
theme-adaptations               Theme Adaptations - Use `adaptations` for opt-in token, theme-local token, and component
                                changes under viewport width, primary-pointer precision, contrast preference, or motion
                                preference. Conditions in one `when` are ANDed. Rules are ordinary ordered...
adaptation-rules                Adaptation order and validation - Precedence follows rule order. Root theme values apply
                                first, then every matching rule in declaration order. A later rule may deliberately
                                restore a root value. `onDark` and `onLight` media-surface overrides apply after
                                adaptations and...
building-themes-for-production  Build a theme - `npx astryx theme build` compiles a defineTheme file into
                                production-ready artifacts. Recommended for SSR apps (Next.js, Remix) where styles must
                                be present on first paint.
icon-registry                   Built themes with an icon registry - `theme build` emits an icon import when it detects
                                a named import used by the theme's `icons:` field. Move the registry to a separate
                                module and use a named import. When the registry is TypeScript or JSX, the build
                                compiles it, and the...
building-a-theme-family         Building a Theme Family - Use family mode when an app switches among one base theme and
                                its selected descendants. The build writes one keyed CSS file containing every member,
                                plus one keyed JavaScript module and one declaration file, beside the root source. When
                                a...
token-utilities                 Token Utilities - Use `tokenVar()` when a non-StyleX styling library wants a CSS
                                variable reference, and `resolveThemeTokens()` when JavaScript needs token values for a
                                specific theme and mode without React context. Themes are registered by name when...
theme-api-reference             Theme API reference - Every function and constant below is exported from
                                `@astryxdesign/core/theme`. Most apps need only `defineTheme`, `Theme` and `npx astryx
                                theme build`; reach for these when you inspect themes at runtime, generate theme CSS in
                                your own...
usetheme-hook                   useTheme Hook - `useTheme()` reads the nearest `Theme` and effective color mode from
                                React context. Prefer `dataVars` for CSS-capable SVG and DOM values. Use this hook for
                                canvas, charts, maps, third-party configuration objects, or an SVG API that...

Read one section: npx astryx docs author-a-theme <section>
Read everything:  npx astryx docs author-a-theme --full
Up: npx astryx docs guides
Next: npx astryx docs browser-support


### Temas disponibles

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx theme list`.

Themes
7 available

slug:        butter
displayName: Butter
description: Warm, creamy yellows with a friendly blue accent. Playful enough for consumer surfaces, soft enough to stay readable.
maintained:  no
package:     @astryxdesign/cli
source:      bundled
owner:       @astryxdesign/theme-butter
installed:   no
added:       no
default:     no

slug:        chocolate
displayName: Chocolate
description: Warm chocolate theme for Astryx - rich brown palette with Fraunces headings, Albert Sans body, and Lucide icons
maintained:  no
package:     @astryxdesign/cli
source:      bundled
owner:       @astryxdesign/theme-chocolate
installed:   no
added:       no
default:     no

slug:        gothic
displayName: Gothic
description: Dark-only deep blue-grays with a blackletter display face. Dramatic and editorial, for surfaces that want to be remembered.
maintained:  no
package:     @astryxdesign/cli
source:      bundled
owner:       @astryxdesign/theme-gothic
installed:   no
added:       no
default:     no

slug:        matcha
displayName: Matcha
description: Earthy greens with a calm, organic feel. Naturalistic and grounded, great for wellness or content-first apps.
maintained:  no
package:     @astryxdesign/cli
source:      bundled
owner:       @astryxdesign/theme-matcha
installed:   no
added:       no
default:     no

slug:        neutral
displayName: Neutral
description: Restrained, true-neutral grays. Minimal and quiet, so the content stays the focus.
maintained:  yes
package:     @astryxdesign/cli
source:      bundled
owner:       @astryxdesign/theme-neutral
installed:   no
added:       no
default:     no

slug:        stone
displayName: Stone
description: Warm stone and slate, earthy and understated, with just enough character to feel handcrafted.
maintained:  no
package:     @astryxdesign/cli
source:      bundled
owner:       @astryxdesign/theme-stone
installed:   no
added:       no
default:     no

slug:        y2k
displayName: Y2K
description: Soft periwinkle, neon green and holographic pastels, with Poppins and a Crimson Text display serif. Bubbly, playful, and unmistakably retro.
maintained:  no
package:     @astryxdesign/cli
source:      bundled
owner:       @astryxdesign/theme-y2k
installed:   no
added:       no
default:     no

Import one: npx astryx theme add <slug> [--package <package>]
Fork source: npx astryx theme eject <slug> [target-path]

More themes in packages you could add: npx astryx discover theme



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
