# 73. Astryx (Meta) — sistema de diseño y skill oficial para agentes


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


Astryx es el sistema de diseño de Meta: una librería de componentes React (90+), temas, tokens y plantillas, con una superficie pensada para agentes: un CLI (`astryx`) que sirve documentación, catálogos y un playbook de construcción, y una skill oficial que `astryx init` instala en el proyecto para que cualquier agente construya UI dentro del sistema.


## Qué incluye


- La skill oficial para agentes que genera `astryx init` (bloque ASTRYX, íntegro en la referencia).
- El árbol completo de temas de documentación del CLI (`astryx docs`), como mapa de todo lo consultable.
- Instalación y puesta en marcha: CLI global o por proyecto, `init`, temas y verificación con `doctor`.
- Mapa de las habilidades hermanas de este repo: 74 (playbook build), 75 (tokens), 76 (layout), 77 (temas), 78 (fundamentos), 79 (componentes y hooks), 80 (templates), 81 (estilos), 82 (principios y trabajo con IA).


## Cuándo usarla


Como punto de entrada a Astryx en cualquier proyecto de Maiko: al empezar una web app nueva con React, al adoptar el sistema en un proyecto existente, o como referencia de diseño profesional para las apps de Ingenia.co_work y sus clientes.


## Requisitos y configuración


Node.js y npm. Instalación: `npm i @astryxdesign/cli` en el proyecto (o `npx astryx`), y `npx astryx init` una vez por proyecto para instalar la skill de agente y el setup. El CLI es la fuente viva: lo que esta skill resume se puede volver a leer actualizado con `npx astryx docs <tema>`.


## Flujo de trabajo


1. Instalar el CLI y correr `npx astryx init` en el proyecto (instala la skill de agente y deja el setup).
2. Añadir el tema una vez: `npx astryx theme add neutral` (o el tema que corresponda) e importar `reset.css` + `astryx.css` en la entrada de la app.
3. Construir cada página desde un template con el playbook de la habilidad 74, nunca desde cero.
4. Consultar tokens (75), layout (76) y componentes (79) desde el CLI antes de escribir código.
5. Antes de entregar, correr `npx astryx doctor --built <dir>` y corregir lo que marque.


## Reglas de calidad


- Nada de `<div>` para layout ni `style={{}}`: componentes de layout y tokens, siempre.
- La documentación del CLI manda sobre la memoria: ante la duda, `npx astryx component <Name>` o `npx astryx docs <tema>`.
- Los cambios de una clase de piezas (paleta, densidad, un tipo de componente) van en el tema, no página por página.


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx (Meta) — sistema de diseño y skill oficial para agentes".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: Astryx es el sistema de diseño de Meta: una librería de componentes React (90+), temas, tokens y plantillas, con una superficie pensada para agentes: un CLI (`astryx`) que sirve documentación, catálogos y un playbook de construcción, y una skill oficial que `astryx init` instala en el proyecto para que cualquier agente construya UI dentro del sistema.

Qué debes tener en cuenta:

- Toda página nace de un template (`astryx build "<idea>"`); se conserva su marco, gap y padding, y se reemplaza el contenido.
- Sin `<div>` ni estilos inline: layout con componentes (VStack, HStack, Grid, Stack, Card) y valores con tokens.
- Antes de usar un componente, lee sus props con `astryx component <Name>`; los nombres de Astryx difieren de otras librerías (el texto va en `label`, los booleanos empiezan con `is`/`has`).
- Cierra cada entrega con `astryx doctor --built <dir>`.

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Instala Astryx en este proyecto y déjalo listo para construir la primera página."
- "Explícame el mapa de documentación de Astryx y qué tema leo para diseñar el layout de un panel de gestión."


## Referencia completa (contenido íntegro de la fuente)


### La skill oficial para agentes (generada por `astryx init --all --to skills`)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx init --all --to skills`.

````markdown
---
name: astryx-project
description: "This project builds its UI with Astryx, a design system and UI library, through the astryx command; use it whenever you build or change a page or any UI here (components, layout, styling, theming, a doctor finding), even when the request never says Astryx."
---

<!-- ASTRYX:START -->
<!-- astryx-managed sha256:b5dd7520017c5151248a48a31fd08ccb4fd9748f8f7ab477358f4dd0d8736c19 -->
Astryx v0.7.34 · 90+ components
CLI: run every command as `npx astryx <cmd>` (shown below as `astryx ...`).

SETUP (once, in app entry e.g. main.tsx) — without these, components render unstyled:
  import "@astryxdesign/core/reset.css";
  import "@astryxdesign/core/astryx.css";
  reset.css makes the page follow the OS light/dark setting. Existing app whose own colors don't follow it (no light-dark() or prefers-color-scheme): add :where(html:not([data-theme])) { color-scheme: light } after the imports, plus .dark { color-scheme: dark } if it puts .dark on <html>. A <Theme> doesn't change the app's own colors.

WORKFLOW — start every page from a template, never from scratch:
1. `astryx build "<idea>"` — names the template to scaffold from and the parts it lacks.
2. `astryx template <name> <path>` — scaffold it; keep its frame, gap and padding; replace the content.
3. `astryx component <Name>` to read props before using one; `astryx template <Block>` prints a block example to read for a part it lacks. Astryx names differ from other libraries: buttons, badges, tokens and tabs take their text in `label` (Text, Heading and Link take children), booleans start with `is` or `has` (`isOpen`, `isDisabled`), and every input takes `value` and `onChange`.
Changing an existing page? Keep it: skip step 2 and add components inside its sections; read a block example when it helps.
Before you deliver a build, run `astryx doctor --built <dir>`; don't deliver it if it fails.
When asked to share a page as one file, run `astryx experimental export <page.tsx>`: the file opens anywhere and its controls work; `--reverse` gets the source back.

RULES:
- No <div> — components handle all layout and spacing.
- Read `astryx docs layout` before changing a template's frame.
- Dense data = rows (Table, List/Item), not Card-wrapped lists. Badge = counts only.
- Style with component props first, then tokens (var(--color-*|--spacing-*|--radius-*)). No raw hex/px. No StyleX/Tailwind compiler here — don't use xstyle/utility classes directly. Some templates use StyleX and need a compiler plugin; see `astryx docs styling-overview`.
- Palettes and custom colors go through the theme, never :root overrides; so does a denser or roomier app, never gap and padding changes page by page. A change to one kind of part (the sidebar, its selected item, the gaps in a form) is a theme change too, not props on one page. Run `astryx theme add <slug>` to import; in code, extend an imported theme to customize it; `theme eject <slug>` only forks source. See `astryx docs theme`.
- SELF-CHECK: re-read the file; replace any raw <div>/<span>, imported .css/@apply, or hardcoded #hex/px with the component or a token.

`astryx help` lists every command. Key ones beyond the workflow:
  search "<query>"   find any component / hook / doc / template
  discover <words>   integrations you could add
  docs <topic>       getting-started, principles, tokens, theme … (`astryx docs` lists all)
  docs cli           commands and API reference
  docs authoring     build an integration package, and every field it holds
  upgrade --from <old version> --apply   run after a dependency bump
To remove this block, run `astryx init --remove-agents`, which removes it from the agent files at the project root and in the folder you run it in; from any other file it leaves, delete everything from ASTRYX:START to ASTRYX:END.
<!-- ASTRYX:END -->
````


### Árbol completo de temas de documentación

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs`.

Docs tree

authoring             Build an npm package that adds components, templates, themes, docs, and codemods to Astryx apps,
                      and look up every field of every file it holds. - @astryxdesign/cli
calendars             Show dates in the Persian, Hebrew, Hijri, Buddhist, Japanese, Chinese, Dangi, and other calendars
                      while values stay Gregorian ISO dates. - @astryxdesign/cli
cli                   Commands, programmatic APIs, and output contracts. Building an integration is under `npx astryx
                      docs authoring`. - @astryxdesign/cli
foundations           Color, elevation, icons, illustrations, motion, shape, and spacing: the visual foundations every
                      component builds on. Each topic keeps its own name; open one by it. - @astryxdesign/cli
global                Install Astryx once on your computer and use it in any folder. Each project still runs its own
                      version of Astryx, so a global install never changes what a project gets. - @astryxdesign/cli
guides                Guides that stand on their own: getting started, principles, theming, and working with AI. Each
                      topic keeps its own name; open one by it. - @astryxdesign/cli
internationalization  Set the active locale, load catalogs, coexist with your own i18n library, show other calendars,
                      handle RTL, and test translations. - @astryxdesign/cli
layout                Build an app layout outside-in: scaffold the regions, structure the content, tune the spacing,
                      then adapt across widths. - @astryxdesign/cli
migration             Migrate an existing Tailwind, shadcn, or Radix app to the design system incrementally - setup,
                      component replacement, and verification. - @astryxdesign/cli
styling               Customize component appearance: xstyle, Tailwind, className, rest props, compound components, data
                      attribute selectors, tokens, and StyleX setup. - @astryxdesign/cli
styling-libraries     Integrate Tailwind, StyleX, Panda, Chakra, MUI, CSS-in-JS, CSS Modules, and non-CSS renderers with
                      system tokens. - @astryxdesign/cli
tokens                Complete reference for color, data visualization, syntax, spacing, size, border, focus, radius,
                      shadow, motion, and typography tokens. - @astryxdesign/cli
typography            Font families, geometric type scale, weight, line-height, and semantic text tokens for consistent,
                      accessible text styling. - @astryxdesign/cli
visualization         Build theme-aware charts across SVG, Canvas, and configuration-driven renderers, like Recharts,
                      D3, and Vega-Lite. - @astryxdesign/cli

Topics

author-a-theme    Create, customize, and build a theme: defineTheme, palette generation, token overrides, component
                  style overrides, custom variants, responsive adaptations, and production builds. - @astryxdesign/cli
browser-support   What browsers Astryx targets, which modern platform features it depends on, and how to support older
                  browsers for your own audience. - @astryxdesign/cli
color             Semantic color tokens for surfaces, text, icons, borders, and status indicators. - @astryxdesign/cli
elevation         Shadow tokens for visual elevation and inset state rings. - @astryxdesign/cli
getting-started   Add the design system to your project and start building. - @astryxdesign/cli
icons             Built-in meanings available in the design system. These adapt to the active theme's icons. -
                  @astryxdesign/cli
illustrations     Illustration guidelines for empty states, onboarding flows, and feature highlights. -
                  @astryxdesign/cli
is-my-code-good   Check whether a product surface fits its app and uses Astryx well, require evidence for every claim,
                  and improve it with a repeatable agent review. - @astryxdesign/cli
motion            Duration and easing tokens for animations and transitions. - @astryxdesign/cli
principles        Core design principles and rules for building with the design system. - @astryxdesign/cli
shape             Border radius tokens for consistent component rounding, from sharp corners to full pills. -
                  @astryxdesign/cli
spacing           Spacing scale tokens for padding, gap, and margin: the rhythmic foundation of design system layouts. -
                  @astryxdesign/cli
styling-overview  How to set up CSS - exact imports for three paths: plain, Tailwind, and StyleX for your own code -
                  plus the stylesheet each Astryx package ships. - @astryxdesign/cli
theme             How to use and create themes: see Use a theme for applying themes, and Author a theme for creating and
                  customizing them. - @astryxdesign/cli
use-a-theme       Apply a theme to your app: install, import with the CLI, wire the generated module, switch dark mode,
                  nest themes, and choose runtime or built for production. - @astryxdesign/cli
use-integrations  Install, discover, and use integration packages that add components, templates, themes, and docs to
                  your app. - @astryxdesign/cli
working-with-ai   How to set up AI coding tools to generate correct component code. - @astryxdesign/cli

Usage: npx astryx docs <topic>                  read a topic
       npx astryx docs <topic> --index          list a topic's sections
       npx astryx docs <topic> <section>        read one section
       npx astryx docs cli/api                  go down the docs tree one level at a time
       npx astryx docs cli --depth all          every doc below cli, one line each
With --json, a topic returns its whole doc; add --index for its section list.



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
