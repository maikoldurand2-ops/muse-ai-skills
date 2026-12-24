# 34. Anthropic Frontend Design

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/anthropics/skills/tree/main/skills/frontend-design
- **Estrellas en GitHub:** 211.493 (el repositorio anthropics/skills) (verificado el 24/12/2026)
- **Licencia:** Apache-2.0 en la carpeta de la skill (incluye su propio LICENSE.txt). El repositorio completo no tiene un archivo de licencia en la raíz.

## Qué hace

Guía de criterio visual para construir interfaces nuevas o rediseñar existentes con una identidad propia del encargo, evitando las decisiones por defecto que hacen que una página parezca generada por IA.

## Qué incluye

- Actuar como director de diseño de un estudio: decisiones deliberadas de paleta, tipografía y layout, específicas del brief.
- Partir del tema: industria, materiales y lenguaje propio del producto son la fuente de las decisiones distintivas.
- Tipografía: una o dos familias elegidas a propósito, escala clara, líneas de menos de 80 caracteres.
- Evitar marcas tipográficas por defecto: resaltar una sola palabra del título, etiquetas en mayúsculas, rótulos innecesarios encima del contenido.
- Numeración 01 / 02 / 03 solo si el contenido es realmente una secuencia.
- Movimiento con moderación: un solo momento orquestado funciona mejor que entradas animadas en cada sección.
- Señales típicas de diseño de IA: fondo crema con serif de alto contraste y acento terracota; fondo casi negro con un acento verde ácido; layout tipo periódico con líneas finas; kit de tarjetas SaaS idénticas; rótulos en mayúsculas espaciadas, datos unidos con puntos medios, flecha → en botones.
- Proceso en dos pasos: plan de diseño compacto (4 a 6 colores con nombre, tipografías, concepto de layout con boceto ASCII, principios) y revisión del plan contra el brief antes de escribir código.

## Cuándo usarla

Cuando Maiko pide a Muse AI o a Antigravity una página, landing o interfaz y quiere que tenga personalidad propia y no el aspecto repetido de las páginas hechas con IA.

## Requisitos y configuración

- Ninguno.

## Flujo de trabajo

1. Identificar el producto, la audiencia y el trabajo principal del diseño.
2. Escribir un plan breve: paleta, tipografía, layout y principios.
3. Comparar el plan con el brief y cambiar lo que parezca un valor por defecto genérico.
4. Construir siguiendo el plan revisado.
5. Criticar el resultado con capturas y corregir.

## Reglas de calidad

- Si el brief fija una dirección visual, seguirla exactamente.
- Concentrar lo llamativo en un solo elemento y mantener el resto sobrio.
- Diseño adaptable a móvil, foco visible con teclado, movimiento reducido respetado y contraste accesible.
- Cuidar la especificidad de los selectores CSS para que no se anulen entre sí.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Anthropic Frontend Design".
Fuente de referencia: https://github.com/anthropics/skills/tree/main/skills/frontend-design
Objetivo: Guía de criterio visual para construir interfaces nuevas o rediseñar existentes con una identidad propia del encargo, evitando las decisiones por defecto que hacen que una página parezca generada por IA.
Qué debes tener en cuenta:
- Actúa como director de diseño: toma decisiones de paleta, tipografía y layout específicas para este encargo.
- Antes de programar, escribe un plan breve con 4 a 6 colores, tipografías, layout y principios, y revísalo contra el brief.
- Evita las señales típicas de diseño generado por IA salvo que yo las pida.
- Revisa el resultado con capturas en móvil y escritorio.
Flujo que debes seguir:
1. Identificar el producto, la audiencia y el trabajo principal del diseño.
2. Escribir un plan breve: paleta, tipografía, layout y principios.
3. Comparar el plan con el brief y cambiar lo que parezca un valor por defecto genérico.
4. Construir siguiendo el plan revisado.
5. Criticar el resultado con capturas y corregir.
Reglas de calidad:
- Si el brief fija una dirección visual, seguirla exactamente.
- Concentrar lo llamativo en un solo elemento y mantener el resto sobrio.
- Diseño adaptable a móvil, foco visible con teclado, movimiento reducido respetado y contraste accesible.
- Cuidar la especificidad de los selectores CSS para que no se anulen entre sí.
Antes de empezar, pregúntame: qué se va a diseñar, para quién, cuál es su trabajo principal y si hay una dirección visual o marca definida. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Diseña la landing de Dona Dulce Mordida con una identidad propia, sin aspecto de plantilla."
- "Revisa este plan de diseño y dime qué partes parecen decisiones por defecto de IA."

## Crédito

Fuente original: https://github.com/anthropics/skills/tree/main/skills/frontend-design · Licencia: Apache-2.0 en la carpeta de la skill (incluye su propio LICENSE.txt). El repositorio completo no tiene un archivo de licencia en la raíz.
