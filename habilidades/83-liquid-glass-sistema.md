# 83. Liquid Glass UI — sistema de diseño (vidrio líquido)

> Adaptación para **Muse AI** preparada a partir de la documentación oficial de Liquid Glass UI. El envoltorio está en español; los términos técnicos y props se conservan en inglés, tal como los entrega la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://liquidglass.onemorethink.dev/docs · componentes en React/TypeScript, sin paquete npm: se copian los archivos al proyecto («Copy a file, get exactly what the demo shows»)
- **Extraído:** 24/12/2026

## Qué hace

Liquid Glass UI es un kit de componentes React con el lenguaje visual «Liquid Glass» de Apple: superficies de vidrio que **doblan (refractan) la página que tienen detrás**, dibujadas por un motor WebGL2 propio. Cada componente hace una cosa que los demás no hacen. No es una librería que se instala: **se copian los archivos al proyecto y son tuyos**.

## Cómo funciona (el motor)

- **Un solo motor:** un único contexto WebGL2 dibuja todas las superficies de vidrio de la página, en TypeScript puro sin librerías gráficas (solo Slider, Switch y Checkbox tienen un segundo contexto propio).
- **Tu DOM manda:** el vidrio es un canvas *detrás* de tus propios elementos; cualquier router, estilos y markup siguen funcionando. El comportamiento (teclado, foco, formularios, ARIA) viene de **UI SDK** (`@ui-sdk/core`, `@ui-sdk/react`, en beta).
- **Gratis en reposo:** el bucle de render corre solo mientras un resorte (spring) se mueve; parado, no consume nada.
- **Soporte:** necesita WebGL2 (todos los navegadores actuales, desktop y móvil). Sin WebGL2 —o antes del primer frame— cada componente conserva su **aspecto CSS plano**: nunca una caja vacía. Con `prefers-reduced-motion`, los resortes se detienen y los cambios se funden en 150 ms.

## La única regla

> **Copiar los archivos textuales (verbatim).** El aspecto vive en las constantes exactas del shader y en los valores de los resortes. Se personaliza con props y clases, **nunca editando el motor**.

## Materiales y superficies (el vocabulario del sistema)

- **Material:** `clear` (el vidrio dobla lo que hay detrás) o `tinted` (toma tu color de fondo).
- **Surface (qué vidrio):** `hybrid` (esmerilado con borde brillante; por defecto), `liquid` (claro, nítido, se dobla en el borde), `frosted` (lechoso). La decide el `GlassSurfaceProvider` más cercano o la prop `surface` de cada componente.
- **Sobre `liquid`:** `tint` (cuánto tinte cubre el fondo, 0–1; 0,85 sobre página clara, 0,62 sobre oscura) y `blur` (esmerilado del fondo en px, por defecto 3). Con texto encima, el vidrio claro cubre 0,85 y difumina 3 px **para que la etiqueta se lea**.
- **Sobre `frosted`/`clear`:** `tintAmount` (0 = clear → 1 = tinted), `tintColor` (cualquier color CSS; su opacidad es la fuerza) y `adaptive` (el vidrio responde a lo que tiene detrás para mantener el texto legible; por defecto `true`).
- **Tempo:** `default` o `quick` (etiquetas en 250 ms en vez de ~400 ms; timings de Emil Kowalski), global con `setGlassTempo`.

## Cuándo usarla

- En proyectos **React** de Maiko (p. ej. Pontes da Vida TB): copiar los componentes tal cual, con la salvedad de que UI SDK está en beta y su API puede cambiar.
- Como **referencia de lenguaje** para recrear el aspecto en CSS puro en las apps de un solo HTML (Apps Script): ver la habilidad **85**.
- Catálogo de componentes y reglas de uso: habilidad **84**.
