# 31. Taste Skill (dirección artística para webs)

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/Leonxlnx/taste-skill
- **Estrellas en GitHub:** 133.097 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Skill que le da a un agente de código criterio de dirección artística para construir sitios web, portafolios y dashboards: parte del trabajo que la página debe resolver, escribe los textos, elige el layout y revisa el resultado en un navegador para evitar páginas genéricas.

## Qué incluye

- Enfoque de la versión 2.6: recibir el encargo y el material (imágenes, fuentes, videos), elegir layout, escribir el texto y comprobar la página en el navegador, incluidas las versiones para teléfono.
- Primero el propósito: un dashboard para operar un estudio y una web para vender sus servicios tienen objetivos distintos y necesitan diseños distintos.
- Escritura: el título y su explicación van juntos; precios junto a sus condiciones; controles junto al resultado que cambian. Incluye una guía de copywriting que también funciona por separado.
- Herramientas para inspeccionar el material entregado (imágenes, tipografías, clips) antes de maquetar, y revisión local en navegador.
- Paquete compacto que no requiere instalación global, cuenta ni clave de API; los scripts de revisión usan Node 22+ y Chrome, Edge o Chromium.

## Cuándo usarla

Para las webs, portafolios y landings que Maiko crea para clientes de Ingenia.co_work (videos, identidad visual, sitios), cuando quiere que el resultado tenga dirección de arte propia y textos claros, y para revisar en navegador cómo se ve en móvil.

## Requisitos y configuración

- Ninguno obligatorio para aplicar los criterios desde este resumen.
- Para la skill original: `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend`, o descargar el ZIP de la versión 2.6. La revisión en navegador necesita Node 22+ y un navegador Chromium.

## Flujo de trabajo

1. Definir qué debe lograr la página y quién la usa.
2. Reunir el material real: fotos, logo, tipografías, textos, cifras.
3. Escribir primero el mensaje principal y después el layout.
4. Diseñar y construir, con atención a la versión móvil.
5. Abrir la página en el navegador, revisar toda la página, transiciones e interacciones, y corregir.
6. Entregar con una lista de lo revisado.

## Reglas de calidad

- El diseño depende del trabajo que la página debe hacer.
- No inventar contenido: usar el material real o marcar lo que es de ejemplo.
- Revisar la página completa en el navegador, no solo el código.
- Los textos deben ser concretos y estar junto a lo que explican.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Taste Skill (dirección artística para webs)".
Fuente de referencia: https://github.com/Leonxlnx/taste-skill
Objetivo: Skill que le da a un agente de código criterio de dirección artística para construir sitios web, portafolios y dashboards: parte del trabajo que la página debe resolver, escribe los textos, elige el layout y revisa el resultado en un navegador para evitar páginas genéricas.
Qué debes tener en cuenta:
- Antes de diseñar, aclara qué debe lograr la página y para quién.
- Escribe el mensaje principal antes de decidir el layout.
- Usa el material real que te dé; si falta, pregúntame o márcalo como ejemplo.
- Revisa el resultado en anchos de móvil y escritorio y corrige lo que se vea genérico o roto.
Flujo que debes seguir:
1. Definir qué debe lograr la página y quién la usa.
2. Reunir el material real: fotos, logo, tipografías, textos, cifras.
3. Escribir primero el mensaje principal y después el layout.
4. Diseñar y construir, con atención a la versión móvil.
5. Abrir la página en el navegador, revisar toda la página, transiciones e interacciones, y corregir.
6. Entregar con una lista de lo revisado.
Reglas de calidad:
- El diseño depende del trabajo que la página debe hacer.
- No inventar contenido: usar el material real o marcar lo que es de ejemplo.
- Revisar la página completa en el navegador, no solo el código.
- Los textos deben ser concretos y estar junto a lo que explican.
Antes de empezar, pregúntame: qué página es, qué debe lograr, qué material real tengo (fotos, logo, textos) y en qué formato la quieres. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Diseña el portafolio de Ingenia.co_work con dirección artística propia y revísalo en móvil."
- "Mejora esta landing para que no parezca hecha por IA y revisa los textos."

## Crédito

Fuente original: https://github.com/Leonxlnx/taste-skill · Licencia: MIT.
