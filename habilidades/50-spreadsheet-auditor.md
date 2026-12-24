# 50. Spreadsheet Auditor

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Sheets y Excel — planillas, dashboards y automatización
- **Fuente original:** https://github.com/petehottelet/spreadsheet-auditor
- **Estrellas en GitHub:** 14 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Skill de agente para Claude y Codex, y herramienta de línea de comandos, que audita hojas de Excel y modelos financieros existentes para encontrar errores de cálculo. Solo audita: informa defectos, pero nunca reescribe ni "arregla" el libro original.

## Qué incluye

- Detecta errores de fórmula, referencias rotas, rangos con errores de uno (off-by-one), totales que no cuadran, referencias circulares y riesgos de calidad de datos.
- Primero determinista: comprobaciones en Python que generan hallazgos con la celda exacta y la evidencia.
- Informe ordenado por gravedad, en Markdown, JSON o HTML, y una copia anotada opcional.
- Uso en CI para fallar si un libro tiene defectos críticos.
- Proyecto pequeño (14 estrellas al verificar), así que conviene revisar sus hallazgos.

## Cuándo usarla

Para revisar planillas heredadas o presupuestos antes de enviarlos a un cliente, o cuando un número parece mal y hay que encontrar la celda.

## Requisitos y configuración

- Python para la herramienta original (`pip install "spreadsheet-auditor[all]"`).

## Flujo de trabajo

1. Trabajar sobre una copia o en modo solo lectura.
2. Ejecutar la auditoría o revisar fórmulas manualmente.
3. Ordenar hallazgos por gravedad.
4. Explicar cada hallazgo con su celda y evidencia.
5. Proponer correcciones sin aplicarlas sin permiso.

## Reglas de calidad

- No modificar el archivo original durante la auditoría.
- Cada hallazgo debe indicar la celda y la evidencia.
- Diferenciar errores confirmados de riesgos posibles.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Spreadsheet Auditor".
Fuente de referencia: https://github.com/petehottelet/spreadsheet-auditor
Objetivo: Skill de agente para Claude y Codex, y herramienta de línea de comandos, que audita hojas de Excel y modelos financieros existentes para encontrar errores de cálculo. Solo audita: informa defectos, pero nunca reescribe ni "arregla" el libro original.
Qué debes tener en cuenta:
- Audita la planilla sin modificarla.
- Busca errores de fórmula, referencias rotas, rangos incorrectos, totales que no cuadran, referencias circulares y problemas de datos.
- Entrega un informe ordenado por gravedad con hoja, celda, evidencia y corrección sugerida.
Flujo que debes seguir:
1. Trabajar sobre una copia o en modo solo lectura.
2. Ejecutar la auditoría o revisar fórmulas manualmente.
3. Ordenar hallazgos por gravedad.
4. Explicar cada hallazgo con su celda y evidencia.
5. Proponer correcciones sin aplicarlas sin permiso.
Reglas de calidad:
- No modificar el archivo original durante la auditoría.
- Cada hallazgo debe indicar la celda y la evidencia.
- Diferenciar errores confirmados de riesgos posibles.
Antes de empezar, pregúntame: qué archivo audito y si quieres solo el informe o también una propuesta de correcciones. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Audita este presupuesto y dime si algún total no cuadra."
- "Encuentra la celda que causa este número raro."

## Crédito

Fuente original: https://github.com/petehottelet/spreadsheet-auditor · Licencia: MIT.
