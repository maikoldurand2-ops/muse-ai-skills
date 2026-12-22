# 04. GSAP Skills — skills oficiales de animación GSAP

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/greensock/gsap-skills
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** GSAP Skills: ¡skills oficiales de animación de GSAP! (original: GSAP Skills：GSAP 官方动效技能！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Skills oficiales de GSAP (GreenSock) que enseñan a un agente a usar correctamente GSAP: buenas prácticas, patrones comunes y plugins.

## Qué incluye el repositorio

8 skills: gsap-core (to/from/fromTo, easing, duración, stagger, matchMedia), gsap-timeline (secuencias), gsap-scrolltrigger, gsap-plugins (SplitText, Flip, Draggable, CustomEase...), gsap-react (useGSAP, limpieza), gsap-frameworks (Vue, Svelte), gsap-performance, gsap-utils.

## Requisitos

GSAP (npm: gsap). GSAP y sus plugins son gratuitos.

## Flujo de trabajo

1. Elegir la propiedad a animar y la curva (ease) adecuada.
2. Organizar la secuencia con gsap.timeline() y el parámetro de posición.
3. Usar stagger para entradas escalonadas.
4. Para video renderizado: timeline pausada y controlada por tiempo, nunca por reloj real.

## Reglas de calidad

- Preferir transforms y opacity por rendimiento.
- Respetar prefers-reduced-motion en interfaces web.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "GSAP Skills — skills oficiales de animación GSAP".
Objetivo: Skills oficiales de GSAP (GreenSock) que enseñan a un agente a usar correctamente GSAP: buenas prácticas, patrones comunes y plugins.
Flujo que debes seguir:
1. Elegir la propiedad a animar y la curva (ease) adecuada.
2. Organizar la secuencia con gsap.timeline() y el parámetro de posición.
3. Usar stagger para entradas escalonadas.
4. Para video renderizado: timeline pausada y controlada por tiempo, nunca por reloj real.
Reglas de calidad:
- Preferir transforms y opacity por rendimiento.
- Respetar prefers-reduced-motion en interfaces web.
Requisitos técnicos: GSAP (npm: gsap). GSAP y sus plugins son gratuitos.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Anima este titular con GSAP: entrada letra por letra con stagger y salida suave."
- "Crea una timeline GSAP de 10 s para una intro de logo."

## Crédito

Repositorio original: https://github.com/greensock/gsap-skills · Post: https://x.com/iskunzhenbai/status/2135292004678697401
