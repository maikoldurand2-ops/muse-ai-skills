# 09. PixelFX — 244 efectos pixel art en código

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/patch-gg/pixelfx
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** PixelFX: ¡244 efectos pixel art en código! (original: PixelFX：244 个像素特效代码！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

244 efectos pixel art, cada uno una pequeña pieza de código, más una skill para crear efectos propios (fuego, explosiones, agua, hielo, rayos, sci-fi, impactos, proyectiles, magia, clima, UI...).

## Qué incluye el repositorio

1 skill (pixelfx) y herramientas tools/render.mjs, tools/list.mjs, tools/new.mjs, tools/check.mjs.

## Requisitos

Node.js y un checkout del repositorio pixelfx.

## Flujo de trabajo

1. Buscar primero si ya existe un efecto: node tools/list.mjs <palabras>.
2. Renderizar y mirar la hoja de contacto: node tools/render.mjs <categoria>/<nombre>.
3. Para uno nuevo: describirlo en una línea con dirección de arte (qué es, cómo se mueve, paleta, timing).
4. Leer 2-3 efectos cercanos, crear borrador con node tools/new.mjs, renderizar, juzgar y corregir.
5. Verificar con node tools/check.mjs <id>.

## Reglas de calidad

- Un personaje que actúa tiene anticipación, pausa en el contacto y recuperación.
- Los efectos de una sola vez deben terminar vacíos; nada dibujado fuera del lienzo.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "PixelFX — 244 efectos pixel art en código".
Objetivo: 244 efectos pixel art, cada uno una pequeña pieza de código, más una skill para crear efectos propios (fuego, explosiones, agua, hielo, rayos, sci-fi, impactos, proyectiles, magia, clima, UI...).
Flujo que debes seguir:
1. Buscar primero si ya existe un efecto: node tools/list.mjs <palabras>.
2. Renderizar y mirar la hoja de contacto: node tools/render.mjs <categoria>/<nombre>.
3. Para uno nuevo: describirlo en una línea con dirección de arte (qué es, cómo se mueve, paleta, timing).
4. Leer 2-3 efectos cercanos, crear borrador con node tools/new.mjs, renderizar, juzgar y corregir.
5. Verificar con node tools/check.mjs <id>.
Reglas de calidad:
- Un personaje que actúa tiene anticipación, pausa en el contacto y recuperación.
- Los efectos de una sola vez deben terminar vacíos; nada dibujado fuera del lienzo.
Requisitos técnicos: Node.js y un checkout del repositorio pixelfx.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz una explosión pixel art y expórtala como secuencia PNG o GIF."
- "Crea un efecto de lluvia pixel art en loop para un fondo de video."

## Crédito

Repositorio original: https://github.com/patch-gg/pixelfx · Post: https://x.com/iskunzhenbai/status/2135292004678697401
