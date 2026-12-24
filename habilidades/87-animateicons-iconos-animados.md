# 87. AnimateIcons: iconos animados para React y para HTML/JS puro

> Guía técnica propia en español para **Muse AI**, basada en el repositorio MIT `Avijit07x/animateicons`. No copia sus iconos ni su código: los ejemplos de abajo son propios o muestran solo cómo se llama a la librería.

- **Categoría:** iconos animados para apps y sitios web (post 9 de @awe0_io, 24/12/2026)
- **Fuente de referencia:** https://github.com/Avijit07x/animateicons · Sitio: https://animateicons.in
- **Estrellas en GitHub:** 1.599 (verificado el 24/12/2026)
- **Licencia:** MIT (archivo `LICENSE` y `package.json` de los paquetes). Las formas de los iconos vienen de **Lucide** (ISC) y **Hugeicons** (MIT); el repositorio incluye `THIRD_PARTY_NOTICES.md` con esos avisos, que deben conservarse si se redistribuye código de la librería. Uso comercial permitido.
- **Último commit:** `06faab6`, 03/12/2026, 11:54 (hora de São Paulo). No archivado. Última versión en npm: `@animateicons/react` 0.13.1 y `@animateicons/vanilla` 0.2.1 (03/12/2026).
- **Origen en el post:** punto 3 de "点赞会跳、铃铛会晃，8 个动态图标库" ("El like salta, la campana se balancea: 8 librerías de iconos animados").
- **Qué es:** más de 1.500 iconos animados (999 de la familia Lucide y 501 de la familia Huge, contados en el repositorio). Cada animación está hecha a mano y se comporta igual en todos los frameworks. Está construido sobre `motion`, que viene incluido.
- **Stack:** paquetes para **React/Next.js** (`@animateicons/react`), **JavaScript puro, web components, Svelte, Solid y Astro** (`@animateicons/vanilla`), Vue 3/Nuxt y Angular 20-22. También tiene CLI (`npx animateicons add bell-ring`), registro shadcn y servidor MCP.
- **¿Sirve en Google Apps Script?** Sí. `@animateicons/vanilla` tiene una versión para páginas sin build: un `<script>` desde CDN que registra la etiqueta `<animate-icons name="bell">`. Verificado en Chrome cargando `https://cdn.jsdelivr.net/npm/@animateicons/vanilla@0.2.1/dist/cdn/lucide.js`.

## Por qué esta librería y no las otras del post

De las 8 librerías del post, esta es la única que cubre **a la vez** React/Next y HTML/JS puro sin build, con licencia MIT y 1.500 iconos. `pqoqubbw/icons` (Lucide animated) y `itshover/itshover` son solo de React y se solapan con ella; `heroicons-animated` es más pequeña y tiene una versión Pro de pago. Para SVG animado sin JavaScript, ver la habilidad **88** (line-md).

## Cuándo usarla

- Botones con icono que responden al pasar el cursor o al hacer clic (copiar, enviar, descargar, configuración).
- Menús, tarjetas y enlaces donde el icono acompaña la interacción del contenedor.
- Avisos que deben animarse **solo cuando ocurre algo** (una notificación nueva), disparando la animación desde código.
- **No** usarla para decorar todos los iconos de una página: animar solo los que dan información o respuesta al usuario.

## Instalación y uso

### React / Next.js

```bash
pnpm add @animateicons/react
```

```tsx
import { BellRingIcon } from "@animateicons/react/lucide"; // o desde "@animateicons/react/huge"

export function Notificaciones() {
  return <BellRingIcon size={24} color="currentColor" />;
}
```

Por defecto los iconos se animan al pasar el cursor. Para que se animen cuando se interactúa con el **botón** que los contiene (y no solo con el icono), la librería trae el hook `useIconHover`:

```tsx
"use client";
import { useIconHover } from "@animateicons/react";
import { BellRingIcon } from "@animateicons/react/lucide";

export default function BotonAvisos() {
  const { ref, triggerProps } = useIconHover();
  return (
    <button {...triggerProps} aria-label="Notificaciones">
      <BellRingIcon ref={ref} size={24} />
    </button>
  );
}
```

Props principales: `size` (24), `color` (`currentColor`), `duration` (1), `isAnimated` (`true`) y `className`.

### Google Apps Script o HTML puro (sin build, desde CDN)

```html
<script src="https://cdn.jsdelivr.net/npm/@animateicons/vanilla@0.2.1/dist/cdn/lucide.js"></script>

<button id="btn-avisos" aria-label="Notificaciones">
  <animate-icons name="bell" size="24" is-animated="false"></animate-icons>
</button>

<script>
  // La campana NO se anima sola: solo cuando llega un aviso nuevo
  function alLlegarAvisoNuevo() {
    document.querySelector("#btn-avisos animate-icons").startAnimation();
  }
</script>
```

- Atributos de la etiqueta: `name`, `library` (`lucide` o `huge`), `size`, `color`, `duration` e `is-animated` (`"false"` desactiva el hover, pero `startAnimation()` sigue funcionando).
- El script también expone el objeto global `AnimateIcons` (`createIcon`, `defineIcons`, `icons`).
- Para iconos Huge: `dist/cdn/huge.js`.
- **Peso:** el script de CDN trae todos los iconos de su familia; el archivo de Lucide pesa unos 948 KB sin comprimir y unos 110 KB comprimido con gzip (medido el 24/12/2026). Úsalo si necesitas varios iconos animados; para uno o dos iconos puntuales, las recetas propias en SVG/CSS de la habilidad **88** pesan mucho menos.
- Fija la versión (`@0.2.1`) para que un cambio de la librería no rompa la web.
- En `HtmlService` el JavaScript corre en el navegador del visitante, así que el CDN funciona igual que en una web normal. Si la política del cliente no permite CDN externos, copiar solo los iconos necesarios con `npx animateicons add <icono>` en un proyecto con build, o usar las recetas propias de la habilidad 88.

## Buenas prácticas UX para iconos animados

1. **Animar al interactuar o ante un evento, no siempre.** Un icono que se mueve sin motivo roba atención.
2. **La campana solo vibra cuando llega una notificación nueva.** Una animación constante hace pensar que siempre hay algo sin leer (regla señalada por @ai_haibara8 en el hilo del post). Para indicar "hay avisos sin leer", usar un punto o contador estático, no movimiento.
3. **Nunca en bucle infinito** los iconos de notificación, avisos o estados. El bucle se reserva para indicadores de carga, y solo mientras dura la carga.
4. **Respetar `prefers-reduced-motion`.** AnimateIcons lo respeta por sí mismo: con esa preferencia, el hover no anima y `startAnimation()` deja el icono quieto (según su documentación; comprobado en Chrome que al disparar `startAnimation()` con movimiento reducido el icono no se transforma).
5. **El icono no sustituye al texto.** Un botón de solo icono necesita `aria-label`; el icono decorativo lleva `aria-hidden="true"`.
6. **Duración corta:** una animación de icono debería durar menos de ~1 s.
7. **En móvil no hay hover:** asegurar que la acción funcione con toque y, si la animación importa, dispararla con el clic.

## Relación con otras habilidades

- **88 line-md:** iconos SVG que se dibujan solos, sin JavaScript; mejor opción para confirmaciones y cargas ligeras, y trae recetas propias en SVG/CSS.
- **62-69 botones y micro-interacciones:** para el botón en sí (ripple, brillo, efecto magnético); los iconos animados son el detalle dentro del botón.
- **37 shadcn/ui:** si el proyecto React usa shadcn, AnimateIcons se puede añadir desde su registro shadcn.
- **40 Emil Kowalski Skills y 41 Jakub Krehel Skills:** criterio general de movimiento e interacción.

## Reglas de calidad

1. Una sola librería de iconos animados por proyecto; no mezclar estilos (trazo, grosor) de varias.
2. Animar pocos iconos: los de acción y los de estado.
3. Revisar en escritorio y en móvil, y con movimiento reducido activado; si algo no se pudo probar, decirlo.
4. Mantener los avisos de licencia de terceros si se redistribuye código de la librería.

## Cómo usarla en Muse AI

1. Adjunta este archivo o pega el bloque de activación.
2. Indica el proyecto, el stack (React/Next o Apps Script/HTML puro), qué iconos quieres animar y cuándo deben animarse.
3. Pide la revisión final en navegador, en móvil y con movimiento reducido.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "AnimateIcons: iconos animados para React y para HTML/JS puro".
Fuente de referencia: https://github.com/Avijit07x/animateicons (licencia MIT; formas basadas en Lucide ISC y Hugeicons MIT)
Objetivo: añadir iconos animados con sentido, accesibles y livianos a apps, web apps y sitios web.
Qué debes tener en cuenta:
- Pregúntame primero el stack. En React/Next usa @animateicons/react (o el hook useIconHover para animar desde el botón). En Google Apps Script o HTML puro usa @animateicons/vanilla desde CDN con la etiqueta <animate-icons name="...">, fijando la versión.
- Si solo hacen falta uno o dos iconos animados en Apps Script, considera las recetas propias en SVG/CSS de la habilidad 88, que pesan mucho menos que el script completo.
- Anima solo al interactuar (hover, clic, foco) o cuando ocurre un evento.
- La campana de notificaciones solo se anima cuando llega un aviso nuevo; nunca en bucle. Para "sin leer", usa un punto o contador estático.
- Respeta prefers-reduced-motion.
- Todo botón de solo icono lleva aria-label; los iconos decorativos llevan aria-hidden="true".
- En móvil no hay hover: la acción debe funcionar con toque.
Flujo:
1. Confirmar proyecto, stack e iconos a animar.
2. Decidir el disparador de cada icono (hover, clic o evento).
3. Implementar con la librería o, si conviene, con SVG/CSS propio.
4. Revisar accesibilidad, peso y movimiento reducido.
5. Probar en escritorio y móvil y decir qué se verificó y qué no.
Antes de empezar, pregúntame: qué proyecto es, qué stack usa, qué iconos quieres animar y si el uso es comercial. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Pon una campana animada en mi web app de Apps Script que solo se mueva cuando llegue un aviso nuevo."
- "En mi landing en Next.js quiero que los iconos de los botones de contacto se animen al pasar el cursor, sin exagerar."

## Crédito

Fuente de referencia: https://github.com/Avijit07x/animateicons · Licencia: MIT · Iconos base: Lucide (ISC) y Hugeicons (MIT) · Origen: post de @awe0_io https://x.com/awe0_io/status/2135983423227658336 · Regla de la campana: comentario de @ai_haibara8 en ese hilo. Código de ejemplo propio.
