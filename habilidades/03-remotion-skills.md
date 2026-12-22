# 03. Remotion Skills — skills oficiales para hacer video con React

> Adaptación para **Muse AI** preparada a partir del post de @iskunzhenbai y del repositorio original. Es un resumen y reestructuración en español, no una copia literal del SKILL.md original. Para los detalles técnicos completos, consulta el repositorio fuente.

- **Fuente original:** https://github.com/remotion-dev/skills
- **Licencia declarada en GitHub:** sin licencia declarada
- **Descripción en el post:** Remotion Skills: ¡skills oficiales para hacer video con React! (original: Remotion Skills：React 做视频官方技能！)
- **Nombre en el video del post:** 03 Remotion Create / 05 Remotion Render / 19 Remotion Captions / 20 Remotion Elements

## Qué hace

Colección oficial de Agent Skills de Remotion (video programático con React).

## Qué incluye el repositorio

14 skills: remotion-best-practices (router), remotion-create (crear video nuevo), remotion-render (exportar video, audio o imagen fija), remotion-captions (agregar y estilar subtítulos), remotion-elements (buscar e importar elementos compartidos), remotion-studio (previsualizar y editar), remotion-markup, remotion-multimedia (Mediabunny), remotion-maps, remotion-interactivity, remotion-docs, remotion-saas, remotion-upgrade, remotion-license.

## Requisitos

Node.js + proyecto Remotion (npx create-video@latest). Licencia de Remotion: gratis para individuos y empresas pequeñas; revisar condiciones para empresas grandes. El repo no declara licencia.

## Flujo de trabajo

1. Crear el proyecto con remotion-create.
2. Escribir componentes React animados con useCurrentFrame(), interpolate() y spring().
3. Usar Sequence para ordenar escenas, con fps y duración definidos en la composición.
4. Previsualizar en Remotion Studio.
5. Renderizar con remotion-render a MP4 (o GIF/imagen).

## Reglas de calidad

- Todo depende del número de fotograma (determinista).
- Subtítulos con remotion-captions; elementos reutilizables con remotion-elements.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Si Muse AI puede ejecutar código o terminal, pídele que instale los requisitos y renderice el MP4. Si no puede, pídele el proyecto completo (código + comandos) para renderizarlo en tu computadora o con otro agente.
4. Pide siempre una revisión de fotogramas antes de dar el video por terminado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Remotion Skills — skills oficiales para hacer video con React".
Objetivo: Colección oficial de Agent Skills de Remotion (video programático con React).
Flujo que debes seguir:
1. Crear el proyecto con remotion-create.
2. Escribir componentes React animados con useCurrentFrame(), interpolate() y spring().
3. Usar Sequence para ordenar escenas, con fps y duración definidos en la composición.
4. Previsualizar en Remotion Studio.
5. Renderizar con remotion-render a MP4 (o GIF/imagen).
Reglas de calidad:
- Todo depende del número de fotograma (determinista).
- Subtítulos con remotion-captions; elementos reutilizables con remotion-elements.
Requisitos técnicos: Node.js + proyecto Remotion (npx create-video@latest). Licencia de Remotion: gratis para individuos y empresas pequeñas; revisar condiciones para empresas grandes. El repo no declara licencia.
Antes de empezar, pregúntame: formato (9:16, 16:9 o 1:1), duración, marca/colores, textos y si hay material de referencia. Al terminar, entrega el MP4 (o el proyecto y los comandos para renderizarlo) y una lista de revisión de fotogramas.
Respóndeme siempre en español.
```

### Ejemplos de uso

- "Crea un proyecto Remotion con un video de 20 s que presente mis servicios de Ingenia.co_work."
- "Agrega subtítulos animados a este video en Remotion y expórtalo en 1080x1920."

## Crédito

Repositorio original: https://github.com/remotion-dev/skills · Post: https://x.com/iskunzhenbai/status/2135292004678697401
