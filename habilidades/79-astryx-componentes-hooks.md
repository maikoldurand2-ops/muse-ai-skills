# 79. Astryx — catálogo de componentes y hooks


> Adaptación para **Muse AI** preparada a partir de la documentación oficial «agent-ready» de Astryx, el sistema de diseño de Meta, extraída con su CLI oficial. El envoltorio está en español; el contenido técnico de la sección «Referencia completa» se reproduce íntegro de la fuente (en inglés, tal como lo entrega el CLI).


- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad

- **Fuente original:** https://astryx.atmeta.com · CLI `@astryxdesign/cli` v0.7.34 · código: https://github.com/meta/astryx

- **Licencia:** MIT (paquetes `@astryxdesign/cli` y `@astryxdesign/core`, v0.7.34)


## Qué hace


El catálogo completo de componentes de Astryx (nombre, import y descripción de uso, tal como lo lista el CLI en detalle compacto) y la lista completa de hooks por categoría, más un ejemplo íntegro de la ficha de un componente (Button) para saber qué devuelve `astryx component <Name>` antes de usarlo.


## Qué incluye


- Tabla completa de componentes: name, import y description (salida de `astryx component --list --detail compact`).
- Lista completa de hooks de `@astryxdesign/core` por categoría (`astryx hook --list`).
- Ejemplo íntegro de ficha de componente: Button (uso, accesibilidad y props).


## Cuándo usarla


Para elegir el componente correcto para cada parte de una página y para saber desde dónde importarlo; la ficha completa de props de un componente concreto se lee siempre en vivo con el CLI antes de usarlo.


## Requisitos y configuración


Proyecto con `@astryxdesign/core` instalado: el catálogo se lee desde el paquete. Comandos: `npx astryx component --list --detail compact`, `npx astryx component <Name>`, `npx astryx hook --list`, `npx astryx search <query>`.


## Flujo de trabajo


1. Buscar la pieza por necesidad (`npx astryx search <query>`) o en la tabla de esta skill.
2. Antes de usar un componente, leer su ficha completa: `npx astryx component <Name>` (props, accesibilidad, ejemplos).
3. Importar desde la ruta del catálogo (`@astryxdesign/core/<Name>`).
4. Para lógica reutilizable, revisar primero si ya existe un hook en la lista.


## Reglas de calidad


- Los nombres y APIs de Astryx difieren de otras librerías: el texto va en `label` en botones, badges, tokens y tabs; los booleanos empiezan con `is`/`has`; todo input toma `value` y `onChange`.
- Nunca adivinar props: la ficha del CLI es la fuente.


## Cómo usarla en Muse AI


1. Abre un chat o proyecto nuevo en Muse AI.

2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*

3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.

4. Pide la revisión final y la lista de lo verificado.


### Bloque de activación (copiar y pegar en Muse AI)


```text

A partir de ahora actúa con la habilidad "Astryx — catálogo de componentes y hooks".

Fuente de referencia: https://astryx.atmeta.com (Astryx, sistema de diseño de Meta; CLI @astryxdesign/cli v0.7.34).

Objetivo: El catálogo completo de componentes de Astryx (nombre, import y descripción de uso, tal como lo lista el CLI en detalle compacto) y la lista completa de hooks por categoría, más un ejemplo íntegro de la ficha de un componente (Button) para saber qué devuelve `astryx component <Name>` antes de usarlo.

Qué debes tener en cuenta:

- El catálogo de esta skill es la foto de la v0.7.34; para props exactas, `astryx component <Name>` en vivo.
- Datos densos se muestran como filas (Table, List/Item); Badge es solo para conteos.

Antes de empezar, pregúntame: qué proyecto es, si ya usa Astryx (o React con otro sistema) y qué pantalla o componente vamos a trabajar. Respóndeme siempre en español.

```


### Ejemplos de uso


- "Qué componente de Astryx uso para un panel lateral de detalle al hacer clic en una fila de tabla."
- "Lee la ficha de Button y arma el formulario de login con sus props reales."


## Referencia completa (contenido íntegro de la fuente)


### Catálogo de componentes (180)

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx component --list --detail compact`.

| name | import | description |
|---|---|---|
| AppShell | @astryxdesign/core/AppShell | AppShell is the page shell for an application. It provides slots for top navigation, side navigation, banners, and main content. Use it as the root wrapper for every page. It handles responsive mobile navigation and skip-to-content automatically. Configure side nav collapse on SideNav with its collapsible prop. |
| AspectRatio | @astryxdesign/core/AspectRatio | Maintains a fixed width-to-height ratio for its children as its container resizes. Use it for media containers like videos, images, thumbnails, or any content that needs consistent proportions. It takes its width from the container and derives its height from the ratio, so it needs an ancestor with a definite width. |
| Avatar | @astryxdesign/core/Avatar | Avatar represents a person or team with a profile photo, initials, or a default icon. Use it in comment headers, contact lists, chat messages, user cards, and anywhere you need to identify someone visually. |
| AvatarGroup | @astryxdesign/core/AvatarGroup | AvatarGroup displays multiple avatars in an overlapping row with an optional overflow indicator. Uses a compositional API: pass Avatar children directly so each avatar can carry its own props (status dots, click handlers, etc.). |
| AvatarGroupOverflow | @astryxdesign/core/AvatarGroup | AvatarGroupOverflow appears at the end of an AvatarGroup to summarize people who are not shown individually. Use it when a group is sliced to a small number of visible avatars but the hidden count still matters. |
| AvatarStatusDot | @astryxdesign/core/Avatar | Size-aware status indicator dot that reads avatar size from context and scales proportionally. Each variant pairs a colour with a distinct built-in shape (filled, ring, minus) so status is never conveyed by colour alone (WCAG 1.4.1). |
| Badge | @astryxdesign/core/Badge | Badge highlights a status or category at a glance. Use it sparingly: only when a value represents a distinct state (Active, Failed) or a grouping tag (Engineering, Design). Most metadata (dates, durations, counts, descriptions) should be plain description text, not badges. |
| Banner | @astryxdesign/core/Banner | Banner shows a persistent message at the top of a page or section. Use it for form errors, system updates, maintenance notices, or success confirmations that the user needs to see until they act on it. |
| Blockquote | @astryxdesign/core/Blockquote | A quotation block with a rule on its inline-start edge and secondary text color. Use to highlight quoted content, testimonials, or excerpts. The rule and padding are logical, so they move to the right edge in right-to-left locales. |
| BottomSheet | @astryxdesign/core/BottomSheet | A mobile touch surface for filters, actions, forms, and detail views that should rise from the bottom of the viewport. For a multi-step flow, give each step its own sheet and one state value that names the open step (see Replacing a sheet); open a second sheet over the first when a step should stay visible beneath it. |
| BottomSheetSwitcher | @astryxdesign/core/BottomSheet | Deprecated: write each step as its own BottomSheet with isOpen, controlled by one state value that names the open step. Closing the top sheet and opening the next in the same update, from a control inside the open step, runs the same replace handoff (see BottomSheet, Replacing a sheet), with no sheetId and no switcher; a step changed from a control outside the flow (a page control, or code after focus left the step) closes and opens with ordinary push and pop motion. BottomSheetSwitcher keeps working until a future minor release removes it: a flow used on its own behaves as released (with three fixes: a toast raised from a step renders above the flow and can be pressed, under reduced motion its steps follow the reduced-motion rule, and a step with a hasAutoFocus field opens on that field in every browser), and a flow stacked with other sheets is one level of the stack (it recedes and is blocked when covered, shares the one scrim, and stands down from dismissal while covered). Modal and hasScrim={false} flows migrate the same way. Set activeSheet to a nested BottomSheet's sheetId to open or switch steps, and to null to close. |
| BreadcrumbItem | @astryxdesign/core/Breadcrumbs | BreadcrumbItem represents one destination, action, current location, or sibling-menu trigger inside a Breadcrumbs trail. |
| Breadcrumbs | @astryxdesign/core/Breadcrumbs | Breadcrumbs show a trail of links from the root to the current page. Use them at the top of detail pages, settings panels, or anywhere the user needs to see where they are and navigate back up. |
| Button | @astryxdesign/core/Button | Button triggers an action when clicked. Use it for form submissions, confirmations, navigation, or any interaction that needs a clear call to action. |
| ButtonGroup | @astryxdesign/core/ButtonGroup | ButtonGroup joins related actions into a single connected control. Use it when multiple buttons represent related choices or operations that belong together visually, like copy/cut/paste, or undo/redo. |
| IconButton | @astryxdesign/core/IconButton | A button that shows only an icon with no visible text. Use IconButton in toolbars, table rows, and compact UI where space is tight and the icon is universally understood. |
| ToggleButton | @astryxdesign/core/ToggleButton | ToggleButton switches between selected and unselected states to represent a persistent on/off choice. Use it standalone for binary actions like bold, mute, or favorite, or inside a ToggleButtonGroup for single-select or multi-select toolbar controls. |
| ToggleButtonGroup | @astryxdesign/core/ToggleButton | Groups toggle buttons for exclusive (single) or multi-select behavior. Uses discriminated union on type for type-safe value/onChange. Under the touch presentation a press tracks like a menu: press a toggle and slide across the others, and the highlight follows. Only the toggle you lift on toggles, and lifting outside the group toggles nothing. With a finger, each toggle's target grows toward 44 px, without the toggles growing: half the gap between toggles, and the end toggles keep their room outward. A visible box of another control under the finger, inside the same container as the group, wins, unless that control holds the group or the browser does not hit-test it (one styled `pointer-events: none`, one in an `inert` subtree, or one inside a shadow root that does not hold the group, or inside an iframe). |
| Calendar | @astryxdesign/core/Calendar | Calendar lets the user pick a date or date range from a month grid. Use it in booking flows, scheduling UIs, date filters, or anywhere the user needs to see surrounding dates for context. |
| Card | @astryxdesign/core/Card | Card is a bordered container for discrete, self-contained items: things you could reorder, remove, or interact with independently. It is flat by default; raise it with elevation. Cards are NOT the default layout tool. Most content groups don't need a container at all; spacing and alignment create visual grouping naturally. Only reach for a Card when items need clear interaction boundaries or visual comparison in a grid. |
| ClickableCard | @astryxdesign/core/ClickableCard | An interactive card for navigation or action targets. Nested interactive elements work independently. |
| SelectableCard | @astryxdesign/core/SelectableCard | A card that toggles between selected and unselected states with an accent border. For navigation use ClickableCard. |
| Carousel | @astryxdesign/core/Carousel | Carousel scrolls a row of items horizontally when they overflow the available width. Use it for card grids, image galleries, product lists, or any set of items that should be browsable without taking up the full page. |
| ChatComposer | @astryxdesign/core/Chat | ChatComposer is the message-entry shell for a chat surface. It coordinates a controlled or uncontrolled draft, provides a default token-capable input and send/stop action, and arranges optional drawer, header, footer, and status content. Custom inputs and send controls can join the same value, submission, disabled, stop, and focus contract through useChatComposerContext(). |
| ChatComposerDrawer | @astryxdesign/core/Chat | Use ChatComposerDrawer in the ChatComposer drawer slot for supplementary content such as attachments, context chips, or previews. Provide count only when people should be able to collapse that content. |
| ChatComposerInput | @astryxdesign/core/Chat | Pass ChatComposerInput to ChatComposer's input slot when the draft needs trigger menus, inline tokens, history recall, dictation insertion, or file intake. |
| ChatDictationButton | @astryxdesign/core/Chat | ChatDictationButton is a toggle button that starts and stops voice dictation inside a chat composer. It pairs with useChatDictation to show a microphone icon when idle and animated frequency bars when listening. Place it in the sendActions slot of ChatComposer. |
| ChatLayout | @astryxdesign/core/Chat | ChatLayout is the layout shell for full-page chat interfaces. It renders messages in normal page flow and docks the composer to the bottom with a frosted glass blur layer. Set the density prop to control spacing; it defaults to balanced. Use it to wrap ChatMessageList and ChatComposer for a complete chat experience with built-in auto-scroll and a scroll-to-bottom button. |
| ChatLayoutScrollButton | @astryxdesign/core/Chat | Floating scroll-to-bottom button that appears when the user scrolls away from the latest messages. It fades in as a compact icon button and expands to show a label when new messages arrive. ChatLayout renders this by default: pass a custom element to the scrollButton prop to override, or null to hide it entirely. |
| ChatMessage | @astryxdesign/core/Chat | Sender context wrapper: handles avatar, name, metadata, and alignment based on sender role. |
| ChatMessageBubble | @astryxdesign/core/Chat | Styled content container for the chat "bubble." Reads sender from parent ChatMessage context to auto-style the background. Use filled for standard messages and ghost when content needs alignment without a visible boundary. Supports name/metadata slots aligned with bubble padding, and multi-bubble grouping via the group prop for consecutive messages from the same sender. |
| ChatMessageList | @astryxdesign/core/Chat | Presentational message container with density context and infinite scroll support. Provides role="log" with aria-live="polite" for accessibility. A flex spacer pushes messages to the bottom when the list isn't full; set align="top" to start messages at the top instead. |
| ChatMessageMetadata | @astryxdesign/core/Chat | Place ChatMessageMetadata below a message or in the last ChatMessageBubble metadata slot to show a timestamp, footer content, and optional delivery status. Non-rendering scalar slots (booleans and empty strings) create no separator; numeric zero remains visible. Composite React content remains caller-owned. |
| ChatSendButton | @astryxdesign/core/Chat | Use ChatSendButton as ChatComposer's send control when the action should switch between sending and stopping. Inside ChatComposer it reads readiness, streaming state, and action callbacks from context; standalone usage supplies those values explicitly. |
| ChatSystemMessage | @astryxdesign/core/Chat | Use ChatSystemMessage for concise, non-sender content inside a chat transcript. Choose the default variant for factual status notices and the divider variant for date or section breaks. Long default content wraps within the available width. It carries no live role: inside a ChatMessageList, the log announces new notices. The divider branch includes a labelled separator. |
| ChatTokenizedText | @astryxdesign/core/Chat | Use ChatTokenizedText inside a chat message when stored plain text contains serialized token values that should be projected as inline badges or caller-rendered token content. Unmatched text is preserved exactly and empty token values are ignored so rendering always finishes. |
| ChatToolCalls | @astryxdesign/core/Chat | ChatToolCalls displays tool or function call invocations from an LLM response. Pass an array of calls and the component handles the rest: a single call renders inline, while multiple calls collapse into a summary with the latest call visible at the surface. Use it anywhere an AI agent shows what actions it took. |
| CheckboxInput | @astryxdesign/core/CheckboxInput | CheckboxInput toggles a single on/off value. Use it for settings like "Enable notifications", terms acceptance, or opt-in choices. For multiple checkboxes in a group, use CheckboxList instead. |
| CheckboxList | @astryxdesign/core/CheckboxList | CheckboxList shows a small group of checkboxes so users can turn several options on or off at once. Place it in settings pages, filter panels, or forms where every choice should be visible without scrolling. For a single standalone checkbox (like "I agree to the terms"), use CheckboxInput instead. If only one option can be picked, use RadioList. If the list is long enough to need searching or scrolling, use MultiSelector instead. |
| CheckboxListItem | @astryxdesign/core/CheckboxList | Individual checkbox item with label, description, and end content slot. Works in collection mode (inside a CheckboxList with a value array) or standalone mode (inside List, or inside a CheckboxList without value, such as a select-all item). On a touch screen (a coarse primary pointer), a toggleable row is one press target: a touch on the label, the description or the box itself shows the pressed state on the row and its checkbox together. Where the primary pointer is fine, the box keeps its own press. |
| Citation | @astryxdesign/core/Citation | Citations display inline references to external sources. Use them to attribute information within AI-generated responses, articles, or anywhere provenance and source links are needed. |
| Code | @astryxdesign/core/Code | Code marks short inline references such as function names, variables, file paths, and command-line flags. Use CodeBlock for standalone or multi-line snippets. |
| CodeBlock | @astryxdesign/core/CodeBlock | CodeBlock renders syntax-highlighted code with line numbers, a copy button, and optional collapsible sections. Use CodeBlock for multi-line snippets like source files, terminal commands, and configuration examples. Use Code for inline references to function names, variables, or CLI flags within body text. |
| CodeDiff | @astryxdesign/core/CodeDiff | Read-only, syntax-highlighted diff of one file for code review surfaces. Renders a file header (path, Added/Deleted/Renamed token, +/− line counts, an endContent slot, and an optional disclosure) over the file's hunks in unified or split (side-by-side) view. Every code and diff-marking colour in the hunk area (code tokens, row tints, line numbers, change glyphs and bars, hunk headers, and inline change marks) comes from the CodeBlock syntax-theme slots, so a syntax theme styles CodeDiff and a CodeBlock with isDiff alike. Borders use the border colour and annotation rows use page colours. Going from one syntax theme to another repaints the rows without a remount; adding or removing syntaxTheme remounts them and their annotation content. renderLineAnnotation adds a full-width row under any line (for review comments) and onLineNumberClick turns line numbers into buttons. Pass the file as one source: its two versions, {before, after} (null for the side of an added or deleted file), or one file's unified diff, the text git diff prints, {patch}; each with an optional path and oldPath. CodeDiff diffs again only when a source field changes. For a whole git diff, splitUnifiedDiff(text) returns one entry per file, a source as it stands, with its kind of change and +/− line counts. Display options cover how a change is marked (classic +/− glyphs, bars, or none), whether changed rows are tinted, and word- or character-level highlighting of what changed inside each removed/added line pair. Each changed line carries a visually hidden "Added"/"Removed" label, so the change reads without colour in every mode. Unwrapped, line numbers and change indicators stay pinned while the code scrolls; in split view each side is its own scroller, so the split stays fixed at half and half, the sides scroll sideways in lockstep, and a row is as tall as its taller side. While a split pane's code overflows sideways, its sideways overscroll is contained, so a trackpad neither swipes the browser back nor scrolls the page sideways from that pane. In right-to-left pages the hunk area stays left-to-right, like a code editor: annotation content reads in the page direction, and annotation rows scroll with the code. When two texts differ too much to compare line by line within a bounded amount of work, CodeDiff lists every old line as removed and every new line as added. CodeDiff folds those lines behind a "Large change: N lines" row, where N counts the block's removed plus added lines, with a Show full diff button. A file with more than 2,000 other changed lines starts folded the same way, because every row costs render time. Its line diff is still there when the reader opens it. A fold opens by itself when a line it would hide has an annotation, so no review comment is hidden. Rows are plain DOM with no virtualization: collapse or window very large files. |
| Collapsible | @astryxdesign/core/Collapsible | Collapsible hides and reveals content behind a trigger button. Use it in settings panels, FAQ pages, or detail views to keep the page scannable while letting users drill into sections they care about. Wrap multiple collapsibles in CollapsibleGroup for accordion behavior. For custom collapsible components, use the `useCollapsible` hook directly (`npx astryx hook useCollapsible`). |
| CollapsibleGroup | @astryxdesign/core/Collapsible | Coordinates multiple Collapsible instances so only one (single mode) or any number (multiple mode) can be open at a time. Renders no wrapper DOM element unless dividers are enabled. |
| CommandPalette | @astryxdesign/core/CommandPalette | CommandPalette is a searchable dialog for quick access to commands, navigation, and actions. Use it as a keyboard-driven launcher powered by SearchSource for filtering and selection. |
| CommandPaletteEmpty | @astryxdesign/core/CommandPalette | Empty state display for the results area. CommandPalette renders it automatically when a search returns no results, or when there is no query and bootstrap() returns nothing. |
| CommandPaletteFooter | @astryxdesign/core/CommandPalette | CommandPalette renders CommandPaletteFooter automatically. Pass a CommandPaletteFooter to the footer slot only when replacing the default guidance. |
| CommandPaletteGroup | @astryxdesign/core/CommandPalette | Visual grouping with a heading label. Place inside CommandPaletteList. |
| CommandPaletteInput | @astryxdesign/core/CommandPalette | Use CommandPaletteInput inside CommandPalette for a popup-backed command query, or as an independent search field when no result popup is present. |
| CommandPaletteItem | @astryxdesign/core/CommandPalette | Use CommandPaletteItem for one non-interactive result row inside CommandPaletteList or CommandPaletteGroup. CommandPalette owns the composite keyboard model; standalone items expose only their explicit visual state and pointer activation. |
| CommandPaletteList | @astryxdesign/core/CommandPalette | Scrollable results container. Renders as a listbox standalone, and inside CommandPalette while selectable results exist. Contains CommandPaletteItem and CommandPaletteGroup children. |
| CommentPin | @astryxdesign/core/CommentPin | Use CommentPin as the interactive anchor for comments attached to images, documents, canvases, table regions, or content margins. Pass the distinct participants (lead first), the total number of threads the host grouped at that anchor, and how many of them are unread. The component intentionally has no coordinates, anchor IDs, thread IDs, clustering algorithm, resolved state, or popover: those stay with the product so the same marker can sit over transformed media or in normal document layout. Render a pin only for discussion that should show; to hide resolved threads, stop rendering their pins. Participant Avatars and the overflow circle suppress their own tooltips and interaction; the pin is the only button and its label is the complete action name. |
| ContextMenu | @astryxdesign/core/ContextMenu | A right-click context menu that appears at the cursor position. Use to provide contextual actions for specific elements or regions without cluttering the UI with visible buttons. |
| DateInput | @astryxdesign/core/DateInput | DateInput lets the user type or pick a date from a calendar popover. Use it for scheduling, deadlines, booking dates, or any form field that needs a specific calendar date. |
| DateRangeInput | @astryxdesign/core/DateRangeInput | DateRangeInput lets users select a start and end date from a dual-month calendar popover, or from a bottom sheet of scrolling months on a phone or a tablet. Use it for filtering data by time period, report generation, analytics dashboards, and booking flows. |
| DateTimeInput | @astryxdesign/core/DateTimeInput | DateTimeInput combines date and time selection in one field. With presentation="adaptive-native" (the default), mouse/trackpad devices use Astryx typed fields and popovers, while coarse-pointer devices use browser/OS date and time controls in the same two-segment field. presentation="native" uses both native controls on every pointer; presentation="adaptive-bottom-sheet" keeps Astryx's own surfaces - pointer fields on fine pointers and the coordinated Date/Time bottom sheet on coarse pointers; "popover" and "bottom-sheet" force one Astryx surface on every pointer. The closed segments stay side by side when at least 400px is available and wrap into full-width rows below 400px, independent of viewport width. Use it for scheduling, event creation, deadline setting, or any form field that needs a specific datetime. |
| AlertDialog | @astryxdesign/core/AlertDialog | AlertDialog asks the user to confirm a destructive or irreversible action before it happens. Use it for things like deleting content, revoking access, or discarding unsaved changes. |
| Dialog | @astryxdesign/core/Dialog | Dialog displays a modal overlay that blocks interaction with the page until the user responds. Use it for delete confirmations, edit forms, terms acceptance, or any decision that should not be skipped. |
| DialogHeader | @astryxdesign/core/Dialog | Use DialogHeader to give a dialog a labelled title area and optional close control. |
| Divider | @astryxdesign/core/Divider | A visual separator that divides content into distinct sections. Use to create clear boundaries between groups of related content, or to demarcate interactive regions within a layout. |
| Drawer | @astryxdesign/core/Drawer | A side panel that floats above page content for inspectors and detail views: the "click a table row, see its details" pattern. Unlike a docked panel it overlays the layout instead of reflowing it. Works on desktop and touch: the width budget applies on desktop and the panel preserves a 56px page reveal at 640px and below without exceeding the width budget. Escape closes the drawer (unless purpose is required) and focus returns to the element that opened it. Entry/exit slide animation respects prefers-reduced-motion. On a phone or tablet (a coarse primary pointer), a tap or a drag that lands while the drawer is still sliding in reaches nothing (for a drawer without a scrim, only one on the panel: the page stays live), and the drawer finishes sliding in; keys and assistive technology stay live, and a mouse or a trackpad still clicks: at once when it was the last pointer used, otherwise once it moves. Stacking contract: sibling drawers stack last-opened on top, Escape closes only the topmost, and closing peels innermost-first; render them as siblings, never nested. |
| DrawerHeader | @astryxdesign/core/Drawer | Compose DrawerHeader in the header slot of a Layout inside the Drawer, as DialogHeader is composed in Dialog, for a title row and, when you pass onOpenChange, a close button. The Layout keeps the header on the drawer inset instead of padding it twice. Drawer renders no close button of its own. Unlike DialogHeader it does not take focus on open (Drawer uses data-autofocus) and does not name the drawer (Drawer label does). |
| DropdownMenu | @astryxdesign/core/DropdownMenu | A dropdown menu that displays a list of actionable items in a popup triggered by a button. Use to present action options as a next step in a process, or to offer contextual actions without cluttering the interface. Like the menus of macOS and iOS, the row under the pointer when it is released is the row that acts, the highlight follows a held mouse or finger, in the anchored popover a mouse opens it on press and can drag straight into it, and a finger held on the trigger opens it with the finger down. The bottom-sheet presentation opens on a click (Enter or Space on the trigger). |
| DropdownMenuCheckboxItem | @astryxdesign/core/DropdownMenu | An independently checkable option inside DropdownMenu. The row owns menuitemcheckbox semantics while the shared Indicator supplies decorative checkbox paint. |
| DropdownMenuDivider | @astryxdesign/core/DropdownMenu | A horizontal rule separating groups of rows in a compound menu. Renders role="separator", so it is never a stop in the arrow-key order. The data-driven equivalent is the `{type: "divider"}` entry in `items`; in the anchored popover both modes render this component, so they look and theme identically. The bottom-sheet presentation draws its own plain divider, which the spacing and theme target of this component do not reach. Host attributes and DOM handlers (id, data-*, aria-*) reach the separator; its role and orientation stay component-owned. |
| DropdownMenuGroup | @astryxdesign/core/DropdownMenu | Use DropdownMenuGroup to give related compound-menu rows one visible and programmatic name. Use an untitled group only when a separate name would not help people understand the rows. |
| DropdownMenuItem | @astryxdesign/core/DropdownMenu | Use DropdownMenuItem inside DropdownMenu compound mode for one action or destination. Keep label, description, icon, and endContent non-interactive; controls belong in separate rows or the menu header/footer. |
| DropdownMenuRadioGroup | @astryxdesign/core/DropdownMenu | Use DropdownMenuRadioGroup inside compound-mode DropdownMenu when several commands represent one mutually exclusive choice. Keep value in caller state, provide a concise accessible label, and render each choice as DropdownMenuRadioItem. |
| DropdownMenuRadioItem | @astryxdesign/core/DropdownMenu | A single option in a DropdownMenuRadioGroup (role="menuitemradio"). Must be used inside a DropdownMenuRadioGroup. |
| DropdownMenuSubMenu | @astryxdesign/core/DropdownMenu | A single menu row that reveals a nested flyout of its own items. The row adopts DropdownMenuItem semantics (label / icon / description / isDisabled); its children become the flyout content. Opens inline-end with viewport auto-flip; Right/Enter/Space opens and focuses the first item, Left/Escape closes and returns focus to the trigger (Right/Left swap in RTL). On a phone (a coarse pointer, decided when the menu opened) the row drills in instead: its rows replace the menu's rows in the same box, led by a Back row named "Back to <parent>", and Back, Escape or the close arrow (ArrowLeft; ArrowRight in right-to-left) return to the row. Host attributes and DOM event handlers (aria-*, data-*, id) reach the trigger row, the element carrying role="menuitem" and aria-haspopup="menu"; a caller's handlers run after the row's own, except for the keys that open the flyout (the open arrow, Enter, Space) and a click on a disabled row. For data-driven menus, give a menu item a nested `items` array instead of using this component directly. |
| EmptyState | @astryxdesign/core/EmptyState | EmptyState shows a placeholder when a content area has no data. Use it for empty lists, zero search results, first-time setups, or cleared inboxes. Always include a title and a next step so the user is not stuck. |
| Field | @astryxdesign/core/Field | Field is a low-level wrapper for custom, native, or third-party controls that do not already provide field label, description, and status UI. Use it when you need the Field shell around a control you own; use styled Astryx inputs like TextInput, Typeahead, and Select directly when they already expose label, description, and validation props. |
| FieldLabel | @astryxdesign/core/Field | Standalone label group for one control or a caller-labelled group, with optional supporting text, optionality indicators, icon, and tooltip. |
| FieldStatus | @astryxdesign/core/FieldStatus | FieldStatus renders validation feedback for fields and field-like controls. Use it directly for custom controls that need the same error, warning, or success presentation as Field. |
| InputGroup | @astryxdesign/core/InputGroup | InputGroup connects an input with prefix/suffix addons in a single visual unit. Use it for URL fields, currency inputs, search fields with action buttons, or any input that needs contextual decorations. |
| InputGroupText | @astryxdesign/core/InputGroup | Use InputGroupText inside InputGroup for a short fixed prefix or suffix, such as a currency symbol, a protocol, or a unit, or for a decorative icon. It is plain text, not a control, and it is not part of the input's accessible name. |
| FileInput | @astryxdesign/core/FileInput | FileInput provides file upload with optional drag-and-drop support. Use it for single or multiple file selection with built-in validation for file type, size, and count. Pair with validation status for upload feedback. |
| Heading | @astryxdesign/core/Heading | Semantic heading component that renders h1-h6 elements with themed styling, themed sizing via type scale tokens, and line-clamp truncation. |
| HoverCard | @astryxdesign/core/HoverCard | HoverCard shows additional information when the user hovers or focuses a trigger element. Use it for profile cards, link summaries, or inline definitions where the user needs more context without navigating away. |
| Icon | @astryxdesign/core/Icon | Icons are small visual symbols that represent actions, objects, or concepts. They improve scannability and reinforce meaning alongside text. Supports both direct SVG components and built-in meanings that adapt to the active theme. |
| InfoTip | @astryxdesign/core/InfoTip | An info icon that reveals help: a small "i" button. Hover and keyboard focus preview the help, and a click, tap, Enter, or Space pins it open until Escape, a second press, a press outside, or focus leaving. Use it next to labels, values, and metrics for permission notes, metric definitions, and field help. Its value over hand-composing Icon inside Tooltip is the pre-wired accessible trigger: a real button with an aria-label, Tab-reachable, tooltip on hover AND focus AND tap, and Escape dismissal. It follows the toggletip pattern: the button reports `aria-expanded="true"` while the help is pinned, and a screen reader hears the help once when it pins. Host `data-*` attributes reach the button; its name and disclosure attributes stay component-owned. |
| Item | @astryxdesign/core/Item | A single, flexible item primitive that unifies the "start content + label + description + end content" pattern across Astryx. Use it wherever you need a structured row: dropdown menus, selectors, contact lists, notifications, file browsers, and activity feeds. |
| Kbd | @astryxdesign/core/Kbd | Renders a keyboard shortcut as styled key badges. Use Kbd in menus and help text to show key combinations; in a Tooltip, write the shortcut as text. |
| Center | @astryxdesign/core/Center | Center aligns content to the middle of its container. Use it for empty states, loading screens, login forms, or any content that should sit in the center of the available space. |
| FormLayout | @astryxdesign/core/FormLayout | A layout container that arranges form fields with consistent spacing and direction. FormLayout handles where fields go, not state or submission. Wrap it in a native <form> for that; <form> has no Astryx replacement, so it stays a plain element. Supports vertical (default), horizontal, and horizontal-labels directions, and can be nested to mix them. |
| Grid | @astryxdesign/core/Grid | A CSS grid layout container for arranging children in rows and columns. Use Grid for card galleries, dashboards, and any multi-column layout. For columns that reflow on small screens, use `columns={{minWidth, max}}`; a numeric `columns` is exactly N columns at every width and never reflows. |
| GridSpan | @astryxdesign/core/Grid | Grid item that spans multiple columns or rows. |
| HStack | @astryxdesign/core/HStack | Horizontal stack that arranges items along the inline axis: left to right in LTR, right to left in RTL. Supports polymorphic rendering. |
| Layout | @astryxdesign/core/Layout | Layout is a general five-slot primitive for arranging header, start, content, end, and footer regions within a page or bounded container. AppShell owns the page shell and app-wide navigation behavior; use HStack or VStack for simple directional stacking. |
| LayoutContent | @astryxdesign/core/Layout | Scrollable main content area. |
| LayoutFooter | @astryxdesign/core/Layout | Bottom bar for action bars, pagination, and status bars. |
| LayoutHeader | @astryxdesign/core/Layout | Top bar for page titles, app bars, and toolbars. |
| LayoutPanel | @astryxdesign/core/Layout | Sidebar for navigation, settings, or inspector panels. |
| Section | @astryxdesign/core/Section | Section is the correct way to create page regions and group related content on a page. Use it for settings groups, form sections, sidebar areas, or any time you need visual separation between parts of a page. If you are tempted to use a Card for a page section, use Section instead. Placed directly in a padded container (Card, Dialog, a parent Section), a Section reaches that container's inline edges, and its block edges when it is the first or last child. |
| Stack | @astryxdesign/core/Stack | Stack arranges items in a row or column with consistent spacing. Use the gap prop to control the space between items. |
| VStack | @astryxdesign/core/VStack | Vertical stack for arranging items top-to-bottom. Supports polymorphic rendering. |
| Lightbox | @astryxdesign/core/Lightbox | A fullscreen overlay for viewing images and videos at full resolution. Supports single-item and gallery modes with prev/next navigation and swiping, optional zoom and pan for images, and native video controls. |
| Link | @astryxdesign/core/Link | A styled anchor for inline and standalone text navigation. Supports external links, underline variants, tooltips, and custom link components for router integration. Use it for navigating between pages or to external URLs. |
| List | @astryxdesign/core/List | A vertical collection of items with consistent spacing, dividers, and optional markers. Supports headers, icons, avatars, badges, and interactive items with click or link behavior. Use it to display ordered or unordered groups of related content. |
| ListItem | @astryxdesign/core/List | List item with label, description, start/end content slots, and interactive patterns. |
| ListInput | @astryxdesign/core/ListInput | ListInput edits a compact, ordered collection of records with consistent fields, built-in add and remove actions, and optional reordering. Standard Astryx controls rendered in its columns inherit the medium control size so inputs align with the Add, remove, reorder, and validation affordances; an explicit field size still takes precedence. Pointer activation measures Add before pointer-down blur or validation can change layout, then keeps it at that viewport position by adjusting available vertical scroll containers from nearest to outermost. The correction is interaction-scoped and rechecked for one animation frame without persistent scroll or resize observation. With an animatedLayout handle, an added record enters, a removed record collapses in place, and the records after it glide, on the same shared layout motion as List; without one the list changes at once. Motion never delays onChange, focus handoff, or the announcement. An add or a removal is announced once the value you pass back applies it: the added key is in value, or the removed key is gone. It then moves focus, unless the user has moved focus to another element in the document that holds the list since; inside a shadow root, a move between its own controls is not seen. Your value may order or replace the other records. Each change waits on its own record, so changes that you apply later, in any order, are each announced. A change you refuse is not announced and moves no focus. Use it for lists with fewer than seven records and up to three simple fields per record, such as guests, travelers, or tag options. Use a Table for larger collections and a card or step-based form when records need many, complex, or inconsistent fields. |
| Markdown | @astryxdesign/core/Markdown | Renders a markdown string as Astryx-styled components. Use Markdown for user-generated content, AI responses, and documentation; it handles headings, lists, tables, code blocks, and citations with consistent styling. |
| MetadataList | @astryxdesign/core/MetadataList | MetadataList displays key-value pairs for object attributes like quality, condition, and status, in a structured layout. Use it for detail panels, settings summaries, and record information. |
| MetadataListItem | @astryxdesign/core/MetadataList | A single labeled metadata value within a MetadataList. |
| MoreMenu | @astryxdesign/core/MoreMenu | MoreMenu is a three-dot button that opens a list of actions. Use it for secondary actions that don't need to be always visible, like in table rows, card headers, or toolbars. Host `data-*` attributes reach the trigger button; its accessible name, `id`, and menu disclosure attributes stay component-owned. |
| MobileNav | @astryxdesign/core/MobileNav | A slide-out drawer for mobile navigation. MobileNav is the mobile counterpart to SideNav and accepts the same children. Use it on narrow viewports where a persistent sidebar is not practical. Inside AppShell, use MobileNavToggle as the trigger; it reads state from context automatically. |
| NavIcon | @astryxdesign/core/NavIcon | NavIcon is a circular icon container with an accent-colored background. Use it in navigation headers such as TopNavHeading and SideNavHeading to visually identify a section or application. |
| SideNav | @astryxdesign/core/SideNav | A sidebar navigation component for organizing application pages with sections, nested items, and icons. Use SideNav as the primary navigation when an app has 5 or more destinations or requires hierarchical grouping. |
| SideNavCollapseButton | @astryxdesign/core/SideNav | Toggle button for sidenav collapse. Place inside SideNav (reads context automatically) or outside it (hand the same controlled collapsible config to both). Renders as an icon-only ghost button, named by its action or by `label`. It reports the rail state with `aria-expanded`, and when it reads the enclosing SideNav or a `handleRef` it names the rail with `aria-controls`. |
| SideNavHeading | @astryxdesign/core/SideNav | Product/suite/account heading with smart interaction boundary logic for links and a menu popover. |
| SideNavItem | @astryxdesign/core/SideNav | Navigation item with icon, selected state, optional end content, and nesting support via children. |
| SideNavSection | @astryxdesign/core/SideNav | Section grouping with an optional title, subtitle, and end content. |
| TopNav | @astryxdesign/core/TopNav | TopNav is a horizontal navigation bar for product-level navigation in application headers. Use TopNav for 5 or fewer always-visible navigation items, or minimal navigation paired with search and controls. For complex navigation hierarchies, use a sidebar; to filter content, use tabs or filter buttons instead. |
| TopNavHeading | @astryxdesign/core/TopNav | Product/suite/account heading for the TopNav heading slot. Supports smart interaction boundary logic: logo, heading text, superheading/subheading with independent links, and an optional menu popover with automatic chevron indicator. |
| TopNavItem | @astryxdesign/core/TopNav | Navigation link item for use in TopNav startContent: renders as an anchor with hover and selected states. With onClick and no href it is an action that behaves as a button. |
| TopNavMegaMenu | @astryxdesign/core/TopNav | Navigation item that displays a wide mega menu panel (up to 960px) on hover. The panel opens below the navigation bar, aligned to the start, center or end of the trigger's TopNav slot. Uses a slots API with items and featured props. TopNavMegaMenuItem renders itself in both desktop and mobile drawer modes. Supports inline collapsible drawer via render mode context. |
| TopNavMegaMenuFeaturedCard | @astryxdesign/core/TopNav | Standard featured card for the TopNavMegaMenu featured slot. Provides a consistent card with optional image, title, description, and CTA link. |
| TopNavMegaMenuItem | @astryxdesign/core/TopNav | An individual item inside an TopNavMegaMenu. Renders itself in both desktop (popover grid) and mobile drawer modes via render mode context. |
| TopNavMenu | @astryxdesign/core/TopNav | Navigation item that displays a hover-triggered popover menu with rich items containing an icon, title, and optional description. |
| NumberInput | @astryxdesign/core/NumberInput | A form input for numeric values with built-in validation, min/max constraints, and step controls. Use NumberInput for quantities, measurements, percentages, and similar inputs. |
| Outline | @astryxdesign/core/Outline | A table-of-contents sidebar for documentation pages, help centers, wikis, and long settings pages. Use it for navigation within a single page, not for app routes. Features a sliding indicator track that animates to the active heading. Each link is in the normal Tab order, and Enter/Space activate. |
| OverflowList | @astryxdesign/core/OverflowList | A horizontal list that automatically hides items when they exceed the available width. Use OverflowList for breadcrumbs, toolbars, tag lists, or any row that needs to collapse gracefully at smaller sizes. |
| Overlay | @astryxdesign/core/Overlay | Overlay layers action or supporting content over media, cards, video, or other bounded surfaces with an optional scrim and reveal behavior. Host attributes and DOM handlers (id, data-*, aria-*) reach the root element. |
| Pagination | @astryxdesign/core/Pagination | Pagination lets users step through pages of content. Place it below a table, list, or card grid so users can move forward and backward through results. Pick a variant to match the context: numbered pages for data tables, a count for large lists, compact for tight spaces, or dots for carousels. |
| Popover | @astryxdesign/core/Popover | A click-triggered overlay anchored to a button or trigger element. Use it for secondary actions, inline confirmations, or supplementary information that does not warrant a full dialog. For hover previews use HoverCard, for brief helper text use Tooltip. Under a finger (a coarse primary pointer), it is presented like a native popover: it grows out of its trigger and shrinks back into it on the theme's motion tokens; with reduced motion it cross-fades, opacity only, in 200 ms or less. |
| PowerSearch | @astryxdesign/core/PowerSearch | PowerSearch is a structured filter bar where each token represents a field, operator, and value. Use it for complex multi-dimensional filtering when users need to combine multiple search criteria. For simple single-field search, use a text input instead. Host `data-*` attributes, `data-testid` included, reach the primary control: the combobox input in the popover presentation and the trigger button in the sheet presentation. The exported `PowerSearchToken` and `PowerSearchFilterEditor`, which a `components.Token` or `components.Editor` override can render, pass them to the token and the editor root. |
| ProgressBar | @astryxdesign/core/ProgressBar | A horizontal bar showing the completion progress of a task. Use it for operations where the duration is known, or as an animated indicator when progress can't be calculated. Supports semantic color variants, value labels, and custom formatting. |
| RadioList | @astryxdesign/core/RadioList | A group of options where only one can be selected at a time. All options are visible at once, making it easy to compare choices. Use it when users need to pick one option from a small set. |
| RadioListItem | @astryxdesign/core/RadioList | Individual radio item with label, description, and content slots. Under a coarse pointer an enabled option's target grows toward 44 px through an invisible hit area. It never shrinks below the row, takes half the gap toward the next option, and the row keeps its size. A tap on another control's visible box inside the same container as this one goes to that control, unless that control holds this one or the browser does not hit-test it (one styled `pointer-events: none`, such as a disabled Link, one in an `inert` subtree, or one inside a shadow root that does not hold this control, or inside an iframe). That hit area is the row's `::after`, so decorate a row with a child. |
| ScrollableArea | @astryxdesign/core/ScrollableArea | Provides a native scroll viewport and a real observed content box. The viewport enters the tab order only while a requested logical axis is effectively scrollable, and containment applies only to effective axes. |
| SegmentedControl | @astryxdesign/core/SegmentedControl | A segmented button group that allows users to make a single selection from a small set of mutually exclusive options. Use SegmentedControl when all options should be visible at once and the selection controls a value or mode, not page navigation. Under a finger, on a touch device (a coarse primary pointer), the selection slides to the new segment, whether a tap, an arrow key or a new value moved it; with Reduce Motion nothing travels: the old selection fades out as the new one fades in. There, pressing the selected segment lifts it, and dragging it carries the selection along with the selected label's colour following it, and the segment under the finger is chosen when it lets go; a tap selects through the browser's click; a pressed unselected segment shows the shared pressed overlay, and nothing dims. A drag that drifts off the control still chooses by its position along it. Going back to the selected segment, or Escape, changes nothing. With a mouse or a pen every change, a click included, slides on the theme's duration and easing, and dragging the selected segment carries it as a finger does. |
| SegmentedControlItem | @astryxdesign/core/SegmentedControl | Individual segment item rendering as a radio button within the segmented control. |
| SelectableCardGroup | @astryxdesign/core/SelectableCardGroup | Use it for a choice among a few rich options shown as cards: a plan, an appearance, a layout. One choice gives users the radio-group keyboard and the position they expect; use `multiple` when several cards can be on. |
| ComplexSelector | @astryxdesign/core/ComplexSelector | Use ComplexSelector when a selection needs richer custom content than a Selector option row. It is intentionally one component: ComplexSelector owns the field, trigger, popover, focus restore, and changeAction flow, while the content render prop owns the selector-specific accessible structure. |
| MultiSelector | @astryxdesign/core/MultiSelector | A checkbox dropdown for selecting multiple values from a list. Selected items can display as a count, labels, or badges. Use it for filtering or when presenting a finite set of options where multiple choices are needed. |
| Selector | @astryxdesign/core/Selector | A dropdown selector for choosing a single value from a list of options. Supports labels, validation, descriptions, and required/optional states. Use it in forms and settings when presenting a moderate number of options. Keyboard typeahead matches a native select: typing on the focused closed trigger selects the matching option directly, repeated presses cycle through options sharing a first letter, and spaces count as match characters ("new y" reaches "New York"). With the menu open, typing moves the highlight and Enter commits. With hasSearch, typing on the closed trigger opens the popup and seeds the search input. |
| SelectorOption | @astryxdesign/core/Selector | Helper component for custom item rendering inside a Selector renderOption or renderValue function. |
| TransferList | @astryxdesign/core/TransferList | Use TransferList directly only in a deliberately custom ComplexSelector surface, such as table column settings with saved views, presets, or a custom footer; TransferListSelector covers the common field. TransferList commits each change to its controlled value at once, so keep a draft yourself when the surface needs Apply and Cancel. |
| TransferListSelector | @astryxdesign/core/TransferList | Use TransferListSelector by default for medium-to-large, inspectable sets where membership and selected order need explicit control. Immediate behavior commits each edit and renders no footer. Choose staged behavior when users must review a set of changes before Apply. Use TransferList directly only in a deliberately custom ComplexSelector surface, such as table column settings with saved views and a custom footer. |
| Skeleton | @astryxdesign/core/Skeleton | A pulsing placeholder that previews the shape of content while it loads. Use it to build loading screens that match the layout of the real content. For content with unknown dimensions, use Spinner instead. |
| Slider | @astryxdesign/core/Slider | A draggable control for selecting a numeric value or range within defined bounds. Supports single value and range selection, tick marks, custom value formatting, and vertical orientation. Use it when users need to explore a continuous range, such as volume, price, or percentage. Under a finger, on any touch device, it tracks as UISlider does: only the thumb takes a drag, through a target larger than it, the value follows the finger's travel rather than jumping to it, a release coasts on before `onChangeEnd`, a swipe from the track scrolls the page, and a tap on the track or a mark sets the value when the finger lifts (the thumb springs there). A mouse drag on a thumb tracks the same way, past the same 10 px in any direction, with no lift or coast; a mouse press on the track moves the thumb there, and only a primary click presses. A pen drags as a finger does, claiming only along the track, and its drag ends at the release with no coast. A wheel or a trackpad scroll over the slider goes to whatever scrolls under it. |
| Spinner | @astryxdesign/core/Spinner | An animated loading indicator for processes with unknown duration, such as data fetching or form submission. Supports visible labels, multiple sizes, and a dark background variant. For content with known dimensions, use Skeleton instead. |
| StatusDot | @astryxdesign/core/StatusDot | A small colored dot that communicates status like online/offline presence or severity levels. Supports five semantic variants and an optional pulse animation. Color alone should not carry the status: pair the dot with a visible text label, give each status its own `icon`, or let the surrounding UI say it. |
| Step | @astryxdesign/core/Stepper | Use one Step per stage inside a Stepper. Each step reads its progress from its `step` index against the Stepper's `activeStep`; give the Stepper `onStepClick` to make steps buttons that ask to go to their stage (a compact horizontal Stepper renders no step buttons). |
| Stepper | @astryxdesign/core/Stepper | Steppers display progress through a sequence of logical and numbered steps. Use them for multi-step workflows like forms, onboarding flows, or checkout processes where users need to see their position and the steps ahead. Rendered as an ordered list (not a navigation landmark). |
| Switch | @astryxdesign/core/Switch | A toggle control for on/off states that take effect immediately. Supports labels, descriptions, loading states, and validation. Use it for settings or preferences that apply instantly. For changes requiring a form submission, use a checkbox instead. Under a finger it moves like the iOS switch on every touch screen: a press lifts the thumb, a drag across flips it, lifting the finger commits, and a tap toggles through the browser's click. The thumb keeps its circle and size on every device, and under a coarse pointer the invisible hit area grows toward 44 × 44 px (no taller in a list row's end slot). A tap on another control's visible box inside the same container as this one goes to that control, unless that control holds this one or the browser does not hit-test it (one styled `pointer-events: none`, such as a disabled Link, one in an `inert` subtree, or one inside a shadow root that does not hold this control, or inside an iframe), and a tap in empty space where hit areas overlap goes to the nearest control inside the same container as this one. With reduced motion on, a change cross-fades on a touch screen and is immediate with a mouse. |
| Table | @astryxdesign/core/Table | Table displays structured data in rows and columns with consistent dimensionality. It supports rich cell content, sorting, selection, pagination, and column management through a composable plugin system. Use Table for data sets with uniform structure; for simpler or inconsistent data, consider a list or card layout instead. |
| TableBody | @astryxdesign/core/Table | <tbody> wrapper for children mode. Holds the data rows. A row must sit inside a section: <table> cannot contain a <tr> directly, because the HTML parser inserts an implied <tbody> when it parses server-rendered markup and React does not when it renders on the client, so rows written straight into Table mismatch on hydration. The data-driven data={...} mode renders this element itself; in children mode it is yours to supply. |
| TableCell | @astryxdesign/core/Table | <td> wrapper that reads TableContext to apply density padding, font size, and divider borders when used inside Table. |
| TableFooter | @astryxdesign/core/Table | <tfoot> wrapper for children mode. Holds summary or total rows beneath the body. A row must sit inside a section: <table> cannot contain a <tr> directly, because the HTML parser inserts an implied <tbody> when it parses server-rendered markup and React does not when it renders on the client, so the two trees mismatch on hydration. Children mode only: the data-driven data={...} path renders a header and a body, never a footer. |
| TableHeader | @astryxdesign/core/Table | <thead> wrapper for children mode. Holds the header row, whose cells are TableHeaderCell; mark that row isHeaderRow so it takes no body-row stripe or hover. A row must sit inside a section: <table> cannot contain a <tr> directly, because the HTML parser inserts an implied <tbody> when it parses server-rendered markup and React does not when it renders on the client, so the two trees mismatch on hydration. The data-driven data={...} mode renders this element itself whenever columns are supplied; in children mode it is yours to supply. |
| TableHeaderCell | @astryxdesign/core/Table | <th> wrapper that reads TableContext to apply density padding, semibold weight, secondary text color, and divider borders when used inside Table. |
| TableRow | @astryxdesign/core/Table | <tr> wrapper that reads TableContext to apply striped, hover, and divider styles when used inside Table. |
| TableSelectionToolbar | @astryxdesign/core/Table | Pass both outputs of useTableSelectionState to their matching consumers: selectionConfig to useTableSelection and selectionState to TableSelectionToolbar. An app that keeps its own selection, such as every row matching a query across server pages, passes its own config and state instead. Render product actions through startContent. Keep fixed or floating placement in the surrounding layout. |
| Tab | @astryxdesign/core/TabList | Individual tab item that renders as a button or an anchor link, with selected-state styling and optional icons. |
| TabList | @astryxdesign/core/TabList | TabList provides tab-style navigation for organizing content into categorized sections. Use it to let users switch between related views without leaving the page. A strip narrower than its tabs scrolls horizontally and keeps the selected tab in view. |
| TabMenu | @astryxdesign/core/TabList | Overflow menu trigger that opens a dropdown of additional tab options, showing the selected option's label as the trigger text. Host attributes and DOM event handlers (id, aria-*, data-*, drag and drop) reach the trigger button, not the popup or its options. The button keeps its role, tab stop, and menu disclosure attributes. TabMenu is for the navigation pattern: under role="tablist" the strip holds only Tab children, and a TabMenu there logs a development warning. |
| Text | @astryxdesign/core/Text | Text renders styled body text and headings from the theme. Use Text with a semantic type for body copy, labels, and captions, and Heading for section titles that output the correct h1-h6 element. |
| TextArea | @astryxdesign/core/TextArea | TextArea is a multi-line text input for collecting longer-form content like comments, descriptions, or messages. Use it when the expected input spans multiple lines. For shorter, single-line values, use TextInput. |
| TextInput | @astryxdesign/core/TextInput | TextInput collects short-form text like names, emails, or search queries. Use it for single-line values where the expected input is brief. Pair it with validation status to guide users through required or formatted fields. |
| Thumbnail | @astryxdesign/core/Thumbnail | Thumbnail displays a compact, square preview of an image attachment. It shows a pulsing skeleton while uploading, the image on success, and a placeholder icon when no source is set. Use it in chat composers, file upload lists, or anywhere you need a small image preview with optional remove and click actions. |
| TimeInput | @astryxdesign/core/TimeInput | TimeInput uses a browser/OS time picker on coarse pointers by default and Astryx's typed field on fine pointers. It converts values to a standard format and supports arrow-key adjustment on the typed surface. Use it in forms, scheduling flows, or any interface where users need to select a specific time. |
| Timer | @astryxdesign/core/Timer | Displays a standardized elapsed duration for active work without scheduling a React render on every tick. Elapsed format updates by second below one hour and by minute after one hour; clock format remains second-precise. |
| Timestamp | @astryxdesign/core/Timestamp | Timestamp formats a date or time value into human-readable text. Use it to show when something was created, updated, or is scheduled; picking relative for recency, absolute for precision, or auto to let the component decide. |
| Toast | @astryxdesign/core/Toast | Toast shows a brief, non-blocking notification to confirm an action or present temporary information; show one with `const showToast = useToast()`, which needs no provider or mounted ToastViewport: inside LayerProvider (or a ToastViewport) it uses that viewport, and otherwise the first toast mounts a fallback viewport on document.body with a development warning. Use it for scenarios where the user needs feedback but not a decision, such as saving, deleting, or changing a status. |
| Token | @astryxdesign/core/Token | Token is a small, inline element for representing discrete pieces of associated data, like tags, categories, or selections. Use it to label content, show active filters, or represent removable items like selected recipients in a compose field. |
| Tokenizer | @astryxdesign/core/Tokenizer | Tokenizer is a multi-select input that lets users search, select, and manage multiple items displayed as removable chips. Use it when users need to build a set of selections from a searchable data source, like adding team members, applying tags, or choosing filters. |
| Toolbar | @astryxdesign/core/Toolbar | Toolbar is a horizontal bar with left, center, and right areas. Use it for contextual actions within a content area (above a table, inside a card, or in a panel), not as a page-level header. Set the size once on the toolbar and the controls that read the surrounding size, such as Button, IconButton, TextInput, TabList and Selector, match automatically; other controls, such as ToggleButton and ComplexSelector, need their own size prop. |
| Tooltip | @astryxdesign/core/Tooltip | A short text hint that appears on hover or focus, anchored to a trigger element. Use it to describe icon-only buttons, show the full text of truncated labels, or provide supplementary context without cluttering the UI. |
| TreeList | @astryxdesign/core/TreeList | An expandable tree structure for displaying hierarchical data with branch connector lines. Use it for file explorers, nested category browsers, or any interface that visualizes parent-child relationships. Under a finger, expanding a row glides the rows below it while its children fade in on the same timing, and a collapse plays it back; pass an `animatedLayout` handle for content after the tree to glide too. |
| BaseTypeahead | @astryxdesign/core/Typeahead | Composable combobox engine providing a bare input, search, keyboard navigation, and a styled result dropdown. It renders no input wrapper, border, or selected-value token. Typeahead and Tokenizer compose it for standard fields. |
| Typeahead | @astryxdesign/core/Typeahead | A searchable input for selecting a single item from a large or dynamic dataset. Results appear as the user types, with support for async data sources, debounced search, and custom item rendering. Use it when the option list is too large for a Selector dropdown. |
| TypeaheadItem | @astryxdesign/core/Typeahead | Default dropdown item renderer for typeahead results. Shows label with optional icon, description, and avatar. Exported for use in custom renderItem implementations. If item.element is set, it renders that element instead and ignores icon, description, isDisabled and the styling props. |
| InternationalizationProvider | @astryxdesign/core/i18n | Wraps your app to set the active locale and (optionally) merge additional translation catalogs + per-locale overrides. Astryx components inside the subtree resolve their strings against this context. If no provider is present, components fall back to the shipped English defaults. |
| LinkProvider | @astryxdesign/core/Link | Wraps your app to replace the default <a> tag with a framework-specific link component (e.g. Next.js Link) for client-side routing across all Astryx components. |
| MediaTheme | @astryxdesign/core/theme | Provides token overrides for content rendered on inverted surfaces: media overlays, scrims, toasts, and tooltips. The base behavior flips color-scheme so all light-dark() tokens resolve to the correct side. Only a small set of tokens need explicit overrides beyond that. Themes can further customize component appearance on media surfaces via onDark/onLight in defineTheme(), with both token overrides (e.g. "--color-accent": "#90CAF9") and component overrides (e.g. ghost buttons get a border on dark surfaces). |
| Theme | @astryxdesign/core/theme | Wraps a subtree with a specific Astryx theme. For static production themes, use `npx astryx theme build` and import the generated CSS plus built theme object for first-paint and SSR performance. Use runtime `defineTheme()` when themes are dynamic or for prototyping. |
| VisuallyHidden | @astryxdesign/core/VisuallyHidden | Renders content in the accessibility tree while hiding it visually. Use for accessible names on icon-only controls and supplementary screen-reader context. To announce a change, call `useAnnounce`. Deliberately has no styling props; the whole point is to stay invisible. `xstyle` is still accepted and ignored, only so code written against 0.7.2 keeps compiling; a planned minor removes it. |


### Hooks de @astryxdesign/core por categoría

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx hook --list`.

package: @astryxdesign/core
Accessibility

- useAnnounce

Chat

- useChatComposerContext
- useChatComposerTokens
- useChatDictation
- useChatLayoutContext
- useChatNewMessages
- useChatPasteAsToken
- useChatStreamScroll
- useSpeechRecognition

Focus

- useCombobox
- useFocusTrap
- useGridFocus
- useIndicatorFocusRing
- useKeyboardHint
- useListFocus
- useMultiCombobox
- useTreeFocus
- useTypeahead

Form

- useInputGroup

Interaction

- createReorderable
- createSwipe
- useClickableContainer
- useClipboard
- useCollapsible
- useCommandPaletteContext
- useContainerReveal
- useDragToSnapPoints
- useDropdownMenuContext
- useHotkeys
- useHoverCard
- useInputContainer
- useInputStatusIcon
- useInteractiveRole
- useLayer
- useLightbox
- useLongPress
- useMenuPress
- useOverlay
- usePopover
- useSelectedItemOffset
- useToast
- useTooltip

Layout

- useAppShellMobile
- useAvatarGroup
- useButtonGroup
- useOverflow
- useResizable
- useScrollLock
- useScrollOverflow
- useScrollableArea

Link

- useLinkify

Media

- useImageMode
- useMediaQuery

Motion & gestures

- useAnimatedLayout
- useAnimator
- useEntryAnimation
- usePanGesture
- usePressFeedback
- useSnapPaging

Navigation

- useNavHeadingCloseContext
- useNavHeadingMenuContext
- useOutlineFromDOM
- useOutlineFromMarkdown
- useSideNavCollapse
- useSideNavRenderMode
- useStepperContext
- useTabListContext
- useTopNavRenderMode

Streaming

- useStreamingText

Text

- useTruncation

Theming

- useIndicator

Utilities

- useCalendarConstraints
- useCalendarDays
- useCalendarNavigation
- useCollator
- useDirection
- useIcon
- useLinkComponent
- useLocale
- usePowerSearchConfig
- useTableColumnSettingsState
- useTableSortableState
- useTranslator

Utility

- useDevWarning
- useMergedRefs
- useSyntaxTheme
- useTheme
- useThemeName

Other

- useImperativeAlertDialog
- useImperativeDialog
- useTableColumnResize
- useTableColumnSettings
- useTableColumnsVirtualization
- useTableFilterState
- useTableFiltering
- useTableGroupedRows
- useTableInfiniteScroll
- useTablePagination
- useTableRowExpansion
- useTableRowIndex
- useTableRowStatus
- useTableRowsVirtualization
- useTableSelection
- useTableSelectionState
- useTableSortable
- useTableStickyColumns
- useTableTreeData
- useTableTreeState

Usage: npx astryx hook <name>


### Ejemplo de ficha completa: Button

> Fuente: Astryx (Meta), vía @astryxdesign/cli, extraído el 24/12/2026. Comando: `npx astryx component Button`.

package: @astryxdesign/core

# Button

Button triggers an action when clicked. Use it for form submissions, confirmations, navigation, or any interaction that needs a clear call to action.

**Import:** `import { Button } from '@astryxdesign/core/Button';`

## Usage

```tsx
<Button label="..." />
```

## Accessibility

- **Text label:** Button text must have at least 4.5:1 contrast with the button background in every state. For Hover and Pointer down, measure the final background after the overlay is applied.
- **Essential icon or spinner arc:** An icon used instead of text must have at least 3:1 contrast with the button background. The moving spinner arc must also meet 3:1. An icon beside a visible label does not need its own check.
- **Badge text:** Badge text inside a button must have at least 4.5:1 contrast with the Badge background. Check all 14 built-in Badge colors in Rest, Hover, and Pointer down on page and surface backgrounds. This covers 336 pairs per mode. Check custom end content separately.
- **Visible control boundary:** The button edge needs 3:1 contrast only when users need it to see the control. A text-only button can rely on its label.
- **Keyboard focus indicator:** The focus outline needs at least 3:1 contrast with the area around the button. Check every style. Destructive buttons use a red outline.
- **Disabled appearance:** Disabled controls do not need to meet these contrast ratios.

## Props

- `label`: `string` **(required)** - Accessible label.
- `variant`: `'primary' | 'secondary' | 'ghost' | 'destructive'` = `'secondary'` - Visual style variant.
- `size`: `'sm' | 'md' | 'lg'` = `'md'` - Size variant.
- `elevation`: `'none' | 'low' | 'med' | 'high'` = `'none'` - Resting shadow depth for floating buttons (e.g. a FAB).
- `type`: `'button' | 'submit' | 'reset'` = `'button'` - HTML button type attribute.
- `name`: `string` - HTML name attribute for form submission.
- `value`: `string | number | readonly string[]` - HTML value attribute for form submission.
- `form`: `string` - Associates the button with a form element by ID.
- `isLoading`: `boolean` = `false` - Shows a loading spinner and blocks re-activation while staying focusable (aria-busy + aria-disabled, not native disabled, so keyboard focus is never dropped mid-action).
- `isInterruptible`: `boolean` = `false` - Keep the button clickable while a clickAction is pending: the spinner and aria-busy still show, but the button is not disabled and the action is not deduped, so a re-click lands and interrupts the in-flight action with a fresh one.
- `isDisabled`: `boolean` = `false` - Disables the button.
- `icon`: `ReactNode` - Icon element rendered before the label text.
- `isIconOnly`: `boolean` = `false` - When true, renders as a square icon-only button with label as aria-label.
- `width`: `SizeValue` - Width of the button.
- `children`: `ReactNode` - Optional override for visible text.
- `endContent`: `ReactNode` - Trailing content rendered after the label, typically an Icon or Badge.
- `tooltip`: `string` - Tooltip text shown on hover.
- `onClick`: `(e: MouseEvent) => void` - Standard click handler (passed through from ButtonHTMLAttributes).
- `clickAction`: `(e: MouseEvent) => void | Promise<void>` - Async click handler.
- `href`: `string` - When provided, renders the button as a link element (<a> or custom link component).
- `as`: `ComponentType` - Custom link component to use when href is provided (e.g. Next.js Link).
- `ref`: `Ref<HTMLButtonElement>` - In link mode (with `href` and not disabled) the ref receives the link element, the anchor or the link component's element, although the type names `HTMLButtonElement`; otherwise it receives the button.
- `target`: `string` - HTML target attribute when rendered as a link (e.g. "_blank").
- `rel`: `string` - HTML rel attribute when rendered as a link (e.g. "noopener noreferrer").

Each prop's whole description: `npx astryx component Button --props`

Full output, with anatomy, best practices, examples and theming (classes, data attributes, CSS variables): `npx astryx component Button --detail full`



## Crédito


Fuente original: https://astryx.atmeta.com · https://github.com/meta/astryx · Licencia: MIT.
