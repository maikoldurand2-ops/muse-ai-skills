# 19. Blender Skills — flujo de trabajo de animación 3D en Blender

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/EL4CTEO/blender-skills
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** Blender Skills: flujo de trabajo de animación 3D con Blender. (original: Blender Skills：Blender 三维动画工作流！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Flujos profesionales de Blender 5.3 como Agent Skills: modelado, UVs, PBR, baking, rigging, animación, exportación y control de calidad.

## Qué incluye el repositorio

28 skills, entre ellas blender-core, blender-animation, blender-camera-framing, blender-lighting-lookdev, blender-rendering, blender-compositing, blender-pbr-materials, blender-geometry-nodes, blender-simulation, blender-video-editing, blender-stylized-npr, blender-weather-fx, blender-export-pipelines, blender-asset-qa.

## Requisitos

Blender 5.2 LTS o 5.3 instalado; control por Python (bpy) vía MCP o CLI headless.

## Flujo de trabajo

1. Planificar el proyecto desde el bloqueo de escena.
2. Modelar, materiales y luz.
3. Animar con keyframes, curvas y NLA; encuadrar la cámara.
4. Renderizar y componer.
5. Revisar calidad (asset QA) y exportar.

## Reglas de calidad

- Revisar encuadre y áreas seguras en todos los fotogramas.
- Verificar el render final, no solo la vista previa.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Blender Skills — flujo de trabajo de animación 3D en Blender".
Objetivo: Flujos profesionales de Blender 5.3 como Agent Skills: modelado, UVs, PBR, baking, rigging, animación, exportación y control de calidad.
Flujo que debes seguir:
1. Planificar el proyecto desde el bloqueo de escena.
2. Modelar, materiales y luz.
3. Animar con keyframes, curvas y NLA; encuadrar la cámara.
4. Renderizar y componer.
5. Revisar calidad (asset QA) y exportar.
Reglas de calidad:
- Revisar encuadre y áreas seguras en todos los fotogramas.
- Verificar el render final, no solo la vista previa.
Requisitos técnicos: Blender 5.2 LTS o 5.3 instalado; control por Python (bpy) vía MCP o CLI headless.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Crea en Blender una animación 3D de 10 s de un logo girando con luz de estudio."
- "Haz una escena 3D de producto con cámara en órbita y expórtala en MP4."

## Crédito

Repositorio original: https://github.com/EL4CTEO/blender-skills · Post: https://x.com/iskunzhenbai/status/2135292004678697401
