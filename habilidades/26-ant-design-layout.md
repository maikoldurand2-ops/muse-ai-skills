# 26. Ant Design — sistema de layout con cuadrícula de 24 columnas

> Adaptación para **Muse AI** preparada a partir del segundo post de @iskunzhenbai y de la documentación oficial enlazada. Es un resumen y reestructuración en español, no una copia literal de la guía original. Para los detalles completos, consulta la fuente.

- **Categoría:** Diseño de interfaces (layout, espaciado y cuadrículas)
- **Fuente original:** https://ant.design/docs/spec/layout/
- **Licencia:** Documentación oficial de Ant Design; el código de Ant Design es open source (MIT), la documentación se resume aquí con enlace a la fuente.
- **Descripción en el post:** Ant Design: ¡sistema de layout con cuadrícula de 24 columnas! (original: Ant Design：24 栏栅格布局系统！)
- **Nombre en el video del post:** Ant Design / 24 columns

## Qué hace

Especificación de layout de Ant Design: el layout espacial como punto de partida del diseño visual sistemático, basado en el principio de 'belleza del orden'. Define cinco aspectos: lienzo unificado, adaptación, unidad de cuadrícula, retícula y escalas comunes.

## Qué incluye la guía

- Lienzo de diseño unificado: el equipo de Ant Design usa 1440 de ancho.
- Adaptación: resoluciones comunes 1920, 1440 y 1366 (algunas de 1280). Layout izquierda-derecha: navegación izquierda fija y área de trabajo derecha que escala. Layout arriba-abajo: márgenes laterales con un mínimo y contenido central que escala.
- Unidad de cuadrícula: 8.
- Retícula de 24 columnas: por ejemplo, en 1440 con layout arriba-abajo, un área de contenido de 1168 dividida en 24 columnas; el gutter se mantiene fijo mientras las columnas escalan.
- Recomendaciones para diseñadores: definir claramente el área de layout dinámico, usar números pares, entregar gutter y columna, y definir bloques por columna inicial y final.
- Escalas comunes: conjunto de medidas múltiplos de 8 para decisiones de layout consistentes.

## Requisitos

Ninguno obligatorio. Opcional: componentes Layout, Row y Col de Ant Design (antd) en React.

## Flujo de trabajo

1. Definir el ancho del lienzo y el tipo de adaptación (izquierda-derecha o arriba-abajo).
2. Montar la cuadrícula de 24 columnas con unidad de 8 y gutter fijo.
3. Asignar bloques por columnas (por ejemplo 6 + 12 + 6).
4. Usar escalas múltiplos de 8 para márgenes y separaciones.
5. Revisar el comportamiento al cambiar el ancho de la ventana.

## Reglas de calidad

- Preferir medidas pares y múltiplos de 8.
- El gutter se mantiene fijo; las columnas escalan.
- Muy útil para paneles de administración y sistemas internos.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Pega el código de tu página o componente, o describe la pantalla que quieres crear. Si Muse AI tiene acceso a tu proyecto (por ejemplo Apps Script, HTML o React), pídele que aplique los cambios directamente.
4. Pide una revisión final: lista de cambios, valores de espaciado usados y capturas en móvil y escritorio si es posible.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Ant Design — sistema de layout con cuadrícula de 24 columnas".
Fuente de referencia: https://ant.design/docs/spec/layout/
Objetivo: Especificación de layout de Ant Design: el layout espacial como punto de partida del diseño visual sistemático, basado en el principio de 'belleza del orden'. Define cinco aspectos: lienzo unificado, adaptación, unidad de cuadrícula, retícula y escalas comunes.
Principios clave:
- Lienzo de diseño unificado: el equipo de Ant Design usa 1440 de ancho.
- Adaptación: resoluciones comunes 1920, 1440 y 1366 (algunas de 1280). Layout izquierda-derecha: navegación izquierda fija y área de trabajo derecha que escala. Layout arriba-abajo: márgenes laterales con un mínimo y contenido central que escala.
- Unidad de cuadrícula: 8.
- Retícula de 24 columnas: por ejemplo, en 1440 con layout arriba-abajo, un área de contenido de 1168 dividida en 24 columnas; el gutter se mantiene fijo mientras las columnas escalan.
- Recomendaciones para diseñadores: definir claramente el área de layout dinámico, usar números pares, entregar gutter y columna, y definir bloques por columna inicial y final.
- Escalas comunes: conjunto de medidas múltiplos de 8 para decisiones de layout consistentes.
Flujo que debes seguir:
1. Definir el ancho del lienzo y el tipo de adaptación (izquierda-derecha o arriba-abajo).
2. Montar la cuadrícula de 24 columnas con unidad de 8 y gutter fijo.
3. Asignar bloques por columnas (por ejemplo 6 + 12 + 6).
4. Usar escalas múltiplos de 8 para márgenes y separaciones.
5. Revisar el comportamiento al cambiar el ancho de la ventana.
Reglas de calidad:
- Preferir medidas pares y múltiplos de 8.
- El gutter se mantiene fijo; las columnas escalan.
- Muy útil para paneles de administración y sistemas internos.
Antes de empezar, pregúntame: qué pantalla o componente vamos a trabajar, en qué plataforma (web, móvil, app), qué anchos de pantalla importan y si hay marca, colores o tipografías definidas. Al terminar, entrega el código o diseño y una lista de revisión con los valores de espaciado, alineación y adaptación aplicados.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Diseña un panel administrativo con cuadrícula de 24 columnas estilo Ant Design."
- "Organiza esta página con menú lateral fijo y área de trabajo adaptable."

## Crédito

Fuente original: https://ant.design/docs/spec/layout/ · Post: https://x.com/iskunzhenbai/status/2135316918789902608
