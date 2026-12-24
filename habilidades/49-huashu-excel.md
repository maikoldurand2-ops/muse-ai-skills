# 49. Huashu Excel

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Sheets y Excel — planillas, dashboards y automatización
- **Fuente original:** https://github.com/alchaincyf/huashu-excel
- **Estrellas en GitHub:** 501 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Skill de análisis de datos y Excel (documentación original en chino) que cubre el proceso completo: revisar la tabla sucia, limpiarla, alinear el pedido, analizar, conciliar y entregar, de modo que cada número entregado se pueda rastrear.

## Qué incluye

- Parte de un problema real: una tabla desordenada puede dar un total muy equivocado sin ningún error visible. En su ejemplo, el método habitual dio un total 161 % más alto que el real.
- Revisión previa: detecta títulos antes del encabezado, encabezados de dos niveles, filas de subtotal y total mezcladas con los datos, filas duplicadas, celdas combinadas, números guardados como texto, faltantes escritos como texto y fechas con formatos distintos.
- Conciliación: usa las filas de total que trae la propia tabla como suma de control y compara con el cálculo sobre el detalle.
- Control final (master check): si algo no cuadra, no se entregan los números hasta resolverlo.
- Funciona con varios agentes; la dependencia principal es openpyxl (con pandas).

## Cuándo usarla

Para limpiar y conciliar planillas reales de Maiko, como los registros semanales de "Cena de uso", las bases del CNR Brás o planillas administrativas de clientes, antes de hacer reportes.

## Requisitos y configuración

- Python con openpyxl (y pandas) si se ejecuta la skill original.

## Flujo de trabajo

1. Revisar la estructura original celda por celda antes de limpiar.
2. Listar los problemas encontrados sin adivinar.
3. Limpiar conservando los datos originales en una copia.
4. Calcular sobre el detalle limpio.
5. Conciliar con los totales existentes.
6. Entregar solo si el control final pasa, con la trazabilidad.

## Reglas de calidad

- No sumar filas de subtotal o total junto con el detalle.
- Detectar duplicados y números guardados como texto.
- Explicar cómo se calculó cada número.
- No entregar cifras que no cuadran.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Huashu Excel".
Fuente de referencia: https://github.com/alchaincyf/huashu-excel
Objetivo: Skill de análisis de datos y Excel (documentación original en chino) que cubre el proceso completo: revisar la tabla sucia, limpiarla, alinear el pedido, analizar, conciliar y entregar, de modo que cada número entregado se pueda rastrear.
Qué debes tener en cuenta:
- Antes de calcular, revisa la estructura de la tabla: encabezados, títulos, subtotales, duplicados, celdas combinadas, números como texto y fechas.
- Limpia en una copia y conserva los datos originales.
- Concilia tus resultados con los totales que trae la tabla.
- Si algo no cuadra, dímelo antes de entregar cifras, y explica cómo calculaste cada número.
Flujo que debes seguir:
1. Revisar la estructura original celda por celda antes de limpiar.
2. Listar los problemas encontrados sin adivinar.
3. Limpiar conservando los datos originales en una copia.
4. Calcular sobre el detalle limpio.
5. Conciliar con los totales existentes.
6. Entregar solo si el control final pasa, con la trazabilidad.
Reglas de calidad:
- No sumar filas de subtotal o total junto con el detalle.
- Detectar duplicados y números guardados como texto.
- Explicar cómo se calculó cada número.
- No entregar cifras que no cuadran.
Antes de empezar, pregúntame: qué planilla es, qué pregunta quieres responder y si hay totales de control. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Limpia esta planilla de registros y dime el total por mes, conciliado con los totales existentes."
- "Revisa si esta tabla tiene subtotales mezclados o duplicados."

## Crédito

Fuente original: https://github.com/alchaincyf/huashu-excel · Licencia: MIT.
