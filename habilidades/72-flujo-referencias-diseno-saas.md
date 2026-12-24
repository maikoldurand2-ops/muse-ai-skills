# 72. Flujo de referencias de diseño para webs SaaS con Muse AI

> Guía propia en español para **Muse AI**, basada en el flujo de 5 pasos del post de @0xjackkk y corregida con las mejoras de sus respuestas y con la verificación de los 8 sitios enlazados (24/12/2026). No incluye capturas, prompts de pago ni diseños de terceros.

- **Categoría:** Shaders, flujo de diseño y referencias SaaS (post 7 de @0xjackkk, 23/12/2026)
- **Post original:** https://x.com/0xjackkk/status/2135705301579899037
- **Publicado:** 23/12/2026, 08:53 (hora de São Paulo). Métricas al leerlo: ~13 mil impresiones, 101 likes, 135 guardados, 10 reposts, 7 respuestas, 1 cita.
- **Tipo:** método de trabajo (no es un repositorio). Usa como apoyo las habilidades 21-26, 30-36, 37, 62-69, 70 y 71.

## Qué propone el post

El autor dice que, para que Muse haga una web SaaS "de nivel gran empresa", basta con darle referencias visuales reales de 8 sitios en lugar de describir desde cero. Los agrupa así:

1. **Inspiración y dirección visual:** Recordmee, Recordmee 3D, Inspora, Launchpad Skills.
2. **Interfaz y componentes:** shadcn/ui, CTA Gallery.
3. **Animación y efectos:** Scrolltide Components, Scrolltide Shaders.

Y propone 5 pasos: elegir una referencia en Recordmee o Inspora; definir su layout, tipografía, paleta y dirección; elegir componentes en shadcn/ui o Scrolltide; elegir un fondo animado en Scrolltide Shaders; y pasar todo a Muse para que extraiga el lenguaje de diseño y lo reconstruya **sin copiar literalmente**.

## Qué dicen las respuestas (mejoras incorporadas)

- **No dar los 8 sitios a la vez:** "darle los 8 sitios de una vez hace que los estilos peleen entre sí". Propone 3 etapas: 1 referencia para layout y paleta → shadcn/ui para componentes → al final **un solo shader**, mirando también la velocidad de carga.
- **Delimitar qué se toma de la referencia:** "solo toma de este sitio la maquetación y el espacio en blanco; la paleta y la tipografía son las nuestras", para evitar una mezcla de estilos.
- **Primero un sistema de diseño unificado:** si no, por muchos componentes y shaders que se apilen, el resultado parece un collage.
- Dar referencias reales funciona mejor que repetir "hazlo más premium".

## Verificación de los 8 sitios (24/12/2026)

| # | Sitio del post | Resultado | Decisión |
|---|---|---|---|
| 1 | https://recordmee.com | 200. Galería visible gratis; los prompts y archivos `design.md` son de pago (créditos) | **Usar como inspiración visual gratuita** |
| 2 | https://3d.site.recordmee.com | **404** (`DEPLOYMENT_NOT_FOUND` en Vercel) | **Omitido.** Reemplazo vivo: https://recordmee.com/sections/3d (~55 diseños 3D) |
| 3 | https://inspora.design | 308 → 200. Gratis (pide cuenta solo para guardar) | **Usar como inspiración gratuita** |
| 4 | https://skill.lounchpad.com | **404** (`DEPLOYMENT_NOT_FOUND` en Vercel; `lounchpad.com` redirige a `recordmee.com`) | **Omitido** |
| 5 | https://ui.shadcn.com | 200. MIT | **Duplicado exacto de la habilidad 37** (shadcn/ui). No se crea habilidad nueva; se usa 37 |
| 6 | https://cta.gallery | 308 → 200. Gratis (galería de CTA hecha en Framer) | **Usar como inspiración gratuita** |
| 7 | https://scrolltide.co/components | 308 → 200. **De pago** (US$ 108/año o US$ 239 lifetime); 175 componentes hoy | **Omitido.** Alternativa gratuita MIT: habilidad **71** |
| 8 | https://scrolltide.co/shaders | 308 → 200. **De pago**; 277 shaders confirmados | **Omitido.** Alternativa gratuita MIT: habilidad **70** |

**Aviso de copyright:** la política de Scrolltide del 22/12/2026 prohíbe copiar o imitar con IA sus diseños de pago. Por eso esta guía no usa esas dos bibliotecas; se trabaja con las habilidades 70 y 71 (repositorios MIT) y con código propio.

## Índice de galerías gratuitas de inspiración

| Galería | Para qué sirve | Cómo usarla con Muse |
|---|---|---|
| [recordmee.com](https://recordmee.com) | Muchas webs de referencia, organizadas por sector | Elegir **una** referencia de layout; describirla o adjuntar una captura propia |
| [recordmee.com/sections/3d](https://recordmee.com/sections/3d) | Diseños 3D e inmersivos (~55) | Solo si el proyecto pide 3D; cuidar el peso en móvil |
| [inspora.design](https://inspora.design) | Inspiración de webs, marca, producto, motion y 3D | Buscar referencias por tipo de sección o estilo |
| [cta.gallery](https://cta.gallery) | Botones y bloques de llamada a la acción de webs reales | Elegir **una** idea de CTA al final, en el paso de componentes |

Las galerías son para **mirar y describir**, no para copiar. No pegues en Muse prompts, archivos `design.md` ni código que no tengas derecho a usar.

## Flujo corregido en 5 pasos

1. **Elegir UNA sola referencia principal** en Recordmee o Inspora (o en `recordmee.com/sections/3d` si hace falta 3D). No entregar los 8 sitios juntos.
2. **Delimitar qué se toma de ella:** solo **layout, tipografía (jerarquía y tamaños) y espaciado**. Decir explícitamente qué es **marca propia**: logo, paleta, tipografías de marca, tono de los textos e imágenes.
3. **Crear primero el sistema de diseño** (tokens de color, escala tipográfica, escala de espaciado, radios, sombras) con las habilidades 21-26 y 30-36, y aprobarlo antes de construir páginas.
4. **Componentes e interacciones:** usar **37 shadcn/ui** (React) o, para botones y micro-interacciones, **62-69**; para tarjetas o carruseles con física, **71**. Para ideas de CTA, mirar una sola de CTA Gallery. En Apps Script, HTML + CSS + JS puros.
5. **Al final, UN solo fondo shader** en el Hero con la habilidad **70**, con respaldo estático, pausa fuera de pantalla, respeto a movimiento reducido y prueba de velocidad en móvil.

## Prompt en español (versión corregida)

```text
Quiero diseñar una web [tipo de web: landing SaaS / sitio de servicios / web app] para [marca].

Te paso UNA sola referencia visual: [enlace o captura de Recordmee / Inspora].
De esa referencia toma SOLO: la estructura del layout, la jerarquía tipográfica y el sistema de espaciado.
Son de MI marca y no deben cambiar: [logo], paleta [colores], tipografías [fuentes], tono [formal/cercano] y [imágenes o textos].
No mezcles estilos de otras webs.

Paso 1: propón un sistema de diseño unificado (colores, escala tipográfica, espaciado, radios, sombras, estados de botones) y muéstramelo antes de construir.
Paso 2: cuando lo apruebe, construye la página con ese sistema usando [shadcn/ui en React / HTML, CSS y JavaScript puros para Google Apps Script].
Paso 3: añade micro-interacciones solo donde tengan una intención clara (feedback de clic, foco, carga).
Paso 4: al final, si lo apruebo, agrega UN solo fondo animado suave en el Hero, con versión estática de respaldo, pausa fuera de pantalla y respeto a prefers-reduced-motion. Cuida la velocidad en móvil.

Evita los layouts genéricos de plantilla de IA. Inspírate en la referencia, pero no la copies.
Antes de empezar, pregúntame lo que falte. Respóndeme siempre en español.
```

## Prompt original del post (traducción al español)

> "Estudia estas referencias de diseño que te doy y extrae su tipografía, su paleta de colores, su sistema de espaciado, su estructura de layout, sus formas de interacción y su estilo de animación. Primero crea un sistema de diseño coherente de principio a fin y luego, sobre ese sistema, ayúdame a construir el sitio. Evita por completo los layouts baratos de plantilla genérica de IA y haz que cada detalle de interacción tenga una intención de diseño clara."

El original habla de "estas referencias" en plural; la versión corregida lo limita a **una** referencia y separa lo que es marca propia.

## Relación con otras habilidades

- **21-26:** normas de layout y espaciado de grandes empresas (paso 3).
- **30-36:** estilo, paleta, `DESIGN.md` y evitar el aspecto genérico de IA (paso 3).
- **37:** shadcn/ui, el sitio 5 del post (paso 4).
- **62-69:** botones y micro-interacciones (paso 4).
- **70 y 71:** alternativas gratuitas MIT a los sitios de pago de Scrolltide (pasos 4 y 5).
- **38-39:** revisión final de calidad y rendimiento.

## Reglas de calidad

- Una sola referencia principal por proyecto.
- Separar lo que se toma de la referencia (layout, tipografía, espaciado) de la marca propia.
- Sistema de diseño aprobado antes de construir.
- Un solo shader, al final, probado en móvil.
- No usar sitios caídos, ni contenido de pago o restringido, ni copiar diseños de terceros.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo).
3. Elige una referencia en una de las galerías gratuitas y completa el prompt corregido.
4. Aprueba el sistema de diseño antes de que Muse construya.
5. Pide revisión en escritorio y móvil, incluida la velocidad del Hero.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Flujo de referencias de diseño para webs SaaS".
Origen: post de @0xjackkk https://x.com/0xjackkk/status/2135705301579899037 (flujo corregido)
Objetivo: diseñar webs con una dirección visual clara usando referencias reales, sin mezclar estilos ni copiar.
Reglas:
- Trabaja con UNA sola referencia principal. No me pidas ni uses muchos sitios a la vez.
- De la referencia toma solo layout, jerarquía tipográfica y espaciado; la marca (logo, paleta, fuentes, tono) es la mía.
- Primero propón un sistema de diseño y espera mi aprobación.
- Para componentes usa shadcn/ui (habilidad 37) en React, o HTML/CSS/JS puros en Google Apps Script; botones y micro-interacciones con las habilidades 62-69 y 71.
- El fondo shader va al final, uno solo, con la habilidad 70 y cuidado en móvil.
- Usa solo las galerías gratuitas: recordmee.com, recordmee.com/sections/3d, inspora.design y cta.gallery. No uses sitios caídos ni bibliotecas de pago de Scrolltide.
- Inspírate, no copies.
Antes de empezar, pregúntame: qué web es, para qué marca, qué referencia elegí y el stack. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Quiero una landing para Ingenia.co_work; esta es mi referencia de Recordmee, pero con mis colores y mi logo."
- "Diseña la portada de mi web app con esta referencia de Inspora y, al final, un fondo suave en el Hero que no pese en celular."

## Crédito

Idea del flujo: post de @0xjackkk https://x.com/0xjackkk/status/2135705301579899037 · Mejoras de las respuestas del hilo · Galerías: recordmee.com, inspora.design, cta.gallery
