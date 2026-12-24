# 80. Astryx — catálogo de templates (páginas y bloques)


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


El catálogo completo de templates de Astryx: los templates de página (punto de partida obligatorio de cada pantalla) y los templates de bloque (ejemplos de partes reutilizables), con su id, nombre y descripción, tal como los lista el CLI.


## Qué incluye


- Tabla completa de templates de página (58): id, name y description (`astryx template --list --type page`).
- Tabla completa de templates de bloque (749): id, name y description (`astryx template --list --type block`).
- Los comandos para andamiar un template de página y para leer un bloque de ejemplo.


## Cuándo usarla


Al iniciar cualquier página (elegir el template más cercano con `astryx build "<idea>"` o desde este catálogo) y al construir una parte que el template no trae (buscar el bloque de ejemplo adecuado).


## Requisitos y configuración


Proyecto Astryx (habilidad 73). Comandos: `npx astryx template --list --type page|block`, `npx astryx template <name> <path>`, `npx astryx template <BlockName>`.


## Flujo de trabajo


1. Elegir el template de página más cercano a la idea (con `astryx build` o desde la tabla).
2. Andamiarlo: `npx astryx template <name> <path>` y conservar su marco y espaciado.
3. Para cada parte faltante, leer el bloque de ejemplo correspondiente y escribirla en el estilo del template.
4. Reemplazar datos y textos del ejemplo por los del proyecto.


## Reglas de calidad


- Toda página nace de un template de esta lista (o del shell de la app si ninguno encaja).
- Los bloques son ejemplos para leer, no piezas para pegar sin adaptar.


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx — catálogo de templates (páginas y bloques)".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: El catálogo completo de templates de Astryx: los templates de página (punto de partida obligatorio de cada pantalla) y los templates de bloque (ejemplos de partes reutilizables), con su id, nombre y descripción, tal como los lista el CLI.

Qué debes tener en cuenta:

- El catálogo es la foto de la v0.7.34; el listado vivo sale de `astryx template --list`.
- `astryx build "<idea>"` ya devuelve el template recomendado y los dos siguientes: úsalo primero.

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Qué template de página de Astryx conviene para un checkout con resumen fijo, y qué bloques lo completan."
- "Andamia el template dashboard en src/pages/panel.tsx y dime qué partes trae."


## Referencia completa (contenido íntegro de la fuente)


### Templates de página (58)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx template --list --type page`.

| id | name | description |
|---|---|---|
| ai-chat | AI Chat Conversation | Transcript of alternating turns carrying mixed rich content inline (markdown, code blocks, collapsible tool-call output) beside a resizable artifact panel that holds generated output while the stream keeps scrolling. |
| ai-chat-landing | AI Chat Landing | Zero-state entry surface centered on a single composer with suggestion chips instead of history, sized for the moment before any content exists. |
| dashboard | Analytics Dashboard | Three-band analytics: an active-users chart and a row of headline tiles with sparklines, then demographic bars, then top-pages and top-events tables. |
| login | Basic Login | Minimal centered credential form on a plain ground: two fields and a submit, nothing competing for attention. |
| blank | Blank | Bare scaffold: one heading slot, one empty content region, no navigation and no chrome. |
| canvas-editor | Canvas Editor | Layered artboard workspace: document tabs over a layer rail, a fixed-size frame you zoom on a muted backdrop, and an inspector of position, type, and filter fields that retargets to the selected layer. |
| library | Card Grid | Searchable, browsable card grid with category toggle buttons and a no-results message: uniform tiles organized by topic, narrowing in place, with no detail surface behind them. |
| centered-hero | Centered Hero | Symmetrical centered stack (headline, short blurb, paired call-to-action buttons) resting on one wide, rounded 16:9 picture (at most 1200px), with nothing on either flank competing. |
| payment-form | Checkout Form | Long sectioned form running beside a summary that stays visible while the fields scroll and recalculates as they change, ending on a terminal confirm of the total. |
| checkout-wizard | Checkout Wizard | Multi-step checkout, cart, order, and payment wizard with a running summary that recalculates as answers change. |
| classic-gallery | Classic Gallery | Uniform grid of equal-ratio media tiles under a centered intro, with filter tabs that narrow the set in place. |
| table-collapsible | Collapsible Table | Several tables on one page, each in a collapsible card with its own columns - for groups that do not share a schema, where one table would stand full of empty cells. |
| table-comparison | Comparison Table | Transposed matrix that puts candidates in the columns and criteria in grouped rows, with a pinned label column that survives horizontal scroll, columns you can swap or add, and best-in-row marks you can toggle. |
| contact-form | Contact Form | Flat single-column form mixing control types (text, pill toggles, dropdowns, long free-text) landing on one full-width submit. |
| course-detail | Course Detail | Long-form sales page for a single offering, in two columns - read the pitch, then enroll from a sticky rail. |
| dashboard-comparison | Data Dashboard | Comparison-heavy analytics behind a persistent filter bar: tiles that each carry an inline sparkline and several period-over-period deltas, then segmented breakdowns underneath. |
| form-wizard-dialog | Dialog Wizard | Step through a short flow in a dialog, overlay, or popup launched from the page underneath, which stays where it was. |
| documentation | Documentation Catalog | Reference landing that is pure wayfinding: a banner above a grid of category cards linking into sections, with no article content on the surface itself. |
| documentation-design | Documentation Design | Reference article alternating prose with live rendered examples: an interactive preview, a property table, paired do and don't comparisons, and copyable code blocks. |
| documentation-technical | Documentation Technical | Reference article ordered as sequential numbered steps with code at each stage, plus callout cards for prerequisites and onward links. |
| dashboard-scorecard | Executive Summary Dashboard | Report-shaped analytics with a prose rail beside the charts: a scorecard of headline numbers with period deltas and status coloring, goal-attainment bars, a trend grid, and a written commentary column that folds beneath the content when narrow. |
| file-explorer | File Explorer | Hierarchical browser that drills through nested levels as adjacent columns rather than replacing the list each time, with back navigation and a metadata pane for the selected file. |
| table-filter | Filterable Table | Flat row collection built around progressive filtering: a token bar that escalates into full query syntax, saved views that persist a filter set, column and grouping options, and a resizable detail pane. |
| form-wizard | Form Wizard | Linear multi-step form that moves through one panel at a time, with a horizontal progress track pinned above rather than running down a rail, so every step keeps the full content width for its fields. |
| dashboard-cohort-funnel | Funnel & Cohort Dashboard | Analytics for sequence and retention questions, pairing two shapes a plain dashboard cannot hold: a staged funnel where each step reads as drop-off against the one before, and a two-axis cohort matrix rendered as a heatmap. |
| gallery-hero | Gallery Hero | Centered stack (headline, short blurb, call-to-action buttons) resolving into a multi-image photo grid rather than one wide picture, so the imagery reads as a set. |
| table-grouped | Grouped Table | Row collection bundled into collapsible sections with per-group counts, so a long list reads as a handful of blocks that expand and collapse. |
| ide | IDE | Dense multi-pane workspace of resizable, collapsible regions: a hierarchy tree on one flank, a single read-only code pane in the middle, a docked drawer along the bottom, an inspector opposite. |
| table-inbox | Inbox Table | Two-pane message queue: the table indexes a reading pane rather than being the destination, with a divider you drag to resize. |
| incident-console | Incident Console | Dense row queue with an inspector: severity-coded rows grouped by status, a search filter bar, a segmented status control, and a resizable detail pane for the selected row that opens as a bottom sheet on a phone. |
| form-wizard-inline | Inline Wizard | Accordion wizard stacking every step in one column: the active step expands in place while finished ones collapse to a single line carrying their result and a way back in. |
| kanban-board | Kanban Board | Horizontal lanes of draggable cards where the column itself is the status, so drag and drop between lanes is the state change. |
| login-card | Login Card | Credential form inside an elevated centered card, third-party provider buttons separated from the fields by a divider, secondary sign-up and legal links beneath. |
| login-split | Login Split | Credential form filling one half of a two-pane split, full-bleed media holding the other. |
| login-sso | Login SSO | Progressive credential flow that branches on input: the email domain resolves an identity provider and redirects, with a password path as fallback. |
| messaging-shell | Messaging Shell (not ready) | Team messaging app frame: side navigation of channels and direct messages with presence and unread counts, a message stream with a composer, and a thread panel that opens from a message's replies. |
| mixed-gallery | Mixed Gallery | Featured grid: one wide 3:1 hero beside a 3:2 tile, over a row of three 3:2 tiles, with no captions. |
| detail-page | Order Detail | Single-record detail in two columns: a summary header with status and actions, a repeating line-item list, a totals block that sums it, a chronological activity timeline below them, and a rail of notes, customer and fraud details. |
| editor | Page Editor | Two-pane authoring workspace: a side panel with Blocks and Properties tabs beside a live canvas. |
| dashboard-composition | Portfolio Dashboard | Analytics for a value-over-time question: balance and change tiles above a portfolio-value area chart beside a top-assets list, then market-today cards and a trending-stocks table. |
| product-detail | Product Detail | Single-item detail pairing a media gallery with a selection column: variant swatches, a quantity stepper, primary and secondary commit actions, and collapsible specification sections below. |
| product-gallery | Product Gallery | Uniform card grid where every tile carries media, title, supporting line, and a price. |
| dashboard-progress | Project Status Dashboard | Status analytics mixing progress and time-axis shapes: a completion donut, a horizontal timeline of dated bars against a today marker, a per-owner table with progress and status, an at-risk list, and a burndown. |
| table-page | Searchable Table | Flat table of uniform rows under a block of record-level facts, narrowed three ways at once - a full-text search box, a scope toggle, and per-column popovers - with sortable and filterable columns, per-row hover detail, and totals derived from the visible rows that flag themselves as partial while a filter is on. |
| dashboard-alert-rail | Service Monitoring Dashboard | Always-on analytics with a triage rail: status-colored tiles with sparklines, multi-series time charts over a switchable window, and an independently scrolling alert column that folds into the content when narrow. |
| settings-dialog | Settings Dialog | Preferences inside a modal container with searchable section navigation, so configuration happens without leaving whatever is underneath. |
| settings | Settings Form | Preferences in three scrolling sections that each save on their own, beside a rail of settings pages, with a settings search in the header. |
| settings-sidebar | Settings Panels | Preferences split into nav-switched panels: a persistent section list swaps the pane beside it, and rows edit in place rather than opening a separate form. |
| shell-nav | Shell Nav | Application frame combining both navigation axes: a top menu bar with command-palette search over a resizable hierarchy rail, wrapping placeholder content. |
| side-gallery | Side Gallery | Asymmetric split section: a copy column of headline, supporting text, and links held against a clustered image collage opposite. |
| shell-side-nav | Side Nav | Application frame with a single collapsible, resizable left rail carrying grouped history and search, wrapping the main content. |
| table | Simple Table | Flat row collection where columns sort, rows select into a bulk-action toolbar, and each row carries an overflow menu. |
| theme-showcase | Theme Showcase | Multi-surface comparison shell: sample product screens (a storefront with an account dialog, checkout, chat, activity and inventory) rendered in the active theme on one responsive canvas. |
| shell-top-nav | Top Nav | Application frame with horizontal navigation only: a centered bar whose items open full-width mega-menu panels, over placeholder content that keeps the entire width. |
| table-tree | Tree Table | Hierarchical table where every parent row rolls up from its children - a code repository whose folders show the newest commit beneath them, beside a detail sidebar and a rendered README. |
| form-two-column | Two-column Form | Form split into two columns: a heading, blurb and illustration on one flank beside the form card on the other, stacked on narrow screens. |
| form-wizard-vertical | Vertical Wizard | Multi-step wizard with the steps in a fixed left rail that stays visible while the form scrolls, plus a side panel whose guidance follows the focused field. |
| work-item-detail | Work Item Detail | Single work-item detail in two columns: a title with a status selector, a description, a subtask checklist with progress, an attachments block, and a comment and activity feed in the main column, plus a property rail with assignee, dates, labels, and linked items. |


### Templates de bloque (749)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx template --list --type block`.

| id | name | description |
|---|---|---|
| AlertDialogDeleteConfirmation | AlertDialog - Delete | A delete button that asks the user to confirm before deleting. |
| AlertDialogAsyncAction | AlertDialog - Loading | A confirmation dialog that shows a spinner while the action runs. |
| AppShellShowcase | AppShell | A basic app shell with content padding. |
| AppShellContentOnly | AppShell - Content Only | Minimal shell with no navigation, useful for full-bleed pages, auth screens, or embedded views. |
| AppShellSideNavOnly | AppShell - Side Nav Only | App shell with SideNav header providing app identity, no TopNav needed. |
| AppShellTopNavOnly | AppShell - Top Nav Only | Simple layout with TopNav and no side navigation, suitable for landing pages. |
| AppShellTopNavWithSideNav | AppShell - Top Nav with Side Nav | The most common layout with TopNav for app identity and SideNav for page-level navigation. |
| AppShellWithBanner | AppShell - With Banner | Full layout with TopNav, SideNav, and a dismissable info banner above the top nav. |
| AspectRatioShowcase | AspectRatio | Three aspect ratio containers at equal height (1:1, 4:3, and 16:9), each showing an image with its ratio labeled below. |
| AspectRatioWidescreen | AspectRatio - 16:9 Widescreen Image | 16:9 widescreen aspect ratio wrapping an image. |
| AspectRatioCircleImage | AspectRatio - Circle Image | Circular container via shape="ellipse" with ratio={1}, ideal for avatars and profile images. |
| AspectRatioImageGallery | AspectRatio - Image Gallery | Grid of images with consistent 4:3 aspect ratios. |
| AspectRatioWithSkeleton | AspectRatio - Loading Skeleton | Aspect ratio container with a skeleton loading placeholder. |
| AspectRatioSquareImage | AspectRatio - Square Image | 1:1 square aspect ratio, ideal for avatars and Instagram-style images. |
| AvatarShowcase | Avatar | Four extra-large avatars with profile photos, two of them with a status dot (online and busy). |
| AvatarFallbackChain | Avatar - Fallback Chain | Demonstrates the avatar fallback chain: primary image, fallback image, initials, then default icon. |
| AvatarGroup | Avatar - Group | Overlap multiple avatars in a row to represent a group of people. |
| AvatarInitialsFallback | Avatar - Initials | Show initials instead of a photo. |
| AvatarInteractive | Avatar - Interactive | Make an avatar interactive by passing `href` to render it as a link or `onClick` to render it as a button. |
| AvatarWithImage | Avatar - Photo | Show a profile photo at different sizes. |
| AvatarWithStatus | Avatar - Status Dot | Add a status dot to an avatar to show whether someone is online, away, or busy. |
| AvatarTooltip | Avatar - Tooltip | By default an avatar shows its name in a tooltip on hover and keyboard focus. |
| AvatarUserCard | Avatar - User Card | Place an avatar next to a name and role to create a user card row. |
| CommentPinShowcase | Avatar-first annotations | Avatar-first annotation markers over an image: reviewers see who commented where and open a discussion from its pin. |
| AvatarGroupShowcase | AvatarGroup | Overlapping avatar rows with a sliced visible set and a server-side overflow count. |
| AvatarGroupInteractive | AvatarGroup - Interactive | A facepile whose avatars link to profiles, with an overflow indicator that opens the full member list. |
| AvatarGroupOverflowShowcase | AvatarGroupOverflow | Overflow indicators for hidden avatars, including the default +N label and custom count text. |
| AvatarGroupOverflowCustomText | AvatarGroupOverflow - Custom Text | Provide short custom children such as 12+ when the overflow count needs compact product-specific formatting. |
| AvatarGroupOverflowDefault | AvatarGroupOverflow - Default Count | Use AvatarGroupOverflow without children to render the standard +N overflow count. |
| AvatarStatusDotShowcase | AvatarStatusDot | AvatarStatusDot renders a presence indicator on an Avatar, with variants for positive, neutral, and negative states. |
| AvatarStatusDotVariants | AvatarStatusDot - Variants | Presence dots on Avatars using the success, neutral, and error variants. |
| BadgeCategoryTags | Badge - Colors | Tag items with color-coded categories like teams, priorities, or topics. |
| BadgeCountBadges | Badge - Counts | Show a number inside a badge for notification counts, unread messages, or task totals. |
| BadgeStatusLabels | Badge - Status | Show the state of an item like Active, Pending, or Failed. |
| BadgeShowcase | Badge - Variants | All semantic and color badge variants in a single view. |
| BannerWithActionButton | Banner - Action | Add a button to a banner so the user can act on the message. |
| BannerCollapsibleContent | Banner - Collapsible | Combine an action button, dismiss control, and a collapsible detail area in one banner. |
| BannerDismissable | Banner - Dismiss | Let the user close a banner after reading it. |
| BannerFloating | Banner - Floating | A floating banner raised with `elevation="med"`. |
| BannerSectionVariant | Banner - Full Width | A full-width banner with no border radius for page-level notifications. |
| BannerShowcase | Banner - Statuses | All four status banners stacked: info, success, warning, and error. |
| BannerStatuses | Banner - Statuses | All 4 banner statuses: info, success, warning, and error. |
| BaseTypeaheadShowcase | BaseTypeahead | A custom result renderer that adds supporting metadata while BaseTypeahead retains option semantics and keyboard behavior. |
| BaseTypeaheadCustomSearch | BaseTypeahead - Custom Search Bar | BaseTypeahead embedded inside a custom-styled wrapper. |
| BaseTypeaheadMenu | BaseTypeahead - Menu | A filter field built on BaseTypeahead's `menu`. |
| DrawerShowcase | Basic | Open a modal drawer from a single trigger. |
| BlockquoteShowcase | Blockquote - Showcase | Blockquote with and without citation. |
| BlockquoteTestimonials | Blockquote - Testimonials | Multiple quotes arranged in a card grid for a testimonials section. |
| BlockquoteWithCite | Blockquote - With Attribution | A plain quote and a quote with a cite attribution. |
| BottomSheetShowcase | Bottom Sheet | A mobile filter surface that rises from the bottom edge. |
| BottomSheetHeights | Bottom Sheet - Height variants | Compares hug, capped, and tall starting heights for different amounts of content. |
| BottomSheetMobileKeyboard | Bottom Sheet - Mobile keyboard | Uses a tall, scrollable form that keeps focused controls visible above the mobile keyboard. |
| BottomSheetSwitcherShowcase | Bottom Sheet - Multi-step flow | A three-step flow of standalone sheets of different heights, driven by one state value: moving on replaces the open step in place. |
| BottomSheetNoScrim | Bottom Sheet - No scrim | Keeps the page visible and interactive behind a non-modal bottom sheet. |
| BottomSheetSwitcherReviewFlow | Bottom Sheet - Review flow | A two-step form flow of two standalone sheets driven by one state value: Continue replaces the review step with the confirmation in place, and Back returns. |
| BottomSheetSnapPoints | Bottom Sheet - Snap points | Drag-to-resize stops: a half-height working surface, and a peek that slides away and thins the scrim. |
| BreadcrumbItemShowcase | BreadcrumbItem | BreadcrumbItem represents a single step in a breadcrumb trail, supporting links, icons, current-page markers, and custom link components. |
| BreadcrumbItemBasic | BreadcrumbItem - Basic | Breadcrumb links inside a Breadcrumbs trail. |
| BreadcrumbsShowcase | Breadcrumbs | A breadcrumb trail showing page hierarchy with linked ancestors and a current page. |
| BreadcrumbsDeepHierarchy | Breadcrumbs - Deep Path | A 5-level breadcrumb trail for deeply nested content. |
| BreadcrumbsWithIcons | Breadcrumbs - Icons | Add icons before breadcrumb labels for quick recognition. |
| BreadcrumbsMenuItem | Breadcrumbs - Menu item | Give a mid-trail crumb a `menu` prop to turn it into a menu trigger for switching between sibling destinations. |
| BreadcrumbsCustomSeparator | Breadcrumbs - Separators | Swap the default "/" for a different character like chevrons, arrows, or dots. |
| BreadcrumbsSupportingVariant | Breadcrumbs - Variants | Compare the default and supporting variants side by side. |
| ListInputBudgetAllocation | Budget allocation | Mixed control types in one record: a team Selector in a proportional column beside a percentage NumberInput in a fixed 132px column. |
| ButtonWithEndSlot | Button - End Slot | Buttons with a trailing badge showing a count or status. |
| ButtonFloating | Button - Floating | A floating action button raised with `elevation="med"`. |
| ButtonWithIcon | Button - Icon | Buttons with a leading icon that reinforces the label. |
| ButtonSizeVariants | Button - Sizes | Small, medium, and large buttons side by side. |
| ButtonShowcase | Button - Variants | All four button variants side by side: primary, secondary, ghost, and destructive. |
| ButtonVariants | Button - Variants | All 4 button variants in default, disabled, and loading states. |
| ButtonGroupShowcase | ButtonGroup |  |
| ButtonGroupBasic | ButtonGroup - Basic | Three related actions joined into a single connected control. |
| ButtonGroupFloating | ButtonGroup - Floating | A grouped action bar raised with `elevation="med"`. |
| CalendarShowcase | Calendar | An interactive single-date calendar with a selected date. |
| CalendarConstraints | Calendar - Constraints | Limit which dates can be selected using min/max bounds and custom rules like weekdays only. |
| CalendarRangeWithValue | Calendar - Range | Pick a start and end date with the range highlighted between them. |
| CalendarSingle | Calendar - Single | Pick one date from a month grid. |
| CalendarTwoMonths | Calendar - Two Months | Two months side by side for selecting ranges that span a month boundary. |
| CardShowcase | Card | A card with a heading and body text showing the default container style. |
| CardCallout | Card - Callout | Muted-variant cards for tips, notes, or supplementary information. |
| CardElevations | Card - Elevations | The four elevation levels side by side. |
| CardWithInnerLayout | Card - Layout | A card with a structured header, content area, and footer with action buttons. |
| CardWithSimpleContent | Card - Simple | A card with a heading and body text. |
| CardVariants | Card - Variants | Default, muted, and color variants side by side. |
| CarouselShowcase | Carousel | A horizontal carousel of cards with scroll-snap and navigation buttons. |
| CarouselCards | Carousel - Cards | A horizontally scrollable row of cards with snap scrolling enabled. |
| CarouselSnap | Carousel - Snap | Scroll-snap carousel with navigation buttons and team member cards. |
| CenterShowcase | Center | Content centered horizontally and vertically inside a fixed-height container. |
| CenterHorizontal | Center - Horizontal Center | A formatting control group centered with axis="horizontal" in the default horizontal writing mode. |
| CenterInsideACard | Center - Vertical & Horizontal Center | An empty state with an icon, heading, and description centered both vertically and horizontally inside a card. |
| InternationalizationProvider02Overrides | Change one Astryx string across your app | Reword an Astryx string for every component under the provider, without a full locale catalog. |
| ChatComposerShowcase | ChatComposer |  |
| ChatComposerAttachments | ChatComposer - Attachments | Chat composer with removable file tokens in a collapsible drawer. |
| ChatComposerFlat | ChatComposer - Flat | The composer is raised by default (`elevation="low"`). |
| ChatComposerFooterActions | ChatComposer - Footer Actions | Chat composer with dropdown menus for a model selector and settings in the footer, and a mic button in the send actions slot. |
| ChatComposerFullFeatured | ChatComposer - Full Featured | Chat composer with all slots populated: collapsible attachment drawer, header actions, context progress bar, footer dropdown menus, and mic button. |
| ChatComposerSimple | ChatComposer - Simple | Minimal chat composer with a placeholder and submit handler. |
| ChatComposerStreaming | ChatComposer - Streaming | Chat composer with streaming state and a stop button. |
| ChatComposerValidation | ChatComposer - Validation | Chat composer with error and warning status messages. |
| ChatComposerDrawerShowcase | ChatComposerDrawer | Composer drawer with file tokens, a collapsible toggle, and header actions. |
| ChatComposerDrawerAttachments | ChatComposerDrawer - Attachments | Drawer with two rows: a scrollable carousel of image thumbnails and a row of removable file tokens. |
| ChatComposerDrawerCollapsible | ChatComposerDrawer - Collapsible | Drawer with many items and a collapse toggle. |
| ChatComposerDrawerFeedback | ChatComposerDrawer - Feedback | Chat composer drawer with a feedback prompt and selectable lettered options. |
| ChatComposerDrawerWithProgress | ChatComposerDrawer - With Progress | Drawer paired with a context progress bar in the header. |
| ChatComposerInputShowcase | ChatComposerInput |  |
| ChatComposerInputControlledInput | ChatComposerInput - Controlled | Controlled chat input with live value display. |
| ChatComposerInputDisabled | ChatComposerInput - Disabled | Composer in a disabled state. |
| ChatComposerInputMentionTrigger | ChatComposerInput - Mentions | Chat input with an @ trigger that opens a typeahead menu for mentioning users. |
| ChatComposerInputMultipleTriggers | ChatComposerInput - Multiple Triggers | Chat input with both @ mentions and / commands. |
| ChatComposerInputSlashCommands | ChatComposerInput - Slash Commands | Chat input with a / trigger for command selection. |
| ChatDictationButtonShowcase | ChatDictationButton | Interactive dictation button connected to the SpeechRecognition API via useChatDictation. |
| ChatDictationButtonBasic | ChatDictationButton - Basic | A dictation button wired to useChatDictation and placed in the sendActions slot of a ChatComposer. |
| ChatDictationDictationInComposer | ChatDictationButton - In Composer | Dictation button placed in the sendActions slot of a chat composer. |
| ChatDictationSizes | ChatDictationButton - Sizes | Small and medium dictation buttons side by side. |
| ChatDictationDictationStates | ChatDictationButton - States | Dictation button in idle, listening, and speaking states side by side. |
| ChatLayoutShowcase | ChatLayout |  |
| ChatLayoutPanelChat | ChatLayout - Panel View | Narrow sidebar chat in a constrained container, set to compact density with the density prop. |
| ChatLayoutScrollButtonStates | ChatLayoutScrollButton | Scroll button in hidden, visible, and expanded (with label) states. |
| ChatLayoutScrollButtonLabels | ChatLayoutScrollButton - Labels | Scroll button with different labels for context-specific notifications like new messages, unread replies, or a generic scroll prompt. |
| ChatMessageShowcase | ChatMessage | A user multi-bubble group with delivery status and an assistant ghost response with avatar, name, timestamp, and model info. |
| ChatMessageAvatarName | ChatMessage - Avatar & Name | Messages with avatars and sender names. |
| ChatMessageGhost | ChatMessage - Ghost | Ghost variant for messages without visible bubble boundaries. |
| ChatMessageMultiBubble | ChatMessage - Multi-Bubble | Grouped bubbles using the group prop for corner radius reduction. |
| ChatMessageBubbleShowcase | ChatMessageBubble | Grouped user bubbles with filled styling and a ghost-variant agent response, with timestamps and delivery status. |
| ChatMessageBubbleCustomContent | ChatMessageBubble - Custom Content | Custom in-message content aligned to the bubble text column. |
| ChatMessageBubbleDensity | ChatMessageBubble - Density | Compact, balanced, and spacious density modes side by side. |
| ChatMessageBubbleGrouping | ChatMessageBubble - Grouping | Multi-bubble messages using first, middle, and last group positions. |
| ChatMessageBubbleMetadata | ChatMessageBubble - Metadata | Bubbles with name and metadata slots aligned to bubble padding. |
| ChatMessageBubbleVariants | ChatMessageBubble - Variants | A filled bubble on a user message and a ghost bubble on an assistant message. |
| ChatMessageListShowcase | ChatMessageList | Basic AI chat conversation with user and assistant messages. |
| ChatMessageListDensity | ChatMessageList - Density | Side-by-side comparison of compact, balanced, and spacious densities. |
| ChatMessageListFullFeatured | ChatMessageList - Full Featured | Conversation showcasing system messages, multi-bubble grouping, markdown, code blocks, and metadata. |
| ChatMessageMetadataShowcase | ChatMessageMetadata | Three-message conversation showcasing error status with retry, delivery status, and full footer actions with model label. |
| ChatMessageMetadataFooter | ChatMessageMetadata - Footer Actions | Assistant message with footer actions: copy, retry, thumbs up/down, and model label. |
| ChatMessageMetadataStatus | ChatMessageMetadata - Status | All 5 delivery statuses (sending, sent, delivered, read, and error), each with a timestamp. |
| ChatMessageMetadataTimestamp | ChatMessageMetadata - Timestamps | Timestamp-only metadata on user and assistant messages. |
| ChatSendButtonShowcase | ChatSendButton | Ready, custom icon, and streaming states of the send button. |
| ChatSendButtonCustomIcon | ChatSendButton - Custom Icon | Send buttons with custom icons via sendIcon and stopIcon props. |
| ChatSendButtonInComposer | ChatSendButton - In Composer | Send button inside ChatComposer, where it reads state from context automatically. |
| ChatSendButtonStates | ChatSendButton - States | Disabled, ready, and streaming states at the default size. |
| ChatSystemMessageShowcase | ChatSystemMessage | System messages for date dividers, status updates, and informational notices. |
| ChatSystemMessageWithIcon | ChatSystemMessage - Icon | System messages with a leading icon that reinforces the message type. |
| ChatSystemMessageStatusUpdates | ChatSystemMessage - Status Updates | Realistic status messages in a conversation flow showing membership changes, timestamps, and resolution notices. |
| ChatSystemMessageVariants | ChatSystemMessage - Variants | Default and divider variants side by side. |
| ChatTokenizedTextShowcase | ChatTokenizedText |  |
| ChatTokenizedTextBasic | ChatTokenizedText - Basic | A message with @mention tokens. |
| ChatTokenizedTextColors | ChatTokenizedText - Colors | Tokens with different color variants to distinguish mentions, bugs, and features. |
| ChatToolCallsShowcase | ChatToolCalls |  |
| ChatToolCallsInteractiveToolCalls | ChatToolCalls - Expandable | Tool calls with expandable result details showing diffs and command output in code blocks. |
| ChatToolCallsToolCallsWithNodes | ChatToolCalls - Simple | A single inline tool call above a collapsible multi-call group with diff stats. |
| ChatToolCallsStatuses | ChatToolCalls - Statuses | All four status states (pending, running, complete, and error) shown together in a single group. |
| SelectableCardCheckboxIndicator | Checkbox indicator through renderIndicator | A multiple-choice card group that draws Core's CheckboxIndicator through renderIndicator. |
| CheckboxInputShowcase | CheckboxInput | A checked and an unchecked interactive checkbox. |
| CheckboxInputIndeterminateState | CheckboxInput - Indeterminate | A "select all" checkbox that controls a group of options. |
| CheckboxInputBasic | CheckboxInput - States | Checkboxes with labels and descriptions in checked, unchecked, and disabled states. |
| CheckboxInputStatusVariations | CheckboxInput - Status | Checkboxes with error, warning, and success validation messages. |
| CheckboxListShowcase | CheckboxList |  |
| CheckboxListSelectAllPattern | CheckboxList - Select All With Indeterminate | A "select all" toggle at the top of a checkbox list that switches to an indeterminate dash when only some items are checked, useful for bulk actions like exporting documents or assigning permissions where users often want everything at once. |
| CheckboxListWithEndContent | CheckboxList - With End Content | Badges in the trailing slot show contextual info, like a price or status, next to each option without cluttering the label, so users can compare choices at a glance. |
| CheckboxListItemShowcase | CheckboxListItem | Checkbox list items with labels, descriptions, and different states including disabled. |
| CheckboxListItemBasic | CheckboxListItem - Basic | Checkbox items with labels and descriptions inside a controlled CheckboxList. |
| CitationInlineText | Citation - Inline Text | Citations embedded within a paragraph of text, showing how they flow inline with surrounding content. |
| CitationShowcase | Citation - Showcase | All citation variants at a glance: label chips and numbered badges, with and without icons and links. |
| CitationSourceList | Citation - Source List | A list of citation sources with icons, as you might show at the end of an AI-generated response or article footer. |
| ClickableCardShowcase | ClickableCard | A clickable card that navigates on click. |
| ClickableCardElevated | ClickableCard - Elevated | A clickable card raised with `elevation="med"` so the shadow signals the whole surface is interactive. |
| ClickableCardWithNestedButton | ClickableCardWithNestedButton | A product card that navigates on click but has an independent "Add to cart" button inside. |
| CodeShowcase | Code | Inline code snippets inside a sentence showing how Code renders alongside body text. |
| CodeBlockJSONConfig | Code - Config | A JSON configuration file with a title bar and line numbers. |
| CodeVariousContent | Code - Content Types | Inline code used for variables, terminal commands, CSS properties, file paths, and keyboard shortcuts. |
| CodeBlockHighlightedLines | Code - Highlighted | TypeScript code with specific lines highlighted to draw attention to a key section. |
| CodeInlineInParagraph | Code - Inline | Inline code references mixed within a paragraph of body text. |
| CodeBlockScrollableBlock | Code - Scrollable | A long code block with a max height that enables vertical scrolling. |
| CodeBlockBashCommand | Code - Snippet | Short terminal commands with no header: the copy button sits in its own column beside the code, so a one-line command reads as a single row and a long line ends before the button instead of running under it. |
| CodeBlockTerminal | Code - Terminal | A dark terminal-style command block: a bash CodeBlock wrapped in SyntaxTheme with the GitHub Dark preset, copy button on, and no line numbers. |
| CodeAcrossTextSizes | Code - Text Sizes | Inline code rendered inside heading, body, supporting, and label text. |
| CodeBlockShowcase | CodeBlock | A syntax-highlighted TypeScript code block with line numbers, a title bar, and a copy button. |
| CodeDiffViewedFiles | CodeDiff - Viewed files | The file list of a review page: one CodeDiff per changed file, each with a "Viewed" checkbox in endContent. |
| CollapsibleShowcase | Collapsible | An accordion group with three collapsible sections in single mode: opening one closes the others. |
| CollapsibleControlledAccordion | Collapsible - Controlled | Manage the open section from parent state, so something other than a click can move it: a URL parameter, a form jumping to the step that failed validation, or the Previous/Next controls shown here. |
| CollapsibleDividedAccordion | Collapsible - FAQ | FAQ built with hasDividers: row hairlines and density padding with no custom CSS. |
| CollapsibleMultipleAccordion | Collapsible - Multiple Mode | Several sections open at once, for comparing across them - feature lists, pricing tiers. |
| CollapsibleSingleAccordion | Collapsible - Single Mode | Only one section open at a time, so a single body of content competes for attention. |
| CollapsibleWithoutCard | Collapsible - With Dividers | A flat list on the page background with hand-placed Dividers, for detail panels and sidebars where cards would add too much weight. |
| CollapsibleGroupShowcase | CollapsibleGroup | CollapsibleGroup coordinates its Collapsible children: with type="single", opening one closes the others. |
| CollapsibleGroupAccordion | CollapsibleGroup - Density | density sets the block padding on every row in the group, so a list of sections can be tuned to the surface it sits on without touching the rows. |
| CommandPaletteShowcase | CommandPalette | Basic command palette with static items and keyboard navigation. |
| CommandPaletteAsk | CommandPalette - Ask | A command palette that answers questions as well as finding things: suggested questions and a typing placeholder show what to ask, a pinned last row hands any query to an assistant, and the answer streams in with Stop, Copy and a follow-up field. |
| CommandPaletteAsyncSearch | CommandPalette - Async Search | Server-side search with loading spinner and custom empty states. |
| CommandPaletteCustomFooter | CommandPalette - Custom Footer | Command palette with a custom footer tip message. |
| CommandPaletteDrillIn | CommandPalette - Drill In | A command palette whose results arrive in sections with loading rows, where a result drills into its own actions or a preview and slides back out on the theme's motion, at a steady height with key hints for each view. |
| CommandPaletteFilterChips | CommandPalette - Filter Chips | A command palette that narrows results with typed key:value filters: each finished filter becomes a removable chip below the field, a field menu and value suggestions guide typing, Backspace edits the chips, and an unknown key turns into an error chip with a did-you-mean fix. |
| CommandPaletteAutoGrouped | CommandPalette - Grouped | Command palette with items grouped via auxiliaryData.group. |
| CommandPalettePickerMode | CommandPalette - Picker Mode | Single-value picker with persistent selection and check indicator. |
| CommandPaletteRichItems | CommandPalette - Rich Items | Custom item rendering with icons, keyboard shortcuts, and keyword search. |
| CommandPaletteEmptyShowcase | CommandPaletteEmpty | Command palette empty state shown when no commands are available. |
| CommandPaletteEmptyBasic | CommandPaletteEmpty - Basic | A command palette with no results, showing a custom empty message via emptyBootstrapText. |
| CommandPaletteFooterShowcase | CommandPaletteFooter | Command palette footer with custom tip content. |
| CommandPaletteFooterBasic | CommandPaletteFooter - Basic | A command palette footer with no children, rendering the built-in keyboard navigation hints. |
| CommandPaletteGroupShowcase | CommandPaletteGroup | Command palette groups in both data-driven (auxiliaryData.group) and composed (CommandPaletteGroup + CommandPaletteItem) forms. |
| CommandPaletteGroupBasic | CommandPaletteGroup - Basic | Command palette items organized under group headings using the composed CommandPaletteGroup form. |
| CommandPaletteInputShowcase | CommandPaletteInput | Command palette search input with a custom placeholder and a keyboard shortcut hint in the endContent slot. |
| CommandPaletteInputBasic | CommandPaletteInput - With End Content | Custom placeholder and a keyboard shortcut badge in the trailing slot via endContent. |
| CommandPaletteItemShowcase | CommandPaletteItem | An inline command palette whose items pair each command label with its keyboard shortcut through renderItem. |
| CommandPaletteItemBasic | CommandPaletteItem - Basic | Selectable command palette items inside a CommandPaletteList, including highlighted and disabled states. |
| CommandPaletteListShowcase | CommandPaletteList | Scrollable command palette list with grouped items, including a highlighted item, composed without a full CommandPalette. |
| CommandPaletteListBasic | CommandPaletteList - Item States | Flat list showing the highlighted, selected, and disabled item states. |
| ComplexSelectorShowcase | ComplexSelector | A two-axis picker: choose a fruit and a ripeness level from one control. |
| ComplexSelectorDeadlinePicker | ComplexSelector - Deadline Picker | A multi-step deadline field: pick a preset like Today or Next week, or switch to a custom date and time before applying. |
| ComplexSelectorTreeSearch | ComplexSelector - Tree Search | A destination picker that combines a search field with a TreeList hierarchy. |
| ContextMenuShowcase | ContextMenu | An adaptive context area that supports long-press on compact touch screens and right-click elsewhere. |
| ContextMenuBasic | ContextMenu - Basic | An adaptive context area: long-press opens a BottomSheet on compact touch screens, while right-click opens a cursor-positioned menu elsewhere. |
| ContextMenuBottomSheet | ContextMenu - Bottom Sheet | A ContextMenu using the explicit BottomSheet presentation. |
| ContextMenuItemShowcase | ContextMenuItem | Context menu with custom-rendered items using ContextMenuItem for icons and descriptions. |
| ContextMenuItemBasic | ContextMenuItem - Basic | Context menu items with labels and secondary descriptions. |
| AnimatorPlayingCardsVanilla | createAnimator - Playing cards in plain JavaScript | The playing card from the useAnimator example, built in plain JavaScript with createAnimator and pointer events: it follows a drag, springs back on a gentle release, flies off with momentum on a quick flick, and a button discards it from the keyboard. |
| DragToSnapPointsCardVanilla | createDragToSnapPoints - Playing card in plain JavaScript | The three-place playing card from the useDragToSnapPoints example, built in plain JavaScript with createDragToSnapPoints: a sideways drag settles it on the nearest place or the next after a flick, buttons settle it from the keyboard, and a live region announces the place. |
| DateInputShowcase | DateInput | A date input field with a calendar popover. |
| DateInputClearable | DateInput - Clearable | Date input with a clear button that resets the value. |
| DateInputWithDescription | DateInput - Description | Date input with helper text below the label explaining what the field expects. |
| DateInputFormats | DateInput - Formats | The format prop reuses Timestamp's format vocabulary to control how the committed value is displayed: date, date_long (default), date_weekday, and system_date, or a function for a fully custom string. |
| DateInputDateRange | DateInput - Min/Max Constraints | Date input constrained to a min/max window. |
| DateInputWithValidation | DateInput - Validation | Date input in all three status states: error, warning, and success. |
| DateRangeInputShowcase | DateRangeInput | A date range picker with a button trigger and dual-month calendar popover with preset ranges. |
| DateRangeInputWithValidation | DateRangeInput - Validation | Date range input in all three status states: error, warning, and success. |
| DateRangeInputWithPresets | DateRangeInput - With Presets | Date range picker with quick-select presets for common periods. |
| DateTimeInputShowcase | DateTimeInput | A combined date and time picker. |
| DateTimeInputWithValidation | DateTimeInput - Validation | DateTimeInput in all three status states: error, warning, and success. |
| DialogShowcase | Dialog | Modal dialog with a header, body content, and close button. |
| DialogAdaptivePresentation | Dialog - Adaptive presentation | Opt-in recipe for an AdaptiveDialog wrapper: Dialog remains the default everywhere, while touchPresentation="bottom-sheet" switches only at lg and below when pointer is coarse and hover is unavailable. |
| DialogConfirmationDialog | Dialog - Confirmation | Asks the user to confirm a destructive action before it happens. |
| DialogFormDialog | Dialog - Form | Collects user input without navigating away from the page. |
| DialogFullscreenDialog | Dialog - Fullscreen | Takes over the entire viewport for content that needs maximum space. |
| DialogWithSubtitle | Dialog - Required | Cannot be dismissed by Escape or backdrop click; the user must explicitly choose an action. |
| DialogScrollingContent | Dialog - Scrollable | Constrains the dialog height and scrolls the body when content overflows. |
| DialogHeaderShowcase | DialogHeader | DialogHeader provides a structured header for dialogs with slots for title, subtitle, close button, and optional start or end content. |
| DialogHeaderBasic | DialogHeader - Basic | A DialogHeader with a title, subtitle, and close button, placed in the header slot of a Dialog Layout. |
| DividerFullBleed | Divider - Full Bleed | Divider that extends past container padding to span the full width. |
| DividerShowcase | Divider - Variants | Horizontal dividers in subtle and strong variants, plus a labeled divider. |
| DividerVariants | Divider - Variants | Subtle, labeled, and strong dividers in a single card. |
| DividerVertical | Divider - Vertical | Vertical dividers separating side-by-side metrics. |
| DrawerHeaderShowcase | DrawerHeader | DrawerHeader provides a structured header for drawers with slots for title, subtitle, close button, and optional start or end content. |
| DropdownMenuShowcase | DropdownMenu | A button that opens a dropdown menu with action items. |
| DropdownMenuActions | DropdownMenu - Actions | Action menu with dividers separating safe and destructive operations. |
| DropdownMenuWithDisabledItems | DropdownMenu - Disabled | Menu with selectively disabled items based on permissions. |
| DropdownMenuNoChevron | DropdownMenu - Icon Trigger | Overflow menu triggered by an icon-only button with no chevron or label text. |
| DropdownMenuBottomSheet | DropdownMenu - Presentation by media query | Runs its own media query and passes presentation="bottom-sheet" on compact touch surfaces and presentation="popover" otherwise. |
| DropdownMenuWithSections | DropdownMenu - Sections | Menu items organized into titled sections for easy scanning. |
| DropdownMenuWithSubmenu | DropdownMenu - Submenu | Action menu with a nested submenu. |
| DropdownMenuGroupShowcase | DropdownMenuGroup | A compound-mode menu whose rows are titled in groups. |
| DropdownMenuGroupWithSelectable | DropdownMenuGroup - Selectable rows | Titled groups around a radio group and checkbox rows - the rows the data API cannot express, which is why the heading lives in compound mode. |
| DropdownMenuItemShowcase | DropdownMenuItem | Dropdown menu with custom-rendered items using DropdownMenuItem for icons and descriptions. |
| DropdownMenuItemBasic | DropdownMenuItem - Basic | Dropdown menu items with labels and secondary descriptions. |
| DrawerForm | Edit form with footer actions | Compose a Layout with DrawerHeader, the fields in LayoutContent, and Cancel and Save in a pinned LayoutFooter. |
| EmptyStateShowcase | EmptyState | A no-results empty state with an icon, descriptive message, and a call-to-action button. |
| EmptyStateActions | EmptyState - Actions | Full empty state with icon, message, and action buttons. |
| EmptyStateCompact | EmptyState - Compact | Smaller empty state with reduced spacing for constrained areas. |
| EmptyStateContainer | EmptyState - Container | Empty state wrapped in a Card for first-time setup or onboarding. |
| ListInputFamilyMembers | Family member declaration | Three simple fields per record, the recommended ceiling: a full legal name, a relationship Selector, and a DateInput in a fixed 176px column. |
| FieldShowcase | Field | A Field around a native email input, a control with no field shell of its own: Field adds the label, description, required marker, and validation status, and the input points at them with its id and aria-describedby. |
| FieldLabelShowcase | FieldLabel | Standalone field labels demonstrating required, optional, tooltip, and icon variations. |
| FieldLabelBasic | FieldLabel - Basic | Standalone labels with required and optional indicators and a helper description. |
| FieldStatusShowcase | FieldStatus | Detached field status messages in error, warning, and success states. |
| FieldStatusBasic | FieldStatus - Basic | Detached error and success messages for validation feedback. |
| FileInputShowcase | FileInput |  |
| FileInputBasic | FileInput - Basic | A controlled single-file upload with accepted types, a size limit, and helper text. |
| FormLayoutShowcase | FormLayout | A vertical form layout with nested horizontal rows for paired fields. |
| FormLayoutHorizontal | FormLayout - Horizontal | Two fields side by side for naturally paired inputs like first and last name |
| FormLayoutMixedControls | FormLayout - Mixed Controls | Form with different control types: text input, selector, and checkboxes |
| FormLayoutNested | FormLayout - Nested Address Form | Address form mixing vertical and horizontal layouts for grouped fields |
| FormLayoutHorizontalLabels | FormLayout - Settings Form | Settings form with labels placed beside their inputs |
| GridShowcase | Grid |  |
| GridGalleryExample | Grid - Card Gallery | Card gallery with responsive columns that maintain consistent widths |
| GridWithGridSpan | Grid - Column Spanning | Grid with featured items spanning multiple columns and rows |
| GridDashboardLayout | Grid - Dashboard Layout | Dashboard layout with mixed-size widgets and a full-width summary row |
| GridResponsiveAutoFit | Grid - Responsive Auto-Fit | Responsive grid where cards stretch to fill remaining space |
| GridSpanShowcase | GridSpan | GridSpan lets a grid item span multiple columns or rows within an Grid, enabling masonry-style and asymmetric layouts. |
| GridSpanColumns | GridSpan - Columns | Grid items spanning two of three columns. |
| HeadingShowcase | Heading |  |
| HeadingCardGrid | Heading - Card Grid | A card with a heading and a description clamped to two lines. |
| HeadingPageLayout | Heading - Page Hierarchy | Real-world page layout demonstrating heading levels h1 through h3 with supporting text |
| HeadingTruncation | Heading - Truncation | Single-line and multi-line heading truncation with ellipsis for constrained layouts |
| CommentPinInMargin | Host-owned placement | A margin comment marker beside a document passage: a reader opens the discussion from a compact avatar button in the trailing margin. |
| HoverCardShowcase | HoverCard | A hover card that shows a user profile preview when hovering over or focusing a trigger button. |
| HoverCardInlineTextHoverCard | HoverCard - Definition | Shows a term definition on hover within a paragraph. |
| HoverCardInteractiveContent | HoverCard - Link Preview | Shows a page summary when hovering a link: title, description, and URL. |
| HoverCardProfileHoverCard | HoverCard - Profile Preview | Shows a user profile summary on hover with avatar, handle, bio, and join date. |
| HStackShowcase | HStack | Demonstrates HStack arranging items horizontally with different gaps and alignments. |
| HStackBasic | HStack - Basic | Items arranged in a horizontal row with a consistent gap and centered vertical alignment. |
| IconShowcase | Icon |  |
| IconNonSemanticColors | Icon - Non-Semantic Colors | Non-semantic color palette for icons. |
| IconSemanticColors | Icon - Semantic Colors | All semantic icon color variants with labels. |
| IconSizes | Icon - Size Variants | All icon sizes from extra-small to large. |
| IconStatusIcons | Icon - Status Indicators | Status list using semantic icons for success, warning, error, and info. |
| IconButtonShowcase | IconButton | An icon button with a wrench icon. |
| IconButtonActionBar | IconButton - Action Bar | Row of ghost icon buttons for a compact action toolbar |
| IconButtonFloating | IconButton - Floating | A floating action button (FAB). |
| IconButtonLoadingToggle | IconButton - Loading State | Icon buttons that show a loading spinner on click for async feedback |
| IconButtonTooltipIconButton | IconButton - With Tooltips | Icon buttons with tooltips that explain each action on hover |
| InfoTipShowcase | InfoTip |  |
| InfoTipMetricDefinitions | InfoTip - Metric Definitions | A row of metrics, each label followed by an InfoTip that defines how the value is counted. |
| InfoTipPermissionNotes | InfoTip - Permission Notes | Read-only settings whose labels carry an InfoTip that says who can change each value. |
| InputGroupShowcase | InputGroup |  |
| InputGroupBasic | InputGroup - Basic | A currency field with static prefix and suffix addons around a TextInput. |
| ItemShowcase | Item |  |
| ItemBasicItem | Item - Basic | A basic item with a label, supporting description, and end-aligned timestamp. |
| ItemDocumentTabs | Item - Document Tabs | Single-row, horizontally scrollable document switcher with compact selected rows, leading file icons, instant reveal-on-hover close actions with reserved geometry, stable separators, and an add control outside the scroll area. |
| ItemWithMetadata | Item - Metadata | Status rows with an icon, a title, a short description, and end-aligned metadata such as a timestamp or a status badge, here build, memory, and sync events. |
| ItemWithMedia | Item - Start Content | Items with leading avatars and icons in the startContent slot. |
| KbdShowcase | Kbd |  |
| KbdInlineInstructions | Kbd - Inline Instructions | Keyboard shortcuts rendered inline within instructional text |
| KbdMenuShortcuts | Kbd - Menu Shortcuts | Menu-style list pairing action labels with their keyboard shortcuts |
| KbdModifierCombos | Kbd - Modifier Combinations | Modifier combinations and special keys rendered as shortcut badges |
| LayoutShowcase | Layout |  |
| LayoutBasicCardLayout | Layout - Basic Card | A card layout with header, scrollable content area, and footer with action buttons. |
| LayoutContentOnlyLayout | Layout - Content Only | A minimal layout with just a content area inside a card, without header or footer. |
| LayoutContentWidth | Layout - Content Width | A layout using contentWidth to constrain and center content while keeping dividers full-bleed. |
| LayoutDualPanelLayout | Layout - Dual Panel | A file browser style layout with start panel for folders, main content for files, and end panel for details. |
| LayoutFullBleedContent | Layout - Full Bleed Content | A layout where content extends edge-to-edge with zero padding, ideal for tables or images. |
| LayoutSidebarLayout | Layout - Sidebar Navigation | A settings page layout with a navigation sidebar panel, content area, header, and footer. |
| LayoutContentShowcase | LayoutContent | LayoutContent is the scrollable main content area within a Layout, providing automatic padding and scroll containment between the header and footer. |
| LayoutContentBasic | LayoutContent - Basic | A scrollable main content area below a fixed header. |
| LayoutFooterShowcase | LayoutFooter | LayoutFooter is a fixed footer slot within a Layout, pinned to the bottom for persistent actions like form buttons or navigation. |
| LayoutFooterActions | LayoutFooter - Actions | A fixed footer with end-aligned action buttons below scrollable content. |
| LayoutHeaderShowcase | LayoutHeader | LayoutHeader is a fixed header slot within a Layout, pinned to the top for titles, navigation, and action buttons. |
| LayoutHeaderWithActions | LayoutHeader - With Actions | A fixed page header with a title and a primary action, above scrollable content. |
| LayoutPanelShowcase | LayoutPanel | LayoutPanel is a sidebar slot within a Layout, used for navigation, detail views, or secondary content alongside the main content area. |
| LayoutPanelNavigation | LayoutPanel - Navigation | A fixed-width side panel holding a navigation list next to the main content. |
| LightboxShowcase | Lightbox | A fullscreen image viewer with caption. |
| LightboxGallery | Lightbox - Gallery | A thumbnail grid that opens a fullscreen gallery. |
| LightboxVideo | Lightbox - Video | Opens a video in the lightbox. |
| LightboxZoom | Lightbox - Zoom | A lightbox with zoom and pan enabled. |
| LinkShowcase | Link | A standalone link. |
| LinkExternalLinks | Link - External Links | A vertical list of external links that open in a new tab with an indicator icon. |
| LinkInlineLink | Link - Inline Text | A link embedded within a paragraph of body text. |
| LinksWithTooltips | Link - With Tooltips | Horizontal row of standalone links with descriptive hover tooltips. |
| LinkProviderCustomLink | Link Provider - Custom Link Component | Routes every Astryx link through a custom component that intercepts the click, the hook frameworks like Next.js use for client-side navigation. |
| ListShowcase | List |  |
| ListBasicList | List - Basic | Simple list with labels and descriptions for settings-style layouts. |
| ListBulletedFeatures | List - Bulleted Features | Bulleted list of feature highlights using disc markers. |
| ListMessageList | List - Message List | Chat-style message list with avatars, preview text, and unread badges. |
| ListOrderedSteps | List - Ordered Steps | Numbered step-by-step instructions using decimal list markers. |
| ListItemBasicItem | List Item - Basic | Basic list items with labels and descriptions. |
| ListItemWithMedia | List Item - Media | List items with leading avatars and icons. |
| ListItemWithMetadata | List Item - Metadata | List items with end-aligned metadata. |
| ListItemShowcase | ListItem | List items with icons, descriptions, and end content slots demonstrating the full ListItem API. |
| InternationalizationProvider01ShippedLocale | Load a shipped Astryx locale catalog | Load a locale catalog shipped by Astryx and re-render InternationalizationProvider with a new locale to update Astryx strings live. |
| ListInputMailingList | Mailing list | A one-column list that starts empty, shows the empty state with Add still available, and stops adding at six addresses. |
| MarkdownShowcase | Markdown | Rich markdown content with headings, lists, and formatting. |
| MarkdownCitedContent | Markdown - Cited Content | Markdown with citation chips linked to external sources |
| MarkdownCompactAIResponse | Markdown - Compact AI Response | Compact markdown styled for AI responses with shifted heading levels |
| MarkdownDataTable | Markdown - Data Table | Comparison table rendered from a markdown string |
| MarkdownRichContent | Markdown - Rich Content | Markdown with headings, lists, code blocks, tables, blockquotes, and task lists |
| MediaThemeImageOverlay | MediaTheme - Image Overlay | A common image card pattern: place text and actions over a dark gradient and wrap the overlay content in MediaTheme mode="dark". |
| MediaThemeLightScrim | MediaTheme - Light Scrim | A light scrim over an image. |
| MediaThemeShowcase | MediaTheme - Media Overlay | A compact media overlay showing MediaTheme adapting text, icons, badges, and button variants over an image-backed dark surface. |
| MetadataListShowcase | MetadataList |  |
| MetadataListBasicMetadata | MetadataList - Basic | Single-column key-value metadata list. |
| MetadataListCollapsibleMetadata | MetadataList - Collapsible | Metadata list with a show-more toggle after a set number of items. |
| MetadataListHorizontalMetadata | MetadataList - Horizontal | Horizontal metadata items for compact inline display. |
| MetadataListMultiColumnMetadata | MetadataList - Multi-Column | Multi-column metadata grid with token tags. |
| MetadataListItemShowcase | MetadataListItem | Metadata list items displaying labeled values in various formats including text, badges, and links. |
| MetadataListItemBasic | MetadataListItem - Basic | A titled section of label and value rows for one record, here a deployment's environment, health status badge, version, and last deploy date. |
| InternationalizationProvider03RtlDirection | Mirror the layout for right-to-left text | Toggle text direction with the `dir` prop and watch Astryx components mirror. |
| MobileNavShowcase | MobileNav |  |
| MobileNavBasicMobileNav | MobileNav - Basic Drawer | Mobile navigation drawer with sectioned nav items triggered by a menu button |
| MobileNavEndSideMobileNav | MobileNav - End Side Drawer | Navigation drawer that slides in from the right side of the screen |
| MobileNavWithoutTitleMobileNav | MobileNav - Without Title | Mobile navigation drawer without a title header |
| MobileNavToggleShowcase | MobileNavToggle | Demonstrates MobileNavToggle as a standalone hamburger button for opening the mobile navigation drawer. |
| MobileNavToggleBasic | MobileNavToggle - Basic | A nav toggle with a custom icon and accessible label instead of the default hamburger. |
| DrawerScrim | Modal or non-modal (hasScrim) | The default modal drawer dims the page, traps focus, and closes on a scrim click. |
| MoreMenuShowcase | MoreMenu | A basic three-dot menu with simple action items. |
| MoreMenuBottomSheet | MoreMenu - Bottom Sheet | A visible overflow trigger that opens actions in a BottomSheet. |
| MoreMenuDefaultMoreMenu | MoreMenu - Default | Basic three-dot overflow menu with simple text-only action items. |
| MoreMenuWithDividers | MoreMenu - With Dividers | A three-dot menu with a divider separating destructive actions from safe ones. |
| MoreMenuWithSections | MoreMenu - With Sections | A three-dot menu with actions organized into labeled groups. |
| MultiSelectorShowcase | MultiSelector |  |
| MultiSelectorBottomSheet | MultiSelector - Bottom Sheet | Keeps a multi-selection list open in a bottom sheet while choices are toggled. |
| MultiSelectorColumnVisibilitySelector | MultiSelector - Column Visibility | Column visibility toggle with hidden label, search, select-all, and selection count. |
| MultiSelectorForm | MultiSelector - Form Composition | Two multi-selectors in a form with required/optional states. |
| MultiSelectorGhostToolbar | MultiSelector - Ghost Toolbar | Borderless MultiSelector variant composed with ghost buttons in a toolbar. |
| MultiSelectorSearchableMultiSelector | MultiSelector - Searchable | Multi-select with search filtering and select-all. |
| MultiSelectorSectionedMultiSelector | MultiSelector - Sectioned Permissions | Multi-select with options grouped into labeled sections. |
| NavHeadingMenuShowcase | NavHeadingMenu | NavHeadingMenu passed as the menu prop of SideNavHeading, letting the heading act as a product switcher popover trigger. |
| NavIconShowcase | NavIcon | Circular icon containers for navigation headers with accent backgrounds. |
| NavIconBasic | NavIcon - Basic | Circular icon containers wrapping semantic icons. |
| NumberInputShowcase | NumberInput | A number input for quantity entry. |
| NumberInputClearableNumberInput | NumberInput - Clearable | Number input with a clear button, unit suffix, and min/max constraint |
| NumberInputRangeNumberInput | NumberInput - Range Constrained | Number input with min/max boundaries and a helper description |
| NumberInputStatuses | NumberInput - Status Variants | Number inputs showing error, warning, and success validation states |
| NumberInputWithUnits | NumberInput - With Units | Number input with a percentage unit suffix and valid range |
| OutlineShowcase | Outline | A document outline with the active section highlighted by the sliding indicator track. |
| OutlineControlled | Outline - Controlled | Drive the active section yourself with activeId and onActiveIdChange. |
| OutlineDeepNesting | Outline - Deep Nesting | Heading levels 1 through 4 map to progressively deeper indentation, so a long document with sub-sections stays scannable. |
| OutlineDensity | Outline - Density | Two density variants control item padding. |
| OverflowListShowcase | OverflowList | A list of buttons that collapses overflowing items into a +N indicator. |
| OverflowListOverflowBadges | OverflowList - Badge Tags | Resizable row of badges that collapses into a count badge on overflow |
| OverflowListCappedToolbar | OverflowList - Capped Toolbar | maxVisibleItems caps the row at three actions even when more would fit; the rest move to a dropdown |
| OverflowListCollapseFromStartList | OverflowList - Collapse From Start | Overflow list that hides items from the start, keeping the latest visible |
| OverflowListOverflowDropdownActions | OverflowList - Dropdown Actions | Action toolbar that collapses overflow buttons into a dropdown menu |
| OverflowListMultiRowTags | OverflowList - Multi-row Tags | Tags wrap onto up to two rows with maxRows, then collapse the rest into a count badge |
| OverlayShowcase | Overlay | A media card with an always-visible scrim and centered action content. |
| OverlayBottomStrip | Overlay - Bottom Strip | Places compact supporting content in a bottom scrim strip without covering the entire image. |
| OverlayHoverReveal | Overlay - Hover Reveal | Reveals an overlay action on hover or keyboard focus. |
| PaginationDotsCarousel | Pagination - Dots Carousel | A review carousel using dot pagination to step through testimonial cards. |
| PaginationPageSize | Pagination - Page Size Selector | A transactions table with pagination and a page size dropdown at the bottom. |
| PaginationVariants | Pagination - Variants | Four of the six display variants stacked: dots, compact, count, and pages. |
| PaginationWithTable | Pagination - With Table | Pagination below a data table with client-side page slicing. |
| SelectableCardGroupShowcase | Plan picker | Three plan cards in a row, one chosen at a time. |
| PopoverShowcase | Popover |  |
| PopoverBottomSheetAlternative | Popover - Bottom Sheet Alternative | Opt-in BottomSheet alternative for compact touch surfaces where actions should use a modal presentation anchored to the bottom edge. |
| PopoverConfirmAction | Popover - Confirm Action | Inline confirmation popover for destructive actions with delete and cancel buttons. |
| PopoverFilterPanel | Popover - Filter Panel | Popover with checkbox filters and apply/reset actions. |
| PopoverKeyboardShortcuts | Popover - Keyboard Shortcuts | Popover displaying a list of keyboard shortcuts with key and description pairs. |
| PopoverSettingsPanel | Popover - Settings Panel | Popover with toggle switches for managing user preferences like notifications, dark mode, and sounds. |
| PowerSearchShowcase | PowerSearch | Token-based filter bar with enum and text fields, pre-populated with sample filters. |
| PowerSearchContentSearch | PowerSearch - Content Search | Power search with contentSearchFieldKey so free-text input maps to a title field automatically. |
| PowerSearchFullFeatured | PowerSearch - Full Featured | Power search with multiple field types: enum, multi-select, entity, and text filters. |
| PowerSearchPresetFilters | PowerSearch - Preset Filters | Power search initialized with pre-set filter tokens for status and priority. |
| PowerSearchSearchWithTable | PowerSearch - Search with Table | Composition of PowerSearch with Table using usePowerSearchConfig to auto-generate config and filter data. |
| ProgressBarShowcase | ProgressBar | A progress bar filled to 60%. |
| ProgressBarCustomFormat | ProgressBar - Custom Format | Progress bar with a custom value label showing disk usage in GB. |
| ProgressBarIndeterminate | ProgressBar - Indeterminate | Indeterminate progress bar for operations with unknown duration. |
| ProgressBarSemanticVariants | ProgressBar - Semantic Variants | All semantic color variants stacked vertically. |
| ProgressBarWithValueLabel | ProgressBar - With Value Label | Progress bar with its current percentage displayed. |
| SelectableCardRadioIndicator | Radio indicator through renderIndicator | A single-choice card group that draws Core's RadioIndicator through renderIndicator. |
| RadioListShowcase | RadioList |  |
| RadioListHorizontalLayout | RadioList - Horizontal Layout | Radio list with horizontal orientation for compact selections. |
| RadioListPricingTier | RadioList - Pricing Tier | Radio list with pricing info in end content for plan selection. |
| RadioListWithDescriptions | RadioList - With Descriptions | Radio list with descriptions on the group and each item. |
| RadioListWithValidation | RadioList - With Validation | Required radio list with an error message when nothing is selected. |
| RadioListItemShowcase | RadioListItem | Radio list items with labels, descriptions, and different states including disabled. |
| RadioListItemBasic | RadioListItem - Basic | Radio items with labels and descriptions inside a controlled RadioList. |
| ResizableShowcase | Resizable | Horizontal resizable split with a draggable handle between two panels. |
| ResizableSidebar | Resizable - Collapsible with snap points | A collapsible sidebar with snap points, driven by useResizable. |
| ScrollableAreaShowcase | ScrollableArea | A fixed-height file panel that scrolls on the block axis; the heading sits inside the viewport, so it scrolls away with the content. |
| ScrollableAreaInlineRail | ScrollableArea - Inline Rail | axis="inline" scrolls the same cards sideways; isFullBleed lets the rail run to the panel edges while the content padding keeps the first card aligned with the heading. |
| ScrollableAreaOverscrollChaining | ScrollableArea - Overscroll | The same section, two edge policies: the default overscroll="allow" hands a gesture that reaches the end to the panel behind it, while overscroll="contain" stops it at the section edge. |
| ScrollableAreaStickyPassthrough | ScrollableArea - Sticky Passthrough | A section whose content fits clips instead of scrolling, so its sticky label passes outward and pins to the panel edge. |
| ScrollableAreaStickyGroupHeaders | ScrollableArea - Sticky Section Labels | A scrollable viewport is the containing block for position: sticky, so section labels pin to the top edge of the list instead of the page. |
| ScrollableAreaTwoAxisBoard | ScrollableArea - Two-Axis Board | axis="both" gives the content box max-content inline sizing, so a board wider and taller than its panel scrolls on both axes from one viewport. |
| SectionWashHighlight | Section - Default with Wash | A default section stacked with a full-width muted section. |
| SectionVariants | Section - Variants | All three background variants stacked: section (default surface), muted, and transparent. |
| SectionWithDividers | Section - With Dividers | Adjacent sections separated by bottom dividers, like a settings page. |
| SegmentedControlShowcase | SegmentedControl |  |
| SegmentedControlDisabledItem | SegmentedControl - Disabled Item | Segmented control with an individually disabled option for unavailable choices. |
| SegmentedControlFillLayout | SegmentedControl - Fill Layout | Segmented control that stretches segments equally to fill the available width, useful for fixed-width containers. |
| SegmentedControlIconOnly | SegmentedControl - Icon Only | Compact segmented control with hidden labels, showing only icons for space-constrained layouts. |
| SegmentedControlWithIcons | SegmentedControl - With Icons | Segmented control with icon and label pairs for a view mode switcher. |
| SegmentedControlItemShowcase | SegmentedControlItem | Segmented control items with text labels and icons, including a disabled item. |
| SegmentedControlItemBasic | SegmentedControlItem - Basic | A row of label-only options that switches between a few views, here Board, List, and Timeline. |
| SelectableCardShowcase | SelectableCard | An add-on picker where several options can be on at once: each card is a checkbox that toggles on its own, and a selected card shows an accent ring. |
| SelectableCardElevated | SelectableCard - Elevated | Raised selectable cards with `elevation="low"`, each toggling on its own. |
| SelectableCardMulti | SelectableCardMulti | Multi-select tag picker using color variant selectable cards with color-matched selection borders. |
| SelectorShowcase | Selector |  |
| SelectorBottomSheet | Selector - Bottom Sheet | Presents a single-selection list in a bottom sheet for compact touch interfaces. |
| SelectorClearable | Selector - Clearable | Selector with a clear button to reset the selected value. |
| SelectorGhostToolbar | Selector - Ghost Toolbar | Borderless Selector variant composed with ghost buttons in a toolbar. |
| SelectorWithSections | Selector - Grouped Sections | Selector with options grouped into labeled sections. |
| SelectorOptionDescriptions | Selector - Option descriptions | Options carry a description, so the dropdown draws a two-line row. |
| SelectorWithStatus | Selector - Validation States | Selector showing error, warning, and success validation states. |
| SelectorOptionShowcase | SelectorOption | Selector with custom-rendered options using SelectorOption for icons and descriptions. |
| SelectorOptionBasic | SelectorOption - Basic | A selector whose options are rendered with SelectorOption, adding a secondary description below each label. |
| SelectableCardGroupShippingSpeed | Shipping speed | A vertical group of full-width cards for options that need a line of detail: each speed shows its delivery time and its price. |
| InternationalizationProvider04Calendar | Show Calendar and DateInput in another calendar | Set the `calendar` prop and the `Calendar` and `DateInput` inside the provider show that calendar system. |
| SideNavShowcase | SideNav |  |
| SideNavEndContent | SideNav - End Content | Side navigation items with badges, counts, and context menus as trailing content. |
| SideNavWithHeaderMenu | SideNav - Header with Menu | Side navigation with an account switcher dropdown in the header for multi-account apps. |
| SideNavNestedItems | SideNav - Nested Items | Side navigation with collapsible nested items for settings or hierarchical menus. |
| SideNavCollapseButtonShowcase | SideNavCollapseButton | Demonstrates SideNavCollapseButton inside a collapsible SideNav. |
| SideNavCollapseButtonBasic | SideNavCollapseButton - Basic | Place a collapse button in the SideNav footer to let users toggle the rail between expanded and collapsed states. |
| SideNavHeadingShowcase | SideNavHeading | Demonstrates SideNavHeading with an app name, logo icon, superheading, and subheading. |
| SideNavHeadingBasic | SideNavHeading - Basic | A SideNav header with an app icon and a linked title. |
| SideNavItemShowcase | SideNavItem | Demonstrates SideNavItem with selected, icon, disabled, and nested states. |
| SideNavItemBasic | SideNavItem - Basic | Navigation links inside a SideNav, each with a label, an icon, and an href. |
| SideNavSectionShowcase | SideNavSection | Demonstrates SideNavSection with titled groups of navigation items. |
| SideNavSectionBasic | SideNavSection - Basic | Group related SideNavItems under titled sections. |
| SkeletonShowcase | Skeleton | A skeleton loading placeholder. |
| SkeletonCardSkeleton | Skeleton - Card Loading | Card skeleton with avatar, name, and content lines. |
| SkeletonStaggeredList | Skeleton - Staggered List | Staggered skeleton lines with varying widths. |
| SkeletonTableRowSkeleton | Skeleton - Table Rows | Table skeleton with staggered column widths. |
| DrawerStart | Slide in from the start edge | Set side="start" to open from the inline start edge: left in LTR and right in RTL. |
| SliderShowcase | Slider | A slider control set to 50%. |
| SliderFormattedValue | Slider - Formatted Value | Slider with custom formatting showing temperature in Fahrenheit. |
| SliderRangeSlider | Slider - Range | Range slider for selecting a value range like price bounds. |
| SliderWithStatus | Slider - Validation States | Sliders with error, warning, and success validation states. |
| SliderWithMarks | Slider - With Marks | Slider with labeled tick marks at fixed intervals. |
| SpinnerShowcase | Spinner | A large spinner indicator. |
| SpinnerOnMedia | Spinner - On Media Shade | Default and onMedia shade spinners for light and dark backgrounds. |
| SpinnerSizes | Spinner - Sizes | All spinner sizes displayed side by side. |
| SpinnerWithLabel | Spinner - With Label | Spinners with text and rich multi-line labels. |
| StackAlignment | Stack - Alignment | Buttons positioned at the start, center, and end of a row. |
| StackDirections | Stack - Directions | Tokens arranged horizontally (HStack) and vertically (VStack) side by side. |
| StackFillItem | Stack - Fill Item | An avatar, text, and button in a row; the text stretches to fill the available space. |
| StackItemShowcase | StackItem | StackItem can be used within HStack or VStack for more granular control over individual item sizing and alignment, but is optional; stack children work without it. |
| StackItemFill | StackItem - Fill | A static-width item next to one that fills the remaining space. |
| StatusDotShowcase | StatusDot | Status dots in all five semantic variants. |
| StatusDotPulsing | StatusDot - Pulsing | Animated pulsing dots for live, processing, and error states. |
| StatusDotStatusIndicators | StatusDot - Status Indicators | Labeled status dot list for presence indicators like online, away, and offline. |
| StatusDotVariants | StatusDot - Variants | All five semantic color variants displayed in a row. |
| StepShowcase | Step | A single Step, with every part it can render: the indicator, the label with its optional marker and trailing endContent, and the description beneath. |
| StepContent | Step - Content Slot | Children passed to a Step render below its description, indented to line up with the label rather than the indicator, and stay outside the clickable label area so buttons inside remain their own targets. |
| StepIndicator | Step - Indicator | Everything the indicator prop accepts: the auto default, an always-number badge, a custom ReactNode, and none, each on its own completed Step so the prop is the only difference between them. |
| StepStates | Step - States | Every state a single Step can land in, each shown as one Step in its own Stepper. |
| StepperShowcase | Stepper - Checkout Progress | The default stepper: a horizontal track where every step owns an equal segment of the progress bar above its label. |
| StepperCustomContent | Stepper - Custom Content | A vertical stepper where each step owns a slice of the page. |
| StepperWidthResponsiveCollapse | Stepper - Horizontal Narrow Collapsed | A narrow horizontal stepper using horizontalOptions. |
| StepperIndicatorModes | Stepper - Indicator Modes | The indicator prop side by side: none (the bar and label carry the progress on their own), auto (check when done, ring when current, number ahead), always-number, and a custom icon per step. |
| StepperOnTrackHorizontal | Stepper - On-Track Horizontal | The on-track layout in horizontal orientation: instead of sitting beside the label, each indicator is slotted into the connector itself, so the numbered nodes read as beads on one continuous line. |
| StepperOnTrackVertical | Stepper - On-Track Vertical | The on-track layout in vertical orientation: indicators sit inline on a continuous connector rail, with each label and description beside its node. |
| StepperStatus | Stepper - Validation Status | Semantic status per step in a verification flow: success shows a green check, error a red glyph, accent the in-progress step. |
| SwitchShowcase | Switch | A toggle switch for enabling notifications. |
| SwitchDisabled | Switch - Disabled | Disabled switch with label and description for gated features. |
| SwitchSettingsPanel | Switch - Settings Panel | Settings panel with spread-spaced switches in a card. |
| SwitchWithDescription | Switch - With Description | Toggle with a label and supporting description text. |
| SwitchWithStatus | Switch - With Status | Switches with error, warning, and success validation states. |
| SyntaxThemeShowcase | SyntaxTheme - Compact Preset | A concise code block rendered with the One Dark Pro syntax preset to show how SyntaxTheme changes highlighting colors without making the page long. |
| SyntaxThemeDarkPreset | SyntaxTheme - Dark Preset | Wrap a code block in SyntaxTheme to apply a dark syntax preset such as Dracula. |
| SyntaxThemeLightPreset | SyntaxTheme - Light Preset | Use a light syntax preset for code examples that need to sit on light documentation surfaces. |
| TabShowcase | Tab | Tab is an individual tab item within a TabList, supporting labels, icons, selected icons, and end content slots. |
| TabWithSelectedIcon | Tab - Selected Icon | A tab that changes its icon when selected. |
| TableShowcase | Table | Data-driven table with proportional and pixel column widths and hover highlighting. |
| TableColumnSettingsTable | Table - Column Settings | Table with a column visibility picker in the toolbar. |
| TableCustomRowTable | Table - Custom Row | An orders table where a small plugin renders each cancelled order as one full-width row with a message. |
| TableGridDividersTable | Table - Grid Dividers | Compact table with grid dividers showing both row and column borders, suited for dense numeric data. |
| TableInCard | Table - In Card | Table composed inside a card with a heading, demonstrating container bleed alignment. |
| TableInlineFilterTable | Table - Inline Filters | Table with inline filter controls rendered directly below each column header. |
| TablePaginatedTable | Table - Paginated Data | Paginated data table navigating through a larger dataset page by page. |
| TableFilterableTable | Table - Popover Filters | Table with popover filter controls triggered by icons in column headers. |
| TableResizableTable | Table - Resizable Columns | Table with draggable column resize handles. |
| TableRichCellTable | Table - Rich Cell Content | Table with rich cell content using Link for emails and Badge for role labels. |
| TableSelectableTable | Table - Row Selection | Table with row selection checkboxes and a select-all header checkbox. |
| TableLeadingMarkSelection | Table - Selection in the Leading Mark | Selection without a checkbox column: each item shows its avatar, and the checkbox takes the avatar slot while a mouse is over it, on keyboard focus, and everywhere once anything is selected; on touch screens it always shows. |
| TableSortableTable | Table - Sortable Columns | Table with sortable columns. |
| TableStripedTable | Table - Striped Rows | Table with alternating row colors and hover highlighting for easy scanning. |
| TableBulkActionsTable | Table: Bulk Actions | Controlled row selection with the reusable TableSelectionToolbar rendered in flow above the table. |
| TableFloatingBulkActionsTable | Table: Floating Bulk Actions | The reusable TableSelectionToolbar inside a capped, self-contained scroll region for a long non-sticky table below metric cards. |
| TabListShowcase | TabList |  |
| TabListTabsFillLayout | TabList - Fill Layout | Tabs that stretch to fill the available width with a bottom divider. |
| TabListTabsWithActions | TabList - With Actions | Page header pattern with tabs on the left and action buttons pushed to the right. |
| TabListTabsWithBadge | TabList - With Badge | Tabs with notification badge counts rendered via endContent. |
| TabListTabsWithIcons | TabList - With Icons | Tabs with leading icons alongside text labels. |
| TabListTabsWithMenu | TabList - With Overflow Menu | Tab list with a dropdown menu for additional items that do not fit inline. |
| TabListTabsWithStatusDot | TabList - With Status Dot | Tabs with status dot indicators rendered via endContent to show live environment health at a glance. |
| TabMenuShowcase | TabMenu | TabMenu is an overflow menu within a TabList that groups additional tab options into a dropdown, showing the selected option's label as the trigger text. |
| TabMenuBasic | TabMenu - Basic | An overflow menu at the end of a TabList that collects secondary tabs behind a dropdown. |
| ListInputShowcase | Tag options | A reorderable tag editor. |
| TextShowcase | Text |  |
| TextColors | Text - Colors | Text color options (primary, secondary, accent, disabled, placeholder) applied to body text to show their intended use. |
| TextHeadingLevels | Text - Heading Levels | All 6 heading levels (h1 through h6) rendered with Heading to show the full type scale. |
| TextInline | Text - Inline | Mixing body and code text inline within a single line using the default inline display mode. |
| TextTruncation | Text - Truncation | Single-line and multi-line text truncation with ellipsis using maxLines in a width-constrained container. |
| TextTypes | Text - Types | The five body-scale text types (body, large, label, supporting, code) with their default styling from the theme, plus strikethrough and tabular numbers. |
| TextWeight | Text - Weight | The 4 font weight variants (normal, medium, semibold, bold) applied to body text. |
| TextWordBreak | Text - Word Break | Compares break-word and break-all word break modes on a long unbreakable string. |
| TextWrap | Text - Wrap | The 4 text-wrap modes (wrap, nowrap, balance, pretty) shown in width-constrained containers. |
| TextAreaShowcase | TextArea | A text area with placeholder text. |
| TextAreaCharacterCount | TextArea - Character Count | A textarea with maxLength and a live character counter. |
| TextAreaWithIcon | TextArea - Icon | A textarea with a leading icon that hints at the expected content, like a pencil for notes. |
| TextAreaStates | TextArea - States | Required, disabled, and loading textareas side by side. |
| TextAreaValidation | TextArea - Validation | All three status variants (error, warning, and success) with status messages, plus error without a message. |
| TextInputShowcase | TextInput |  |
| FieldWithDescription | TextInput - Description | Fields with helper text below the label. |
| TextInputIcon | TextInput - Icon | Inputs with a leading icon that hints at the expected content. |
| FieldRequired | TextInput - Required & Optional | Required and optional field indicators side by side. |
| TextInputSearch | TextInput - Search | Search input with a hidden label, start icon, and clear button. |
| TextInputSizes | TextInput - Sizes | Small, medium, and large inputs side by side. |
| TextInputStates | TextInput - States | Error, warning, and success statuses with messages, an error without a message, and disabled and loading fields. |
| TextInputStatusVariant | TextInput - Status variant | The statusVariant prop controls whether the status message is attached to the bordered input (default, overlapping directly below) or detached from it (floating below as a separate element with spacing). |
| TextInputTypes | TextInput - Types | Text, password, and email types plus field-level features: tooltip, required, optional, and description. |
| FieldStatusVariants | TextInput - Validation States | All three validation states: error, warning, and success. |
| ThemeApply | Theme - Apply Theme | Wrap a subtree in Theme to apply a theme to every child component in that region. |
| ThemeShowcase | Theme - Distinct Themes | Two visually distinct theme providers wrapping identical content to show how Theme changes the visual treatment of child components. |
| ThemeNested | Theme - Nested Theme | Nested Theme providers let a local region use a different theme without affecting the rest of the page. |
| ThemeSwitcher | Theme - Switch Themes | Use state to switch the theme object passed to Theme and preview a different visual treatment. |
| ThumbnailShowcase | Thumbnail | A thumbnail with an image and label. |
| ThumbnailDisabled | Thumbnail - Disabled | Thumbnails in the disabled state with reduced opacity. |
| ThumbnailGallery | Thumbnail - Gallery | A row of clickable, removable thumbnails with labels; clicking one reports which was selected. |
| ThumbnailRemovable | Thumbnail - Removable | Thumbnails with a remove button overlay. |
| ThumbnailStates | Thumbnail - States | All visual states side by side: image loaded, placeholder, skeleton loading, and upload overlay. |
| TimeInputShowcase | TimeInput | A time input that uses the browser/OS picker on touch by default and Astryx typed entry on fine pointers. |
| TimeInputConstrained | TimeInput - Constrained | Time inputs with min/max constraints limiting selection to specific windows. |
| TimeInputFormats | TimeInput - Formats | 24-hour and with-seconds formats side by side. |
| TimeInputIncrement | TimeInput - Increment | Time input with a custom step increment. |
| TimeInputStates | TimeInput - States | Disabled, error, warning, and success states. |
| TimerShowcase | Timer |  |
| TimerFormats | Timer - Formats | Elapsed compact units and stopwatch clock notation shown from the same start time. |
| TimerInline | Timer - Inline | A Timer composed into status copy while inheriting the surrounding typography. |
| TimerTypography | Timer - Typography | Timer using its Timestamp-matched default typography and an emphasized override. |
| TimestampShowcase | Timestamp |  |
| TimestampAutoFormat | Timestamp - Auto | Auto format that shows relative time for recent dates and switches to the full date for older ones. |
| TimestampColors | Timestamp - Colors | Timestamp rendered in the primary, secondary, disabled, and accent colors. |
| TimestampFormats | Timestamp - Formats | Absolute display formats side by side: date, date_long, date_weekday, date_time, time, and the system_* variants. |
| TimestampRelativeFormat | Timestamp - Relative | Relative time labels from seconds to months ago, with hover tooltips showing the full date. |
| TimestampTimezone | Timestamp - Timezone | Timestamps with the timezone abbreviation appended. |
| TimestampTooltipTimezones | Timestamp - Tooltip time zones | Hover tooltips that show one instant across several time zones or formats. |
| ToastShowcase | Toast | Imperative toast notifications triggered with useToast and rendered in the toast viewport. |
| ToastAction | Toast - Action | Persistent toasts with a trailing button or link so the user can act on the notification, like undoing a delete or viewing a report. |
| ToastDeduplication | Toast - Deduplication | Prevent duplicate toasts with uniqueID. |
| ToastDismiss | Toast - Dismiss | Show a persistent toast and dismiss it programmatically using the function returned by useToast. |
| ToastStacking | Toast - Stacking | Multiple toasts stacking vertically with smooth enter and exit animations. |
| ToastTypes | Toast - Types | Info and error toast variants side by side. |
| ToggleButtonShowcase | ToggleButton |  |
| ToggleButtonColor | ToggleButton - Color | Toggle buttons with colored icons in the pressed state. |
| ToggleButtonGroup | ToggleButton - Group | Toggle button groups in single-select and multi-select modes. |
| ToggleButtonIconSwap | ToggleButton - Icon Swap | Icon-only toggle buttons that swap between outline and solid icons when pressed. |
| ToggleButtonLabel | ToggleButton - Label | Toggle buttons with visible text labels that show a font weight shift on press. |
| ToggleButtonStates | ToggleButton - States | Default, pressed, disabled, and loading states of a standalone toggle button. |
| ToggleButtonGroupShowcase | ToggleButtonGroup | ToggleButtonGroup manages a set of ToggleButtons with single-select or multi-select behavior for options like view modes or filters. |
| ToggleButtonGroupVertical | ToggleButtonGroup - Vertical | A vertically stacked ToggleButtonGroup using the vertical orientation, shown with both single-select and multi-select behavior, ideal for sidebar-style option lists and vertical toolbars. |
| TokenShowcase | Token |  |
| TokenClickable | Token - Clickable | Interactive tokens that respond to clicks. |
| TokenColors | Token - Colors | All 11 color variants in default and disabled states. |
| TokenEndContent | Token - End Content | Tokens with trailing content like a count badge or status indicator after the label. |
| TokenIcon | Token - Icon | Tokens with a leading icon that identifies the entity type. |
| TokenRemovable | Token - Removable | Tokens with a dismiss button for selections the user can undo. |
| TokenizerShowcase | Tokenizer | A tokenizer with preset tags and search source. |
| TokenizerClear | Tokenizer - Clear | Tokenizer with a built-in clear-all button for bulk removal of all selected tokens. |
| TokenizerCreatable | Tokenizer - Creatable | Free-text tokenizer for creating custom tags and a combined create-or-search pattern. |
| TokenizerEndContent | Tokenizer - End Content | Tokenizer with an action button in the end slot. |
| TokenizerIcon | Tokenizer - Icon | Tokenizer with a leading search icon to visually reinforce the search behavior. |
| TokenizerMaxEntries | Tokenizer - Max Entries | Tokenizer with a maximum selection limit. |
| TokenizerOverflow | Tokenizer - Overflow | Tokenizer with overflow truncation when unfocused. |
| TokenizerStates | Tokenizer - States | Tokenizer in disabled, error, warning, and success states. |
| ToolbarBulkActions | Toolbar - Bulk Actions | A compact toolbar with the muted variant for showing bulk selection actions. |
| ToolbarCardHeader | Toolbar - Card Header | A toolbar as a card header with a left-aligned title and icon actions on the right. |
| ToolbarSizes | Toolbar - Sizes | Small, medium, and large toolbars stacked one above the other. |
| ToolbarWithTabs | Toolbar - Tab Navigation | A toolbar with tabs in the start slot and an action button at the end. |
| ToolbarTableFilter | Toolbar - Table Filter | Filter bar above a table: a search box leads the row, each field beside it is a closed trigger that doubles as its own filter chip - the bare field name unset, the whole clause once set - and the clauses fold from the end into a count as the row narrows, followed by a live result count, a clear all, and a column picker. |
| ToolbarThreeSlot | Toolbar - Three Slot | A toolbar with start, center, and end content using the three-lane layout: the title stays centered, and the lanes wrap when they do not fit. |
| TooltipShowcase | Tooltip |  |
| TooltipActionBarTooltips | Tooltip - Action Bar | Tooltips on an action button bar with contextual descriptions. |
| TooltipHookUsage | Tooltip - Hook Usage | The useTooltip hook wired to a custom trigger without the Tooltip wrapper: the hook supplies the ref, aria-describedby and the rendered tooltip. |
| TooltipInlineTextTooltips | Tooltip - Inline Text | Tooltips on inline text terms for definitions. |
| TopNavShowcase | TopNav |  |
| TopNavCenteredNavigation | TopNav - Centered Navigation | Navigation layout with center-aligned nav items flanked by a logo heading and end actions. |
| TopNavEnterpriseDashboard | TopNav - Enterprise Dashboard | Full-featured navigation bar with icon-labeled nav items, search, notifications, and a primary CTA. |
| TopNavHoverMenu | TopNav - Hover Menu | Navigation bar with a hover-triggered dropdown menu showing product items with icons and descriptions. |
| TopNavMegaMenu | TopNav - Mega Menu | Marketing-style navigation with a wide mega menu (up to 960px) featuring product items and a promotional featured card. |
| TopNavMultipleDropdowns | TopNav - Multiple Dropdowns | Navigation bar with multiple hover-triggered dropdown menus that auto-close when switching between them. |
| TopNavWithLogo | TopNav - With Logo | Navigation bar with a branded logo icon, heading link, nav items, and a profile action. |
| TopNavHeadingShowcase | TopNavHeading | Demonstrates TopNavHeading with a logo and text, both as a plain display and as a clickable link. |
| TopNavHeadingBasic | TopNavHeading - Basic | A product heading with a logo inside a TopNav, linked to the home page. |
| TopNavItemShowcase | TopNavItem | Demonstrates TopNavItem with selected, icon, disabled, and default states. |
| TopNavItemBasic | TopNavItem - Basic | Navigation links inside a TopNav with one item marked as selected. |
| TopNavMegaMenuShowcase | TopNavMegaMenu | Demonstrates TopNavMegaMenu with items and a featured card in the mega menu panel. |
| TopNavMegaMenuBasic | TopNavMegaMenu - Basic | A mega menu trigger inside a TopNav that opens a panel of rich link items. |
| TopNavMegaMenuFeaturedCardShowcase | TopNavMegaMenuFeaturedCard | Demonstrates TopNavMegaMenuFeaturedCard with a title, description, and CTA link. |
| TopNavMegaMenuFeaturedCardBasic | TopNavMegaMenuFeaturedCard - Basic | A promotional card with a title, description, and call-to-action link. |
| TopNavMegaMenuItemShowcase | TopNavMegaMenuItem | Demonstrates TopNavMegaMenuItem with icons, titles, and descriptions in a two-column grid, as the mega menu panel lays them out. |
| TopNavMegaMenuItemBasic | TopNavMegaMenuItem - Basic | Rich link items with an icon, title, and description. |
| TopNavMenuShowcase | TopNavMenu | Demonstrates TopNavMenu with a hover-triggered dropdown containing items with icons and descriptions. |
| TopNavMenuBasic | TopNavMenu - Basic | A dropdown menu inside a TopNav built from an items array with icons and descriptions. |
| TreeListVariants | Tree List - Variants | The `variant` prop controls whether hierarchy guide lines are shown: `lineGuides` (default) draws connector lines between parent and child rows, while `noGuides` relies on indentation alone. |
| TreeListShowcase | TreeList |  |
| TreeListFileTreeWithIcons | TreeList - File Tree With Icons | File browser tree with folder and document icons distinguishing directories from files. |
| TreeListInteractiveSettings | TreeList - Interactive Settings | Settings tree with clickable items and a documentation link. |
| TreeListMailboxTree | TreeList - Mailbox Tree | Email folder tree with unread badge counts. |
| TreeListNavigationTree | TreeList - Navigation Tree | Navigation tree with a selected item for the current page. |
| TypeaheadShowcase | Typeahead |  |
| TypeaheadLimitedResults | Typeahead - Limited Results | Typeahead with a capped dropdown showing at most three results. |
| TypeaheadSearchField | Typeahead - Search Field | Search input with icon and suggestions on focus. |
| TypeaheadWithHelperText | Typeahead - With Helper Text | Typeahead with a description below the label. |
| TypeaheadWithValidation | Typeahead - With Validation | Typeahead with an error validation message. |
| TypeaheadItemShowcase | TypeaheadItem | Typeahead with custom item rendering using TypeaheadItem for avatars and descriptions. |
| TypeaheadItemBasic | TypeaheadItem - Basic | A typeahead whose results are rendered with TypeaheadItem, adding a secondary description below each label. |
| CodeDiffShowcase | Unified and split view | Two versions of a file passed to CodeDiff as one source, before and after, and rendered in unified or split view. |
| AnimatorPlayingCards | useAnimator - Playing cards | A playing card that follows a drag: a gentle release springs it back on its release velocity, and a quick flick throws it away with momentum before the next card is dealt. |
| useAnnounceHookUsage | useAnnounce - Filter Result Count | A product filter that announces its result count with useAnnounce: once typing pauses for 500 ms, a screen reader hears "3 results" or "No results". |
| AppShellMobileHookUsage | useAppShellMobile - Custom Mobile Trigger | Custom mobile navigation trigger built with useAppShellMobile. |
| useCalendarConstraintsHookUsage | useCalendarConstraints - Hotel Booking Range | A hotel booking range picker enforcing season min/max dates, a 7-night maximum stay once check-in is picked, and a custom rule disabling closed Mondays. |
| useCalendarDaysHookUsage | useCalendarDays - Month Grid | A compact custom month view: a seven-column table built from the weeks and dayNames that useCalendarDays returns, with only as many rows as the month needs. |
| useCalendarNavigationHookUsage | useCalendarNavigation - Month Pager | A calendar month pager with previous/next navigation buttons, localized month-year label, and cross-month arrow key navigation using pendingFocus. |
| useChatDictationHookUsage | useChatDictation - Voice input | A composer filled by useChatDictation in the provider locale. |
| useChatPasteAsTokenHookUsage | useChatPasteAsToken - Long paste | A composer whose pasteAsToken comes from useChatPasteAsToken with a threshold of 40 and a Pasted note label. |
| useClickableContainerHookUsage | useClickableContainer - Clickable Project Card | A project card that useClickableContainer makes clickable anywhere: a click on the card follows its title link, while the Star button, the owner link and a text selection keep their own behavior, and Ctrl/Cmd+click or middle-click opens the project in a new tab. |
| useClipboardHookUsage | useClipboard - Share Link | A share card that copies its invite link with useClipboard: the Copy button reads "Copied" while isCopied is true, a screen reader hears "Link copied", and a second press restarts the reset timer. |
| CollapsibleHookUsage | useCollapsible - Custom Disclosure | Custom disclosure UI built directly with useCollapsible for headless open/close state. |
| CollapsibleSidePanelTrigger | useCollapsible - Side Panel Trigger | A separate button opens a side panel: useCollapsible gives the button its click and disclosure state, and the drawer the id the button points at. |
| useCollatorHookUsage | useCollator - Locale-aware Name Sort | A list of names sorted with the compare function from useCollator: accented and lowercase names land where a reader expects, and switching the provider locale to Swedish moves Å and Ö after Z. |
| useComboboxHookUsage | useCombobox - Assign To Field | An "Assign to" TextInput and a list of Item rows, with the field, listbox and option props from useCombobox spread onto them: typing filters a list of teammates, ArrowUp and ArrowDown move the active option while focus stays in the input, Enter picks it and Escape closes the list. |
| useContainerRevealHookUsage | useContainerReveal - Reveal-on-hover Row Actions | File rows keep their edit/delete actions hidden at rest and reveal them on hover or keyboard focus via useContainerReveal; the actions stay mounted and in the tab order. |
| useDirectionHookUsage | useDirection - Hook Usage | Demonstrates reading ambient text direction during render to draw a direction-aware canvas sparkline whose time axis runs from the logical inline start edge. |
| DragToSnapPointsCard | useDragToSnapPoints - Playing card on three places | A playing card that a sideways drag moves between three places: a slow release settles on the nearest, a quick flick carries to the next, and a release moving back returns where it started. |
| useFocusTrapHookUsage | useFocusTrap - Quick Edit Panel | A custom quick-edit panel, not built on Dialog, that traps focus with useFocusTrap: focusFirst moves focus to its field on open, Tab and Shift+Tab stay inside it, Escape closes it through onEscape, and closing returns focus to the Quick edit button. |
| useGridFocusHookUsage | useGridFocus - Color Swatch Grid | A color swatch picker in rows of eight with one Tab stop. |
| useHotkeysHookUsage | useHotkeys - Search and Help Shortcuts | Page shortcuts registered with useHotkeys: "/" focuses the search field and "?" opens the shortcut help, while typing either character in the field just types it. |
| HoverCardHookUsage | useHoverCard - Profile Preview | Custom profile preview using useHoverCard with direct trigger and render control. |
| useIconHookUsage | useIcon - Status Row | A custom status row that draws the semantic success, warning and error icons with useIcon. |
| useImageModeHookUsage | useImageMode - Photo Caption | A photo banner with a caption over the sky. |
| useIndicatorFocusRingHookUsage | useIndicatorFocusRing - Custom Checkbox Ring | Renders a custom checkbox backed by a visually hidden native input: spreads useIndicatorFocusRing focusProps onto the input container and wraps only CheckboxIndicator in the target ref so the focus ring hugs the indicator. |
| useInputContainerHookUsage | useInputContainer - Search Field Wrapper | A custom search field wrapper with a leading search icon, padding and a trailing Clear button. |
| useInputStatusIconHookUsage | useInputStatusIcon - Coupon Code Status | A custom bordered coupon-code input whose status affordance comes from useInputStatusIcon. |
| useInteractiveRoleHookUsage | useInteractiveRole - One Tile, Four Roles | A polymorphic Tile used four ways: with an href it renders as a link, with an onClick as a button, with neither as plain content, and placed as a Popover trigger it becomes the trigger button through context - the resolution order in one place. |
| useKeyboardHintHookUsage | useKeyboardHint - Arrow-key Hint | A custom five-star rating with one Tab stop calls useKeyboardHint directly: tabbing into it shows a "<- -> to navigate" hint, the first arrow press dismisses it, and tabbing back in does not show it again. |
| LayerHookUsage | useLayer - Anchored Layer | Low-level anchored overlay rendered with useLayer and a custom surface. |
| LightboxHookUsage | useLightbox - Gallery Grid | Photo gallery thumbnail grid using useLightbox for trigger props, keyboard navigation, and open state. |
| useLinkComponentHookUsage | useLinkComponent - Article Cards | A custom Article card renders its title link with the component useLinkComponent resolves: the as prop first, then the nearest LinkProvider, then a native anchor. |
| useLinkifyHookUsage | useLinkify - Links in a Comment Thread | Plain-text comments where useLinkify turns the URL and the email address into Links, and a custom pattern turns issue references like #123 into tracker links - the patterns option in action. |
| useListFocusHookUsage | useListFocus - Recent Files | A "Recent files" list of buttons with keyboard navigation from useListFocus: ArrowUp and ArrowDown move between rows, Home and End jump to the first and last row, focus wraps at the ends, and only one row is in the tab order. |
| useLocaleHookUsage | useLocale - Invoice Summary | An invoice summary that formats its date and amount with Intl using the locale from useLocale, so switching the provider from English to German changes "Nov 2, 2026" and "$1,234.50" to "2. Nov. 2026" and "1.234,50 $" with no second locale source. |
| useLongPressHookUsage | useLongPress - Touch & Right-Click Context Actions | Pairs useLongPress with a pointer contextmenu handler and an explicit Actions button on a document card, opening a contextual action panel positioned at the touch or cursor point. |
| useMergedRefsHookUsage | useMergedRefs - AutoGrowTextArea | An AutoGrowTextArea that forwards the caller's ref and also keeps its own ref to measure scrollHeight. |
| useMultiComboboxHookUsage | useMultiCombobox - Issue Labels | A Labels field built on useMultiCombobox: typing filters the labels, the arrow keys move the active option while focus stays in the field, Enter or a click toggles a label and the list stays open, and selected labels show as removable tokens above the field. |
| useOutlineFromDOMHookUsage | useOutlineFromDOM - Article | An article of headings and an Outline built from those headings through useOutlineFromDOM. |
| useOutlineFromMarkdownHookUsage | useOutlineFromMarkdown - Docs Article | A docs-style article with an Outline next to it, built from the same Markdown string through useOutlineFromMarkdown. |
| useOverflowHookUsage | useOverflow - Editor Toolbar | Resize the card: useOverflow moves the toolbar actions that do not fit into a More menu, and shows them again when the card gets wider. |
| useOverlayHookUsage | useOverlay - Product Quick View | A product card that is its own overlay container: useOverlay returns the ref and props to spread on the Card and a bottom strip to render once over the image. |
| PanDraggableBox | usePanGesture - A draggable box | The smallest pan example, in two forms side by side: the usePanGesture hook and the createPanGesture factory. |
| PanPlayingCard | usePanGesture - A playing card (advanced) | An advanced usePanGesture example: a playing card follows a drag, settles back on a gentle release and flies off on a quick flick, while a Discard button deals the next card from the keyboard and announces it. |
| PopoverHookUsage | usePopover - Quick Actions | Custom quick-actions popover using usePopover for trigger refs, ARIA attributes, and focus trapping. |
| usePowerSearchConfigHookUsage | usePowerSearchConfig - Filtered Directory Table | A people directory with a PowerSearch bar over a Table: typed field definitions feed usePowerSearchConfig, returning the search config and an applyFilters helper that updates Table rows. |
| usePressFeedbackHookUsage | usePressFeedback - Pressable Card | A Card made pressable with usePressFeedback: its marker and the interactionOverlayStyles backgroundImage overlay go straight on the Card, so a press darkens the card the way every Astryx pressable does; focusOutlineStyles.focusVisible gives it the shared Astryx focus ring for keyboard focus; and a click, Enter or Space flips it. |
| useScrollableAreaHookUsage | useScrollableArea - Activity Log Panel | A fixed-height Activity log panel whose entries scroll up and down. |
| useScrollLockHookUsage | useScrollLock - Full-screen Mobile Menu | A custom full-screen menu opened from a Menu button. |
| useScrollOverflowHookUsage | useScrollOverflow - Filter Strip Edge Fades | A row of active filters that scrolls sideways. |
| CarouselSnapPaging | useSnapPaging - Onboarding Pages | Onboarding cards in a Carousel with hasSnap={useSnapPaging()}: under a finger or a trackpad swipe, each flick moves one view and rests on a card's start edge. |
| useSpeechRecognitionHookUsage | useSpeechRecognition - Transcript | A headless useSpeechRecognition control. |
| useStreamingTextHookUsage | useStreamingText - Streaming Response | A chat-style reply card: while the response streams in bursts, useStreamingText reveals it steadily character by character; when streaming ends the full text snaps into place. |
| useSyntaxThemeHookUsage | useSyntaxTheme - Keyword color | The word const painted with the keyword color from useSyntaxTheme, inside the GitHub Light syntax theme. |
| ColumnResizeHookUsage | useTableColumnResize - Draggable Columns | A Table using useTableColumnResize. |
| useTableColumnSettingsStateHookUsage | useTableColumnSettingsState - Column Visibility Picker | A Table toolbar with a Columns menu of checkboxes: toggling Email updates active columns, Reset restores defaults, and the config is passed directly to useTableColumnSettings. |
| ColumnsVirtualizationHookUsage | useTableColumnsVirtualization - Wide Table | A Table with 121 columns: a pinned Sensor column and 120 monthly readings at fixed widths. |
| TableGroupedRowsTable | useTableGroupedRows - Collapsible Groups | A table grouped into collapsible sections with useTableGroupedRows. |
| InfiniteScrollHookUsage | useTableInfiniteScroll - Load More Products | A Table appends product batches automatically or through its Load more command. |
| TableRowExpansionTable | useTableRowExpansion - Order Details | Orders whose chevron (or right-click) opens a full-width detail panel listing the order's line items. |
| TableRowIndexTable | useTableRowIndex - Numbered Rows | A table with a prepended row-number column via useTableRowIndex. |
| TableRowStatusTable | useTableRowStatus - Semantic and Custom Markers | A job table using both row-status paths: status resolves themed semantic glyphs and tones, while color stays a custom paint choice with an optional caller-selected icon or the stable dot. |
| RowsVirtualizationHookUsage | useTableRowsVirtualization - Fixed Height Rows | A Table with 1,000 product rows inside a 320px-tall parent, which bounds its scroll area. |
| useTableSortableStateHookUsage | useTableSortableState - Multi-Sort Orders | Orders with no sort code of their own: useTableSortableState owns the sort state, returns the sorted orders, and hands useTableSortable a ready config. |
| StickyColumnsHookUsage | useTableStickyColumns - Pinned Columns | A Table using useTableStickyColumns to pin the Name column to the start edge and Status to the end edge. |
| TableTreeTable | useTableTreeData: Tree Table | A file-tree table built from nested data. |
| useThemeHookUsage | useTheme - Token Values | Read resolved theme token values with useTheme for non-CSS consumers like SVG charts. |
| useThemeNameHookUsage | useThemeName - Active theme | The name of the theme around the caller, read with useThemeName. |
| useToastHookUsage | useToast - Settings Saved | Shows a toast from the function useToast returns: a "Settings saved" confirmation with an Undo action, a uniqueID so pressing the button again replaces the toast instead of stacking another, and an error toast when the request fails. |
| useTranslatorHookUsage | useTranslator - Load More Footer | A "Load more" footer under a list that gets its button label and its "Showing 3 of 9" count from the function useTranslator returns, with app message keys supplied per locale through InternationalizationProvider, so switching the provider to French changes both strings. |
| useTreeFocusHookUsage | useTreeFocus - Keyboard File Tree | A custom file tree built from plain rows with tree roles. |
| useTruncationHookUsage | useTruncation - Tooltip on Cut-Off Text | A narrow table column shows the full path in a Tooltip only where useTruncation reports the text is cut off; the short path shows none. |
| useTypeaheadHookUsage | useTypeahead - Type to Focus a Country | A country list of buttons with useListFocus arrow keys and useTypeahead type-to-focus. |
| VisuallyHiddenShowcase | VisuallyHidden |  |
| VisuallyHiddenLiveRegion | VisuallyHidden - Live Region | useAnnounce speaks a visual-only state change to assistive technology; VisuallyHidden adds context the screen reader reads with the visible text. |
| VisuallyHiddenStructuralHeading | VisuallyHidden - Structural Heading | Give a visually implicit section an accessible name so screen-reader users can navigate to it. |
| VisuallyHiddenSupplementaryContext | VisuallyHidden - Supplementary Context | Stat cards whose trend arrows get screen-reader-only text, so a change like +12% is read as an increase from last month. |
| VStackShowcase | VStack | Demonstrates VStack arranging items vertically with different gaps. |
| VStackBasic | VStack - Basic | A heading and paragraphs stacked vertically with a consistent gap. |
| DrawerWidths | Width budget: pixels or any CSS length | Compare a numeric pixel width with rem and percentage lengths. |
| DrawerHeaderWithCloseButton | With close button | Pass onOpenChange to render a close button that calls it with false. |
| DrawerHeaderSubtitleEndContent | With subtitle and end content | Add a subtitle under the title and put a status, such as a Badge, in endContent. |



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
