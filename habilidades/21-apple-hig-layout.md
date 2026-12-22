# 21. Apple HIG — Layout (Guías de interfaz humana)

> Adaptación para **Muse AI** preparada a partir del segundo post de @iskunzhenbai y de la documentación oficial enlazada. Es un resumen y reestructuración en español, no una copia literal de la guía original. Para los detalles completos, consulta la fuente.

- **Categoría:** Diseño de interfaces (layout, espaciado y cuadrículas)
- **Fuente original:** https://developer.apple.com/design/human-interface-guidelines/layout
- **Licencia:** Documentación oficial de Apple; contenido con derechos de autor de Apple, sin licencia abierta. Aquí solo se resumen principios con enlace a la fuente.
- **Descripción en el post:** Apple: ¡Guías de diseño de interfaz humana! (original: Apple：人机界面设计指南！)
- **Nombre en el video del post:** Apple / Safe area

## Qué hace

Principios de layout de las Human Interface Guidelines de Apple: ordenar el contenido por importancia, alinear, agrupar, revelar de forma progresiva, diferenciar controles del contenido y adaptar la interfaz a distintos tamaños, orientaciones y tamaños de texto, respetando las áreas seguras (safe areas).

## Qué incluye la guía

- Ordenar el contenido por importancia relativa: la gente lee de arriba abajo y del lado inicial al final.
- Alinear elementos para facilitar el escaneo; la indentación comunica jerarquía (lo indentado se percibe como subordinado).
- Agrupar elementos relacionados con espacio negativo, contenedores o separadores.
- Usar revelación progresiva (disclosure, menús, vistas anidadas, secciones desplazables) para interfaces más limpias.
- Diferenciar controles del contenido; el contenido de fondo a pantalla completa puede extenderse bajo barras laterales, barras de herramientas y tab bars.
- Respetar safe areas, márgenes y guías del sistema: la safe area es la zona no tapada por elementos de hardware (como Dynamic Island) ni por barras del sistema.
- Adaptarse a size classes compact/regular, tamaños de pantalla, orientación, Dynamic Type, idiomas de derecha a izquierda y ventanas redimensionables.
- Probar primero los layouts más grande y más pequeño, con varios dispositivos, localizaciones y tamaños de texto.

## Requisitos

Ninguno obligatorio. Útil para apps iOS/macOS, PWAs y sitios móviles; en web, las safe areas se manejan con env(safe-area-inset-*).

## Flujo de trabajo

1. Definir la plataforma y los tamaños de pantalla objetivo.
2. Ordenar el contenido por importancia y definir la jerarquía.
3. Alinear y agrupar elementos relacionados; decidir qué se revela de forma progresiva.
4. Aplicar safe areas y márgenes del sistema.
5. Planificar la adaptación: tamaños compactos y regulares, orientación, texto grande, RTL.
6. Revisar en el tamaño más pequeño y el más grande, y con texto aumentado.

## Reglas de calidad

- Nada importante debajo de barras del sistema, notch o Dynamic Island.
- Elementos alineados se perciben relacionados; no desalinear sin intención.
- El layout debe soportar texto grande sin recortar ni superponer contenido.
- No deformar la proporción de imágenes de fondo; escalarlas para llenar la pantalla.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Pega el código de tu página o componente, o describe la pantalla que quieres crear. Si Muse AI tiene acceso a tu proyecto (por ejemplo Apps Script, HTML o React), pídele que aplique los cambios directamente.
4. Pide una revisión final: lista de cambios, valores de espaciado usados y capturas en móvil y escritorio si es posible.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Apple HIG — Layout (Guías de interfaz humana)".
Fuente de referencia: https://developer.apple.com/design/human-interface-guidelines/layout
Objetivo: Principios de layout de las Human Interface Guidelines de Apple: ordenar el contenido por importancia, alinear, agrupar, revelar de forma progresiva, diferenciar controles del contenido y adaptar la interfaz a distintos tamaños, orientaciones y tamaños de texto, respetando las áreas seguras (safe areas).
Principios clave:
- Ordenar el contenido por importancia relativa: la gente lee de arriba abajo y del lado inicial al final.
- Alinear elementos para facilitar el escaneo; la indentación comunica jerarquía (lo indentado se percibe como subordinado).
- Agrupar elementos relacionados con espacio negativo, contenedores o separadores.
- Usar revelación progresiva (disclosure, menús, vistas anidadas, secciones desplazables) para interfaces más limpias.
- Diferenciar controles del contenido; el contenido de fondo a pantalla completa puede extenderse bajo barras laterales, barras de herramientas y tab bars.
- Respetar safe areas, márgenes y guías del sistema: la safe area es la zona no tapada por elementos de hardware (como Dynamic Island) ni por barras del sistema.
- Adaptarse a size classes compact/regular, tamaños de pantalla, orientación, Dynamic Type, idiomas de derecha a izquierda y ventanas redimensionables.
- Probar primero los layouts más grande y más pequeño, con varios dispositivos, localizaciones y tamaños de texto.
Flujo que debes seguir:
1. Definir la plataforma y los tamaños de pantalla objetivo.
2. Ordenar el contenido por importancia y definir la jerarquía.
3. Alinear y agrupar elementos relacionados; decidir qué se revela de forma progresiva.
4. Aplicar safe areas y márgenes del sistema.
5. Planificar la adaptación: tamaños compactos y regulares, orientación, texto grande, RTL.
6. Revisar en el tamaño más pequeño y el más grande, y con texto aumentado.
Reglas de calidad:
- Nada importante debajo de barras del sistema, notch o Dynamic Island.
- Elementos alineados se perciben relacionados; no desalinear sin intención.
- El layout debe soportar texto grande sin recortar ni superponer contenido.
- No deformar la proporción de imágenes de fondo; escalarlas para llenar la pantalla.
Antes de empezar, pregúntame: qué pantalla o componente vamos a trabajar, en qué plataforma (web, móvil, app), qué anchos de pantalla importan y si hay marca, colores o tipografías definidas. Al terminar, entrega el código o diseño y una lista de revisión con los valores de espaciado, alineación y adaptación aplicados.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Revisa esta pantalla de mi app con las guías de layout de Apple y dime qué corregir."
- "Diseña la versión móvil de esta landing respetando safe areas y jerarquía visual."

## Crédito

Fuente original: https://developer.apple.com/design/human-interface-guidelines/layout · Post: https://x.com/iskunzhenbai/status/2135316918789902608
