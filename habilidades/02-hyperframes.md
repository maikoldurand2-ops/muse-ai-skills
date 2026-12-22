# 02. HyperFrames — escribir HTML y renderizar video

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/heygen-com/hyperframes
- **Licencia declarada en GitHub:** Apache License 2.0
- **Descripción en el post:** HyperFrames: ¡escribe HTML y renderiza video! (original: HyperFrames：写 HTML 渲染视频！)
- **Nombre en el video del post:** 02 HyperFrames / 04 HyperFrames CLI

## Qué hace

Editor de video con IA de código abierto de HeyGen: se escribe HTML (con GSAP) y se renderiza a MP4. Sirve para películas de lanzamiento, explicativos, videoclips, gráficos, mapas, clips verticales, títulos, subtítulos y overlays. Maiko ya tiene un fork: maikoldurand2-ops/hyperframes.

## Qué incluye el repositorio

Skills principales: hyperframes, hyperframes-cli, hyperframes-registry (unos 450 bloques listos: transiciones, títulos, kinetic type, subtítulos, gráficos, 3D), media-use, reverse-any-video, remotion-to-hyperframes, slideshow, style-sampling, figma, más doctrinas internas de movimiento y transiciones.

## Requisitos

Node.js 22.19 o superior. CLI: npx hyperframes (crear proyecto, previsualizar, renderizar).

## Flujo de trabajo

1. Definir formato, duración y fps.
2. Crear la composición HTML: cada elemento con tiempo lleva class='clip', data-start y data-duration (en segundos).
3. La duración total es el data-duration de la raíz.
4. Construir UNA timeline pausada y registrarla en window.__timelines.
5. Previsualizar, revisar fotogramas clave y renderizar a MP4.

## Reglas de calidad

- Nada de Date.now(), Math.random() sin semilla, timers ni bucles infinitos: todo lo visible es función del tiempo de la timeline (render determinista).
- Animar transforms (no left/top/width/height) y no mezclar transform CSS con transform de GSAP.
- No animar display/visibility en un .clip; animar un hijo.
- Rutas de assets relativas assets/...; fuentes externas declaradas con @font-face hacia un archivo local.
- Corrección de color, grano, blur y viñetas sobre footage con las herramientas de medios de HyperFrames, no con filtros CSS.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "HyperFrames — escribir HTML y renderizar video".
Objetivo: Editor de video con IA de código abierto de HeyGen: se escribe HTML (con GSAP) y se renderiza a MP4. Sirve para películas de lanzamiento, explicativos, videoclips, gráficos, mapas, clips verticales, títulos, subtítulos y overlays. Maiko ya tiene un fork: maikoldurand2-ops/hyperframes.
Flujo que debes seguir:
1. Definir formato, duración y fps.
2. Crear la composición HTML: cada elemento con tiempo lleva class='clip', data-start y data-duration (en segundos).
3. La duración total es el data-duration de la raíz.
4. Construir UNA timeline pausada y registrarla en window.__timelines.
5. Previsualizar, revisar fotogramas clave y renderizar a MP4.
Reglas de calidad:
- Nada de Date.now(), Math.random() sin semilla, timers ni bucles infinitos: todo lo visible es función del tiempo de la timeline (render determinista).
- Animar transforms (no left/top/width/height) y no mezclar transform CSS con transform de GSAP.
- No animar display/visibility en un .clip; animar un hijo.
- Rutas de assets relativas assets/...; fuentes externas declaradas con @font-face hacia un archivo local.
- Corrección de color, grano, blur y viñetas sobre footage con las herramientas de medios de HyperFrames, no con filtros CSS.
Requisitos técnicos: Node.js 22.19 o superior. CLI: npx hyperframes (crear proyecto, previsualizar, renderizar).
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Crea con HyperFrames un video HTML de 15 s que convierta esta imagen en un póster animado."
- "Haz un clip vertical 9:16 con título cinético y subtítulos para mi marca."

## Crédito

Repositorio original: https://github.com/heygen-com/hyperframes · Post: https://x.com/iskunzhenbai/status/2135292004678697401
