# 23. Microsoft Fluent 2 — sistema de espaciado de 4 px

> Adaptación para **Muse AI** preparada a partir del segundo post de @iskunzhenbai y de la documentación oficial enlazada. Es un resumen y reestructuración en español, no una copia literal de la guía original. Para los detalles completos, consulta la fuente.

- **Categoría:** Diseño de interfaces (layout, espaciado y cuadrículas)
- **Fuente original:** https://fluent2.microsoft.design/layout
- **Licencia:** Documentación oficial de Microsoft Fluent 2; contenido de Microsoft sin licencia abierta indicada en la página. Aquí solo se resumen principios con enlace a la fuente.
- **Descripción en el post:** Microsoft Fluent 2: ¡sistema de espaciado de 4 px! (original: Microsoft Fluent 2：4px 间距体系！)
- **Nombre en el video del post:** Microsoft / 4 px grid

## Qué hace

Sistema de layout de Fluent 2: cómo usar el espacio para crear relaciones entre componentes, destacar lo importante y ayudar a decidir con comodidad en cualquier pantalla. Su escala global de espaciado tiene como unidad base 4 px.

## Qué incluye la guía

- Proximidad: elementos cercanos se perciben relacionados; el espacio agrupa sin necesidad de líneas divisorias.
- Jerarquía con espacio vacío: lo que tiene más espacio alrededor atrae más atención.
- Escala global de espaciado con base de 4 px; incluye 2, 6 y 10 para alinear iconos. Tokens de sizeNone 0 a size560 56 (2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 36, 40, 48, 52, 56).
- Multiplataforma: puntos en iOS, dp en Android, px en web.
- Espaciado de componentes, de patrones, de layout y adaptable (responsive).
- Áreas táctiles mínimas: 44 x 44 en iOS y web, 48 x 48 en Android.
- Cuadrícula: columnas, gutters y márgenes; 12 columnas es común; gutters múltiplos de la unidad base; rejillas fijas, elásticas o híbridas.

## Requisitos

Ninguno obligatorio. Se puede implementar con variables CSS (por ejemplo --space-*).

## Flujo de trabajo

1. Definir la escala de espaciado basada en 4 px.
2. Asignar espacios pequeños dentro de componentes y mayores entre secciones.
3. Agrupar por proximidad y dar más espacio a lo más importante.
4. Montar la cuadrícula (columnas, gutters, márgenes) según el tipo de contenido.
5. Ajustar espaciado y áreas táctiles para móvil.

## Reglas de calidad

- Usar valores de la escala; evitar números arbitrarios.
- El espaciado es una herramienta de consistencia, no una regla ciega: ajustarlo si rompe un patrón visual.
- Garantizar áreas táctiles mínimas en móvil.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Pega el código de tu página o componente, o describe la pantalla que quieres crear. Si Muse AI tiene acceso a tu proyecto (por ejemplo Apps Script, HTML o React), pídele que aplique los cambios directamente.
4. Pide una revisión final: lista de cambios, valores de espaciado usados y capturas en móvil y escritorio si es posible.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Microsoft Fluent 2 — sistema de espaciado de 4 px".
Fuente de referencia: https://fluent2.microsoft.design/layout
Objetivo: Sistema de layout de Fluent 2: cómo usar el espacio para crear relaciones entre componentes, destacar lo importante y ayudar a decidir con comodidad en cualquier pantalla. Su escala global de espaciado tiene como unidad base 4 px.
Principios clave:
- Proximidad: elementos cercanos se perciben relacionados; el espacio agrupa sin necesidad de líneas divisorias.
- Jerarquía con espacio vacío: lo que tiene más espacio alrededor atrae más atención.
- Escala global de espaciado con base de 4 px; incluye 2, 6 y 10 para alinear iconos. Tokens de sizeNone 0 a size560 56 (2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 36, 40, 48, 52, 56).
- Multiplataforma: puntos en iOS, dp en Android, px en web.
- Espaciado de componentes, de patrones, de layout y adaptable (responsive).
- Áreas táctiles mínimas: 44 x 44 en iOS y web, 48 x 48 en Android.
- Cuadrícula: columnas, gutters y márgenes; 12 columnas es común; gutters múltiplos de la unidad base; rejillas fijas, elásticas o híbridas.
Flujo que debes seguir:
1. Definir la escala de espaciado basada en 4 px.
2. Asignar espacios pequeños dentro de componentes y mayores entre secciones.
3. Agrupar por proximidad y dar más espacio a lo más importante.
4. Montar la cuadrícula (columnas, gutters, márgenes) según el tipo de contenido.
5. Ajustar espaciado y áreas táctiles para móvil.
Reglas de calidad:
- Usar valores de la escala; evitar números arbitrarios.
- El espaciado es una herramienta de consistencia, no una regla ciega: ajustarlo si rompe un patrón visual.
- Garantizar áreas táctiles mínimas en móvil.
Antes de empezar, pregúntame: qué pantalla o componente vamos a trabajar, en qué plataforma (web, móvil, app), qué anchos de pantalla importan y si hay marca, colores o tipografías definidas. Al terminar, entrega el código o diseño y una lista de revisión con los valores de espaciado, alineación y adaptación aplicados.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Define tokens de espaciado basados en 4 px para mi sitio y aplícalos a los componentes."
- "Revisa los espacios de esta interfaz con la escala de Fluent 2 y corrige inconsistencias."

## Crédito

Fuente original: https://fluent2.microsoft.design/layout · Post: https://x.com/iskunzhenbai/status/2135316918789902608
