# 33. Hallmark

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/Nutlope/hallmark
- **Estrellas en GitHub:** 72.454 (verificado el 24/12/2026)
- **Licencia:** MIT. Las fotos de la biblioteca conservan su propia licencia (CC0, dominio público, CC BY o CC BY-SA) y se acreditan en la página.

## Qué hace

Skill de diseño de Together AI para crear páginas que no parezcan generadas por IA. Elige entre 50 temas, construye la página alrededor de la acción que el visitante vino a hacer y la revisa en un navegador real contra una lista de señales de diseño hecho por máquina.

## Qué incluye

- **50 temas**, cada uno un "material" (papel, tipografía, color, superficies, componentes y textura) con imagen de una página terminada. Un tema no decide el contenido ni el orden.
- Modo **custom**: diseña solo a partir del pedido, buscando una idea propia del cliente.
- Construcción según el trabajo: una página de reservas reserva, una tienda vende; la acción principal está donde la categoría la espera y la página termina en ella.
- **755 fotos con licencia abierta**, elegidas por tema y acreditadas en la página; no usa bancos como Unsplash, Pexels o Pixabay.
- Revisión con `sloplint` en ocho anchos y un revisor con contexto nuevo. Puede capturar capturas de una URL, servidor local o app.
- Rediseño y auditoría con nombre: `/hallmark redesign` conserva contenido y funcionamiento; `/hallmark audit` solo informa. Antes del rediseño registra enlaces, campos, acciones y títulos para comprobar que nada se perdió.

## Cuándo usarla

Para landings orientadas a conversión de clientes de Ingenia.co_work (reservas, contacto por WhatsApp, ventas) y para rediseñar páginas existentes sin perder contenido ni enlaces.

## Requisitos y configuración

- Ninguno obligatorio para aplicar los criterios desde este resumen.
- Para la skill original: Node 18+; para las revisiones en navegador, `puppeteer-core` y Chrome.

## Flujo de trabajo

1. Leer el proyecto y pedir el material real (fotos, capturas, cifras).
2. Definir la acción principal de la página.
3. Elegir un tema o el modo custom.
4. Construir primero el hero, revisarlo y después el resto.
5. Revisar en varios anchos y corregir las señales de diseño genérico.
6. Entregar con las decisiones de diseño explicadas.

## Reglas de calidad

- Nunca publicar problemas de base como contraste insuficiente.
- No inventar fotos, cifras ni testimonios.
- No perder enlaces, campos ni acciones en un rediseño.
- Acreditar las fotos usadas según su licencia.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Hallmark".
Fuente de referencia: https://github.com/Nutlope/hallmark
Objetivo: Skill de diseño de Together AI para crear páginas que no parezcan generadas por IA. Elige entre 50 temas, construye la página alrededor de la acción que el visitante vino a hacer y la revisa en un navegador real contra una lista de señales de diseño hecho por máquina.
Qué debes tener en cuenta:
- Define la acción principal de la página y constrúyela alrededor de ella.
- Elige una dirección visual propia y explícame por qué.
- Usa material real o fotos con licencia abierta acreditadas; no inventes datos.
- Revisa en anchos de móvil, tablet y escritorio y elimina señales de diseño genérico de IA.
Flujo que debes seguir:
1. Leer el proyecto y pedir el material real (fotos, capturas, cifras).
2. Definir la acción principal de la página.
3. Elegir un tema o el modo custom.
4. Construir primero el hero, revisarlo y después el resto.
5. Revisar en varios anchos y corregir las señales de diseño genérico.
6. Entregar con las decisiones de diseño explicadas.
Reglas de calidad:
- Nunca publicar problemas de base como contraste insuficiente.
- No inventar fotos, cifras ni testimonios.
- No perder enlaces, campos ni acciones en un rediseño.
- Acreditar las fotos usadas según su licencia.
Antes de empezar, pregúntame: qué página es, cuál es la acción principal, qué material real tengo y si es una página nueva o un rediseño. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Crea una landing de reservas para una clínica con una acción principal clara."
- "Rediseña esta página sin perder enlaces ni formularios."

## Crédito

Fuente original: https://github.com/Nutlope/hallmark · Licencia: MIT. Las fotos de la biblioteca conservan su propia licencia (CC0, dominio público, CC BY o CC BY-SA) y se acreditan en la página.
