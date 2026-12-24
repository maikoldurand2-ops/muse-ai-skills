# 68. React Awesome Button: botones 3D con presión, progreso y versión social

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su código. Para los detalles completos, consulta la fuente.

- **Categoría:** Botones y micro-interacciones UI (post de @edgrows, 23/12/2026)
- **Fuente original:** https://github.com/rcaferati/react-awesome-button (web: https://react-awesome-button.caferati.dev)
- **Estrellas en GitHub:** 1.346 (verificado el 24/12/2026)
- **Licencia:** MIT.
- **Último commit:** 10/07/2026, 22:30 (hora de São Paulo). Versión 8.3.3. No archivado.
- **Stack:** React (peer dependency React ≥ 18) + TypeScript + estilos SCSS/CSS. Paquete npm `@rcaferati/react-awesome-button`.
- **¿Sirve directo en Google Apps Script?** No (React). El **efecto 3D de presión** se reproduce fácilmente en CSS puro con `box-shadow` y `translateY`.

## Qué hace

Componente de botón con estética **3D** (una "tecla" con profundidad que se hunde al presionar), animado, ligero y con temas. Incluye tres componentes:

| Componente | Uso |
|---|---|
| `AwesomeButton` | Botón base animado; puede actuar como enlace si recibe `href`. |
| `AwesomeButtonProgress` | Botón que ejecuta una acción asíncrona y muestra progreso, éxito o error. |
| `AwesomeButtonSocial` | Botón para compartir en redes sociales. |

## Qué incluye

- **10 temas incluidos:** amber, blue, bojack, bruce, c137, eric, flat, indigo, red, rickiest.
- Tamaños `small`, `medium`, `large` o ancho automático; anima cambios de tamaño y de ancho.
- Props útiles: `ripple`, `textTransition` (transición del texto al cambiar la etiqueta), `animateSize`, `disabled`, `active`, iconos `before`/`after`.
- Callbacks del ciclo de presión: `onPress`, `onPressed`, `onReleased`.

## Patrón clave: botón 3D en CSS (propio)

```html
<button class="btn3d">Guardar</button>
<style>
  .btn3d{--prof:5px;border:0;border-radius:10px;padding:12px 22px;background:#2563eb;color:#fff;
    font-weight:700;cursor:pointer;box-shadow:0 var(--prof) 0 #1e40af;
    transition:transform .08s ease, box-shadow .08s ease}
  .btn3d:hover{filter:brightness(1.05)}
  .btn3d:active{transform:translateY(var(--prof));box-shadow:0 0 0 #1e40af}
  .btn3d:focus-visible{outline:3px solid #93c5fd;outline-offset:3px}
  @media (prefers-reduced-motion:reduce){.btn3d{transition:none}}
</style>
```

## Botón con progreso en Apps Script

Para acciones con `google.script.run`: al hacer clic, hundir el botón, mostrar "Guardando…", y en `withSuccessHandler` mostrar "✓ Guardado"; en `withFailureHandler`, mostrar el error y restaurar el botón. Evitar doble envío deshabilitando mientras se procesa.

## Reglas de calidad

- La profundidad (3–6 px) debe ser visible pero no exagerada.
- Estados de éxito y error claros en botones de progreso.
- Foco visible y contraste suficiente.
- Movimiento reducido: mantener el cambio de estado sin animación.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido e indica el stack: web app de Google Apps Script (HTML puro con `HtmlService`) o proyecto React/Next.js/Tailwind.
4. Pide la revisión final en navegador (escritorio y móvil) y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "React Awesome Button: botones 3D con presión y progreso".
Fuente de referencia: https://github.com/rcaferati/react-awesome-button
Licencia de la fuente: MIT
Objetivo: diseñar botones y micro-interacciones de interfaz con buen feedback, accesibles y fieles a la marca.
Qué debes tener en cuenta:
- Pregúntame primero el stack. Si es Google Apps Script, entrega HTML + CSS + JavaScript sin build, sin React ni Tailwind, y usa google.script.run para el servidor.
- Inspírate en los patrones de la fuente, pero escribe código propio; no copies archivos completos de repositorios con licencia restringida.
- Anima solo transform y opacity cuando sea posible y respeta prefers-reduced-motion.
Flujo que debes seguir:
1. Definir tipo de botón y estados.
2. Elegir profundidad, colores y tamaño.
3. Implementar presión 3D con sombra y translateY.
4. Agregar progreso, éxito, error y bloqueo de doble envío.
5. Probar teclado, móvil y movimiento reducido.
Reglas de calidad:
- Feedback claro de éxito y error.
- Sin doble envío.
- Foco visible.
- Respetar prefers-reduced-motion.
Antes de empezar, pregúntame: qué botón necesitas (normal, con progreso o para compartir), el stack, y los colores de marca. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Diseña botones 3D estilo tecla para mi app de reservas en Apps Script."
- "Agrega un botón Guardar con progreso, éxito y error en bompar-odonto."

## Crédito

Fuente original: https://github.com/rcaferati/react-awesome-button · Licencia: MIT
