# 29. App dental: microinteracciones clínicas de reservas y seguimiento

> Adaptación para **Muse AI** preparada a partir del video del post de @UxDamini_. Es un resumen propio en español del diseño y las animaciones que se ven en ese video, no una skill publicada por la autora: el post no enlaza ningún repositorio, archivo ni lista de habilidades. El video no se incluye en este repositorio. A lo largo del archivo se separa lo **observado** en los fotogramas de lo **recomendado** para implementarlo.

- **Categoría:** Motion design de interfaces (animaciones e interacciones de UI)
- **Fuente original:** https://x.com/UxDamini_/status/2135593313197863301 (post de Damini Maurya, @UxDamini_, publicado el 23/12/2026 a la 01:28, hora de São Paulo)
- **Licencia:** el post no declara licencia. El diseño de la app dental pertenece a su autora. Aquí solo se describen principios de diseño y movimiento, con enlace a la fuente.
- **Descripción en el post:** "Scared of the dentist? Not anymore. 🦷 This app makes booking and managing dental visits completely stress-free. Clean UI, zero confusion, and total peace of mind."
- **Media del post:** un video cuadrado de 32 s (original 1440 x 1440, 60 fps; revisado en una copia de 720 x 720) que muestra, en dos teléfonos lado a lado, una app de clínica dental: inicio, mapa dental, radiografías, calendario, reagendado de la visita y mensajes con el equipo.

## Qué hace

Da a Muse AI un sistema visual y un repertorio de microinteracciones inspirados en esta app dental, para diseñar interfaces de salud que se sientan claras, tranquilas y confiables. Sirve para apps de **clínicas odontológicas, salud, reservas médicas y seguimiento de pacientes**: consultar un mapa o historial, revisar estudios, ver citas, reagendar y hablar con el equipo de atención.

Se combina de forma natural con [21 Apple HIG Layout](21-apple-hig-layout.md) (jerarquía y safe areas en iOS), [22 Material Design Layout](22-material-design-layout.md) (layouts adaptables en Android), [27 D3motion](27-d3motion-updated.md) (criterio de movimiento: un movimiento principal por beat, física natural) y [28 Mintday UI](28-mintday-ui-microinteracciones.md) (scrubbing, transición hero y confirmaciones en otra app de la misma autora).

## Sistema visual

**Observado en los fotogramas** (colores muestreados sobre la copia de 720 x 720, así que pueden variar uno o dos tonos por la compresión):

- **Fondo:** gris muy claro, casi blanco, medido entre **`#F7F9F8`** y **`#F8FAF9`**. No coincide con la referencia `#F2F2F6`, que es algo más gris y azulada.
- **Tarjetas:** blancas (`#FFFFFF`), con esquinas muy redondeadas y sombra muy suave.
- **Botones principales:** pill de color oscuro, medido entre **`#192730`** y **`#1D2830`**, un negro azulado, no un `#1A1A1A` neutro. Ejemplos: "Explore map →", "Dental scans →", "View treatment plan →", "Confirm new time →", "Done →".
- **Acento verde lima claro** para selecciones y confirmaciones: el día activo del calendario y el horario elegido; el badge "✓ Confirmed", la pill activa de la barra inferior y la tarjeta "✓ Visit updated" son de un verde lima más pálido (alrededor de `#C8FCAA` en la tarjeta de confirmación); la tarjeta "Your care team" usa un verde lima parecido. El verde intenso tipo `#34C759` no aparece como color dominante; el verde del video es más claro y amarillento.
- **Azul claro degradado** en los encabezados destacados: tarjeta "My dental map" del inicio, fondo del mapa dental, tarjeta de la cita en el calendario y encabezado de "My visit". Va de un celeste claro arriba (alrededor de `#A7D1FC` en el hero del inicio y `#C6EBFE` en el mapa) a un azul algo más intenso abajo (alrededor de `#90BCF0` y `#A6D0FF`).
- **Tipografía:** sans-serif limpia, con títulos en negrita y texto secundario en gris.
- **Iconos:** lineales y finos en la barra inferior y en los detalles; además hay iconos de color en "My records" (escáner coral, plan verde) y un molar 3D translúcido en el hero.
- **Navegación inferior flotante** en forma de pill blanca, con 4 iconos; el activo ("Home") lleva fondo verde lima y etiqueta.

**Recomendado para implementar:** usar `#F7F9F8` (o `#F8FAF9`) o un gris claro equivalente como fondo, radios de `24–32 px` en tarjetas grandes, botones pill `#192730`–`#1D2830`, verde lima claro para selección y confirmación, y el degradado azul solo en encabezados destacados. La tipografía puede ser SF Pro en iOS o Inter en web y Android, y los iconos lineales pueden usar trazo de `1.5 px`; la fuente y el grosor exacto no se pueden identificar en el video.

## Las 6 pantallas y flujos del video

1. **Home.** Saludo "Good morning," con el nombre "Mia Chen", avatar y campana de notificaciones. Tarjeta hero azul "28 teeth mapped / My dental map", con "Last exam · Dec 12", botón "Explore map →" y un molar 3D. Sección "Next visit" con Dr. James Park, "Routine cleaning", "Tue, Jan 12", "10:30 AM" y badge "✓ Confirmed". Sección "My records" con dos tarjetas, "Dental scans" ("4 views") y "Treatment plan" ("2 of 3 steps done"). Barra inferior flotante de 4 iconos. Que "My records" se desplace en horizontal no se puede confirmar: en el video las dos tarjetas caben en pantalla.
2. **My dental map.** Mapa circular de dientes sobre fondo azul, con la etiqueta "28 teeth" y la fecha "Dec 12". Cada diente es una pieza redondeada, orientada hacia el centro, con una marca interior que parece una ranura o "U" alargada. Al recorrer el mapa, el diente seleccionado se resalta con un contorno y halo verde lima y un círculo blanco en el centro, y una línea lo une con la lectura central (número y cuadrante: "36 Lower left", "23 Upper left", "13 Upper right", "15 Upper right", "34 Lower left"). La tarjeta inferior "Selected tooth" cambia con la selección ("First molar", "Canine", "Second premolar", "First premolar"), con "Tooth NN · Examined Dec 12", y debajo está el botón "Dental scans →". Sobre el ángulo: si los 28 dientes se reparten por igual, la separación entre dientes consecutivos es 360° / 28 ≈ **12,86°**; ese valor es una deducción geométrica, no una medida tomada del video.
3. **Dental scans.** Visor de radiografía panorámica con una lupa circular que sigue el cursor o el dedo y muestra la zona ampliada. Debajo, 4 miniaturas (la activa con borde oscuro) y un contador de vista ("01 / 04", "04 / 04", con etiquetas como "Panorama" o "Left side"). Slider de zoom con botones − y +, con valores visibles de **2.0x** a **3.1x**. Texto de ayuda "Drag the lens to explore the sample scan." y botón "View treatment plan →", que al inicio aparece gris y luego pasa a oscuro.
4. **Calendar.** Control segmentado "Month" / "Week" (en el video solo se muestra la vista mensual), "January 2027" con flechas de mes, grilla mensual con el día activo en un círculo verde lima (12 y luego 14) y, debajo, la tarjeta azul de la cita ("Routine cleaning", "Tue, Jan 12 · 10:30 AM"). Al tocar la tarjeta, esta crece y sube hasta convertirse en el encabezado azul de "My visit", conservando color, foto del doctor y datos: una transición de **elemento compartido**. Al terminar, la pantalla vuelve al calendario con la tarjeta ya actualizada.
5. **My visit.** Reagendado de la cita. Encabezado azul con "January 2027", "30 min", el doctor y una fila horizontal de días (Mon 11 a Sun 17) que funciona como selector. "Available times" en pills (9:00 AM, 10:30 AM, 11:30 AM, 1:30 PM, 3:00 PM, 4:30 PM); el horario elegido se marca en verde lima. Resumen "Scheduled visit" frente a "New time". El botón "Confirm new time →" está gris mientras no hay un horario nuevo y pasa a oscuro sólido al elegirlo. Al confirmar aparece la tarjeta verde "✓ Visit updated" con la nueva fecha y hora ("Thu, Jan 14", "3:00 PM") y pequeñas partículas de confeti verdes y azuladas; el botón pasa a "Done →". Al pulsar "Done →", la pantalla se colapsa de vuelta al calendario, que ya muestra el día 14 y la cita del jueves. En paralelo, la tarjeta "Your care team" de Messages cambia de "Next visit · Tue, Jan 12 at 10:30 AM" a "Thu, Jan 14 at 3:00 PM".
6. **Messages / Chat.** Pantalla "Messages" con la tarjeta verde "Your care team" (próxima visita y botón "Message front desk"), "Conversations" (Dr. James Park, Front desk) y "Shared with you" (Dental scans). En la conversación con Dr. James Park ("Demo conversation") hay un mensaje con la radiografía adjunta ("Dental scans · 4 views"). Aparecen los chips de sugerencia "Where are my scans?" y "Next visit?"; el chip "Next visit?" sube y se convierte en una burbuja verde enviada. Luego se ve el indicador de escritura de 3 puntos y la respuesta "Your next visit is with Dr. James Park." con una tarjeta de calendario "Thu, Jan 14 · 3:00 PM". La etiqueta "Demo conversation" indica que es una demostración.

## Guía de implementación técnica

- **Web / React:** Framer Motion / Motion (`layoutId` para la transición de la tarjeta de cita al encabezado de "My visit", `drag` para el mapa y la lupa, `spring`, `AnimatePresence` para confirmaciones y burbujas) o GSAP (timelines para la secuencia confirmar → confeti → volver, y `Draggable`).
- **Móvil:** React Native Reanimated con Gesture Handler (gestos de arrastre, `sharedTransitionTag`) y SwiftUI (`matchedGeometryEffect`, `.spring()`).
- **Mapa dental:** un componente "diente" reutilizable, colocado en círculo con `transform: rotate(ángulo) translateY(-radio)` y el ángulo `i * 360 / 28`. El scrubbing puede calcular el diente más cercano al ángulo del dedo respecto del centro.
- **Lupa:** una máscara circular (`clip-path: circle()` o una máscara SVG) que muestra la misma imagen ampliada y desplazada en sentido contrario al movimiento de la lupa, sincronizada con el slider de zoom.
- **Figma (prototipo):** Smart Animate entre frames con nombres de capa coincidentes para la transición de la tarjeta de cita; presets de spring *Gentle* para cambios de pantalla y *Bouncy* para selecciones y confirmaciones; la lupa con una máscara de recorte (*clipping mask*) circular.
- **Confirmación:** encadenar el cambio de estado del botón, la tarjeta "✓ Visit updated" y el confeti, y actualizar a la vez el calendario y la tarjeta de mensajes.

## Requisitos

Ninguno obligatorio para aplicar los criterios. Para construir un prototipo: el entorno del stack elegido (Node.js para React o React Native, Xcode para SwiftUI, o Figma).

## Flujo de trabajo

1. Definir la pantalla y la acción principal (explorar el mapa, revisar una radiografía, reagendar, preguntar al equipo).
2. Construir primero la interfaz en reposo con el sistema visual: fondo claro, tarjetas blancas redondeadas, botones pill oscuros, verde lima para selección y azul solo en encabezados destacados.
3. Elegir las microinteracciones y describir sus estados: reposo, gesto, selección, transición, confirmación y error.
4. Animar solo `transform` y `opacity`, con springs suaves.
5. Agregar la variante de movimiento reducido y revisar contraste, teclado, foco y lectores de pantalla.
6. Revisar fotogramas clave y entregar explicando qué se verificó.

## Reglas de calidad, rendimiento y accesibilidad

- **Rendimiento a 60 fps:** animar únicamente `transform` y `opacity`. Evitar animar `width`, `height`, `top`, `left` o sombras grandes. Para el elemento compartido, usar transformaciones (FLIP). En la lupa, mover la máscara y la imagen con `transform` en lugar de redibujar filtros costosos en cada fotograma.
- **Movimiento reducido:** respetar `prefers-reduced-motion: reduce` (en React Native, `AccessibilityInfo.isReduceMotionEnabled`; en SwiftUI, `accessibilityReduceMotion`). Sustituir desplazamientos, expansiones y confeti por fundidos cortos o cambios inmediatos, manteniendo visible el estado final.
- **Contraste:** el verde lima claro funciona como fondo de selección, pero el texto encima debe ser oscuro; no usar ese verde para texto pequeño sobre blanco. Revisar también el texto blanco sobre los botones grises deshabilitados.
- **Teclado y lector de pantalla:** el mapa dental, el slider de zoom, el selector de días y las pills de horario deben poder usarse con teclado o acciones de accesibilidad, no solo arrastrando. Anunciar el diente seleccionado, el horario elegido y la confirmación (por ejemplo, con `aria-live`).
- **Foco visible** en todos los controles interactivos y áreas táctiles de al menos 44 x 44 px.
- **Datos de salud:** no inventar diagnósticos ni datos clínicos; usar datos reales del producto o marcar claramente los datos de ejemplo. El video muestra una conversación marcada como "Demo conversation".

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica qué app o pantalla quieres (clínica dental, salud, reservas médicas, seguimiento de pacientes), en qué plataforma y qué flujos necesitas. Si tienes capturas o referencias, adjúntalas.
4. Itera con comentarios hasta que el resultado te convenza. Si Muse AI puede generar código, pídele el componente en el stack elegido.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "App dental: microinteracciones clínicas de reservas y seguimiento".
Fuente de referencia: https://x.com/UxDamini_/status/2135593313197863301
Objetivo: diseñar interfaces de clínicas dentales, salud, reservas médicas y seguimiento de pacientes que se sientan claras, tranquilas y confiables, con microinteracciones cuidadas.

Sistema visual:
- Fondo gris muy claro (#F7F9F8).
- Tarjetas blancas (#FFFFFF) con esquinas muy redondeadas (24–32 px).
- Tipografía sans-serif limpia (SF Pro en iOS, Inter en web y Android).
- Botones pill oscuros (#192730 a #1D2830).
- Verde lima claro para selecciones y confirmaciones (por ejemplo #B8F995 en fondos, con texto oscuro encima).
- Degradado azul claro (celeste arriba, azul algo más intenso abajo) reservado para encabezados destacados.
- Iconos lineales finos (trazo de 1.5 px) y barra de navegación inferior flotante tipo pill.

Pantallas y flujos:
1. Home: saludo, avatar y campana; hero azul con el resumen y un objeto 3D; próxima cita con badge de confirmación; registros en tarjetas; navegación inferior flotante.
2. Mapa dental circular: piezas redondeadas orientadas al centro (separación de 360°/28 ≈ 12,86° con 28 dientes); al recorrerlo, el diente elegido se resalta en verde, la lectura central muestra número y cuadrante y la tarjeta inferior cambia.
3. Visor de estudios: lupa circular ampliada que sigue el dedo o cursor, miniaturas y slider de zoom.
4. Calendario: control segmentado mes/semana, día activo en círculo verde y tarjeta de cita que se expande como elemento compartido hacia el detalle.
5. Reagendar: selector horizontal de días, horarios en pills, botón de confirmar que pasa de deshabilitado a oscuro sólido, confirmación con check y confeti, y vuelta al calendario con los datos sincronizados en mensajes.
6. Mensajes: tarjeta del equipo sincronizada, adjunto de estudio en el hilo, chip de sugerencia que sube y se convierte en burbuja, indicador de escritura de 3 puntos y respuesta con tarjeta de cita.

Stack según la plataforma: Framer Motion / Motion o GSAP en web y React; React Native Reanimated en móvil; SwiftUI con matchedGeometryEffect y .spring() en iOS; en Figma, Smart Animate con nombres de capa coincidentes, springs Gentle y Bouncy, y lupa con máscara de recorte.

Flujo que debes seguir:
1. Definir la pantalla y la acción principal.
2. Construir primero la interfaz en reposo con el sistema visual.
3. Elegir las microinteracciones y describir sus estados: reposo, gesto, selección, transición, confirmación y error.
4. Animar solo transform y opacity, con springs suaves.
5. Agregar la variante de movimiento reducido y revisar accesibilidad.
6. Verificar los fotogramas clave y entregar explicando qué se verificó.

Reglas de calidad:
- Animar únicamente transform y opacity para mantener 60 fps.
- Respetar prefers-reduced-motion: con movimiento reducido, usar fundidos cortos o cambios inmediatos y quitar el confeti.
- Contraste suficiente: texto oscuro sobre el verde lima claro; foco visible.
- Mapa, lupa, selector de días y horarios utilizables con teclado y lector de pantalla.
- Áreas táctiles de al menos 44 x 44 px.
- Nada de transiciones genéricas; un movimiento principal por acción.
- No inventar datos clínicos: usar datos reales o marcar los datos de ejemplo.

Antes de empezar, pregúntame: qué app o pantalla es, qué plataforma y stack uso, qué flujos necesito, y si tengo referencias o capturas. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Diseña el mapa dental circular de una app de clínica, donde al recorrer los dientes se resalte el seleccionado y cambie la tarjeta inferior."
- "Haz que la tarjeta de la cita del calendario se expanda hasta el encabezado de la pantalla para reagendar."
- "Crea el flujo de reagendar visita: elegir día y horario, confirmar, mostrar la confirmación con check y volver al calendario actualizado."
- "Diseña un visor de radiografías con lupa circular y slider de zoom."

## Crédito

Fuente original: video del post de @UxDamini_ · Autora: Damini Maurya (@UxDamini_) · Post: https://x.com/UxDamini_/status/2135593313197863301
