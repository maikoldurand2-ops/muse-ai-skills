# 17. Animation Skills — 16 estilos de animación para videos cortos

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/artemnovitckii/claude-animation-skills
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** Animation Skills: 16 habilidades de animación para videos cortos. (original: Animation Skills：16 个动画技能做短视频！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Dieciséis skills que hacen animaciones para reels sin necesidad de grabar nada: se escribe el nombre del estilo y la idea.

## Qué incluye el repositorio

16 skills: anthropic (horizonte fijo, estilo películas de lanzamiento), breakdown (vista explosionada 3D), dan-koe (línea minimalista blanco y negro), graph (gráfico de línea con número que sube), kurzgesagt, low-poly, map-route (mapa 3D con ruta), minecraft, minimalistic-graphics, ps2, roblox, sims, stick-figure, vox (collage de papel), zach-d-films / zach-3d-films (explicativos 3D 'qué pasaría si').

## Requisitos

Node.js; three.js/Remotion según el estilo.

## Flujo de trabajo

1. Elegir el estilo.
2. Dar la idea o el texto.
3. Generar la animación en código.
4. Renderizar en vertical y revisar.

## Reglas de calidad

- Usar los estilos como inspiración estética, sin usar marcas registradas de terceros en piezas comerciales.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Animation Skills — 16 estilos de animación para videos cortos".
Objetivo: Dieciséis skills que hacen animaciones para reels sin necesidad de grabar nada: se escribe el nombre del estilo y la idea.
Flujo que debes seguir:
1. Elegir el estilo.
2. Dar la idea o el texto.
3. Generar la animación en código.
4. Renderizar en vertical y revisar.
Reglas de calidad:
- Usar los estilos como inspiración estética, sin usar marcas registradas de terceros en piezas comerciales.
Requisitos técnicos: Node.js; three.js/Remotion según el estilo.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz un reel estilo Vox (collage) sobre el aumento del gasto en IA."
- "Anima un gráfico de línea estilo 'graph' que cuente de 0 a 100."

## Crédito

Repositorio original: https://github.com/artemnovitckii/claude-animation-skills · Post: https://x.com/iskunzhenbai/status/2135292004678697401
