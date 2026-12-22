# 22. Google Material Design 3 — layouts canónicos adaptables

> Adaptación para **Muse AI** preparada a partir del segundo post de @iskunzhenbai y de la documentación oficial enlazada. Es un resumen y reestructuración en español, no una copia literal de la guía original. Para los detalles completos, consulta la fuente.

- **Categoría:** Diseño de interfaces (layout, espaciado y cuadrículas)
- **Fuente original:** https://m3.material.io/foundations/layout/canonical-examples/overview
- **Licencia:** Documentación oficial de Google Material Design; contenido de Google sin licencia abierta indicada en la página. Aquí solo se resumen principios con enlace a la fuente.
- **Descripción en el post:** Google Material Design: ¡layout de página adaptable! (original: Google Material Design：自适应页面布局！)
- **Nombre en el video del post:** Google / Adaptive layout

## Qué hace

Ejemplos de layout canónicos de Material Design 3 para pantallas comunes en todos los breakpoints (tamaños de ventana). Se apoyan en el scaffold (estructura base con barras, rail y paneles) y existen también en código como punto de partida.

## Qué incluye la guía

- Tres layouts canónicos: feed, list-detail y supporting pane, cada uno con configuraciones compact, medium y expanded.
- Feed: organiza elementos como tarjetas en una cuadrícula configurable para ver mucho contenido rápido.
- List-detail: lista explorable junto al detalle de cada elemento, en dos paneles lado a lado.
- Supporting pane: contenido principal (normalmente unos dos tercios) y panel secundario de apoyo.
- El scaffold puede incluir regiones de barra, rail y panel.
- Layouts personalizados: partir de los canónicos o superponer elementos del scaffold; estrategia de capas (levitate) para tareas enfocadas como revisar un carrito o responder comentarios.
- Recursos: M3 Design Kit en Figma y layouts canónicos en Jetpack Compose y MDC-Android.

## Requisitos

Ninguno obligatorio. Aplica a web, Android y apps multiplataforma.

## Flujo de trabajo

1. Identificar el caso de uso: explorar contenido (feed), navegar lista y detalle (list-detail) o contenido principal con apoyo (supporting pane).
2. Definir breakpoints compact, medium y expanded.
3. Elegir el scaffold: barra inferior, rail lateral, paneles.
4. Diseñar cómo cambia el layout entre breakpoints.
5. Revisar que la navegación y el contenido principal sigan accesibles en cada tamaño.

## Reglas de calidad

- Un layout debe adaptarse a cada breakpoint, no solo encogerse.
- En supporting pane, el contenido principal ocupa la mayor parte del espacio.
- Usar capas solo para tareas enfocadas.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Pega el código de tu página o componente, o describe la pantalla que quieres crear. Si Muse AI tiene acceso a tu proyecto (por ejemplo Apps Script, HTML o React), pídele que aplique los cambios directamente.
4. Pide una revisión final: lista de cambios, valores de espaciado usados y capturas en móvil y escritorio si es posible.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Google Material Design 3 — layouts canónicos adaptables".
Fuente de referencia: https://m3.material.io/foundations/layout/canonical-examples/overview
Objetivo: Ejemplos de layout canónicos de Material Design 3 para pantallas comunes en todos los breakpoints (tamaños de ventana). Se apoyan en el scaffold (estructura base con barras, rail y paneles) y existen también en código como punto de partida.
Principios clave:
- Tres layouts canónicos: feed, list-detail y supporting pane, cada uno con configuraciones compact, medium y expanded.
- Feed: organiza elementos como tarjetas en una cuadrícula configurable para ver mucho contenido rápido.
- List-detail: lista explorable junto al detalle de cada elemento, en dos paneles lado a lado.
- Supporting pane: contenido principal (normalmente unos dos tercios) y panel secundario de apoyo.
- El scaffold puede incluir regiones de barra, rail y panel.
- Layouts personalizados: partir de los canónicos o superponer elementos del scaffold; estrategia de capas (levitate) para tareas enfocadas como revisar un carrito o responder comentarios.
- Recursos: M3 Design Kit en Figma y layouts canónicos en Jetpack Compose y MDC-Android.
Flujo que debes seguir:
1. Identificar el caso de uso: explorar contenido (feed), navegar lista y detalle (list-detail) o contenido principal con apoyo (supporting pane).
2. Definir breakpoints compact, medium y expanded.
3. Elegir el scaffold: barra inferior, rail lateral, paneles.
4. Diseñar cómo cambia el layout entre breakpoints.
5. Revisar que la navegación y el contenido principal sigan accesibles en cada tamaño.
Reglas de calidad:
- Un layout debe adaptarse a cada breakpoint, no solo encogerse.
- En supporting pane, el contenido principal ocupa la mayor parte del espacio.
- Usar capas solo para tareas enfocadas.
Antes de empezar, pregúntame: qué pantalla o componente vamos a trabajar, en qué plataforma (web, móvil, app), qué anchos de pantalla importan y si hay marca, colores o tipografías definidas. Al terminar, entrega el código o diseño y una lista de revisión con los valores de espaciado, alineación y adaptación aplicados.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Diseña un panel de administración adaptable con layout list-detail de Material 3."
- "Convierte esta página en un feed de tarjetas que funcione en móvil, tablet y escritorio."

## Crédito

Fuente original: https://m3.material.io/foundations/layout/canonical-examples/overview · Post: https://x.com/iskunzhenbai/status/2135316918789902608
