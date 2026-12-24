# 32. Impeccable

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/pbakaus/impeccable
- **Estrellas en GitHub:** 130.379 (verificado el 24/12/2026)
- **Licencia:** Apache-2.0.

## Qué hace

Vocabulario y conjunto de comandos de diseño para agentes de código. Permite pedir cambios concretos ("más audaz", "más sobrio", "pulir"), revisar una interfaz con `critique` y `audit`, y detectar señales de diseño genérico de IA antes de publicar.

## Qué incluye

- **24 comandos** agrupados: dirigir (`bolder`, `quieter`, `distill`, `colorize`, `typeset`, `layout`, `animate`, `delight`, `overdrive`), revisar (`critique`, `audit`), terminar (`polish`, `harden`, `clarify`, `adapt`, `optimize`, `onboard`), iterar en vivo (`live`, `generate`) y planificar (`shape`, `init`, `document`, `extract`).
- `critique` puntúa el diseño con heurísticas de usabilidad y ordena qué corregir primero; `audit` revisa accesibilidad, rendimiento, temas y adaptación, con hallazgos de P0 (bloqueante) a P3 (pulido).
- Detector de señales de IA con **63 reglas deterministas** (Inter en todo, degradados morado a azul, tarjetas dentro de tarjetas, texto gris sobre fondos de color, icono en cuadro redondeado sobre cada título, relleno apretado, saltos de jerarquía de títulos). No usa LLM ni clave de API.
- Archivos de contexto: `init` escribe `PRODUCT.md` y `document` captura el sistema visual en `DESIGN.md`.
- **Compatibilidad:** funciona con Claude Code, Codex, GitHub Copilot, Gemini CLI, **Google Antigravity** (carpeta `.agent/`), **Muse** (solo a nivel de usuario, en `~/workspace/custom-skills/`) y otros. En Muse se instala sin el hook de diseño automático ni subagentes nativos.
- El detector también corre por CLI: `npx impeccable detect src/`.

## Cuándo usarla

Para revisar y pulir páginas y apps que Maiko ya tiene (Ingenia.co_work, sitios de clientes, web apps de Apps Script), sobre todo al trabajar con Antigravity, y para pedirle a Muse AI una revisión ordenada por prioridad.

## Requisitos y configuración

- Ninguno obligatorio para aplicar los criterios desde este resumen.
- Para la herramienta original: Node.js para el CLI y el agente correspondiente. El modo `live` edita solo una copia local; no debe inyectarse en un sitio publicado.

## Flujo de trabajo

1. Definir el contexto del producto (para quién es y qué debe hacer).
2. Elegir un objetivo acotado: una sección o componente, no toda la página.
3. Hacer `critique` o `audit` y ordenar los hallazgos por prioridad.
4. Aplicar el comando de dirección que corresponda (pulir, tipografía, layout, etc.).
5. Volver a revisar y entregar la lista de cambios.

## Reglas de calidad

- Objetivos concretos dan mejores resultados que pedidos generales.
- Corregir primero lo bloqueante (P0) y después el pulido.
- Evitar las señales típicas de página generada por IA, salvo que el brief las pida.
- Mantener el sistema visual existente si el proyecto ya tiene uno.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Impeccable".
Fuente de referencia: https://github.com/pbakaus/impeccable
Objetivo: Vocabulario y conjunto de comandos de diseño para agentes de código. Permite pedir cambios concretos ("más audaz", "más sobrio", "pulir"), revisar una interfaz con `critique` y `audit`, y detectar señales de diseño genérico de IA antes de publicar.
Qué debes tener en cuenta:
- Haz una revisión tipo critique (usabilidad) y tipo audit (accesibilidad, rendimiento, adaptación), con hallazgos ordenados de P0 a P3.
- Señala las marcas típicas de diseño generado por IA.
- Propón cambios concretos sobre secciones acotadas y explícame cada uno.
- Al final, haz una pasada de pulido y vuelve a revisar.
Flujo que debes seguir:
1. Definir el contexto del producto (para quién es y qué debe hacer).
2. Elegir un objetivo acotado: una sección o componente, no toda la página.
3. Hacer `critique` o `audit` y ordenar los hallazgos por prioridad.
4. Aplicar el comando de dirección que corresponda (pulir, tipografía, layout, etc.).
5. Volver a revisar y entregar la lista de cambios.
Reglas de calidad:
- Objetivos concretos dan mejores resultados que pedidos generales.
- Corregir primero lo bloqueante (P0) y después el pulido.
- Evitar las señales típicas de página generada por IA, salvo que el brief las pida.
- Mantener el sistema visual existente si el proyecto ya tiene uno.
Antes de empezar, pregúntame: qué página o componente revisamos, para quién es, y si hay un sistema visual o marca que respetar. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz un audit de la landing de Ingenia.co_work y ordéname los problemas por prioridad."
- "Pule la sección de precios y quita lo que se vea genérico de IA."

## Crédito

Fuente original: https://github.com/pbakaus/impeccable · Licencia: Apache-2.0.
