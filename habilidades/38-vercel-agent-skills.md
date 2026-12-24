# 38. Vercel Agent Skills (web-design-guidelines y react-best-practices)

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/vercel-labs/agent-skills
- **Estrellas en GitHub:** 36.313 (verificado el 24/12/2026)
- **Licencia:** **Sin licencia declarada en el repositorio**: GitHub no encuentra archivo LICENSE. El README incluye al final una sección que dice "MIT", y el SKILL.md de `react-best-practices` indica `license: MIT`, pero no hay texto de licencia publicado. Por eso aquí solo hay un resumen propio en español, sin copiar su contenido.

## Qué hace

Colección oficial de skills de Vercel para agentes. Las dos más útiles para interfaces son `web-design-guidelines`, que revisa código de UI contra buenas prácticas web, y `react-best-practices`, con reglas de rendimiento para React y Next.js ordenadas por impacto.

## Qué incluye

- `web-design-guidelines`: auditoría de más de 100 reglas sobre accesibilidad, foco visible, formularios, animación (movimiento reducido, transformaciones), tipografía, imágenes, rendimiento, navegación y estado en la URL, modo oscuro, interacción táctil e internacionalización.
- `react-best-practices`: el README habla de más de 40 reglas en 8 categorías; el SKILL.md actual menciona 70 reglas en 8 categorías. Categorías: eliminar cascadas de carga (crítico), tamaño del bundle (crítico), rendimiento en servidor, obtención de datos en cliente, evitar renders innecesarios, rendimiento de renderizado y microoptimizaciones de JavaScript.
- Otras skills del repositorio: `vercel-optimize`, `writing-guidelines`, `react-native-skills`, `react-view-transitions`, `composition-patterns` y `deploy-to-vercel`.
- Formato Agent Skills; instalación con `npx skills add vercel-labs/agent-skills`.

## Cuándo usarla

Para revisar la calidad y el rendimiento de webs y apps React de Ingenia.co_work o de clientes antes de entregarlas, y para pedirle a Muse AI una auditoría ordenada de accesibilidad y UX.

## Requisitos y configuración

- Ninguno para aplicar los criterios. Para instalar las skills originales: Node.js.

## Flujo de trabajo

1. Identificar las pantallas o archivos a revisar.
2. Revisar accesibilidad, foco, formularios, imágenes y adaptación.
3. En React, revisar cargas en cascada, bundle, renders y datos.
4. Ordenar los hallazgos por impacto.
5. Corregir y volver a revisar.

## Reglas de calidad

- Priorizar lo que más afecta al usuario: accesibilidad y tiempos de carga.
- Indicar archivo y línea de cada hallazgo cuando sea posible.
- No cambiar el comportamiento funcional al optimizar sin avisar.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Vercel Agent Skills (web-design-guidelines y react-best-practices)".
Fuente de referencia: https://github.com/vercel-labs/agent-skills
Objetivo: Colección oficial de skills de Vercel para agentes. Las dos más útiles para interfaces son `web-design-guidelines`, que revisa código de UI contra buenas prácticas web, y `react-best-practices`, con reglas de rendimiento para React y Next.js ordenadas por impacto.
Qué debes tener en cuenta:
- Revisa mi interfaz contra buenas prácticas web: accesibilidad, foco, formularios, animación, imágenes, rendimiento, navegación y adaptación.
- Si es React o Next.js, revisa también rendimiento: cascadas de carga, bundle, renders innecesarios y obtención de datos.
- Entrega los hallazgos ordenados por impacto con su ubicación y la corrección propuesta.
Flujo que debes seguir:
1. Identificar las pantallas o archivos a revisar.
2. Revisar accesibilidad, foco, formularios, imágenes y adaptación.
3. En React, revisar cargas en cascada, bundle, renders y datos.
4. Ordenar los hallazgos por impacto.
5. Corregir y volver a revisar.
Reglas de calidad:
- Priorizar lo que más afecta al usuario: accesibilidad y tiempos de carga.
- Indicar archivo y línea de cada hallazgo cuando sea posible.
- No cambiar el comportamiento funcional al optimizar sin avisar.
Antes de empezar, pregúntame: qué archivos o pantallas revisamos, qué framework usa y si quieres solo el informe o también las correcciones. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Revisa esta landing y dime problemas de accesibilidad y rendimiento."
- "Optimiza esta página de React que tarda en cargar."

## Crédito

Fuente original: https://github.com/vercel-labs/agent-skills · Licencia: Sin licencia declarada en el repositorio: GitHub no encuentra archivo LICENSE. El README incluye al final una sección que dice "MIT", y el SKILL.md de `react-best-practices` indica `license: MIT`, pero no hay texto de licencia publicado. Por eso aquí solo hay un resumen propio en español, sin copiar su contenido.
