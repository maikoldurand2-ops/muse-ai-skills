# 20. Claude Remotion — motion graphics profesionales con Remotion

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/haidrrrry/claude-remotion-skill
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** Claude Remotion: habilidad práctica de motion design con Remotion. (original: Claude Remotion：Remotion 动效实战技能！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Skill que enseña a crear y editar videos de motion graphics profesionales con Remotion: edición con IA, B-roll, subtítulos, diseño de sonido, desde un solo prompt. Produce motion graphics deterministas y editables (texto, colores y tiempos exactos).

## Qué incluye el repositorio

remotion-motion-graphics/SKILL.md (flujo + 10 reglas de movimiento no negociables), references/motion-patterns.md (17 componentes listos: reveals, corrección de color, grano, Ken Burns, contadores, transiciones, subtítulos), references/design-rules.md (paletas, tipografía, ritmo, sonido, checklist) y assets/theme.ts.

## Requisitos

Node.js + Remotion.

## Flujo de trabajo

1. Definir objetivo, formato y duración.
2. Elegir tema (colores, easings, presets de spring).
3. Construir escenas con los patrones de movimiento.
4. Agregar subtítulos o sonido si aplica.
5. Extraer fotogramas con ffmpeg, inspeccionarlos visualmente y corregir antes de entregar.

## Reglas de calidad

- Springs y curvas bezier, nunca interpolación lineal.
- Entradas con 3 propiedades (fade + subida + escala), nunca solo opacidad.
- Coreografía escalonada (desfases de 3-6 fotogramas).
- Fondos con malla de degradado en movimiento + corrección + grano + viñeta.
- Ken Burns en cada imagen fija.
- Nunca entregar un render sin verificar fotogramas.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Claude Remotion — motion graphics profesionales con Remotion".
Objetivo: Skill que enseña a crear y editar videos de motion graphics profesionales con Remotion: edición con IA, B-roll, subtítulos, diseño de sonido, desde un solo prompt. Produce motion graphics deterministas y editables (texto, colores y tiempos exactos).
Flujo que debes seguir:
1. Definir objetivo, formato y duración.
2. Elegir tema (colores, easings, presets de spring).
3. Construir escenas con los patrones de movimiento.
4. Agregar subtítulos o sonido si aplica.
5. Extraer fotogramas con ffmpeg, inspeccionarlos visualmente y corregir antes de entregar.
Reglas de calidad:
- Springs y curvas bezier, nunca interpolación lineal.
- Entradas con 3 propiedades (fade + subida + escala), nunca solo opacidad.
- Coreografía escalonada (desfases de 3-6 fotogramas).
- Fondos con malla de degradado en movimiento + corrección + grano + viñeta.
- Ken Burns en cada imagen fija.
- Nunca entregar un render sin verificar fotogramas.
Requisitos técnicos: Node.js + Remotion.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz una intro de marca de 8 s con logo animado y kinetic typography en Remotion."
- "Crea un reel vertical sin rostro de 30 s con subtítulos animados."

## Crédito

Repositorio original: https://github.com/haidrrrry/claude-remotion-skill · Post: https://x.com/iskunzhenbai/status/2135292004678697401
