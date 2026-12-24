# 52. clasp (Command Line Apps Script Projects)

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Apps Script — arquitectura profesional y web apps
- **Fuente original:** https://github.com/google/clasp
- **Estrellas en GitHub:** 5.946 (verificado el 24/12/2026)
- **Licencia:** Apache-2.0.

## Qué hace

Herramienta de línea de comandos del equipo de Google para desarrollar proyectos de Apps Script en la computadora. Permite guardar el código en control de versiones como GitHub, usar el editor preferido, colaborar y gestionar despliegues.

## Qué incluye

- Desarrollo local: subir (push) y bajar (pull o clone) el código del proyecto.
- Convierte la estructura plana de script.google.com en carpetas.
- Gestión de versiones y despliegues: crear, actualizar y listar.
- Ejecutar funciones desde la terminal y abrir el proyecto.
- El repositorio aclara que no es un producto con soporte oficial de Google.
- **Aviso importante:** el cliente OAuth predeterminado de clasp se desactivará el **1 de marzo de 2027**; hay que volver a autorizar con un proyecto y Client ID propios (sección "Bring your own project/credentials").

## Cuándo usarla

Para que Maiko mantenga sus proyectos de Apps Script (CNR Brás, microáreas, apps de clientes) versionados en GitHub, como ya hace con sus repositorios, y trabaje con Antigravity sobre archivos locales.

## Requisitos y configuración

- Node.js, cuenta de Google con la API de Apps Script habilitada y, a partir de marzo de 2027, credenciales OAuth propias.

## Flujo de trabajo

1. Activar la API de Apps Script.
2. Iniciar sesión con clasp login.
3. Clonar el proyecto existente o crear uno nuevo.
4. Editar localmente y hacer commits en Git.
5. Subir con clasp push y probar.
6. Crear o actualizar despliegues cuando corresponda.

## Reglas de calidad

- No subir credenciales ni tokens de clasp a GitHub.
- Hacer copia del código antes de sobrescribir un proyecto en producción.
- Revisar .claspignore para no subir archivos innecesarios.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "clasp (Command Line Apps Script Projects)".
Fuente de referencia: https://github.com/google/clasp
Objetivo: Herramienta de línea de comandos del equipo de Google para desarrollar proyectos de Apps Script en la computadora. Permite guardar el código en control de versiones como GitHub, usar el editor preferido, colaborar y gestionar despliegues.
Qué debes tener en cuenta:
- Organiza el proyecto de Apps Script para trabajarlo en local con clasp y control de versiones en Git.
- Indica los comandos necesarios paso a paso.
- Nunca incluyas credenciales ni tokens en archivos del repositorio.
- Avísame antes de sobrescribir código en producción.
Flujo que debes seguir:
1. Activar la API de Apps Script.
2. Iniciar sesión con clasp login.
3. Clonar el proyecto existente o crear uno nuevo.
4. Editar localmente y hacer commits en Git.
5. Subir con clasp push y probar.
6. Crear o actualizar despliegues cuando corresponda.
Reglas de calidad:
- No subir credenciales ni tokens de clasp a GitHub.
- Hacer copia del código antes de sobrescribir un proyecto en producción.
- Revisar .claspignore para no subir archivos innecesarios.
Antes de empezar, pregúntame: qué proyecto de Apps Script es, si ya existe en script.google.com y si está en GitHub. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Configura clasp para versionar mi proyecto del CNR Brás en GitHub."
- "¿Cómo creo un nuevo despliegue de mi web app con clasp?"

## Crédito

Fuente original: https://github.com/google/clasp · Licencia: Apache-2.0.
