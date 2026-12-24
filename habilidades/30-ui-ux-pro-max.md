# 30. UI UX Pro Max

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- **Estrellas en GitHub:** 169.105 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Skill de diseño para agentes de IA que propone un sistema de diseño completo a partir del tipo de producto: estilo visual, paleta, tipografía, patrón de página y reglas de UX. Sirve para partir de una base coherente en vez de improvisar colores y fuentes.

## Qué incluye

- **80 estilos buscables** (51 activos, 29 complementarios y 9 obsoletos que redirigen a uno vigente): glassmorphism, claymorphism, minimalismo, brutalismo, neumorfismo, bento grid, modo oscuro, UI nativa de IA, y sistemas oficiales como Fluent 2, Polaris, Spectrum y la experiencia nativa de Apple.
- **194 paletas de color** alineadas con 194 tipos de producto y **194 reglas de razonamiento** por industria (novedad de la v2.0).
- **74 combinaciones tipográficas** con importaciones de Google Fonts, y **25 tipos de gráfico** recomendados para dashboards.
- **141 pautas de UX**: accesibilidad, antipatrones, texto que no se corta en pantallas estrechas o con zoom, etiquetas compactas, manejo de errores en formularios y mapas web.
- Guías para **22 stacks** (React, Next.js, Vue, Svelte, HTML + Tailwind, shadcn/ui, SwiftUI, React Native, Flutter, etc.) y 34 patrones de landing.
- Comando de sistema de diseño que puede guardarlo como `design-system/<app>/MASTER.md` con archivos de excepción por página y tokens legibles por máquina; soporta interfaces RTL.

## Cuándo usarla

Cuando Maiko necesita definir rápido el estilo, la paleta y la tipografía de una landing o web app para Ingenia.co_work o para un cliente (por ejemplo, un sitio de clínica, un portafolio o un dashboard), o cuando Antigravity tiene que generar una interfaz y conviene darle un sistema de diseño en vez de dejar que elija por defecto.

## Requisitos y configuración

- Ninguno obligatorio para aplicar los criterios desde este resumen.
- Para usar la herramienta original: Node.js para el CLI (`npm install -g ui-ux-pro-max-cli`, luego `uipro init --ai <agente>`; hay opción para Antigravity) o instalación como plugin. El CLI ejecuta scripts en Python. Existe una versión Premium de pago con funciones de marca; este repositorio cubre la versión abierta.

## Flujo de trabajo

1. Identificar el tipo de producto, la audiencia y el objetivo principal de la página.
2. Elegir un estilo visual adecuado y justificarlo en una frase.
3. Definir la paleta (primario, secundario, CTA, fondo, texto) y la combinación tipográfica.
4. Elegir el patrón de página y el orden de secciones.
5. Aplicar las pautas de UX y accesibilidad del stack elegido.
6. Revisar contraste, texto en pantallas estrechas y estados de error antes de entregar.

## Reglas de calidad

- La elección de estilo debe responder al producto y a la audiencia, no a una moda.
- Verificar contraste de texto y botones; algunos estilos (por ejemplo, glassmorphism o neumorfismo) tienen riesgos de accesibilidad.
- El texto esencial debe reacomodarse sin cortarse en anchos estrechos, con zoom o con texto ampliado.
- Los estados de badges o chips no pueden depender solo del color.
- No inventar datos, testimonios ni cifras para llenar secciones.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "UI UX Pro Max".
Fuente de referencia: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
Objetivo: Skill de diseño para agentes de IA que propone un sistema de diseño completo a partir del tipo de producto: estilo visual, paleta, tipografía, patrón de página y reglas de UX. Sirve para partir de una base coherente en vez de improvisar colores y fuentes.
Qué debes tener en cuenta:
- Propón el estilo visual, la paleta, la tipografía y el patrón de página según el tipo de producto y la audiencia.
- Explica en una frase por qué ese estilo encaja.
- Define colores con nombre y hex, roles tipográficos y orden de secciones.
- Revisa contraste, adaptación a móvil y errores de formulario antes de entregar.
Flujo que debes seguir:
1. Identificar el tipo de producto, la audiencia y el objetivo principal de la página.
2. Elegir un estilo visual adecuado y justificarlo en una frase.
3. Definir la paleta (primario, secundario, CTA, fondo, texto) y la combinación tipográfica.
4. Elegir el patrón de página y el orden de secciones.
5. Aplicar las pautas de UX y accesibilidad del stack elegido.
6. Revisar contraste, texto en pantallas estrechas y estados de error antes de entregar.
Reglas de calidad:
- La elección de estilo debe responder al producto y a la audiencia, no a una moda.
- Verificar contraste de texto y botones; algunos estilos (por ejemplo, glassmorphism o neumorfismo) tienen riesgos de accesibilidad.
- El texto esencial debe reacomodarse sin cortarse en anchos estrechos, con zoom o con texto ampliado.
- Los estados de badges o chips no pueden depender solo del color.
- No inventar datos, testimonios ni cifras para llenar secciones.
Antes de empezar, pregúntame: qué producto o página es, quién la va a usar, qué acción principal debe lograr y si ya hay marca, colores o tipografías. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Propón un sistema de diseño para la landing de una clínica dental: estilo, paleta, tipografía y secciones."
- "Revisa esta página y dime qué estilo tiene y si la paleta y la tipografía son coherentes."
- "Genera un MASTER.md de sistema de diseño para el dashboard de Ingenia.co_work."

## Crédito

Fuente original: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill · Licencia: MIT.
