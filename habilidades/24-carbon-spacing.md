# 24. IBM Carbon — estándar de espaciado de componentes

> Adaptación para **Muse AI** preparada a partir del segundo post de @iskunzhenbai y de la documentación oficial enlazada. Es un resumen y reestructuración en español, no una copia literal de la guía original. Para los detalles completos, consulta la fuente.

- **Categoría:** Diseño de interfaces (layout, espaciado y cuadrículas)
- **Fuente original:** https://carbondesignsystem.com/building-blocks/foundations/spacing/overview
- **Licencia:** Documentación oficial de IBM Carbon Design System; el código de Carbon es open source (Apache-2.0), la documentación se resume aquí con enlace a la fuente.
- **Descripción en el post:** IBM Carbon: ¡estándar de espaciado de componentes! (original: IBM Carbon：组件间距标准！)
- **Nombre en el video del post:** IBM / Spacing scale

## Qué hace

Sistema de espaciado de Carbon: enfoque consistente del espacio (el área negativa entre elementos y componentes, controlada con margin y padding) mediante tokens y componentes de layout.

## Qué incluye la guía

- Escala de espaciado con múltiplos de 2, 4 y 8, complementaria a la cuadrícula 2x y a la escala tipográfica.
- 13 tokens: spacing-01 2 px, 02 4, 03 8, 04 12, 05 16, 06 24, 07 32, 08 40, 09 48, 10 64, 11 80, 12 96, 13 160 px.
- Se aplica a margin o padding, vertical u horizontal, dentro de componentes y entre componentes.
- Otras opciones: center, auto y gutter (entre las columnas de la cuadrícula).
- Componente Stack: distancia igual entre elementos, horizontal o vertical, con gap personalizable; los hijos no usan margin, el padre controla el layout.
- Relaciones: lo cercano se percibe relacionado; patrones de espaciado iguales indican igual peso; el espacio separa secciones sin divisores.
- Jerarquía: lo que tiene más espacio alrededor se percibe más importante.
- Espacio en blanco: ayuda a procesar información; secciones pueden ser densas, pero la página no debe estar abarrotada.

## Requisitos

Ninguno obligatorio. Opcional: paquetes de Carbon (@carbon/react) si se usa su sistema.

## Flujo de trabajo

1. Elegir los tokens de la escala para cada nivel: detalle, componente, sección.
2. Usar Stack o gap en lugar de márgenes sueltos.
3. Agrupar por proximidad y separar secciones con espacio.
4. Dar más espacio a los elementos de mayor importancia.
5. Revisar densidad: que la página respire.

## Reglas de calidad

- Usar solo valores de la escala de Carbon.
- Preferir que el contenedor padre controle el espacio entre hijos.
- No llenar todo el espacio: el vacío también comunica.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Pega el código de tu página o componente, o describe la pantalla que quieres crear. Si Muse AI tiene acceso a tu proyecto (por ejemplo Apps Script, HTML o React), pídele que aplique los cambios directamente.
4. Pide una revisión final: lista de cambios, valores de espaciado usados y capturas en móvil y escritorio si es posible.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "IBM Carbon — estándar de espaciado de componentes".
Fuente de referencia: https://carbondesignsystem.com/building-blocks/foundations/spacing/overview
Objetivo: Sistema de espaciado de Carbon: enfoque consistente del espacio (el área negativa entre elementos y componentes, controlada con margin y padding) mediante tokens y componentes de layout.
Principios clave:
- Escala de espaciado con múltiplos de 2, 4 y 8, complementaria a la cuadrícula 2x y a la escala tipográfica.
- 13 tokens: spacing-01 2 px, 02 4, 03 8, 04 12, 05 16, 06 24, 07 32, 08 40, 09 48, 10 64, 11 80, 12 96, 13 160 px.
- Se aplica a margin o padding, vertical u horizontal, dentro de componentes y entre componentes.
- Otras opciones: center, auto y gutter (entre las columnas de la cuadrícula).
- Componente Stack: distancia igual entre elementos, horizontal o vertical, con gap personalizable; los hijos no usan margin, el padre controla el layout.
- Relaciones: lo cercano se percibe relacionado; patrones de espaciado iguales indican igual peso; el espacio separa secciones sin divisores.
- Jerarquía: lo que tiene más espacio alrededor se percibe más importante.
- Espacio en blanco: ayuda a procesar información; secciones pueden ser densas, pero la página no debe estar abarrotada.
Flujo que debes seguir:
1. Elegir los tokens de la escala para cada nivel: detalle, componente, sección.
2. Usar Stack o gap en lugar de márgenes sueltos.
3. Agrupar por proximidad y separar secciones con espacio.
4. Dar más espacio a los elementos de mayor importancia.
5. Revisar densidad: que la página respire.
Reglas de calidad:
- Usar solo valores de la escala de Carbon.
- Preferir que el contenedor padre controle el espacio entre hijos.
- No llenar todo el espacio: el vacío también comunica.
Antes de empezar, pregúntame: qué pantalla o componente vamos a trabajar, en qué plataforma (web, móvil, app), qué anchos de pantalla importan y si hay marca, colores o tipografías definidas. Al terminar, entrega el código o diseño y una lista de revisión con los valores de espaciado, alineación y adaptación aplicados.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Aplica la escala de espaciado de Carbon a este dashboard y explícame los cambios."
- "Organiza esta lista de tarjetas con un Stack y tokens de espaciado consistentes."

## Crédito

Fuente original: https://carbondesignsystem.com/building-blocks/foundations/spacing/overview · Post: https://x.com/iskunzhenbai/status/2135316918789902608
