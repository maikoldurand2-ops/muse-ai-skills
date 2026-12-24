# 61. Kashlo: web app de finanzas personales con Sheets

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Apps Script — arquitectura profesional y web apps
- **Fuente original:** https://github.com/dk-vasudevan/kashlo
- **Estrellas en GitHub:** 0 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Ejemplo pequeño de web app de finanzas personales respaldada por una Google Sheet propia: gastos, ingresos, inversiones y grupos de gastos. Sirve como referencia de una app privada en Apps Script con datos en Sheets. El repositorio tiene **0 estrellas** al verificar, así que es una referencia de estudio, no un proyecto consolidado.

## Qué incluye

- Instalación copiando la hoja plantilla y publicando como web app privada (ejecutar como el propietario, acceso solo para uno mismo).
- Páginas de resumen, transacciones, paneles, revisión de duplicados, gestión y configuración.
- Detección de posibles duplicados y edición múltiple con vista previa.
- Incluye AGENTS.md, configuración de clasp de ejemplo y pruebas con Playwright (playwright.config.cjs y la carpeta tests/).

## Cuándo usarla

Para tomar como referencia al construir web apps privadas sobre Sheets, como controles financieros de Dona Dulce Mordida o de clientes de Ingenia.co_work.

## Requisitos y configuración

- Cuenta de Google; Node.js para ejecutar las pruebas.

## Flujo de trabajo

1. Copiar la plantilla de datos.
2. Revisar la estructura del código y del manifiesto.
3. Adaptar a las necesidades propias.
4. Probar en una copia.
5. Publicar con acceso restringido.

## Reglas de calidad

- Mantener la app privada si maneja datos financieros.
- No guardar datos sensibles innecesarios.
- Probar en una copia antes de usar datos reales.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Kashlo: web app de finanzas personales con Sheets".
Fuente de referencia: https://github.com/dk-vasudevan/kashlo
Objetivo: Ejemplo pequeño de web app de finanzas personales respaldada por una Google Sheet propia: gastos, ingresos, inversiones y grupos de gastos. Sirve como referencia de una app privada en Apps Script con datos en Sheets. El repositorio tiene **0 estrellas** al verificar, así que es una referencia de estudio, no un proyecto consolidado.
Qué debes tener en cuenta:
- Usa este ejemplo como referencia de web app privada con Apps Script y Google Sheets.
- Mantén el acceso restringido y prueba en una copia.
- Incluye pruebas cuando sea posible.
Flujo que debes seguir:
1. Copiar la plantilla de datos.
2. Revisar la estructura del código y del manifiesto.
3. Adaptar a las necesidades propias.
4. Probar en una copia.
5. Publicar con acceso restringido.
Reglas de calidad:
- Mantener la app privada si maneja datos financieros.
- No guardar datos sensibles innecesarios.
- Probar en una copia antes de usar datos reales.
Antes de empezar, pregúntame: qué app quieres construir, qué datos guardará y quién tendrá acceso. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Diseña una web app privada para registrar gastos e ingresos de mi negocio."
- "Agrega detección de duplicados a mi app de registros."

## Crédito

Fuente original: https://github.com/dk-vasudevan/kashlo · Licencia: MIT.
