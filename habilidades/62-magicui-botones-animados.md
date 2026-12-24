# 62. Magic UI: botones animados y efectos llamativos

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de su código. Para los detalles completos, consulta la fuente.

- **Categoría:** Botones y micro-interacciones UI (post de @edgrows, 23/12/2026)
- **Fuente original:** https://github.com/magicuidesign/magicui (web: https://magicui.design)
- **Estrellas en GitHub:** 24.480 (verificado el 24/12/2026)
- **Licencia:** MIT.
- **Último commit:** 23/12/2026, 20:24 (hora de São Paulo). No archivado.
- **Stack:** React + Next.js + Tailwind CSS + Motion (antes Framer Motion), en formato de registro compatible con shadcn/ui. Incluye servidor MCP, una skill para agentes (`skills/magic-ui`) y `llms.txt`.
- **¿Sirve directo en Google Apps Script?** No tal cual (requiere React y Tailwind). Sus efectos se pueden **recrear en CSS/JS puro** para `HtmlService` (ver receta abajo).

## Qué hace

Biblioteca de componentes y efectos animados para "design engineers": fondos, textos, tarjetas y **botones con efectos llamativos** pensados para llamadas a la acción (CTA) de landing pages y productos.

## Botones que incluye

Revisando el registro del repositorio (`apps/www/registry/magicui/`) aparecen estos botones:

| Componente | Efecto |
|---|---|
| `shimmer-button` | Luz que recorre el borde/interior del botón en bucle; varias variantes visuales (afterburner, aurora, glossy, sonar…). |
| `shiny-button` | Destello que cruza el botón. |
| `ripple-button` | Onda circular que nace en el punto del clic (duración por defecto 600 ms, color por defecto blanco). |
| `ripple-button-shader` | Onda con sombreadores (variantes contour, ember, liquid, matrix, mercury, prism). |
| `pulsating-button` | Pulso suave continuo para llamar la atención. |
| `rainbow-button` | Borde/fondo con degradado arcoíris animado. |
| `interactive-hover-button` | Al pasar el cursor, un punto crece y el texto cambia con una flecha. |

También tiene efectos que combinan bien con botones: `border-beam`, `shine-border`, `ripple` (fondo) y `confetti` (celebración al confirmar).

## Compatibilidad con los proyectos de Maiko

- **React / Next.js / Tailwind** (por ejemplo Restaura-me, bompar-odonto, sitios de Ingenia.co_work hechos con framework): uso directo copiando el componente desde el registro.
- **Google Apps Script / HTML puro** (web apps del CNR Brás, formularios, paneles): no instalar React. Pedir a Muse una versión en CSS puro del efecto elegido.

## Patrones clave y parámetros orientativos

- **Shimmer de borde:** un pseudo-elemento o un degradado cónico que gira detrás del botón; el botón tapa el centro dejando ver solo un "filo" de luz. Velocidad típica de una vuelta: 2–3 s, lineal e infinita. Usar una sola vez por pantalla (CTA principal).
- **Ripple al clic:** círculo posicionado en las coordenadas del puntero dentro del botón (`position: relative; overflow: hidden`), que escala de 0 a ~4 y baja su opacidad a 0 en ~600 ms con `ease-out`.
- **Pulso:** `transform: scale()` entre 1 y ~1,03–1,05 con una sombra que se expande, ciclo de ~1,5–2 s. Evitar en botones secundarios.
- **Press:** ligero desplazamiento hacia abajo de 1 px al presionar (`active`), transición ~300 ms `ease-in-out`.
- **Movimiento reducido:** detener bucles (shimmer, pulso, arcoíris) y dejar el estado final estático.

## Receta CSS para Apps Script (shimmer, código propio)

```html
<button class="btn-shimmer"><span>Agendar visita</span></button>
<style>
  .btn-shimmer{position:relative;overflow:hidden;isolation:isolate;border:0;border-radius:999px;
    padding:12px 22px;background:#111827;color:#fff;font-weight:600;cursor:pointer}
  .btn-shimmer::before{content:"";position:absolute;inset:-150%;z-index:-2;
    background:conic-gradient(from 0deg,transparent 0 70%,#60a5fa 85%,transparent 100%);
    animation:girar 2.5s linear infinite}
  .btn-shimmer::after{content:"";position:absolute;inset:2px;border-radius:inherit;background:#111827;z-index:-1}
  .btn-shimmer span{position:relative}
  @keyframes girar{to{transform:rotate(360deg)}}
  .btn-shimmer:focus-visible{outline:3px solid #93c5fd;outline-offset:3px}
  @media (prefers-reduced-motion:reduce){.btn-shimmer::before{animation:none}}
</style>
```
(Probar en el navegador y ajustar colores a la marca.)

## Reglas de calidad

- Un solo botón "espectacular" por vista; el resto, sobrio.
- Contraste suficiente del texto sobre el efecto; foco visible con teclado.
- No usar efectos en bucle en formularios largos ni en apps de trabajo diario (distraen).

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido e indica el stack: web app de Google Apps Script (HTML puro con `HtmlService`) o proyecto React/Next.js/Tailwind.
4. Pide la revisión final en navegador (escritorio y móvil) y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Magic UI: botones animados y efectos llamativos".
Fuente de referencia: https://github.com/magicuidesign/magicui
Licencia de la fuente: MIT
Objetivo: diseñar botones y micro-interacciones de interfaz con buen feedback, accesibles y fieles a la marca.
Qué debes tener en cuenta:
- Pregúntame primero el stack. Si es Google Apps Script, entrega HTML + CSS + JavaScript sin build, sin React ni Tailwind, y usa google.script.run para el servidor.
- Inspírate en los patrones de la fuente, pero escribe código propio; no copies archivos completos de repositorios con licencia restringida.
- Anima solo transform y opacity cuando sea posible y respeta prefers-reduced-motion.
Flujo que debes seguir:
1. Confirmar stack y CTA principal.
2. Elegir un solo efecto (shimmer, ripple, pulso, arcoíris).
3. Implementar con transform/opacity y foco visible.
4. Agregar variante de movimiento reducido.
5. Probar en escritorio y móvil y listar lo verificado.
Reglas de calidad:
- Un efecto destacado por pantalla.
- Accesible con teclado y lectores de pantalla.
- Respetar prefers-reduced-motion.
- En Apps Script, HTML/CSS/JS sin build.
Antes de empezar, pregúntame: qué botón o CTA quieres mejorar, en qué proyecto y stack (Apps Script o React/Tailwind), y qué colores de marca usar. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Hazme un botón principal con efecto shimmer para la landing de Ingenia.co_work."
- "Recrea el ripple de Magic UI en CSS puro para mi web app de Apps Script."

## Crédito

Fuente original: https://github.com/magicuidesign/magicui · Licencia: MIT
