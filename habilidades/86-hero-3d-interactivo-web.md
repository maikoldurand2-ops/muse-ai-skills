# 86. Hero 3D interactivo para webs con Three.js y model-viewer

> Guía técnica propia en español para **Muse AI**, inspirada en la parte web del repositorio MIT `gmidave/ai-motion-studio` (su skill `3d-and-cad` y su plantilla `templates/threejs`, que es una escena WebGL de navegador con iluminación de estudio y giro con el mouse). No copia su código: el ejemplo de abajo es propio.

- **Categoría:** 3D interactivo para sitios web y apps (post 8 de @yapaydunyaIar, 23/12/2026)
- **Fuente de referencia:** https://github.com/gmidave/ai-motion-studio
- **Estrellas en GitHub:** 539 (verificado el 24/12/2026)
- **Licencia:** MIT. GitHub la clasifica como "Other" porque el aviso dice "Copyright (c) 2026 @GMIDave", pero el texto es el de la licencia MIT.
- **Último commit:** `749a2ed`, 17/12/2026, 18:52 (hora de São Paulo). No archivado.
- **Origen en el post:** punto 10, "eksiksiz bir 3d hareketli tasarım araç seti" (un kit completo de diseño motion 3D), con el enlace truncado `github.com/gmidave/ai-mot…`.
- **Qué es el repositorio:** un "plano de control" para agentes de código que reúne 38 herramientas abiertas de video, 3D, CAD, voz y audio (HyperFrames, Remotion, FFmpeg, Blender MCP, Three.js, model-viewer, Manim, Motion Canvas, Tone.js, nerfstudio, ComfyUI, etc.). **No incluye esas herramientas**: se instalan desde sus fuentes oficiales. Trae reglas de enrutamiento (`AGENTS.md`, `CLAUDE.md`), 6 skills (`motion-graphics`, `3d-and-cad`, `ai-video-and-splatting`, `editing-and-export`, `captions-and-subtitles`, `voice-and-audio`), plantillas iniciales y scripts de pipeline.
- **Stack útil para web:** Three.js (MIT) y `<model-viewer>` de Google (Apache-2.0), ambos en el navegador, sin build si se cargan desde CDN con *import maps* o como módulo.
- **¿Sirve en Google Apps Script?** Sí, en una web app con `HtmlService`: el JavaScript corre en el navegador del visitante, así que Three.js y model-viewer funcionan cargados desde CDN, siempre con una imagen estática de respaldo.

## Por qué esta habilidad y no todo el kit

Casi todo el kit es **producción de video** y ya está cubierto por las habilidades **02** (HyperFrames), **03** y **20** (Remotion), **05** (FFmpeg) y **19** (Blender). Lo que **no** estaba en el repositorio es una habilidad para poner **un objeto 3D interactivo dentro de una página web**: un producto que gira solo, que el visitante puede rotar con el mouse o el dedo, o un modelo GLB real de un cliente. Eso es lo que documenta esta habilidad.

Usos para Maiko:
- **Ingenia.co_work:** Hero de una landing con el producto del cliente en 3D (una lata, una caja, un frasco, un logo extruido), o un visor 3D de un producto para catálogos.
- **Web apps (Apps Script, React):** un elemento 3D puntual en la portada o en una pantalla de bienvenida, nunca en todas las pantallas.

## Dos caminos: ¿cuál elegir?

| Camino | Cuándo usarlo | Ventaja | Costo |
|---|---|---|---|
| **Three.js** | Formas simples hechas en código (primitivas, logo extruido, composición abstracta) o cuando necesitas controlar luces, cámara y animación al detalle | Control total, sin archivos de modelo | Más código; hay que cuidar rendimiento |
| **`<model-viewer>`** | Ya existe un modelo **GLB/glTF** del producto (hecho en Blender o entregado por el cliente) | Una sola etiqueta HTML; trae `camera-controls`, `auto-rotate`, carga diferida, póster y AR en móvil | Depende de la calidad y el peso del GLB |

Regla práctica: **si hay un GLB, usa model-viewer; si no, usa Three.js con geometría propia.** No uses los dos en la misma página.

## Receta propia 1: objeto 3D con Three.js (HTML puro, sin build)

```html
<div id="hero3d" style="position:relative;height:60vh;min-height:320px">
  <img id="hero3d-fallback" src="producto-poster.webp" alt="Producto"
       style="position:absolute;inset:0;width:100%;height:100%;object-fit:contain" hidden>
</div>
<script type="importmap">
{ "imports": {
  "three": "https://cdn.jsdelivr.net/npm/three@0.172.0/build/three.module.js",
  "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.172.0/examples/jsm/"
} }
</script>
<script type="module">
import * as THREE from "three";
import { OrbitControls } from "three/addons/controls/OrbitControls.js";

const caja = document.getElementById("hero3d");
const respaldo = document.getElementById("hero3d-fallback");
const menosMovimiento = matchMedia("(prefers-reduced-motion: reduce)").matches;

let renderer;
try {
  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true, powerPreference: "low-power" });
} catch (e) {
  respaldo.hidden = false;           // sin WebGL: se muestra la imagen
}
if (renderer) {
  renderer.setPixelRatio(Math.min(devicePixelRatio, innerWidth < 768 ? 1.5 : 2));
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  caja.appendChild(renderer.domElement);
  renderer.domElement.style.cssText = "width:100%;height:100%;touch-action:pan-y";

  const escena = new THREE.Scene();
  const camara = new THREE.PerspectiveCamera(40, 1, 0.1, 50);
  camara.position.set(0, 1.2, 4.5);

  escena.add(new THREE.HemisphereLight(0xffffff, 0x222233, 0.8));
  const principal = new THREE.DirectionalLight(0xffffff, 2.5); principal.position.set(3, 5, 4);
  const contra = new THREE.DirectionalLight(0x88aaff, 1.5);     contra.position.set(-4, 2, -3);
  escena.add(principal, contra);

  // Objeto de ejemplo: reemplazar por la forma del producto o por un GLB cargado con GLTFLoader
  const objeto = new THREE.Mesh(
    new THREE.CylinderGeometry(0.8, 0.8, 2, 48),
    new THREE.MeshStandardMaterial({ color: 0xd94f3d, metalness: 0.2, roughness: 0.35 })
  );
  escena.add(objeto);

  const controles = new OrbitControls(camara, renderer.domElement);
  controles.enableDamping = true;
  controles.enableZoom = false;     // que la rueda del mouse siga bajando la página
  controles.enablePan = false;
  controles.autoRotate = !menosMovimiento;
  controles.autoRotateSpeed = 1.2;

  function medir() {
    const { clientWidth: w, clientHeight: h } = caja;
    renderer.setSize(w, h, false);
    camara.aspect = w / h;
    camara.updateProjectionMatrix();
  }
  new ResizeObserver(medir).observe(caja);
  medir();

  let visible = true;
  new IntersectionObserver(([e]) => { visible = e.isIntersecting; }).observe(caja);

  renderer.setAnimationLoop(() => {
    if (!visible || document.hidden) return;   // no gastar batería fuera de pantalla
    controles.update();
    renderer.render(escena, camara);
  });
}
</script>
```

## Receta propia 2: modelo GLB con model-viewer

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/@google/model-viewer@4.0.0/dist/model-viewer.min.js"></script>

<model-viewer src="producto.glb" poster="producto-poster.webp"
  alt="Modelo 3D del producto" camera-controls auto-rotate
  loading="lazy" reveal="auto" shadow-intensity="1"
  interaction-prompt="none" touch-action="pan-y"
  style="width:100%;height:60vh;background:transparent">
</model-viewer>
```

Con `prefers-reduced-motion` conviene quitar `auto-rotate` desde JavaScript. El atributo `poster` es la imagen que se ve mientras carga o si el modelo falla.

## Rendimiento y accesibilidad (obligatorio en móvil)

1. **Densidad de píxeles limitada:** máximo 2 en escritorio y 1,5 en pantallas menores de 768 px.
2. **Pausar lo que no se ve:** detener el bucle cuando el Hero sale de pantalla (`IntersectionObserver`) o la pestaña está oculta (`document.hidden`).
3. **Movimiento reducido:** con `prefers-reduced-motion: reduce`, sin giro automático; el visitante puede rotar si quiere.
4. **Respaldo estático:** si no hay WebGL o el modelo no carga, mostrar una imagen del producto. El mensaje principal nunca depende del 3D.
5. **No secuestrar el scroll:** desactivar zoom con la rueda y usar `touch-action: pan-y` para que el dedo siga desplazando la página en el celular.
6. **Peso:** modelos GLB comprimidos (Draco o Meshopt), texturas de 1K o 2K como máximo, y carga diferida. Objetivo: menos de ~3 MB para el modelo.
7. **Un solo 3D por página.** Si además hay un fondo shader (habilidad 70), elegir uno de los dos en móvil.
8. **Texto en HTML encima o al lado**, nunca dentro del canvas, con buen contraste.

## Google Apps Script

- Funciona en `HtmlService` porque se ejecuta en el navegador. Cargar Three.js o model-viewer desde CDN.
- Si el modelo GLB está en Google Drive, hay que servirlo con acceso público y puede fallar por CORS; es más fiable alojarlo en el mismo sitio del cliente o en un almacenamiento con CORS abierto.
- Probar en un celular real antes de entregar.

## Licencias de las herramientas vecinas (no instalar sin necesidad)

El kit lista herramientas con restricciones que **no** hacen falta para esta habilidad: LYGIA (Prosperity Public License, gratis solo para uso no comercial), gaussian-splatting de Inria (no comercial), Hunyuan3D-2 (excluye UE, Reino Unido y Corea del Sur), Fish Speech (límites de ingresos) y Remotion (licencia de empresa para organizaciones de más de 3 empleados). Para webs de clientes, quedarse con **Three.js (MIT)** y **model-viewer (Apache-2.0)**.

## Relación con otras habilidades

- **70 Scrolltide Shaders Skill:** fondos shader de píxeles; esta habilidad es para geometría 3D. No combinar ambos en móvil.
- **04 GSAP Skills:** para animar la cámara o el objeto al hacer scroll.
- **30-42:** diseño y calidad de páginas web; el 3D es un acento, no reemplaza la jerarquía.
- **19 Blender Skills:** para crear o preparar el modelo GLB que luego se muestra con model-viewer.
- **02, 03, 05, 20:** producción de video; no se usan aquí.

## Reglas de calidad

1. El 3D apoya el mensaje; si distrae del titular o del botón, se quita.
2. Siempre hay imagen de respaldo y el texto está en HTML.
3. Revisar en escritorio y en un móvil modesto; si no se pudo probar, decirlo.
4. Usar solo colores y materiales de la marca del cliente.
5. No usar modelos, logos ni personajes de terceros sin permiso.

## Cómo usarla en Muse AI

1. Adjunta este archivo o pega el bloque de activación.
2. Indica el sitio, el producto que irá en 3D, si existe un GLB, la paleta y el stack (HTML puro / Apps Script o React).
3. Pide la versión de respaldo y la revisión en móvil.

### Bloque de activación (copiar y pegar en Muse AI)

```text
A partir de ahora actúa con la habilidad "Hero 3D interactivo para webs con Three.js y model-viewer".
Fuente de referencia: https://github.com/gmidave/ai-motion-studio (licencia MIT)
Objetivo: poner un objeto 3D interactivo y liviano en una página web o web app, rápido en móvil y accesible.
Qué debes tener en cuenta:
- Si existe un modelo GLB del producto, usa <model-viewer>; si no, usa Three.js con geometría propia. Nunca los dos en la misma página.
- Pregúntame el stack. En Google Apps Script o HTML puro, carga desde CDN sin build.
- Limita la densidad de píxeles (2 en escritorio, 1,5 en móvil) y pausa el render fuera de pantalla o con la pestaña oculta.
- Con prefers-reduced-motion, sin giro automático.
- Incluye siempre una imagen estática de respaldo; el texto va en HTML.
- No bloquees el scroll: sin zoom con la rueda y touch-action: pan-y.
- Un solo elemento 3D por página; no lo combines con un fondo shader en móvil.
- Usa solo Three.js (MIT) y model-viewer (Apache-2.0); no instales herramientas con licencias restringidas del kit.
Flujo:
1. Confirmar sitio, producto, si hay GLB, paleta y stack.
2. Elegir el camino (model-viewer o Three.js).
3. Escribir primero el respaldo y luego la escena.
4. Añadir pausas, movimiento reducido, límites de densidad y scroll libre.
5. Revisar en escritorio y móvil y decir qué se verificó y qué no.
Antes de empezar, pregúntame: qué sitio es, qué producto va en 3D, si tengo un modelo GLB, la paleta de marca y el stack. Respóndeme siempre en español.
```

### Ejemplos de uso

- "Pon la lata de Dona Dulce Mordida girando en 3D en el Hero de la landing, que funcione bien en celular."
- "Tengo un GLB del producto de un cliente; quiero un visor 3D en su web hecho en Apps Script, con foto de respaldo."

## Crédito

Fuente de referencia: https://github.com/gmidave/ai-motion-studio · Licencia: MIT · Origen: post de @yapaydunyaIar https://x.com/yapaydunyaIar/status/2135819984945520879 · Three.js: MIT · model-viewer: Apache-2.0. Código de ejemplo propio.
