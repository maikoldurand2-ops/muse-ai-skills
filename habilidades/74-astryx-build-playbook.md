# 74. Astryx — playbook para construir páginas (astryx build)


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


El flujo oficial de Astryx para construir una página: partir siempre de un template, andamiarlo en el proyecto, adaptarlo conservando su marco y espaciado, completar las partes que faltan con bloques y componentes leídos desde el CLI, y aplicar el tema una sola vez.


## Qué incluye


- El playbook íntegro que imprime `astryx build` sin argumentos: los 5 pasos y las reglas para mantenerse dentro del sistema.
- Un ejemplo real de salida de `astryx build "<idea>"` (kit: template + componentes sugeridos + comandos).


## Cuándo usarla


Cada vez que se crea una página nueva en un proyecto Astryx, o se rehace una existente: es el procedimiento estándar antes de escribir cualquier JSX.


## Requisitos y configuración


Un proyecto con Astryx instalado (habilidad 73). Comandos: `npx astryx build`, `npx astryx template`, `npx astryx component`, `npx astryx theme`.


## Flujo de trabajo


1. Describir la página: `npx astryx build "<lo que estás construyendo>"` y tomar el template que devuelve.
2. Andamiar el template en el proyecto: `npx astryx template <name> <path>`.
3. Adaptarlo: conservar marco, gap y padding; reemplazar datos, textos y secciones.
4. Para cada parte que falte: leer un bloque de ejemplo (`npx astryx template <BlockName>`) y las props de los componentes (`npx astryx component <Name>`).
5. Instalar el tema una vez (`npx astryx theme add neutral`) y verificar con `npx astryx doctor --built <dir>`.


## Reglas de calidad


- Nunca maquetar una página desde cero: siempre desde un template.
- Sin `<div>`/HTML crudo para layout y sin `style={{}}`: componentes y tokens.
- Envolver la app en `<Theme theme={themes[defaultThemeSlug]}>` e importar `reset.css` + `astryx.css`; el prop `theme` toma el objeto tema, nunca un nombre como "light".


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx — playbook para construir páginas (astryx build)".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: El flujo oficial de Astryx para construir una página: partir siempre de un template, andamiarlo en el proyecto, adaptarlo conservando su marco y espaciado, completar las partes que faltan con bloques y componentes leídos desde el CLI, y aplicar el tema una sola vez.

Flujo que debes seguir:

1. `astryx build "<idea>"` para elegir el template de partida.
2. `astryx template <name> <path>` para andamiarlo.
3. Adaptar conservando marco y espaciado; bloques y `astryx component <Name>` para las partes que falten.
4. Tema una sola vez con `astryx theme add <slug>`.
5. Verificar con `astryx doctor --built <dir>` antes de entregar.

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Construye la página de inicio de un panel de gestión siguiendo el playbook de Astryx y muéstrame el kit que devuelve `astryx build`."
- "Adapta este template de dashboard a una clínica: conserva el marco y cambia el contenido."


## Referencia completa (contenido íntegro de la fuente)


### Playbook oficial (workflow sin query)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx build`.

How to build a page with Astryx

1. Find the page template to start from

command: npx astryx build "<what you're building>"

returns: the [page] template to start from (always one: the closest match, or the app shell when nothing matches), the next two templates, the [component]s for the parts it lacks, and [block] examples to read

2. Scaffold that template into your project

command: npx astryx template <name> <path>
purpose: write the page template to <path>

3. Adapt it: keep its frame and spacing, replace its content

command: npx astryx template <BlockName>
purpose: read a block example for a part the template lacks, then write that part in the template's style

command: npx astryx component <Name>
purpose: read props before you change a component

4. Install @astryxdesign/theme-neutral, then add it as the app's theme (once)

command: npx astryx theme add neutral
purpose: write the astryx-themes module the app root takes its theme from

5. Rules (keep it on-system)

- Start every page from a page template. Never lay out a page from scratch.
- Changing a page you already have? Keep it. Add components inside its sections; read a block example when it helps.
- Keep the template's page frame, gap, and padding values. Replace its data, copy, and sections.
- No <div>/raw HTML for layout - use VStack/HStack/Grid/Stack/Card etc.
- No style={{}} - use component props, and design tokens for values.
- Wrap the app in <Theme theme={themes[defaultThemeSlug]}> (import {Theme} from '@astryxdesign/core/theme', and {themes, defaultThemeSlug} from the astryx-themes module the theme step writes) and import core reset.css + astryx.css. The theme prop takes that theme object, never a name such as "light".

Related

command: npx astryx template --list --type page
purpose: every page template

command: npx astryx docs tokens
purpose: the design tokens

command: npx astryx search <query>
purpose: a neutral lookup of any component, doc, or template


### Ejemplo real de kit para una idea

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx build "panel de gestión con tabla de pacientes y tarjetas de resumen"`.

Build kit for "panel de gestión con tabla de pacientes y tarjetas de resumen"

Start from the TEMPLATE and build its parts with COMPONENTS. A BLOCK EXAMPLE shows how a part is built.
Changing a page you already have? Keep it, and add components; read a block example when it helps.

TEMPLATE
No template matched, so start from the app shell. For a new page, scaffold it and build inside it.

name:        shell-top-nav
package:     @astryxdesign/core
description: Application frame with horizontal navigation only: a centered bar whose items open full-width mega-menu panels, over placeholder content that keeps the entire width.
command:     npx astryx template shell-top-nav --type page src/pages/shell-top-nav.tsx

Install missing dependencies: npm install @heroicons/react@"^2.2.0"

This template uses StyleX. Your project needs a StyleX compiler plugin - see `npx astryx docs styling-overview stylex-own-code` for setup steps.

COMPONENTS
For the parts you build in the template (top 3 of 4; --verbose for all). Read one: npx astryx component <name>

name:        Collapsible
package:     @astryxdesign/core
description: Collapsible hides and reveals content behind a trigger button.

name:        Drawer
package:     @astryxdesign/core
description: A side panel that floats above page content for inspectors and detail views: the "click a table row, see its details" pattern.

name:        useResizable
package:     @astryxdesign/core
description: Hook for adding drag-to-resize behavior to layout regions.

frame:      AppShell, TopNav, SideNav, Layout
foundation: VStack, HStack, Grid, StackItem, Card, Section, Text, Heading, Button, Icon, Badge, Divider



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
