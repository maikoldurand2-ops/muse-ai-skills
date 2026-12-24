# 43. Anthropic XLSX

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Sheets y Excel — planillas, dashboards y automatización
- **Fuente original:** https://github.com/anthropics/skills/tree/main/skills/xlsx
- **Estrellas en GitHub:** 211.493 (el repositorio anthropics/skills) (verificado el 24/12/2026)
- **Licencia:** Apache-2.0 en la carpeta de la skill (incluye su propio LICENSE.txt). El repositorio completo no tiene un archivo de licencia en la raíz.

## Qué hace

Criterios para crear, editar y analizar hojas de cálculo (.xlsx, .csv) de forma profesional: usar fórmulas reales en lugar de valores escritos a mano, recalcular, entregar archivos sin errores y documentar los supuestos.

## Qué incluye

- Fórmulas vivas: los totales, porcentajes y cálculos deben ser fórmulas de la hoja, no números pegados.
- Recalcular el libro después de escribir fórmulas y revisar que no queden errores como `#REF!`, `#DIV/0!`, `#VALUE!`, `#N/A` o `#NAME?`.
- Cero errores en la entrega.
- Supuestos y fuentes documentados, para que otra persona entienda de dónde sale cada número.
- Formatos adecuados (moneda, fechas, porcentajes), encabezados claros y hojas ordenadas.

## Cuándo usarla

Para las planillas que Maiko arma para clientes de Ingenia.co_work (presupuestos de obra, control administrativo), para los reportes semanales de "Cena de uso" y los registros del CNR Brás, y cuando Muse AI o Gemini deben entregar un Excel listo para usar.

## Requisitos y configuración

- Ninguno obligatorio. Para generar o recalcular archivos se puede usar una herramienta de hojas de cálculo, LibreOffice o librerías como openpyxl.

## Flujo de trabajo

1. Entender qué debe calcular la planilla y con qué datos.
2. Organizar hojas, encabezados y formatos.
3. Escribir fórmulas en lugar de valores calculados fuera.
4. Recalcular y revisar errores.
5. Documentar supuestos y entregar.

## Reglas de calidad

- Nada de totales escritos a mano si pueden ser fórmulas.
- Recalcular antes de entregar.
- Revisar errores de fórmula y referencias.
- No inventar datos; marcar los supuestos.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Anthropic XLSX".
Fuente de referencia: https://github.com/anthropics/skills/tree/main/skills/xlsx
Objetivo: Criterios para crear, editar y analizar hojas de cálculo (.xlsx, .csv) de forma profesional: usar fórmulas reales en lugar de valores escritos a mano, recalcular, entregar archivos sin errores y documentar los supuestos.
Qué debes tener en cuenta:
- Usa fórmulas reales de la hoja para todos los cálculos, nunca valores escritos a mano.
- Recalcula el libro y verifica que no haya errores (#REF!, #DIV/0!, #VALUE!, #N/A, #NAME?).
- Aplica formatos correctos y documenta los supuestos y fuentes.
- Entrégame el archivo y una lista de lo que verificaste.
Flujo que debes seguir:
1. Entender qué debe calcular la planilla y con qué datos.
2. Organizar hojas, encabezados y formatos.
3. Escribir fórmulas en lugar de valores calculados fuera.
4. Recalcular y revisar errores.
5. Documentar supuestos y entregar.
Reglas de calidad:
- Nada de totales escritos a mano si pueden ser fórmulas.
- Recalcular antes de entregar.
- Revisar errores de fórmula y referencias.
- No inventar datos; marcar los supuestos.
Antes de empezar, pregúntame: qué planilla necesitas, qué datos tienes, qué cálculos debe hacer y en qué formato la quieres. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Crea un presupuesto de obra en Excel con fórmulas de subtotales y total."
- "Revisa esta planilla y dime si los totales son fórmulas o valores fijos."

## Crédito

Fuente original: https://github.com/anthropics/skills/tree/main/skills/xlsx · Licencia: Apache-2.0 en la carpeta de la skill (incluye su propio LICENSE.txt). El repositorio completo no tiene un archivo de licencia en la raíz.
