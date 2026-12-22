# 08. Reanimate — descomponer una animación cuadro a cuadro y replicarla

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/NiazMorshed2007/reanimate
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** Reanimate: descompone una animación cuadro a cuadro y la replica. (original: Reanimate：逐帧拆解动画再复刻！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Ingeniería inversa de cualquier animación o sección (URL de sitio, grabación de pantalla, mp4/mov/webm, gif, Lottie, prototipo) cuadro a cuadro, y verificación de que la copia se mueve igual que la referencia.

## Qué incluye el repositorio

1 skill (reanimate).

## Requisitos

Herramientas para capturar/extraer fotogramas (ffmpeg, navegador headless) y el motor de destino (HTML/CSS/JS, React...).

## Flujo de trabajo

1. Definir el alcance (qué sección o animación).
2. Preparar el entorno.
3. Capturar la referencia cuadro a cuadro.
4. Escribir la especificación de movimiento (tiempos, curvas, secuencia, layout).
5. Construir la réplica.
6. Grabar la réplica, compararla con la referencia cuadro a cuadro, corregir y repetir.
7. Reportar las diferencias restantes.

## Reglas de calidad

- 'Terminado' = la copia coincide en timing, easing, secuencia y layout, comprobado con evidencia.
- Replicar el movimiento, no copiar marcas, logos ni contenido protegido de terceros.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Reanimate — descomponer una animación cuadro a cuadro y replicarla".
Objetivo: Ingeniería inversa de cualquier animación o sección (URL de sitio, grabación de pantalla, mp4/mov/webm, gif, Lottie, prototipo) cuadro a cuadro, y verificación de que la copia se mueve igual que la referencia.
Flujo que debes seguir:
1. Definir el alcance (qué sección o animación).
2. Preparar el entorno.
3. Capturar la referencia cuadro a cuadro.
4. Escribir la especificación de movimiento (tiempos, curvas, secuencia, layout).
5. Construir la réplica.
6. Grabar la réplica, compararla con la referencia cuadro a cuadro, corregir y repetir.
7. Reportar las diferencias restantes.
Reglas de calidad:
- 'Terminado' = la copia coincide en timing, easing, secuencia y layout, comprobado con evidencia.
- Replicar el movimiento, no copiar marcas, logos ni contenido protegido de terceros.
Requisitos técnicos: Herramientas para capturar/extraer fotogramas (ffmpeg, navegador headless) y el motor de destino (HTML/CSS/JS, React...).
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Replica el movimiento de esta animación de referencia en HTML y compárala cuadro a cuadro."
- "Analiza este GIF y dime la especificación de movimiento para rehacerlo."

## Crédito

Repositorio original: https://github.com/NiazMorshed2007/reanimate · Post: https://x.com/iskunzhenbai/status/2135292004678697401
