# 13. Explainer Video — replicar estilos de canales explicativos virales

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/doorlessai/explainer-video
- **Licencia declarada en GitHub:** MIT License
- **Descripción en el post:** Explainer Video: replica el estilo de videos explicativos virales. (original: Explainer Video：复刻爆款讲解视频风！)
- **Nombre en el video del post:** (no aparece con este nombre en el video)

## Qué hace

Recrea los estilos visuales de más de 100 canales virales de YouTube de 3D y animación (Vox, Kurzgesagt, Fern, 3Blue1Brown, Johnny Harris, LEMMiNO, TED-Ed...) en código puro Three.js y Canvas, sin costo de generación de video con IA.

## Qué incluye el repositorio

1 skill (explainer-video) con biblioteca de estilos.

## Requisitos

Node.js, Three.js/Canvas y herramientas de render del repo.

## Flujo de trabajo

1. Elegir el estilo de canal de referencia.
2. Escribir guion y storyboard por escenas.
3. Construir las escenas en código con la paleta y lenguaje del estilo.
4. Agregar narración o subtítulos si aplica.
5. Renderizar y revisar.

## Reglas de calidad

- Imitar el estilo (paleta, composición, ritmo), no copiar contenido ni marcas de esos canales.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Explainer Video — replicar estilos de canales explicativos virales".
Objetivo: Recrea los estilos visuales de más de 100 canales virales de YouTube de 3D y animación (Vox, Kurzgesagt, Fern, 3Blue1Brown, Johnny Harris, LEMMiNO, TED-Ed...) en código puro Three.js y Canvas, sin costo de generación de video con IA.
Flujo que debes seguir:
1. Elegir el estilo de canal de referencia.
2. Escribir guion y storyboard por escenas.
3. Construir las escenas en código con la paleta y lenguaje del estilo.
4. Agregar narración o subtítulos si aplica.
5. Renderizar y revisar.
Reglas de calidad:
- Imitar el estilo (paleta, composición, ritmo), no copiar contenido ni marcas de esos canales.
Requisitos técnicos: Node.js, Three.js/Canvas y herramientas de render del repo.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Haz un explicativo de 60 s estilo Kurzgesagt sobre qué son las tierras raras."
- "Crea un video estilo Vox con mapas y recortes sobre un tema de geopolítica."

## Crédito

Repositorio original: https://github.com/doorlessai/explainer-video · Post: https://x.com/iskunzhenbai/status/2135292004678697401
