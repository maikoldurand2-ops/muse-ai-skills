# 10. Motionmaxxing — llevar el motion design con IA al máximo nivel

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/Tejashmakwana/motionmaxxing
- **Licencia declarada en GitHub:** Apache License 2.0
- **Descripción en el post:** Motionmaxxing: lleva el motion design hecho con IA al máximo. (original: Motionmaxxing：把 AI 动效拉满！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Skill que convierte videos de motion graphics genéricos ('AI slop') en piezas que parecen hechas por un diseñador senior: lanzamientos, promos, reveals, stings de marca, kinetic type, anuncios sociales, CTA.

## Qué incluye el repositorio

1 skill con criterios de calidad, leyes de oficio, lista de 'nunca entregar' y revisión automática del render (look.py, lint.mjs).

## Requisitos

HyperFrames o HTML + GSAP. Opcional: clave de ElevenLabs para guion con voz y música.

## Flujo de trabajo

1. Encontrar una idea que solo esa marca podría tener (logo, control principal, material, verbo, voz).
2. Construir un mundo para esa idea (suelo, luz, profundidad, textura, 3D).
3. Si hay URL, capturar la marca (colores, tipografías, logo oficial, textos, capturas).
4. Construir con GSAP controlado por tiempo, usando curvas medidas de 53 recreaciones profesionales.
5. Revisar el propio render con honestidad usando las verificaciones incluidas.

## Reglas de calidad

- Lo que se afirma se muestra ocurriendo, no solo como texto; nada inventado presentado como real.
- Cada beat causa el siguiente; el énfasis se dosifica (una cosa iluminada por cuadro).
- Nunca entregar: HUD o etiquetas de esquina, layouts tipo diapositiva, UI genérica de tarjetas, la primera asociación obvia del nombre, estadísticas inventadas.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Motionmaxxing — llevar el motion design con IA al máximo nivel".
Objetivo: Skill que convierte videos de motion graphics genéricos ('AI slop') en piezas que parecen hechas por un diseñador senior: lanzamientos, promos, reveals, stings de marca, kinetic type, anuncios sociales, CTA.
Flujo que debes seguir:
1. Encontrar una idea que solo esa marca podría tener (logo, control principal, material, verbo, voz).
2. Construir un mundo para esa idea (suelo, luz, profundidad, textura, 3D).
3. Si hay URL, capturar la marca (colores, tipografías, logo oficial, textos, capturas).
4. Construir con GSAP controlado por tiempo, usando curvas medidas de 53 recreaciones profesionales.
5. Revisar el propio render con honestidad usando las verificaciones incluidas.
Reglas de calidad:
- Lo que se afirma se muestra ocurriendo, no solo como texto; nada inventado presentado como real.
- Cada beat causa el siguiente; el énfasis se dosifica (una cosa iluminada por cuadro).
- Nunca entregar: HUD o etiquetas de esquina, layouts tipo diapositiva, UI genérica de tarjetas, la primera asociación obvia del nombre, estadísticas inventadas.
Requisitos técnicos: HyperFrames o HTML + GSAP. Opcional: clave de ElevenLabs para guion con voz y música.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz una promo de 20 s para mi marca que parezca de un diseñador de motion senior, no genérica de IA."
- "Critica este video de motion design y dime qué lo hace ver barato."

## Crédito

Repositorio original: https://github.com/Tejashmakwana/motionmaxxing · Post: https://x.com/iskunzhenbai/status/2135292004678697401
