# 05. FFmpeg Skill — 41 herramientas de edición local

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/kajisho5/ffmpeg-skill
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** FFmpeg Skill: ¡41 herramientas de edición que corren en local! (original: FFmpeg Skill：41 个剪辑工具本地跑！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Editor de video y audio local para agentes: 41 herramientas FFmpeg con contrato legible por máquina y servidor MCP. Corta, une, reencuadra, cambia velocidad, pone subtítulos, overlays, quita silencios, sincroniza, normaliza loudness, convierte HDR a SDR y exporta por plataforma. Sin nube ni claves de API.

## Qué incluye el repositorio

1 skill principal (ffmpeg-skill) y un servidor MCP.

## Requisitos

FFmpeg instalado en la máquina donde corre el agente.

## Flujo de trabajo

1. Inspeccionar el archivo (duración, resolución, fps, audio).
2. Aplicar la operación pedida (cortar, unir, reencuadrar a 9:16, velocidad, subtítulos, overlays).
3. Normalizar loudness para la plataforma de destino.
4. Exportar con el preset de la plataforma (Reels, TikTok, YouTube, WhatsApp) y verificar el resultado.

## Reglas de calidad

- Trabajar sobre copias; nunca sobrescribir el original sin permiso.
- Verificar el archivo final con ffprobe.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "FFmpeg Skill — 41 herramientas de edición local".
Objetivo: Editor de video y audio local para agentes: 41 herramientas FFmpeg con contrato legible por máquina y servidor MCP. Corta, une, reencuadra, cambia velocidad, pone subtítulos, overlays, quita silencios, sincroniza, normaliza loudness, convierte HDR a SDR y exporta por plataforma. Sin nube ni claves de API.
Flujo que debes seguir:
1. Inspeccionar el archivo (duración, resolución, fps, audio).
2. Aplicar la operación pedida (cortar, unir, reencuadrar a 9:16, velocidad, subtítulos, overlays).
3. Normalizar loudness para la plataforma de destino.
4. Exportar con el preset de la plataforma (Reels, TikTok, YouTube, WhatsApp) y verificar el resultado.
Reglas de calidad:
- Trabajar sobre copias; nunca sobrescribir el original sin permiso.
- Verificar el archivo final con ffprobe.
Requisitos técnicos: FFmpeg instalado en la máquina donde corre el agente.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Corta este video de 0:12 a 0:45, pásalo a vertical 9:16 y normaliza el audio para Reels."
- "Une estos 3 clips con transiciones y agrega los subtítulos de este .srt."

## Crédito

Repositorio original: https://github.com/kajisho5/ffmpeg-skill · Post: https://x.com/iskunzhenbai/status/2135292004678697401
