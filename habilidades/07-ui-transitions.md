# 07. UI Transitions — 43+ transiciones de interfaz pulidas

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/Jakubantalik/transitions.dev
- **Licencia declarada en GitHub:** Other
- **Descripción en el post:** UI Transitions: ¡más de 43 transiciones de interfaz pulidas! (original: UI Transitions：43+ 精修转场动效！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Biblioteca de 43+ transiciones de UI listas para producción (badges, dropdowns, modales, cambios de página, pop-in de números, intercambio de texto/iconos, check de éxito, skeletons, shimmer, tabs...) y skills para aplicarlas o pulir movimiento existente.

## Qué incluye el repositorio

transitions-dev, transitions-ds (componentes de design system), transitions-polish (tokens de duración, distancia, escala, blur y easing), transitions-ui-generation (efecto de UI generándose), más un agente que escanea código.

## Requisitos

CSS (y algo de JS para algunas transiciones). Licencia 'Other': revisar antes de redistribuir.

## Flujo de trabajo

1. Identificar qué hace el movimiento (abrir modal, cerrar dropdown, etc.).
2. Elegir la receta cuya función coincide (importa el uso, no el número).
3. Instalar las variables de tokens si faltan.
4. Pegar el CSS de la receta y conectar las clases/hooks HTML documentados.
5. Conservar el bloque prefers-reduced-motion.

## Reglas de calidad

- Asimetría abrir/cerrar, hover-in vs hover-out, offsets de stagger y retrasos de intención.
- No reescribir selectores ni quitar accesibilidad.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "UI Transitions — 43+ transiciones de interfaz pulidas".
Objetivo: Biblioteca de 43+ transiciones de UI listas para producción (badges, dropdowns, modales, cambios de página, pop-in de números, intercambio de texto/iconos, check de éxito, skeletons, shimmer, tabs...) y skills para aplicarlas o pulir movimiento existente.
Flujo que debes seguir:
1. Identificar qué hace el movimiento (abrir modal, cerrar dropdown, etc.).
2. Elegir la receta cuya función coincide (importa el uso, no el número).
3. Instalar las variables de tokens si faltan.
4. Pegar el CSS de la receta y conectar las clases/hooks HTML documentados.
5. Conservar el bloque prefers-reduced-motion.
Reglas de calidad:
- Asimetría abrir/cerrar, hover-in vs hover-out, offsets de stagger y retrasos de intención.
- No reescribir selectores ni quitar accesibilidad.
Requisitos técnicos: CSS (y algo de JS para algunas transiciones). Licencia 'Other': revisar antes de redistribuir.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Anima una interfaz de app donde aparece un modal, un dropdown y un check de éxito con transiciones pulidas."
- "Haz que este titular aparezca como si una IA lo estuviera generando."

## Crédito

Repositorio original: https://github.com/Jakubantalik/transitions.dev · Post: https://x.com/iskunzhenbai/status/2135292004678697401
