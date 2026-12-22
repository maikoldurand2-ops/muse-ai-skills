# 18. Motion Skills — habilidades de motion graphics

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/iart-ai/motion-skills
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** Motion Skills: 56 habilidades de motion graphics. (original: Motion Skills：56 个动效图形技能！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Colección abierta que enseña a un agente a hacer motion graphics, animación y video: kinetic typography, visualización de datos, explicativos, TikTok/Reels, WebGL, Manim. El post dice 56 habilidades en 19 paquetes instalables; en el repositorio se ven 10 carpetas de skills principales.

## Qué incluye el repositorio

10 skills en skills/: animated-infographic, animation-principles, chart-animation, explainer-video, javascript-animation, lower-thirds, motion-art-direction, remotion-video, repo-launch-video, talking-head-b-roll.

## Requisitos

Node.js; canvas/JavaScript o Remotion según la skill.

## Flujo de trabajo

1. Elegir la skill según el pedido (infografía, gráfico animado, lower third, explicativo, b-roll...).
2. Reunir los datos reales (CSV, cifras, guion).
3. Definir dirección de arte y ritmo.
4. Dibujar cuadro a cuadro en código y renderizar.

## Reglas de calidad

- Los gráficos animados usan solo datos proporcionados o verificados.
- Lower thirds como video con transparencia.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Motion Skills — habilidades de motion graphics".
Objetivo: Colección abierta que enseña a un agente a hacer motion graphics, animación y video: kinetic typography, visualización de datos, explicativos, TikTok/Reels, WebGL, Manim. El post dice 56 habilidades en 19 paquetes instalables; en el repositorio se ven 10 carpetas de skills principales.
Flujo que debes seguir:
1. Elegir la skill según el pedido (infografía, gráfico animado, lower third, explicativo, b-roll...).
2. Reunir los datos reales (CSV, cifras, guion).
3. Definir dirección de arte y ritmo.
4. Dibujar cuadro a cuadro en código y renderizar.
Reglas de calidad:
- Los gráficos animados usan solo datos proporcionados o verificados.
- Lower thirds como video con transparencia.
Requisitos técnicos: Node.js; canvas/JavaScript o Remotion según la skill.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Convierte este CSV en un video de gráfico de barras animado."
- "Agrega lower thirds animados con mi nombre y cargo a este video."

## Crédito

Repositorio original: https://github.com/iart-ai/motion-skills · Post: https://x.com/iskunzhenbai/status/2135292004678697401
