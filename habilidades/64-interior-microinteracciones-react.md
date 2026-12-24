# 64. Interior: micro-interacciones de React para el medio segundo después del clic

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su código. Para los detalles completos, consulta la fuente.

- **Categoría:** Botones y micro-interacciones UI (post de @edgrows, 23/12/2026)
- **Fuente original:** https://github.com/ddoemonn/interior (web: https://interior.dev)
- **Estrellas en GitHub:** 1.307 (verificado el 24/12/2026)
- **Licencia:** MIT.
- **Último commit:** 23/12/2026, 16:32 (hora de São Paulo). No archivado.
- **Stack:** React + TypeScript + `motion` (única dependencia). No hay paquete npm: cada componente es **un archivo** que se copia al proyecto. Cada archivo exporta un hook sin estilos (`useX`) con todo el comportamiento y un componente de ejemplo con estilos. Tiene servidor MCP gratuito (`https://www.interior.dev/api/mcp`).
- **¿Sirve directo en Google Apps Script?** No (es React). Sus **principios** (estados reservados, sin saltos, teclado completo, movimiento reducido) sí se aplican a botones en HTML/JS puro.

## Qué hace

Componentes de micro-interacción centrados en lo que pasa **justo después de un clic**: carga, confirmación, copia, validación, etc. Su tesis: la confianza se gana o se pierde en ese medio segundo (un botón que cambia de ancho al cambiar el texto, una lista que salta al cargar).

## Qué incluye

La carpeta `components/interior/` tiene **63 componentes**. Los más ligados a botones y feedback:

| Componente | Qué resuelve |
|---|---|
| `loading-button` | Botón que pasa a "cargando" sin cambiar de tamaño; spinner, éxito/error y anuncio para lectores de pantalla. |
| `copy-button` | Copiar al portapapeles con confirmación visual breve. |
| `hold-to-confirm` | Mantener presionado para confirmar acciones delicadas (duración por defecto 1.800 ms). |
| `press-depth` | Sensación física de hundirse al presionar. |
| `ripple` | Onda desde el punto de contacto. |
| `icon-morph` | Un icono se transforma en otro (por ejemplo, menú → cerrar, play → pausa). |
| `like-burst` y `reaction-bar` | Reacciones con pequeño estallido. |
| `long-press` | Pulsación larga en táctil. |
| `spring-switch`, `segmented-control`, `number-stepper` | Controles con resortes. |
| `inline-validation`, `skeleton-swap`, `progress-bar`, `value-flash` | Feedback de formularios, carga y cambios de valor. |

## Principios (resumidos del README)

- Nada se mueve si no pasó algo.
- Todo estado posible tiene su espacio reservado antes de aparecer (evita saltos de layout).
- Todo gesto contempla cómo puede cancelarse (soltar antes, salir del botón, perder foco).
- El teclado es una segunda implementación completa, no un respaldo.
- Con `prefers-reduced-motion` la información sigue llegando; solo se omite el recorrido.

## Parámetros observados en el código

- `loading-button`: fundido entre estados de **150 ms lineal**; instantáneo con movimiento reducido; spinner con giro de **850 ms**; al presionar baja 1 px; `aria-busy` durante la carga y una región `role="status"` con `aria-live="polite"`.
- `hold-to-confirm`: **1.800 ms** de presión para confirmar; al soltar antes, el progreso retrocede en **280 ms** con curva `cubic-bezier(0.23, 1, 0.32, 1)`.

## Aplicación en Apps Script (sin React)

Para un botón "Guardar" en `HtmlService`: fijar un ancho mínimo, deshabilitar mientras corre `google.script.run`, mostrar spinner en el mismo espacio, y al terminar mostrar "✓ Guardado" durante ~1,5 s antes de volver al texto original. Anunciar el resultado con un elemento `aria-live`.

## Reglas de calidad

- El botón no debe cambiar de ancho entre estados.
- Bloquear doble envío mientras carga.
- Confirmación visible de éxito y de error.
- Alternativa por teclado para "mantener presionado".

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido e indica el stack: web app de Google Apps Script (HTML puro con `HtmlService`) o proyecto React/Next.js/Tailwind.
4. Pide la revisión final en navegador (escritorio y móvil) y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Interior: micro-interacciones para el medio segundo después del clic".
Fuente de referencia: https://github.com/ddoemonn/interior
Licencia de la fuente: MIT
Objetivo: diseñar botones y micro-interacciones de interfaz con buen feedback, accesibles y fieles a la marca.
Qué debes tener en cuenta:
- Pregúntame primero el stack. Si es Google Apps Script, entrega HTML + CSS + JavaScript sin build, sin React ni Tailwind, y usa google.script.run para el servidor.
- Inspírate en los patrones de la fuente, pero escribe código propio; no copies archivos completos de repositorios con licencia restringida.
- Anima solo transform y opacity cuando sea posible y respeta prefers-reduced-motion.
Flujo que debes seguir:
1. Identificar la acción y sus estados: reposo, presionado, cargando, éxito, error.
2. Reservar el espacio de cada estado.
3. Implementar feedback con tiempos cortos (100–300 ms) y bloqueo de doble clic.
4. Cubrir teclado y lectores de pantalla.
5. Probar cancelaciones y movimiento reducido.
Reglas de calidad:
- Sin saltos de layout.
- Bloquear doble envío.
- Teclado completo.
- Respetar prefers-reduced-motion.
Antes de empezar, pregúntame: qué acción necesita feedback (guardar, copiar, borrar, enviar), qué stack usas y si hay acciones destructivas que requieran confirmación. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Mejora el botón Guardar de mi web app para que muestre carga, éxito y error sin cambiar de tamaño."
- "Agrega un botón de mantener presionado para borrar registros en Restaura-me."

## Crédito

Fuente original: https://github.com/ddoemonn/interior · Licencia: MIT
