# 58. GAS Best Practices

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Apps Script — arquitectura profesional y web apps
- **Fuente original:** https://github.com/kpcrmv4/gas-best-practices
- **Estrellas en GitHub:** 12 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Skill para Claude Code con buenas prácticas de Google Apps Script sacadas de errores reales en producción, para web apps, proyectos con clasp, generación de PDF, operaciones en Drive y patrones de HtmlService. El README está en inglés y tailandés.

## Qué incluye

- Reglas por tema: caché (CacheService), integridad de datos, despliegues y versiones, Drive, listas desplegables dinámicas, notificaciones por correo, manejo de errores, frontend externo, HtmlService, bloqueos (LockService), registro, procesos largos, menús onOpen, generación de PDF, estructura del proyecto, PropertiesService, migraciones de esquema, seguridad, operaciones con hojas, pruebas, triggers, UrlFetchApp y llamadas entre frontend y servidor.
- Incluye un esqueleto de web app de ejemplo.
- Proyecto pequeño (12 estrellas al verificar); útil como lista de control, contrastando con la documentación oficial.

## Cuándo usarla

Para revisar y endurecer las web apps y automatizaciones de Apps Script de Maiko, sobre todo cuando varios usuarios escriben a la vez o hay procesos largos y cuotas.

## Requisitos y configuración

- Ninguno para aplicar los criterios.

## Flujo de trabajo

1. Revisar estructura, permisos y configuración.
2. Buscar lecturas y escrituras ineficientes en hojas.
3. Revisar concurrencia (bloqueos), caché y cuotas.
4. Revisar manejo de errores y registro.
5. Probar y documentar.

## Reglas de calidad

- Leer y escribir en hojas por lotes, no celda por celda.
- Usar bloqueos cuando varios usuarios pueden escribir a la vez.
- Validar datos del lado del servidor.
- Manejar errores y registrar lo necesario sin exponer datos sensibles.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "GAS Best Practices".
Fuente de referencia: https://github.com/kpcrmv4/gas-best-practices
Objetivo: Skill para Claude Code con buenas prácticas de Google Apps Script sacadas de errores reales en producción, para web apps, proyectos con clasp, generación de PDF, operaciones en Drive y patrones de HtmlService. El README está en inglés y tailandés.
Qué debes tener en cuenta:
- Revisa mi código de Apps Script con buenas prácticas de producción: operaciones por lotes, bloqueos, caché, cuotas, validación en servidor, errores y seguridad.
- Señala cada problema con su ubicación y la corrección propuesta.
- No cambies el comportamiento sin avisarme.
Flujo que debes seguir:
1. Revisar estructura, permisos y configuración.
2. Buscar lecturas y escrituras ineficientes en hojas.
3. Revisar concurrencia (bloqueos), caché y cuotas.
4. Revisar manejo de errores y registro.
5. Probar y documentar.
Reglas de calidad:
- Leer y escribir en hojas por lotes, no celda por celda.
- Usar bloqueos cuando varios usuarios pueden escribir a la vez.
- Validar datos del lado del servidor.
- Manejar errores y registrar lo necesario sin exponer datos sensibles.
Antes de empezar, pregúntame: qué proyecto es, cuántos usuarios lo usan a la vez y qué problema quieres resolver. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Revisa mi web app de registros y dime si puede fallar con varios usuarios a la vez."
- "Optimiza este script que tarda demasiado en leer la hoja."

## Crédito

Fuente original: https://github.com/kpcrmv4/gas-best-practices · Licencia: MIT.
