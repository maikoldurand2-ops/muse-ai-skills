# 25. Atlassian Design — sistema de espaciado con tokens

> Adaptación para **Muse AI** preparada a partir del segundo post de @iskunzhenbai y de la documentación oficial enlazada. Es un resumen y reestructuración en español, no una copia literal de la guía original. Para los detalles completos, consulta la fuente.

- **Categoría:** Diseño de interfaces (layout, espaciado y cuadrículas)
- **Fuente original:** https://atlassian.design/foundations/spacing/
- **Licencia:** Documentación oficial de Atlassian Design System; contenido de Atlassian sin licencia abierta indicada en la página. Aquí solo se resumen principios con enlace a la fuente.
- **Descripción en el post:** Atlassian Design: ¡norma de gestión de espaciado para proyectos! (original: Atlassian Design：项目间距管理规范！)
- **Nombre en el video del post:** Atlassian / Space tokens

## Qué hace

Sistema de espaciado de Atlassian construido sobre una unidad base de 8 px, con una escala limitada de valores y tokens de espacio para lograr consistencia, base para diseño adaptable y densidad configurable.

## Qué incluye la guía

- Unidad base de 8 px = token space.100; cada token es un porcentaje de la base (space.200 = 16 px).
- Tokens: space.0 0, .025 2, .050 4, .075 6, .100 8, .150 12, .200 16, .250 20, .300 24, .400 32, .500 40, .600 48, .800 64, .1000 80 px.
- Tokens negativos de -2 a -32 px para salir del padding de un contenedor o superponer; antes, considerar la primitiva Bleed.
- Valores pequeños (0-8 px): separación entre iconos y texto, padding de badges, botones de icono y celdas, grupos de botones, padding de inputs.
- Valores medianos (12-24 px): padding de componentes grandes, separación entre elementos de una tarjeta y secciones.
- Valores grandes: separación entre secciones y bloques de página.
- Principios: consistencia, agrupar por proximidad, orden y jerarquía con escala y espacio, ritmo visual con patrones de espacio repetidos.

## Requisitos

Ninguno obligatorio. Opcional: tokens de Atlassian (@atlaskit/tokens) si se usa su sistema.

## Flujo de trabajo

1. Definir la unidad base de 8 px y los tokens del proyecto.
2. Asignar valores pequeños, medianos o grandes según el caso de uso.
3. Reemplazar valores sueltos en px por tokens.
4. Revisar consistencia, proximidad, jerarquía y ritmo visual.

## Reglas de calidad

- Usar tokens en lugar de valores px o rem sueltos.
- Elementos similares con el mismo espaciado; no dar la misma importancia visual a todo.
- Evitar tokens negativos salvo necesidad real.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Pega el código de tu página o componente, o describe la pantalla que quieres crear. Si Muse AI tiene acceso a tu proyecto (por ejemplo Apps Script, HTML o React), pídele que aplique los cambios directamente.
4. Pide una revisión final: lista de cambios, valores de espaciado usados y capturas en móvil y escritorio si es posible.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Atlassian Design — sistema de espaciado con tokens".
Fuente de referencia: https://atlassian.design/foundations/spacing/
Objetivo: Sistema de espaciado de Atlassian construido sobre una unidad base de 8 px, con una escala limitada de valores y tokens de espacio para lograr consistencia, base para diseño adaptable y densidad configurable.
Principios clave:
- Unidad base de 8 px = token space.100; cada token es un porcentaje de la base (space.200 = 16 px).
- Tokens: space.0 0, .025 2, .050 4, .075 6, .100 8, .150 12, .200 16, .250 20, .300 24, .400 32, .500 40, .600 48, .800 64, .1000 80 px.
- Tokens negativos de -2 a -32 px para salir del padding de un contenedor o superponer; antes, considerar la primitiva Bleed.
- Valores pequeños (0-8 px): separación entre iconos y texto, padding de badges, botones de icono y celdas, grupos de botones, padding de inputs.
- Valores medianos (12-24 px): padding de componentes grandes, separación entre elementos de una tarjeta y secciones.
- Valores grandes: separación entre secciones y bloques de página.
- Principios: consistencia, agrupar por proximidad, orden y jerarquía con escala y espacio, ritmo visual con patrones de espacio repetidos.
Flujo que debes seguir:
1. Definir la unidad base de 8 px y los tokens del proyecto.
2. Asignar valores pequeños, medianos o grandes según el caso de uso.
3. Reemplazar valores sueltos en px por tokens.
4. Revisar consistencia, proximidad, jerarquía y ritmo visual.
Reglas de calidad:
- Usar tokens en lugar de valores px o rem sueltos.
- Elementos similares con el mismo espaciado; no dar la misma importancia visual a todo.
- Evitar tokens negativos salvo necesidad real.
Antes de empezar, pregúntame: qué pantalla o componente vamos a trabajar, en qué plataforma (web, móvil, app), qué anchos de pantalla importan y si hay marca, colores o tipografías definidas. Al terminar, entrega el código o diseño y una lista de revisión con los valores de espaciado, alineación y adaptación aplicados.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Crea un sistema de tokens de espaciado de 8 px para mi proyecto y aplícalo."
- "Revisa esta interfaz y reemplaza los espacios inconsistentes por tokens de Atlassian."

## Crédito

Fuente original: https://atlassian.design/foundations/spacing/ · Post: https://x.com/iskunzhenbai/status/2135316918789902608
