# 66. Animate UI: botones y primitivas animadas para React

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de sus componentes. Para los detalles completos, consulta la fuente.

- **Categoría:** Botones y micro-interacciones UI (post de @edgrows, 23/12/2026)
- **Fuente original:** el post enlaza https://github.com/animate-ui/animate-ui, que **redirige al repositorio canónico** https://github.com/imskyleen/animate-ui (web: https://animate-ui.com)
- **Estrellas en GitHub:** 5.550 (verificado el 24/12/2026)
- **Licencia:** **MIT + Commons Clause**. Se puede usar en cualquier aplicación, web o producto, comercial o no, pero **no se pueden vender ni redistribuir los componentes en sí**, solos o en un paquete.
- **Último commit:** 21/12/2026, 08:41 (hora de São Paulo). No archivado.
- **Stack:** React + TypeScript + Tailwind CSS + Motion; primitivas animadas para Radix UI, Base UI y React Aria; CLI propia y registro shadcn. También hay versión **Vue**.
- **¿Sirve directo en Google Apps Script?** No (React/Vue). Las ideas (ripple, icono que cambia, copiar con confirmación) se pueden recrear en JS/CSS puro.

## Qué hace

Distribución de componentes animados. En su versión actual (v2) el enfoque es ofrecer **primitivas animadas "drop-in"**: se cambia el import de la primitiva de shadcn/ui por la de Animate UI y el componente gana animación sin reescribirlo. El README propone `npx @animate-ui/cli@latest animate all` para animar todos los componentes shadcn instalados.

## Botones que incluye

En la documentación v2 (`apps/v2/content/docs/primitives/animate-ui/`) hay 8 botones:

| Botón | Efecto |
|---|---|
| `button` | Botón base con escala al pasar el cursor y al presionar. |
| `copy-button` | Copia y cambia el icono a "✓" por un momento. |
| `flip-button` | Gira en 3D para mostrar otra cara. |
| `github-stars-button` | Muestra estrellas de un repositorio con animación. |
| `icon-button` | Botón de icono con animación propia del icono. |
| `liquid-button` | Efecto líquido al interactuar. |
| `ripple-button` | Onda desde el punto del clic. |
| `theme-toggler-button` | Alterna tema claro/oscuro con transición. |

## Parámetros observados

- Ripple: transición de **0,6 s** con `easeOut`; la onda parte de escala 0 y opacidad 0,5 y crece hasta escala 10. Con movimiento reducido, la onda aparece ya expandida sin animar.
- Botón base: usa escalas distintas para hover y para presionar (`whileHover` / `whileTap`), siempre con `transform`.

## Compatibilidad con los proyectos de Maiko

- **React + shadcn/ui** (por ejemplo, si Restaura-me o bompar-odonto usan shadcn): encaja bien; complementar con la habilidad **37 shadcn/ui**.
- **Apps Script**: no instalar; pedir a Muse la versión JS/CSS de la micro-interacción concreta.
- **Licencia:** usar en webs y apps propias o de clientes está permitido; no revender los componentes como biblioteca o plantilla.

## Reglas de calidad

- Animaciones de botón cortas: hover/press 100–200 ms; ripple ~600 ms.
- No animar todos los componentes "porque sí": animar lo que da feedback.
- Respetar `prefers-reduced-motion` y mantener foco visible.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido e indica el stack: web app de Google Apps Script (HTML puro con `HtmlService`) o proyecto React/Next.js/Tailwind.
4. Pide la revisión final en navegador (escritorio y móvil) y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Animate UI: botones y primitivas animadas para React".
Fuente de referencia: https://github.com/imskyleen/animate-ui
Licencia de la fuente: MIT + Commons Clause (no revender ni redistribuir los componentes)
Objetivo: diseñar botones y micro-interacciones de interfaz con buen feedback, accesibles y fieles a la marca.
Qué debes tener en cuenta:
- Pregúntame primero el stack. Si es Google Apps Script, entrega HTML + CSS + JavaScript sin build, sin React ni Tailwind, y usa google.script.run para el servidor.
- Inspírate en los patrones de la fuente, pero escribe código propio; no copies archivos completos de repositorios con licencia restringida.
- Anima solo transform y opacity cuando sea posible y respeta prefers-reduced-motion.
Flujo que debes seguir:
1. Confirmar stack y componentes objetivo.
2. Elegir la micro-interacción (ripple, copiar, flip, tema).
3. Implementar con transform/opacity y tiempos cortos.
4. Cubrir teclado, foco y movimiento reducido.
5. Probar y listar lo verificado.
Reglas de calidad:
- Respetar la Commons Clause: no redistribuir los componentes.
- Animaciones cortas con propósito.
- Foco visible y teclado.
- Respetar prefers-reduced-motion.
Antes de empezar, pregúntame: qué componentes quieres animar, si tu proyecto usa React/shadcn o Apps Script, y si el uso es comercial. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Agrega un botón de copiar con confirmación animada a mi app en React."
- "Quiero un ripple sutil en los botones de mi web app de Apps Script, en JavaScript puro."

## Crédito

Fuente original: https://github.com/imskyleen/animate-ui · Licencia: MIT + Commons Clause (no revender ni redistribuir los componentes)
