# 28. Mintday UI: microinteracciones de una app financiera

> Adaptación para **Muse AI** preparada a partir del video del post de @UxDamini_. Es un resumen propio en español del diseño y las animaciones que se ven en ese video, no una skill publicada por la autora: el post no enlaza ningún repositorio, archivo ni lista de habilidades. El video no se incluye en este repositorio.

- **Categoría:** Motion design de interfaces (animaciones e interacciones de UI)
- **Fuente original:** https://x.com/UxDamini_/status/2135068718527119649 (post de Damini Maurya, @UxDamini_, publicado el 21/12/2026 a las 14:43, hora de São Paulo)
- **Licencia:** el post no declara licencia. El diseño de la app "mintday" pertenece a su autora. Aquí solo se describen principios de diseño y movimiento, con enlace a la fuente.
- **Descripción en el post:** "Just look at the quality of the design and animation. There's a reason our clients pay us thousands of dollars".
- **Media del post:** un video cuadrado de 30 s (1440 x 1440, 60 fps) que muestra, en dos teléfonos lado a lado, una app móvil de finanzas personales con la marca **mintday**: inicio con saldo, pantalla de gastos con gráfico de barras, detalle de una transacción, transferencia a un fondo de ahorro ("Camera fund") y plan mensual con barras de progreso segmentadas.

## Qué hace

Da a Muse AI un sistema visual y un repertorio de microinteracciones inspirados en la app mintday, para diseñar interfaces móviles o web que se sientan cuidadas: tarjetas pastel, números grandes y legibles, iconos con volumen y transiciones con continuidad entre pantallas. Sirve para apps de finanzas, paneles de métricas, seguimiento de metas y cualquier interfaz donde el usuario toca, arrastra o confirma acciones y necesita ver una respuesta clara.

## Qué se ve en el video de referencia

Revisado fotograma a fotograma sobre el video del post:

- **Sistema visual.** Pantallas de fondo muy claro, casi blanco (en muestras del video, alrededor de `#F5F7F6`; la referencia de trabajo recomendada es un off-white suave como `#F8F9FA`). Tarjetas en tonos pastel: verde para el saldo, azul claro para gastos, durazno para el fondo de ahorro y crema para el detalle de una compra. Esquinas muy redondeadas. Tipografía sans-serif geométrica, con el nombre de la marca en negrita redondeada y cifras grandes y gruesas para las métricas (`₹1,33,236`, `₹42,000`). Iconos con aspecto 3D suave: billetera con monedas, taza de café, cámara, disco de vinilo, bolsa de compras. Jerarquía espaciosa, con pocas tarjetas por pantalla y barra de navegación inferior (Home, Insights, botón +, Activity, Savings).
- **Gráfico de gastos interactivo.** En "Spending / Your daily rhythm", al recorrer los días cambia la barra seleccionada (se aclara), se mueve un indicador circular sobre el eje de días, y cambian el importe del día (`₹773`, `₹800`, `₹794`, `₹416`, `₹119`, `₹975`), el texto "1 purchase · % of this month" y el icono 3D de la esquina (monedas, disco, bolsa).
- **Tarjeta que se expande.** La fila o tarjeta de una compra ("Blue Tokai Coffee −₹340") crece hasta convertirse en la tarjeta de encabezado de la pantalla "Transaction", conservando color crema, icono de la taza, nombre e importe. Algo parecido ocurre con la tarjeta del fondo de ahorro, que pasa a ser el encabezado de "Monthly plan" con la cámara 3D grande.
- **Capas superpuestas.** Durante esas transiciones, la pantalla anterior queda detrás, atenuada y parcialmente cubierta por la nueva superficie, lo que da sensación de profundidad.
- **Confirmación y métricas vivas.** Al transferir, el importe sube (`₹87`, `₹4,444`, `₹6,000`), una moneda animada viaja hacia el saldo, el monto del fondo cuenta hacia arriba (`₹36,280`, `₹37,444`, `₹39,255`, `₹40,956`, `₹41,871`, `₹42,000`), la barra de progreso avanza y el botón pasa de "Confirm transfer" a "✓ Transfer complete". En el plan mensual, la barra segmentada se va llenando por segmentos y aparece la etiqueta "✓ Savings updated". En los fotogramas revisados el botón cambia de texto a la confirmación con check; no se distingue un spinner de carga intermedio.

## Las 4 microinteracciones clave

1. **Scrubbing en gráficos de barras.** El usuario arrastra o toca sobre las barras. La barra activa cambia de estado, el indicador sigue al dedo, y el valor, el porcentaje y el icono se actualizan al instante. Implementación sugerida: respuesta inmediata al gesto (sin retraso), cambio de icono con un pequeño rebote de resorte (spring) y números que se actualizan sin saltos de layout.
2. **Bottom sheet con empuje en el eje Z.** Al abrir una hoja desde abajo, la pantalla de fondo se escala ligeramente hacia atrás (por ejemplo, a 0,92–0,96) y se atenúa, con esquinas redondeadas visibles, para simular profundidad. Al cerrar, vuelve a su tamaño. En el video se ve la atenuación y la superposición de capas; el escalado exacto es una decisión de implementación.
3. **Transición hero / elemento compartido.** Una tarjeta se transforma en el encabezado de la pantalla de detalle manteniendo continuidad de color, icono y tipografía. El elemento compartido se anima de su posición y tamaño de origen a los de destino; el resto del contenido de detalle aparece después, con un leve desfase.
4. **Confirmación de estado y métricas vivas.**
   - Morphing de botón: `reposo` → `spinner de carga` → `check de éxito`, cambiando el texto sin que el botón salte de tamaño.
   - Contadores numéricos rodantes tipo odómetro (number rolling): cada dígito rueda dentro de su propia máscara.
   - Barras de progreso segmentadas con animación escalonada (staggered): los segmentos se llenan uno tras otro con un pequeño retardo.

## Stack recomendado

- **Web / React:** Framer Motion / Motion (`layoutId` para elementos compartidos, `spring`, `AnimatePresence`) o GSAP (timelines, ScrollTrigger no necesario aquí, stagger).
- **Móvil multiplataforma:** React Native Reanimated (gestos con Gesture Handler, `sharedTransitionTag` para elementos compartidos, springs).
- **iOS nativo:** SwiftUI, con `matchedGeometryEffect` para la transición hero y `.spring()` / `.bouncy` para rebotes.
- **Combinar con habilidades del repositorio:** [27 D3motion](27-d3motion-updated.md) para el criterio de movimiento (un movimiento principal por beat, física natural, nada de animaciones genéricas), [21 Apple HIG Layout](21-apple-hig-layout.md) para jerarquía y safe areas en iOS, y [22 Material Design Layout](22-material-design-layout.md) para layouts adaptables y patrones de hojas y navegación en Android.

## Requisitos

Ninguno obligatorio para aplicar los criterios. Para construir un prototipo: el entorno del stack elegido (Node.js para React o React Native, Xcode para SwiftUI).

## Flujo de trabajo

1. Definir la pantalla y la acción principal (consultar un día del gráfico, abrir un detalle, confirmar una transferencia).
2. Construir primero la interfaz en reposo: fondo off-white, tarjetas pastel redondeadas, métricas grandes y un icono 3D por tarjeta.
3. Elegir qué microinteracciones aplican y escribir sus estados: reposo, gesto, transición, asentado, confirmación, error.
4. Animar solo `transform` y `opacity`, con springs para respuestas táctiles y curvas suaves para cambios de pantalla.
5. Agregar la variante de movimiento reducido y comprobar teclado, foco y lectores de pantalla.
6. Revisar fotogramas clave (antes, durante y después de cada transición) a velocidad normal y lenta, y entregar explicando qué se verificó.

## Reglas prácticas de implementación

- **Rendimiento a 60 fps:** animar únicamente `transform` (translate, scale, rotate) y `opacity`. Evitar animar `width`, `height`, `top`, `left`, `margin` o sombras grandes en cada fotograma. Para el elemento compartido, usar transformaciones (técnica FLIP) en lugar de cambiar el layout.
- **Springs con moderación:** rebotes cortos en iconos y confirmaciones; transiciones de pantalla sin rebote excesivo.
- **Accesibilidad:** respetar `prefers-reduced-motion: reduce` (en React Native, `AccessibilityInfo.isReduceMotionEnabled`; en SwiftUI, `accessibilityReduceMotion`). Con movimiento reducido, sustituir desplazamientos, escalados y rodadura de números por fundidos cortos o cambios inmediatos, y mantener visible el estado final.
- **Lectores de pantalla:** anunciar el valor seleccionado del gráfico y el resultado de la confirmación (por ejemplo, con regiones `aria-live`); el gráfico debe poder recorrerse con teclado o con acciones de accesibilidad, no solo arrastrando.
- **Áreas táctiles** de al menos 44 x 44 px y contraste suficiente entre texto y tarjetas pastel.
- **Números estables:** usar cifras tabulares (`font-variant-numeric: tabular-nums`) para que los contadores no muevan el layout al cambiar.
- **Datos:** no inventar métricas; usar los datos reales del producto o marcar claramente los datos de ejemplo.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica qué app o pantalla quieres, en qué plataforma y qué microinteracciones necesitas. Si tienes capturas o una referencia visual, adjúntalas.
4. Itera con comentarios hasta que el resultado te convenza. Si Muse AI puede generar código, pídele el componente en el stack elegido.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Mintday UI: microinteracciones de una app financiera".
Fuente de referencia: https://x.com/UxDamini_/status/2135068718527119649
Objetivo: diseñar interfaces con el sistema visual y las microinteracciones de la app mintday: claras en reposo, con respuesta táctil y transiciones con continuidad.

Sistema visual:
- Fondo claro suave off-white (#F8F9FA).
- Tarjetas pastel (verde, azul claro, durazno, crema) con esquinas muy redondeadas (24–32 px).
- Tipografía sans-serif geométrica, con numerales bold y tabulares para las métricas.
- Iconos 3D suaves, integrados con física de resorte (spring).
- Jerarquía espaciosa, pocas tarjetas por pantalla.

Microinteracciones:
1. Scrubbing interactivo en gráficos de barras: la barra activa y el indicador siguen el gesto; el valor, el porcentaje y el icono 3D se actualizan, con un rebote de resorte en el icono.
2. Bottom sheet con empuje en el eje Z: al abrir la hoja, la pantalla de fondo se escala ligeramente hacia atrás y se atenúa para dar profundidad; al cerrar, vuelve a su estado.
3. Transición hero / elemento compartido: la tarjeta se convierte en el encabezado de la pantalla de detalle manteniendo continuidad de color, icono y tipografía.
4. Confirmación de estado y métricas vivas: morphing de botón (reposo → spinner de carga → check de éxito), contadores numéricos rodantes tipo odómetro y barras de progreso segmentadas con animación escalonada.

Stack según la plataforma: Framer Motion / Motion o GSAP en web y React; React Native Reanimated en móvil; SwiftUI con matchedGeometryEffect y .spring() en iOS.

Flujo que debes seguir:
1. Definir la pantalla y la acción principal.
2. Construir primero la interfaz en reposo con el sistema visual.
3. Elegir las microinteracciones y describir sus estados: reposo, gesto, transición, asentado, confirmación y error.
4. Animar solo transform y opacity, con springs moderados.
5. Agregar la variante de movimiento reducido y revisar accesibilidad.
6. Verificar los fotogramas clave y entregar explicando qué se verificó.

Reglas de calidad:
- Animar únicamente transform y opacity para mantener 60 fps.
- Respetar prefers-reduced-motion: con movimiento reducido, usar fundidos cortos o cambios inmediatos.
- El gráfico debe poder usarse con teclado y lector de pantalla, no solo arrastrando.
- Cifras tabulares para que los contadores no muevan el layout.
- Áreas táctiles de al menos 44 x 44 px y contraste suficiente.
- Nada de transiciones genéricas ni movimientos lineales; un movimiento principal por acción.
- No inventar métricas: usar datos reales o marcar los datos de ejemplo.

Antes de empezar, pregúntame: qué app o pantalla es, qué plataforma y stack uso, qué microinteracciones necesito, y si tengo referencias o capturas. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Diseña la pantalla de gastos de una app de finanzas con un gráfico de barras que se pueda recorrer con el dedo, al estilo mintday."
- "Haz que la tarjeta de una compra se expanda hasta el encabezado del detalle, manteniendo el color y el icono."
- "Crea un botón de confirmar transferencia que pase de reposo a carga y luego a check de éxito, con el saldo contando hacia arriba."

## Crédito

Fuente original: video del post de @UxDamini_ · Autora: Damini Maurya (@UxDamini_) · Post: https://x.com/UxDamini_/status/2135068718527119649
