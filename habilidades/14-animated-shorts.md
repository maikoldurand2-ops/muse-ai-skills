# 14. Animated Shorts — cortos animados con historia

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/mromidev/claude-animated-shorts
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** Animated Shorts: cortos animados con historia. (original: Animated Shorts：动画故事短片！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Crea cortos verticales animados de historia de unos 55-70 s en estilo 'personajes 2D en un mundo 3D colorido': personajes planos tipo tarjeta con contorno de tinta, pueblo o mundo 3D pintado, cielo saturado, fondos con desenfoque, cámaras deslizantes, narración, efectos sintetizados y música tipo marcha. Render con three.js.

## Qué incluye el repositorio

1 skill.

## Requisitos

Node.js, three.js y Remotion.

## Flujo de trabajo

1. Escribir una historia corta con inicio, conflicto y cierre.
2. Diseñar personajes 2D y mundo 3D.
3. Animar cámaras y acciones.
4. Agregar narración, efectos y música.
5. Renderizar en vertical 9:16 y revisar.

## Reglas de calidad

- Duración objetivo 55-70 s.
- Mantener la coherencia visual del estilo en todas las escenas.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Animated Shorts — cortos animados con historia".
Objetivo: Crea cortos verticales animados de historia de unos 55-70 s en estilo 'personajes 2D en un mundo 3D colorido': personajes planos tipo tarjeta con contorno de tinta, pueblo o mundo 3D pintado, cielo saturado, fondos con desenfoque, cámaras deslizantes, narración, efectos sintetizados y música tipo marcha. Render con three.js.
Flujo que debes seguir:
1. Escribir una historia corta con inicio, conflicto y cierre.
2. Diseñar personajes 2D y mundo 3D.
3. Animar cámaras y acciones.
4. Agregar narración, efectos y música.
5. Renderizar en vertical 9:16 y revisar.
Reglas de calidad:
- Duración objetivo 55-70 s.
- Mantener la coherencia visual del estilo en todas las escenas.
Requisitos técnicos: Node.js, three.js y Remotion.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz un corto animado vertical de 60 s que cuente la historia de mi emprendimiento de donas."
- "Crea una historia animada 'qué pasaría si...' de 1 minuto."

## Crédito

Repositorio original: https://github.com/mromidev/claude-animated-shorts · Post: https://x.com/iskunzhenbai/status/2135292004678697401
