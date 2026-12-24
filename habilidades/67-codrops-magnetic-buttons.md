# 67. Codrops Magnetic Buttons: botones magnéticos que siguen el cursor

> Adaptación para **Muse AI** preparada a partir del repositorio original. Es una guía propia en español, no una copia de su código. Para los detalles completos, consulta la fuente.

- **Categoría:** Botones y micro-interacciones UI (post de @edgrows, 23/12/2026)
- **Fuente original:** https://github.com/codrops/MagneticButtons (artículo: https://tympanus.net/codrops/?p=50513)
- **Estrellas en GitHub:** 487 (verificado el 24/12/2026)
- **Licencia:** MIT.
- **Último commit:** 24/02/2021, 07:23 (hora de São Paulo). No archivado, pero sin cambios desde 2021.
- **Stack:** HTML + CSS + JavaScript (clases ES) + **GSAP 3**. Sin React.
- **¿Sirve directo en Google Apps Script?** **Casi**: es JavaScript de navegador. El original usa módulos ES y un build; para `HtmlService` conviene reescribir el efecto en JS plano (receta abajo) y, si se quiere GSAP, cargarlo desde CDN.

## Qué hace

Conjunto de **6 demos** de botones con interacción magnética: cuando el cursor se acerca, el botón se desplaza hacia él y vuelve a su sitio al alejarse. Inspirado en la animación de botones de Cuberto. Cada demo suma un efecto hover distinto (relleno, cambio de texto, etc.).

## Cómo funciona (patrón)

1. Se guarda la posición del ratón en cada `mousemove`.
2. En cada fotograma (`requestAnimationFrame`) se calcula la distancia del ratón al centro del botón.
3. Si la distancia es menor que un **radio de activación** (en la demo 1, 0,7 × ancho del botón; en la demo 2, 1,5 × ancho), el botón se mueve una fracción del vector hacia el ratón (**0,3**).
4. El movimiento se suaviza con **interpolación lineal (lerp)**; en la demo 1 el factor es **0,1** por fotograma.
5. El texto interior se mueve en sentido contrario o en menor proporción (demo 1: −0,6 × desplazamiento; demo 2: −0,2 ×), lo que da sensación de profundidad.
6. Al entrar, el texto puede cambiar con GSAP: sale en 0,15 s (`power2.in`) y entra desde abajo en 0,2 s (`expo.out`).

## Receta JS para Apps Script (código propio)

```html
<button class="magnetico" id="cta"><span>Contáctanos</span></button>
<style>
  .magnetico{padding:14px 28px;border-radius:999px;border:1px solid #111;background:#111;color:#fff;cursor:pointer;will-change:transform}
  .magnetico span{display:inline-block;will-change:transform}
</style>
<script>
(function(){
  var b=document.getElementById('cta'), t=b.querySelector('span');
  var fino=window.matchMedia('(hover:hover) and (pointer:fine)').matches;
  var reducido=window.matchMedia('(prefers-reduced-motion:reduce)').matches;
  if(!fino||reducido) return;            // sin efecto en táctil o con movimiento reducido
  var mx=0,my=0,cx=0,cy=0,tx=0,ty=0, dentro=false;
  window.addEventListener('mousemove',function(e){mx=e.clientX;my=e.clientY;});
  function paso(){
    var r=b.getBoundingClientRect();
    var ox=r.left+r.width/2-cx, oy=r.top+r.height/2-cy;   // centro sin desplazamiento
    var d=Math.hypot(mx-ox,my-oy);
    var activo=d < r.width*0.9;
    tx = activo ? (mx-ox)*0.3 : 0;
    ty = activo ? (my-oy)*0.3 : 0;
    cx += (tx-cx)*0.12; cy += (ty-cy)*0.12;
    b.style.transform='translate3d('+cx+'px,'+cy+'px,0)';
    t.style.transform='translate3d('+(cx*0.4)+'px,'+(cy*0.4)+'px,0)';
    requestAnimationFrame(paso);
  }
  requestAnimationFrame(paso);
})();
</script>
```

## Reglas de calidad

- Solo en dispositivos con puntero fino (`hover: hover` y `pointer: fine`); desactivar en táctil.
- Desactivar con `prefers-reduced-motion`.
- No desplazar tanto que el botón "huya" del clic; mantener fuerza ≤ 0,3–0,4.
- El foco por teclado debe seguir funcionando; el efecto es decorativo.
- Usarlo en landings y portafolios, no en formularios de trabajo.

## Cómo usarla en Muse AI

1. Abre un chat o proyecto nuevo en Muse AI.
2. Pega el **bloque de activación** de abajo (o adjunta este archivo) y escribe: *"Adopta esta habilidad y confírmame en 3 líneas cómo la vas a aplicar."*
3. Explica tu pedido e indica el stack: web app de Google Apps Script (HTML puro con `HtmlService`) o proyecto React/Next.js/Tailwind.
4. Pide la revisión final en navegador (escritorio y móvil) y la lista de lo verificado.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Codrops Magnetic Buttons: botones magnéticos".
Fuente de referencia: https://github.com/codrops/MagneticButtons
Licencia de la fuente: MIT
Objetivo: diseñar botones y micro-interacciones de interfaz con buen feedback, accesibles y fieles a la marca.
Qué debes tener en cuenta:
- Pregúntame primero el stack. Si es Google Apps Script, entrega HTML + CSS + JavaScript sin build, sin React ni Tailwind, y usa google.script.run para el servidor.
- Inspírate en los patrones de la fuente, pero escribe código propio; no copies archivos completos de repositorios con licencia restringida.
- Anima solo transform y opacity cuando sea posible y respeta prefers-reduced-motion.
Flujo que debes seguir:
1. Confirmar página, stack y estilo del botón.
2. Definir radio de activación, fuerza y suavizado.
3. Implementar con requestAnimationFrame y transform.
4. Desactivar en táctil y con movimiento reducido.
5. Probar en escritorio y móvil.
Reglas de calidad:
- Solo puntero fino.
- Fuerza moderada para no dificultar el clic.
- Efecto decorativo; teclado intacto.
- Respetar prefers-reduced-motion.
Antes de empezar, pregúntame: en qué página irá el botón magnético, el stack (Apps Script o React), y si prefieres JavaScript puro o GSAP. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Hazme un botón magnético para la portada del portafolio de Ingenia.co_work."
- "Adapta el efecto magnético a JavaScript puro para mi web app de Apps Script."

## Crédito

Fuente original: https://github.com/codrops/MagneticButtons · Licencia: MIT
