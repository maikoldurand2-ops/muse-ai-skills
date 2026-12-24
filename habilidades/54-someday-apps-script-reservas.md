# 54. Someday: reservas tipo Calendly en Apps Script

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Google Apps Script — arquitectura profesional y web apps
- **Fuente original:** https://github.com/rbbydotdev/someday
- **Estrellas en GitHub:** 1.072 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Aplicación real de código abierto para reservar horarios, alternativa a Calendly o cal.com, construida sobre Google Apps Script para usuarios de Gmail. Es un buen modelo de web app completa con frontend moderno y backend en Apps Script.

## Qué incluye

- Frontend con React, TypeScript, shadcn/ui y Vite; backend en Apps Script; gestión con clasp.
- Alojamiento gratuito en la cuenta de Google.
- Horarios de trabajo configurables (calendario, zona horaria, días, horas y duración de turnos).
- Reserva simple: elegir fecha y horario, y completar nombre, correo, teléfono y nota opcional.
- Permite alojar el HTML aparte en un iframe para quitar el banner de Apps Script.
- Demo con endpoints simulados: https://someday-demo.vercel.app/

## Cuándo usarla

Para crear sistemas de reserva o agenda de citas, por ejemplo para una clínica dental u odontológica, un consultorio o servicios de Ingenia.co_work, usando Google Calendar y Apps Script.

## Requisitos y configuración

- Node.js, clasp y un proyecto de Apps Script publicado como web app.

## Flujo de trabajo

1. Definir disponibilidad, duración y zona horaria.
2. Configurar el backend en Apps Script con Calendar.
3. Adaptar el frontend de reservas.
4. Compilar el frontend en un solo archivo HTML y subir con clasp.
5. Publicar y probar con reservas de prueba.

## Reglas de calidad

- Evitar reservas duplicadas en el mismo horario.
- Cuidar los datos personales de quienes reservan.
- Revisar la zona horaria (São Paulo para Maiko).

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Someday: reservas tipo Calendly en Apps Script".
Fuente de referencia: https://github.com/rbbydotdev/someday
Objetivo: Aplicación real de código abierto para reservar horarios, alternativa a Calendly o cal.com, construida sobre Google Apps Script para usuarios de Gmail. Es un buen modelo de web app completa con frontend moderno y backend en Apps Script.
Qué debes tener en cuenta:
- Diseña una app de reservas sobre Apps Script y Google Calendar, con frontend moderno compilado en un solo HTML.
- Define disponibilidad, duración de turnos y zona horaria antes de programar.
- Evita reservas duplicadas y protege los datos personales.
Flujo que debes seguir:
1. Definir disponibilidad, duración y zona horaria.
2. Configurar el backend en Apps Script con Calendar.
3. Adaptar el frontend de reservas.
4. Compilar el frontend en un solo archivo HTML y subir con clasp.
5. Publicar y probar con reservas de prueba.
Reglas de calidad:
- Evitar reservas duplicadas en el mismo horario.
- Cuidar los datos personales de quienes reservan.
- Revisar la zona horaria (São Paulo para Maiko).
Antes de empezar, pregúntame: para qué servicio son las reservas, qué horarios y duración tienen y quién puede acceder. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Crea una agenda de citas para una clínica con horarios disponibles y confirmación."
- "Adapta un sistema de reservas para que envíe aviso por correo."

## Crédito

Fuente original: https://github.com/rbbydotdev/someday · Licencia: MIT.
