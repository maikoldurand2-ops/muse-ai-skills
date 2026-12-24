# 40. Emil Kowalski Skills

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es un resumen propio en español, no una copia de su README ni de sus archivos de skill. Para los detalles completos, consulta la fuente.

- **Categoría:** Páginas web y aplicaciones — diseño, sistemas y calidad
- **Fuente original:** https://github.com/emilkowalski/skills
- **Estrellas en GitHub:** 67.828 (verificado el 24/12/2026)
- **Licencia:** MIT.

## Qué hace

Colección de skills de Emil Kowalski (con experiencia en Vercel y Linear) para diseñadores e ingenieros: criterios de ingeniería de interfaces y de animación para tomar mejores decisiones y evitar los pequeños errores que hacen que una interfaz se vea poco cuidada.

## Qué incluye

- Skill principal `emil-design-eng`, sobre todo de animación, con consejos de diseño.
- Animación: `animate`, `animate-expo`, `review-animations`, `improve-animations`, `find-animation-opportunities`, `remove-animations`, `choreograph`, `animation-performance`, `animation-vocabulary`, `gestures` e `interrupt-ui`.
- Diseño y componentes: `apple-design`, `pick-ui-library`, `ui-research`, `prototype`, `mobile-native`, `break-ui`, `fix-layout-shift` y `learn-taste`.
- Ejemplos de errores frecuentes de los agentes: usar `ease-in` en una animación de entrada cuando corresponde `ease-out`, o un borde sólido en lugar de una sombra semitransparente.

## Cuándo usarla

Para pulir interacciones y animaciones de webs, dashboards y web apps de Maiko, y como complemento de las habilidades 27 a 29 de motion design de interfaces.

## Requisitos y configuración

- Ninguno para aplicar los criterios. Instalación original: `npx skills@latest add emilkowalski/skills`.

## Flujo de trabajo

1. Identificar la interacción o pantalla.
2. Decidir si necesita movimiento y qué comunica.
3. Elegir curva, duración y propiedades adecuadas.
4. Probar con datos extremos e interrupciones.
5. Revisar rendimiento y movimiento reducido.

## Reglas de calidad

- Animar propiedades que el navegador pueda componer y evitar saltos de layout.
- Quitar animaciones que no aportan, como fundidos en cada sección.
- Probar con nombres largos, listas vacías y cifras grandes.
- Respetar `prefers-reduced-motion`.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido y adjunta el código, la planilla, las capturas o las referencias que tengas.
4. Pide la revisión final y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Emil Kowalski Skills".
Fuente de referencia: https://github.com/emilkowalski/skills
Objetivo: Colección de skills de Emil Kowalski (con experiencia en Vercel y Linear) para diseñadores e ingenieros: criterios de ingeniería de interfaces y de animación para tomar mejores decisiones y evitar los pequeños errores que hacen que una interfaz se vea poco cuidada.
Qué debes tener en cuenta:
- Aplica criterios de ingeniería de interfaces y animación: elige curvas, duraciones y propiedades adecuadas, y anima solo lo que aporta.
- Revisa detalles de pulido: sombras, bordes, espaciado, estados y comportamiento en móvil.
- Prueba con datos extremos e interrupciones y respeta el movimiento reducido.
Flujo que debes seguir:
1. Identificar la interacción o pantalla.
2. Decidir si necesita movimiento y qué comunica.
3. Elegir curva, duración y propiedades adecuadas.
4. Probar con datos extremos e interrupciones.
5. Revisar rendimiento y movimiento reducido.
Reglas de calidad:
- Animar propiedades que el navegador pueda componer y evitar saltos de layout.
- Quitar animaciones que no aportan, como fundidos en cada sección.
- Probar con nombres largos, listas vacías y cifras grandes.
- Respetar `prefers-reduced-motion`.
Antes de empezar, pregúntame: qué interfaz o interacción trabajamos, en qué stack y qué sensación quieres lograr. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Revisa las animaciones de esta landing y dime cuáles sobran."
- "Haz que este menú móvil se sienta como una app nativa."

## Crédito

Fuente original: https://github.com/emilkowalski/skills · Licencia: MIT.
