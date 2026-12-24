# 36. Google DESIGN.md (formato)

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/google-labs-code/design.md
- **Estrellas en GitHub:** 30.217 (verificado el 24/12/2026)
- **Licencia:** Apache-2.0.

## Qué hace

Especificación de formato para describir una identidad visual a agentes de código. Un `DESIGN.md` combina tokens de diseño legibles por máquina con explicaciones en prosa de por qué existen y cómo aplicarlos.

## Qué incluye

- Tokens en YAML (front matter o bloques YAML): nombre, colores, tipografía, radios y espaciado, entre otros.
- Prosa en Markdown con la intención del diseño y reglas de uso.
- CLI `npx @google/design.md lint DESIGN.md`: valida contra la especificación, detecta referencias rotas y revisa contraste WCAG, con salida JSON.
- `npx @google/design.md diff A.md B.md`: compara dos versiones y muestra tokens añadidos, eliminados o modificados.

## Cuándo usarla

Para dejar por escrito el sistema visual de un proyecto de Maiko (Ingenia.co_work, un cliente o una web app) y que Muse AI, Antigravity o Gemini lo respeten en cada cambio.

## Requisitos y configuración

- Ninguno para escribir el archivo. Para validar con el CLI: Node.js.

## Flujo de trabajo

1. Reunir los colores, tipografías, radios y espaciados reales del proyecto.
2. Escribir los tokens en YAML y explicar su uso en prosa.
3. Validar el archivo y corregir referencias rotas o problemas de contraste.
4. Pedir a los agentes que lean el `DESIGN.md` antes de diseñar.
5. Versionar los cambios y compararlos con `diff`.

## Reglas de calidad

- Los valores deben ser exactos y coincidir con lo implementado.
- Explicar el propósito de cada token, no solo el valor.
- Revisar contraste entre texto y fondo.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Google DESIGN.md (formato)".
Fuente de referencia: https://github.com/google-labs-code/design.md
Objetivo: Especificación de formato para describir una identidad visual a agentes de código. Un `DESIGN.md` combina tokens de diseño legibles por máquina con explicaciones en prosa de por qué existen y cómo aplicarlos.
Qué debes tener en cuenta:
- Crea o actualiza un DESIGN.md con tokens (colores, tipografía, radios, espaciado) y una explicación de uso para cada grupo.
- Usa solo valores reales del proyecto; si falta alguno, pregúntame.
- Revisa contraste y coherencia antes de entregar.
Flujo que debes seguir:
1. Reunir los colores, tipografías, radios y espaciados reales del proyecto.
2. Escribir los tokens en YAML y explicar su uso en prosa.
3. Validar el archivo y corregir referencias rotas o problemas de contraste.
4. Pedir a los agentes que lean el `DESIGN.md` antes de diseñar.
5. Versionar los cambios y compararlos con `diff`.
Reglas de calidad:
- Los valores deben ser exactos y coincidir con lo implementado.
- Explicar el propósito de cada token, no solo el valor.
- Revisar contraste entre texto y fondo.
Antes de empezar, pregúntame: qué proyecto es y si ya tiene colores, tipografías o componentes definidos. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Escribe el DESIGN.md de Ingenia.co_work con su paleta y tipografía."
- "Compara estas dos versiones del sistema de diseño y dime qué cambió."

## Crédito

Fuente original: https://github.com/google-labs-code/design.md · Licencia: Apache-2.0.
