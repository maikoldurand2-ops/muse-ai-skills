# 76. Astryx — layout: construir de afuera hacia adentro


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Diseño de interfaces (layout, espaciado y cuadrículas)

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


La guía oficial de layout de Astryx: construir la interfaz de afuera hacia adentro — primero el armazón y el presupuesto de cada región, después la estructura del contenido, el espaciado con tokens y, al final, la adaptación a cada ancho de pantalla.


## Qué incluye


- La guía `astryx docs layout` íntegra: scaffold (AppShell, Layout, LayoutPanel, anchos de contenido 640/960), estructura (Section, Table/List frente a Card), espaciado (el contenedor posee el padding) y breakpoints (MobileNav, Dialog/BottomSheet, Grid con minWidth).
- Ejemplo de armazón de tres regiones en TSX incluido en la propia guía.


## Cuándo usarla


Antes de tocar el marco de cualquier página o template Astryx, y al diseñar pantallas nuevas: paneles, herramientas multipanel, formularios y documentos.


## Requisitos y configuración


Proyecto Astryx (habilidad 73). Lectura viva: `npx astryx docs layout` y sus guías por paso (`npx astryx docs layout --index`).


## Flujo de trabajo


1. Elegir el armazón (AppShell con SideNav/TopNav, Layout con paneles, o columna simple) y dar a cada región fija un presupuesto de ancho.
2. Estructurar: un elemento principal y una acción primaria por región; registros como filas (Table/List), Card solo para widgets autocontenidos.
3. Espaciar con tokens: el contenedor posee el padding y los hijos anulan sus márgenes; gaps cerrados unen, gaps amplios separan.
4. Escribir qué hace cada región en cada breakpoint antes de dar el layout por cerrado.


## Reglas de calidad


- El layout se decide de afuera hacia adentro; nunca contenido primero y marco después.
- Un número fijo de columnas nunca reflowa: para reflow, Grid con `columns={{minWidth, max}}`.


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx — layout: construir de afuera hacia adentro".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: La guía oficial de layout de Astryx: construir la interfaz de afuera hacia adentro — primero el armazón y el presupuesto de cada región, después la estructura del contenido, el espaciado con tokens y, al final, la adaptación a cada ancho de pantalla.

Qué debes tener en cuenta:

- Lee esta guía antes de cambiar el marco de un template.
- Datos densos = filas (Table, List), no listas de Cards.
- Anchos de contenido: 640 para texto y formularios, 960 para contenido mixto.

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Diseña el layout de una herramienta de tres regiones (navegación, tabla y detalle) siguiendo la guía de Astryx."
- "Revisa este layout: dime qué regiones están mal presupuestadas según Astryx."


## Referencia completa (contenido íntegro de la fuente)


### Guía completa de layout

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx docs layout`.

Layout
Build an app layout outside-in: scaffold the regions, structure the content, tune the spacing, then adapt across widths.

package: @astryxdesign/cli

Build a layout outside-in. Settle the shell and its region budgets before any content exists, then work inward.
Content-first layouts drift into a padded column of cards, because every section ends up inventing its own container.

1. Scaffold: pick the frame and give every fixed region a width budget. `AppShell` for apps with navigation (`SideNav` by default; `TopNav` for a shallow nav over a control-heavy page), `Layout` with a `LayoutPanel` in its start or end slot for multi-pane tools, and a plain content column for documents and forms. Data views take the full width of their region; text, forms and lists sit in a column capped by `Layout` contentWidth (640 for text and forms, 960 for mixed content). A short form keeps its own 640 column even inside a wide template frame or a multi-column grid
2. Structure: one lead and one primary action per region. `Section` is the default unit, with no border; records render as rows (`Table` for columns, `List` for single lines), never one `Card` each; `Card` is for a self-contained widget or a hard boundary. Body copy is plain `Text` with no props: rank with weight and the secondary color, not smaller text
3. Spacing: the container owns padding, and children zero their margins. Hold one content line per region and use tokens inside regions (raw px only for structural widths). Tight gaps (gap={1} to {2}) bind; generous gaps (gap={4} to {6}) separate. Pin a header or footer with `LayoutHeader` and `LayoutFooter` in `Layout`'s slots
4. Breakpoints: write down what each region does as width changes. Navigation becomes `MobileNav` at `AppShell`'s mobileNav breakpoint, a side panel becomes a `Dialog` or `BottomSheet` (`useMediaQuery`), and columns that must reflow use `Grid` columns={{minWidth, max}}: a number of columns never reflows

A three-region tool frame:
```tsx
<AppShell sideNav={<SideNav>{/* nav items */}</SideNav>}>
  <Layout
    content={<LayoutContent>{/* table fills its region */}</LayoutContent>}
    end={<LayoutPanel width={380} hasDivider isScrollable>{/* detail */}</LayoutPanel>}
  />
</AppShell>
```

Each guide below has the rules, examples and checks for one step. This guide decides layout, not component APIs. Run
`npx astryx build "<idea>"` to start from the closest template for your app type, and `npx astryx component <Name>` for
a component's props.

Guides

scaffold             Pick the shell, budget each region, and choose navigation, before any content exists.
structure            Rank the content in each region, then pick the weakest container that groups it.
headers-and-footers  Pin a header or footer while the body scrolls, so the title and commit actions stay reachable.
side-panels          Add a master-detail side panel that opens on row select instead of navigating away.
layout-spacing       Hold one content line per region, then tune gaps and density.
responsive           Decide what each region does as width changes: divide, reveal, resize, or swap.

Open one: npx astryx docs layout/<name>
Up: npx astryx docs



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
