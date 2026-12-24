# 39. Modern Web Guidance

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/GoogleChrome/modern-web-guidance
- **Estrellas en GitHub:** 31.487 (verificado el 24/12/2026)
- **Licencia:** Apache-2.0.

## Qué hace

Conjunto de skills mantenido por los equipos de Google Chrome, Microsoft Edge, Mozilla Firefox y MDN que da a los agentes buenas prácticas actuales de la plataforma web y datos de compatibilidad entre navegadores, para evitar patrones antiguos y JavaScript innecesario.

## Qué incluye

- Guías seleccionadas por expertos sobre APIs modernas, rendimiento, accesibilidad y alternativas responsables (fallbacks ligeros en vez de polyfills pesados).
- Áreas: experiencia de usuario (View Transitions, animaciones), layout CSS (container queries, subgrid, oklch, text-wrap), rendimiento (INP, scheduler.yield), formularios y UI (Popover API, diálogos, anchor positioning), accesibilidad e IA integrada en el navegador.
- Cubre **284 funciones web modernas**.
- CLI: `npx modern-web-guidance@latest search "..."`, `retrieve "id"` y `legacy-scan .` para encontrar patrones antiguos.

## Cuándo usarla

Cuando Maiko construye o moderniza sitios y web apps y quiere usar funciones nativas del navegador con buena compatibilidad, en lugar de librerías pesadas.

## Requisitos y configuración

- Para el CLI original: Node.js 22 o posterior. Los criterios se pueden aplicar sin instalarlo.

## Flujo de trabajo

1. Identificar la función que se quiere implementar.
2. Buscar la guía moderna correspondiente.
3. Comprobar compatibilidad en Chrome, Edge, Firefox y Safari.
4. Implementar con un fallback ligero si hace falta.
5. Revisar rendimiento y accesibilidad.

## Reglas de calidad

- Preferir APIs nativas de la plataforma cuando tengan buen soporte.
- No usar polyfills pesados si hay una alternativa ligera.
- Verificar compatibilidad antes de usar funciones muy nuevas.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Modern Web Guidance".
Fuente de referencia: https://github.com/GoogleChrome/modern-web-guidance
Objetivo: Conjunto de skills mantenido por los equipos de Google Chrome, Microsoft Edge, Mozilla Firefox y MDN que da a los agentes buenas prácticas actuales de la plataforma web y datos de compatibilidad entre navegadores, para evitar patrones antiguos y JavaScript innecesario.
Qué debes tener en cuenta:
- Usa soluciones modernas y nativas de la plataforma web cuando tengan buen soporte, y evita patrones antiguos o librerías pesadas.
- Indica la compatibilidad entre navegadores y el fallback si hace falta.
- Cuida rendimiento y accesibilidad.
Flujo que debes seguir:
1. Identificar la función que se quiere implementar.
2. Buscar la guía moderna correspondiente.
3. Comprobar compatibilidad en Chrome, Edge, Firefox y Safari.
4. Implementar con un fallback ligero si hace falta.
5. Revisar rendimiento y accesibilidad.
Reglas de calidad:
- Preferir APIs nativas de la plataforma cuando tengan buen soporte.
- No usar polyfills pesados si hay una alternativa ligera.
- Verificar compatibilidad antes de usar funciones muy nuevas.
Antes de empezar, pregúntame: qué función necesitas, en qué proyecto y qué navegadores deben soportarse. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz un diálogo modal accesible con elementos nativos del navegador."
- "Revisa este sitio y dime qué patrones antiguos conviene modernizar."

## Crédito

Fuente original: https://github.com/GoogleChrome/modern-web-guidance · Licencia: Apache-2.0.
