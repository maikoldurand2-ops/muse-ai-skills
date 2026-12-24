# 84. Liquid Glass UI — catálogo de componentes y reglas de uso

> Adaptación para **Muse AI** preparada a partir de la documentación oficial de Liquid Glass UI (páginas Introduction, Button, Action Button y Card). Envoltorio en español; props y nombres en inglés, tal como los entrega la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://liquidglass.onemorethink.dev/docs
- **Extraído:** 24/12/2026 · Sistema y motor: habilidad **83** · Recreación en CSS puro: habilidad **85**

## Catálogo (cada componente hace una cosa)

| Componente | Qué hace |
|---|---|
| **Button** | Botón de vidrio: se hincha bajo el puntero y dobla la página detrás. Al mantener y arrastrar (`pull`), sigue al puntero, se estira y vuelve con resorte; dos botones cercanos se **funden en un solo cuerpo**. |
| **Action Button** | Para UNA acción asíncrona cuyo resultado vive en el botón (Deploy, Publish, Pagar). La flecha flota como una **gota de vidrio** separada; al presionar se funde en el cuerpo y **queda fundida**. |
| **Tabs** | La selección viaja como una **lente** que magnifica lo que pasa. |
| **Tab Bar** | Al arrastrar la selección más allá de un extremo, la barra se estira tras ella y regresa con resorte. |
| **Badge** | El texto fluye a través del vidrio; el borde dobla cada letra. |
| **Slide to Confirm** | Arrastrar el pulgar de vidrio hasta el final para confirmar. |
| **Card** | Contenedor: su borde dobla lo que se desliza detrás. |
| **Slider** | El pulgar se abre en una lente ancha que dobla la pista y se estira al moverse. |
| **Switch** | La perilla se hincha en vidrio claro al cruzar y se asienta en blanco. |
| **Checkbox** | Siempre de vidrio: la marca se dibuja bajo una tapa clara que se hincha al presionar. |
| **Select** | La lista y su botón son un solo líquido: un cuello se estira entre ellos, se afina y se corta. |
| **Button Group** | Varios botones, un solo cuerpo de vidrio. |
| **Dropdown Menu / Menu / Popover** | Las acciones **brotan del control que las abre**; el vidrio del botón crece hasta volverse el menú, en el lado donde el menú queda. |
| **Search** | Un campo, varias capas: brotan como gotas cuando esperás y responden juntas cuando escribís. |
| **Input** | Su botón de borrar es una gota del propio campo: fuera cuando hay texto, fundida cuando no hay. |
| **Dialog** | Un panel de vidrio se alza sobre toda la página, que se oscurece y espera detrás. |
| **Accordion** | Una píldora de vidrio se expande a tarjeta mientras las demás hacen lugar. |
| **Toast** | La página se inclina hacia un lugar y de ahí emerge el toast. |
| **Date Reel** | Rueda de fechas que se desliza y aterriza en una entrada. |
| **Sweep** | Una **ola de color** cruza la pantalla y la página siguiente ya está detrás (ver Action Button). |

## Button (GlassButton) — lo esencial

- Uso: una acción, CTA, botón de barra, enlace con aspecto de botón. Vidrio claro sobre imágenes o color, donde la refracción se luce.
- **No** para acciones asíncronas con resultado en el botón (eso es Action Button), ni para elegir entre opciones (Tabs), ni para **cada** botón de un formulario denso: «keep the glass for the action that matters».
- Props clave: `material` (`clear`|`tinted`), `surface` (`hybrid`|`liquid`|`frosted`), `size` (32/40/48/64 px), `icon` + `iconPosition`, `tint`, `pull` (por defecto true), `asChild`, `tempo`.
- Si `onClick` devuelve una Promise, el botón queda *pending* hasta que se resuelve: ignora nuevos toques y lo anuncia a lectores de pantalla.

## Action Button (GlassActionButton) — el flujo completo

1. **Idle:** la flecha flota separada del cuerpo, como una gota de vidrio aparte.
2. **Press:** la gota se estira por un puente viscoso (gooey) y se funde en el cuerpo.
3. **Pending:** un solo cuerpo; la etiqueta pasa a `pendingLabel` y un spinner gira donde estaba la flecha, hasta que la promesa de `onAction` se resuelve. **No hay segundo toque**: con `type="submit"` tampoco reenvía el formulario.
4. **Success:** `successLabel` y un check que se dibuja solo; el vidrio **se hincha y se ilumina desde el centro** como si se lo presionara, estirando etiqueta y check; queda fundido, salvo que se ponga `resetAfter` (ms; 0 = queda).
5. **Error:** la gota se separa de nuevo, `errorLabel` ocupa la etiqueta hasta el próximo toque (los lectores de pantalla también lo escuchan) y `onActionError` recibe el error.
6. **Reset:** cambiar `resetKey` (nunca remontar con `key`: eso salta sin animación).
- **Regla del kit:** la gota es su único efecto viscoso — **máximo un Action Button por pantalla**, que quede especial.
- **Sweep** (`sweep`): para la acción que da vuelta la página (Publish, Pay, Sign in). Al éxito, la página se inclina levemente hacia el origen (`from`: top/bottom/left/right/center), una ola de color (`colors`) cruza la pantalla y detrás ya está la página siguiente (`sweep.change`). Sin WebGL, sin view transitions o con reduced motion, el botón se comporta como sin sweep y `change` se llama igual. La página tarda ~1,5 s en inclinarse: reservar sweep para acciones que valen esa espera. Portado del demo Publish de glimm (glimm.dev, MIT).

## Card (GlassCard) — lo esencial

- Props: `material`, `surface` (aquí el defecto es `frosted`), `tintAmount`, `tintColor`, `adaptive`, `tint`, `blur`, `live` (repintar el fondo en cada frame, para contenido que se mueve detrás; por defecto false).

## Accesibilidad (reglas del kit, no negociables)

- Botón real `<button>`: Enter y Space ejecutan; el canvas del vidrio es `aria-hidden`, solo se anuncia la etiqueta; botones de solo ícono llevan `aria-label`.
- En pending/done se usa `aria-disabled` (no `disabled`) para que el foco se quede en el botón; `aria-busy` en pending; una región `role="status"` anuncia pending, success y error.
- Con **reduced motion**: gotas y etiquetas cambian sin animación, sweep no reproduce nada y la página simplemente cambia; los cambios se funden en 150 ms y el spinner «respira».
