# 37. shadcn/ui

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/shadcn-ui/ui
- **Estrellas en GitHub:** 131.477 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Colección de componentes accesibles y bien diseñados para React con Tailwind CSS que se copian al código del proyecto, de modo que se pueden personalizar, extender y mantener como propios. No es una dependencia cerrada: el código queda en el proyecto.

## Qué incluye

- Componentes como botones, formularios, diálogos, tablas, menús, pestañas y barras laterales, construidos sobre primitivas accesibles.
- Estilos con Tailwind y variables CSS de tema, fáciles de adaptar a una marca y al modo oscuro.
- CLI para agregar componentes al proyecto.
- Base usada por proyectos de Apps Script con React, como Someday (54) y plantillas similares.

## Cuándo usarla

Para dashboards, paneles administrativos y web apps de clientes de Ingenia.co_work hechos con React, y como base de interfaces de web apps de Apps Script con React y Vite.

## Requisitos y configuración

- Proyecto React con Tailwind CSS (por ejemplo Next.js o Vite). Documentación: https://ui.shadcn.com/docs.

## Flujo de trabajo

1. Confirmar el stack y la versión de Tailwind.
2. Agregar solo los componentes necesarios.
3. Adaptar los tokens de tema a la marca.
4. Componer pantallas y formularios con los componentes.
5. Revisar accesibilidad, foco y adaptación a móvil.

## Reglas de calidad

- No agregar componentes que no se usan.
- Mantener las etiquetas, roles y foco que traen los componentes.
- Personalizar mediante tokens antes que con estilos sueltos.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "shadcn/ui".
Fuente de referencia: https://github.com/shadcn-ui/ui
Objetivo: Colección de componentes accesibles y bien diseñados para React con Tailwind CSS que se copian al código del proyecto, de modo que se pueden personalizar, extender y mantener como propios. No es una dependencia cerrada: el código queda en el proyecto.
Qué debes tener en cuenta:
- Usa componentes estilo shadcn/ui (React + Tailwind) cuando el proyecto los tenga, y respeta sus tokens de tema.
- Mantén la accesibilidad: etiquetas, foco visible y navegación con teclado.
- Adapta colores y radios a la marca mediante variables de tema.
Flujo que debes seguir:
1. Confirmar el stack y la versión de Tailwind.
2. Agregar solo los componentes necesarios.
3. Adaptar los tokens de tema a la marca.
4. Componer pantallas y formularios con los componentes.
5. Revisar accesibilidad, foco y adaptación a móvil.
Reglas de calidad:
- No agregar componentes que no se usan.
- Mantener las etiquetas, roles y foco que traen los componentes.
- Personalizar mediante tokens antes que con estilos sueltos.
Antes de empezar, pregúntame: qué proyecto y stack usas, qué pantallas necesitas y si ya hay un tema definido. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Arma el panel de clientes con tabla, filtros y diálogo de edición usando shadcn/ui."
- "Adapta el tema de shadcn/ui a los colores de mi marca."

## Crédito

Fuente original: https://github.com/shadcn-ui/ui · Licencia: MIT.
