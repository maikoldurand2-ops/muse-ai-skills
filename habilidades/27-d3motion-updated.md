# 27. D3motion (versión actualizada) — animaciones de interfaz con criterio de motion designer

> Adaptación para **Muse AI** preparada a partir del post de @heyyashd y de la skill D3motion actualizada que enlaza. Es un resumen propio en español, no una copia literal del SKILL.md original. Para los detalles completos, consulta la fuente.

- **Categoría:** Motion design de interfaces (animaciones e interacciones de UI)
- **Fuente original:** https://heyyashd-skills.pages.dev (página de descarga de @heyyashd; la skill viene como ZIP con un SKILL.md)
- **Relacionada:** D3 Motion Pro, publicada en GitHub con licencia MIT: https://github.com/uxbyrishi/d3motion-pro-skill
- **Licencia:** la skill actualizada no incluye archivo de licencia ni aviso de licencia. D3 Motion Pro sí declara licencia MIT. Aquí solo se resumen principios, con enlace a la fuente.
- **Descripción en el post:** "Tus animaciones de interfaz generadas con IA no tienen por qué verse como AI slop... actualicé mi skill de motion design y es completamente GRATIS."
- **Media del post:** 6 videos cuadrados de 20 s con widgets animados (Forma, Now Spinning, Boarding Pass, Daily Rhythm, Share Project y Design Huddle), los mismos ejemplos que describe la skill.

## Qué hace

Ayuda a un agente a diseñar y construir interfaces interactivas, widgets animados, flujos de app, demos de producto guiadas por cursor y cuadrículas de motion en HTML, con un resultado que se entienda a primera vista y sin sonido. El objetivo es evitar lo que el post llama "AI slop": transiciones genéricas, brillos morados innecesarios y movimientos robóticos. El post destaca física de resortes real, transiciones fluidas, movimientos de cursor naturales y exportaciones exactas a 60/120 FPS.

## Qué incluye la skill

- Elección del entregable: exploración de diseños, widget o app interactiva, demo automática, HTML listo para renderizar, versión en vivo + exportación, o corrección de una exportación existente.
- Búsqueda de una idea propia del producto: persona y momento, verbo principal, evidencia visible, ancla, interacción distintiva y salida. Incluye la "prueba de intercambio": si al cambiar nombres e iconos por los de otra industria el diseño sigue funcionando igual, hay que rediseñarlo.
- Tres candidatos estructuralmente distintos: objeto primero, decisión primero, cambio primero.
- Traducción de referencias con criterio: separar proporciones, espaciado, tipografía, color, ilustración y movimiento; reconstruir la interfaz con texto, trazados y controles editables en vez de mover una captura.
- Interfaz en reposo: valores de partida para una tarjeta de 344-400 px (padding exterior 20-28 px, elementos relacionados a 6-12 px, secciones a 16-28 px, texto de apoyo 13-15 px, título 20-28 px, valor principal 34-48 px, área táctil de 44 x 44 px o más). Superficies claras, un solo acento vivo por widget; evitar morados, verdes turbios y degradados decorativos salvo que se pidan.
- Interacciones como historias completas: estados reposo, foco, hover, pulsado, cambio, asentado, cancelado y error; hover, activación, arrastre, navegación, feedback, interrupción y accesibilidad.
- Coreografía: un movimiento principal por beat. Duraciones de partida: pulsación 90-150 ms, feedback de icono o color 160-240 ms, cambio de etiqueta 240-280 ms, hover 200-320 ms, cambio de pestaña o panel 350-550 ms, despliegue de objeto 480-780 ms, viaje del cursor 350-800 ms, pausa de lectura 0,8-2,5 s. Curvas de partida cubic-bezier(.22,.8,.2,1) y cubic-bezier(.4,0,.2,1); overshoot poco frecuente.
- Texto que rueda localmente dentro de su propia máscara, sin mover el botón ni la tarjeta.
- Dirección del cursor: apuntar al área real tras el layout, viajar en curva suave, anclar la punta, disparar el cambio en el fotograma de contacto y nunca ejecutar acciones reales (formularios, invitaciones, compras) en una demo.
- Un solo modelo de escena y un solo reloj: evaluar la animación desde el tiempo en segundos; para exportar, un canvas con dibujo directo y una función renderAt(segundos) determinista, sin reloj real, temporizadores ni aleatoriedad sin semilla.
- Nitidez y transparencia: dibujar a la resolución de destino, mantener texto vivo y trazados vectoriales, revisar el alfa sobre blanco, gris oscuro y damero. Un MP4 H.264 normal no tiene canal alfa.
- Colecciones sin recortes: calcular la envolvente de todos los estados visibles, reservar área segura y gutters, ajustar una sola vez la escala.
- Diagnóstico por evidencia (desenfoque, MP4 acelerado, cursor que salta, exportación vacía) y lista de verificación antes de entregar.

## Requisitos

Ninguno obligatorio para aplicar los criterios. Para exportar video: un navegador o renderizador capaz de dibujar el HTML/canvas fotograma a fotograma y FFmpeg para codificar el MP4.

## Flujo de trabajo

1. Leer el brief y decidir el entregable (interactivo, demo, exportación o corrección).
2. Escribir un brief interno corto: persona, verbo principal, evidencia visible, ancla, interacción distintiva y salida.
3. Proponer tres conceptos distintos y elegir el más simple con una acción memorable y útil; aplicar la prueba de intercambio.
4. Construir primero la interfaz en reposo, con espaciado, tipografía y un solo acento.
5. Diseñar la interacción completa: estados, feedback, cancelación y accesibilidad.
6. Coreografiar el movimiento con un movimiento principal por beat y las duraciones de referencia.
7. Si hay exportación: usar un solo reloj en segundos, render determinista y dibujo a resolución de destino.
8. Verificar fotogramas clave (reposo, contacto, punto medio, asentado, expandido, cerrado) y entregar con una explicación breve de lo verificado.

## Reglas de calidad

- La interfaz debe entenderse en reposo y la acción debe poder explicarse tras verla una vez sin sonido.
- Nada de transiciones genéricas, brillos morados innecesarios ni movimientos robóticos o lineales.
- Un movimiento principal por beat; dejar que el resultado se asiente antes de la siguiente acción.
- Un solo acento vivo por widget; evitar degradados decorativos no pedidos.
- Respetar movimiento reducido, foco visible y alternativa de teclado en la versión interactiva.
- Exportación determinista: el mismo instante siempre produce el mismo fotograma.
- No inventar datos ni simular transacciones reales como si hubieran ocurrido.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica qué quieres y, como recomienda el autor en una respuesta, agrega referencias de UI o capturas de tus propios diseños.
4. Itera con comentarios hasta que el resultado te convenza. Si Muse AI puede generar código, pídele el HTML y, si hace falta, el MP4 exportado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "D3motion (versión actualizada) — animaciones de interfaz con criterio de motion designer".
Fuente de referencia: https://heyyashd-skills.pages.dev
Objetivo: diseñar interfaces interactivas, widgets animados y demos guiadas por cursor que se entiendan a primera vista, con física natural y transiciones fluidas, sin aspecto de "AI slop" (transiciones genéricas, brillos morados innecesarios, movimientos robóticos).
Flujo que debes seguir:
1. Leer el brief y decidir el entregable (interactivo, demo, exportación o corrección).
2. Definir persona, verbo principal, evidencia visible, ancla, interacción distintiva y salida.
3. Proponer tres conceptos distintos y elegir el más simple con una acción memorable; aplicar la prueba de intercambio con otra industria.
4. Construir primero la interfaz en reposo: espaciado coherente, tipografía legible y un solo acento vivo.
5. Diseñar la interacción completa con sus estados, feedback, cancelación y accesibilidad.
6. Coreografiar con un movimiento principal por beat y duraciones de referencia (pulsación 90-150 ms, hover 200-320 ms, cambio de panel 350-550 ms, cursor 350-800 ms, pausa de lectura 0,8-2,5 s).
7. Si hay exportación a video: un solo reloj en segundos, render determinista y dibujo a resolución de destino.
8. Verificar fotogramas clave y entregar explicando qué se verificó.
Reglas de calidad:
- La interfaz se entiende en reposo y la acción se explica tras verla una vez sin sonido.
- Nada de transiciones genéricas, brillos morados innecesarios ni movimientos lineales o robóticos.
- Un movimiento principal por beat; overshoot poco frecuente.
- Respetar movimiento reducido, foco visible y teclado en la versión interactiva.
- El mismo instante siempre produce el mismo fotograma en la exportación.
- No inventar datos ni simular acciones reales como si hubieran ocurrido.
Antes de empezar, pregúntame: qué producto o widget es, qué acción principal debe mostrar, si lo quieres interactivo o como video, formato y duración, y si tengo referencias o capturas. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Diseña un widget animado de reproductor de música con interacción natural y exporta una demo de 20 s."
- "Mejora esta animación de interfaz que se ve genérica: quita los brillos morados y haz que el cursor y las transiciones se sientan naturales."
- "Crea una tarjeta de pase de abordar donde elegir asiento cambie el estado y se vea la confirmación."

## Crédito

Fuente original: https://heyyashd-skills.pages.dev · Autor: @heyyashd · Post: https://x.com/heyyashd/status/2135433003686121796
