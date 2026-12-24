# 42. Stitch Skills

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/google-labs-code/stitch-skills
- **Estrellas en GitHub:** 18.885 (verificado el 24/12/2026)
- **Licencia:** Apache-2.0.

## Qué hace

Biblioteca de Agent Skills para trabajar con Google Stitch, la herramienta de diseño de interfaces de Google. Permite generar pantallas, gestionar sistemas de diseño, extraer `DESIGN.md` y convertir diseños en código.

## Qué incluye

- Plugin de diseño: `code-to-design`, `generate-design`, `manage-design-system`, `extract-design-md`, `extract-static-html` y `upload-to-stitch`.
- Plugin de construcción: conversión de pantallas de Stitch a componentes React, React Native y otros frameworks.
- Compatible con Antigravity, Claude Code, Codex, Cursor, GitHub Copilot y OpenCode.
- **Requisitos:** servidor MCP de Stitch (`https://stitch.googleapis.com/mcp`) y una clave de API de Stitch (Settings → API Keys) o autenticación OAuth. Las claves nunca deben subirse a git.

## Cuándo usarla

Cuando Maiko quiere generar o explorar pantallas en Stitch, convertir código existente en diseños o pasar un diseño a componentes, por ejemplo desde Antigravity.

## Requisitos y configuración

- Cuenta de Stitch, clave de API y MCP de Stitch configurado en el agente. Sin Muse AI conectado a Stitch, esta habilidad sirve como referencia de flujo.

## Flujo de trabajo

1. Configurar el MCP de Stitch con la clave guardada fuera del repositorio.
2. Definir el sistema de diseño o extraerlo del código existente.
3. Generar o editar pantallas y variantes.
4. Revisar y ajustar.
5. Convertir a código y validar.

## Reglas de calidad

- No exponer claves de API en archivos versionados.
- Mantener un sistema de diseño coherente entre pantallas.
- Revisar el código generado antes de usarlo.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Stitch Skills".
Fuente de referencia: https://github.com/google-labs-code/stitch-skills
Objetivo: Biblioteca de Agent Skills para trabajar con Google Stitch, la herramienta de diseño de interfaces de Google. Permite generar pantallas, gestionar sistemas de diseño, extraer `DESIGN.md` y convertir diseños en código.
Qué debes tener en cuenta:
- Si tengo acceso a Stitch, ayúdame a generar, editar o convertir pantallas manteniendo el sistema de diseño.
- Nunca escribas claves de API en archivos del proyecto.
- Si no hay acceso a Stitch, descríbeme el flujo y entrega el diseño en HTML/CSS o como DESIGN.md.
Flujo que debes seguir:
1. Configurar el MCP de Stitch con la clave guardada fuera del repositorio.
2. Definir el sistema de diseño o extraerlo del código existente.
3. Generar o editar pantallas y variantes.
4. Revisar y ajustar.
5. Convertir a código y validar.
Reglas de calidad:
- No exponer claves de API en archivos versionados.
- Mantener un sistema de diseño coherente entre pantallas.
- Revisar el código generado antes de usarlo.
Antes de empezar, pregúntame: qué pantallas necesitas, si tienes Stitch configurado y si hay un sistema de diseño definido. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Genera tres variantes de la pantalla de inicio de mi app."
- "Extrae el DESIGN.md de este proyecto y aplícalo a las demás pantallas."

## Crédito

Fuente original: https://github.com/google-labs-code/stitch-skills · Licencia: Apache-2.0.
