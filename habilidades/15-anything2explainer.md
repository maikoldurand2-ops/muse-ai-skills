# 15. Anything2Explainer — de cualquier tema a un video explicativo

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/Vincentwei1021/anything2explainer
- **Licencia declarada en GitHub:** Other
- **Descripción en el post:** Anything2Explainer: genera un video explicativo a partir de un tema. (original: Anything2Explainer：给主题出讲解视频！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Tema de entrada, video explicativo narrado de salida: explicativo de motion graphics sobre fondo negro (estrellas o trama de puntos), con voz TTS, subtítulos y barra de progreso por capítulos. Chino o inglés en el original; gráficos de líneas blancas con acentos morados. Todo dibujado en código con Remotion. Duración habitual 3-5 minutos.

## Qué incluye el repositorio

1 skill con plantilla compilable, biblioteca de elementos gráficos, herramientas de voz/storyboard/render, normas de estilo, protocolo multiagente y criterios de control de calidad; incluye una muestra de referencia.

## Requisitos

Node.js + Remotion; motor TTS. Licencia 'Other': revisar.

## Flujo de trabajo

1. Confirmar tema, duración e idioma.
2. Escribir el guion de narración.
3. Hacer storyboard plano por plano.
4. Programar cada plano en Remotion.
5. Generar voz, subtítulos y barra de capítulos.
6. Renderizar y pasar control de calidad comparando con la muestra.

## Reglas de calidad

- Contenido original; mantener el sistema visual fijo.
- Verificar los datos del tema antes de narrarlos.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Anything2Explainer — de cualquier tema a un video explicativo".
Objetivo: Tema de entrada, video explicativo narrado de salida: explicativo de motion graphics sobre fondo negro (estrellas o trama de puntos), con voz TTS, subtítulos y barra de progreso por capítulos. Chino o inglés en el original; gráficos de líneas blancas con acentos morados. Todo dibujado en código con Remotion. Duración habitual 3-5 minutos.
Flujo que debes seguir:
1. Confirmar tema, duración e idioma.
2. Escribir el guion de narración.
3. Hacer storyboard plano por plano.
4. Programar cada plano en Remotion.
5. Generar voz, subtítulos y barra de capítulos.
6. Renderizar y pasar control de calidad comparando con la muestra.
Reglas de calidad:
- Contenido original; mantener el sistema visual fijo.
- Verificar los datos del tema antes de narrarlos.
Requisitos técnicos: Node.js + Remotion; motor TTS. Licencia 'Other': revisar.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz un video explicativo de 3 minutos sobre cómo la IA ayuda a pequeños negocios, con voz y subtítulos en español."
- "Convierte este documento en un video explicativo narrado."

## Crédito

Repositorio original: https://github.com/Vincentwei1021/anything2explainer · Post: https://x.com/iskunzhenbai/status/2135292004678697401
