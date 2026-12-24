# 59. ASIDE (Apps Script in IDE)

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Apps Script — arquitectura profesional y web apps
- **Fuente original:** https://github.com/google/aside
- **Estrellas en GitHub:** 449 (verificado el 24/12/2026)
- **Licencia:** Apache-2.0.

## Qué hace

Framework de Google para desarrollar Apps Script en un entorno local moderno, con TypeScript, formato, lint, pruebas y varios entornos.

## Qué incluye

- TypeScript compilado y empaquetado al desplegar.
- ESLint y Prettier para un estilo de código uniforme.
- Pruebas con Jest.
- Cambio entre entornos dev y prod.
- Usa clasp para subir y bajar código.
- Opción de crear una interfaz con Angular y Angular Material.
- Inicio con npx @google/aside init.

## Cuándo usarla

Para proyectos de Apps Script de Maiko que necesitan más calidad: tipado, pruebas y separación entre desarrollo y producción.

## Requisitos y configuración

- Node.js, clasp y proyectos de Apps Script para desarrollo y producción si se usan ambos entornos.

## Flujo de trabajo

1. Inicializar ASIDE.
2. Configurar entornos y scripts.
3. Escribir TypeScript en módulos.
4. Ejecutar lint y pruebas.
5. Desplegar primero en desarrollo y luego en producción.

## Reglas de calidad

- El archivo de entrada debe exponer las funciones globales; la lógica va en módulos separados.
- Probar en desarrollo antes de producción.
- No subir credenciales.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "ASIDE (Apps Script in IDE)".
Fuente de referencia: https://github.com/google/aside
Objetivo: Framework de Google para desarrollar Apps Script en un entorno local moderno, con TypeScript, formato, lint, pruebas y varios entornos.
Qué debes tener en cuenta:
- Organiza el proyecto con TypeScript, formato, lint y pruebas.
- Separa desarrollo y producción.
- Explica los comandos de compilación y despliegue.
Flujo que debes seguir:
1. Inicializar ASIDE.
2. Configurar entornos y scripts.
3. Escribir TypeScript en módulos.
4. Ejecutar lint y pruebas.
5. Desplegar primero en desarrollo y luego en producción.
Reglas de calidad:
- El archivo de entrada debe exponer las funciones globales; la lógica va en módulos separados.
- Probar en desarrollo antes de producción.
- No subir credenciales.
Antes de empezar, pregúntame: qué proyecto es y si necesitas entornos separados de desarrollo y producción. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Configura mi proyecto de Apps Script con TypeScript y pruebas."
- "Separa mi app en entornos dev y prod."

## Crédito

Fuente original: https://github.com/google/aside · Licencia: Apache-2.0.
