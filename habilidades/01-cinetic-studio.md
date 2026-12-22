# 01. Cinetic Studio — director de películas de lanzamiento

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/Leonxlnx/cinetic
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** Cinetic Studio: director de videos de lanzamiento, ¡el motion design explota! (original: Cinetic Studio：发布片导演，动效直接炸场！)
- **Nombre en el video del post:** 01 Cinetic Studio

## Qué hace

Habilidad de motion design para agentes. A partir de un brief corto (lanzamiento, demo de función, actualización de producto o explicativo), ayuda a escribir el guion, animar el arte, cortar al ritmo de la música y revisar la exportación. Entrega el video Y el código para modificarlo.

## Qué incluye el repositorio

2 skills: cinetic-studio (películas nuevas) y cinetic (kit Cinetic 2 sobre Remotion para proyectos existentes).

## Requisitos

Node.js; Remotion si se usa el kit Cinetic 2. Instalación original: npx skills add Leonxlnx/cinetic --skill cinetic-studio.

## Flujo de trabajo

1. Elegir un tratamiento visual (dos opciones) y explicar por qué.
2. Dirigir las palabras: guion corto, una idea por plano, texto legible.
3. Construir un argumento visual: cada plano prueba algo del producto.
4. Montar la música/sonido ANTES de cerrar la imagen.
5. Construir y probar: resolver primero los segundos difíciles (apertura, unión más difícil, prueba más fuerte, logo final); planificar cuadro a cuadro.
6. Terminar revisando el archivo exportado (no la vista previa): escuchar el máster, revisar ritmo y legibilidad.

## Reglas de calidad

- Trabajar en segundos y fijar cortes en fotogramas enteros.
- Cada elemento tiene su propio inicio, punto de máxima velocidad y llegada.
- No saturar la máquina: pruebas pequeñas antes del render final.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Cinetic Studio — director de películas de lanzamiento".
Objetivo: Habilidad de motion design para agentes. A partir de un brief corto (lanzamiento, demo de función, actualización de producto o explicativo), ayuda a escribir el guion, animar el arte, cortar al ritmo de la música y revisar la exportación. Entrega el video Y el código para modificarlo.
Flujo que debes seguir:
1. Elegir un tratamiento visual (dos opciones) y explicar por qué.
2. Dirigir las palabras: guion corto, una idea por plano, texto legible.
3. Construir un argumento visual: cada plano prueba algo del producto.
4. Montar la música/sonido ANTES de cerrar la imagen.
5. Construir y probar: resolver primero los segundos difíciles (apertura, unión más difícil, prueba más fuerte, logo final); planificar cuadro a cuadro.
6. Terminar revisando el archivo exportado (no la vista previa): escuchar el máster, revisar ritmo y legibilidad.
Reglas de calidad:
- Trabajar en segundos y fijar cortes en fotogramas enteros.
- Cada elemento tiene su propio inicio, punto de máxima velocidad y llegada.
- No saturar la máquina: pruebas pequeñas antes del render final.
Requisitos técnicos: Node.js; Remotion si se usa el kit Cinetic 2. Instalación original: npx skills add Leonxlnx/cinetic --skill cinetic-studio.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Hazme una película de lanzamiento de 30 s para [producto], formato 9:16, con música y logo al final."
- "Convierte esta actualización de producto en un video de 20 s con ritmo cinematográfico."

## Crédito

Repositorio original: https://github.com/Leonxlnx/cinetic · Post: https://x.com/iskunzhenbai/status/2135292004678697401
