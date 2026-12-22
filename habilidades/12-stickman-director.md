# 12. Stickman Director — de un guion a animación de muñecos de palitos

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/doorlessai/stickman-video-director
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** Stickman Director: convierte un guion en animación de muñecos de palitos. (original: Stickman Director：脚本变火柴人动画！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Convierte temas, notas, artículos o guiones en videos MP4 animados 2D de muñecos de palitos o pizarra, para explicativos, historias cortas, canales sin rostro, Shorts y TikTok. Más de 20 estilos, con voz en off, subtítulos y efectos de sonido.

## Qué incluye el repositorio

1 skill (directing-stickman-videos).

## Requisitos

Node.js y herramientas de render del repo; TTS para la voz.

## Flujo de trabajo

1. Convertir el tema o guion en escenas.
2. Elegir estilo visual (de los más de 20).
3. Generar voz en off, subtítulos y efectos.
4. Animar y renderizar el MP4.
5. Revisar sincronía voz-imagen.

## Reglas de calidad

- Ritmo de historia corta: gancho al inicio, desarrollo, cierre.
- Subtítulos legibles en vertical.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Stickman Director — de un guion a animación de muñecos de palitos".
Objetivo: Convierte temas, notas, artículos o guiones en videos MP4 animados 2D de muñecos de palitos o pizarra, para explicativos, historias cortas, canales sin rostro, Shorts y TikTok. Más de 20 estilos, con voz en off, subtítulos y efectos de sonido.
Flujo que debes seguir:
1. Convertir el tema o guion en escenas.
2. Elegir estilo visual (de los más de 20).
3. Generar voz en off, subtítulos y efectos.
4. Animar y renderizar el MP4.
5. Revisar sincronía voz-imagen.
Reglas de calidad:
- Ritmo de historia corta: gancho al inicio, desarrollo, cierre.
- Subtítulos legibles en vertical.
Requisitos técnicos: Node.js y herramientas de render del repo; TTS para la voz.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Convierte este guion en un video de muñecos de palitos de 45 s con voz en off."
- "Haz un explicativo estilo pizarra sobre cómo funciona mi servicio."

## Crédito

Repositorio original: https://github.com/doorlessai/stickman-video-director · Post: https://x.com/iskunzhenbai/status/2135292004678697401
