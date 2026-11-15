# 04 — Animaciones: cuál usar según el producto

Todas las clases y `@keyframes` llevan el prefijo de la landing. En los ejemplos se usa `pfx`.

## Cómo elegir

Una landing tiene **una animación protagonista** (explica el mecanismo, ocupa una sección completa) y **2 o 3 de apoyo** (marquee, contadores, revelado al hacer scroll). Nunca más de 4 en total.

La protagonista se elige por lo que hay que explicar:

| Lo que hay que explicar | Animación protagonista |
|---|---|
| Qué lleva adentro (fórmula, ingredientes, materiales) | **Órbita** de activos alrededor del producto |
| Cómo está construido por dentro (capas, piezas) | **Vista explotada** o hotspots numerados |
| Un círculo vicioso o proceso que se repite | **Ciclo circular** animado |
| El resultado visible (limpieza, piel, pelo, orden) | **Slider antes/después** arrastrable |
| Cómo se usa | **3 pasos** con video o secuencia |
| Que se disuelve, se sirve, se aplica | **Llenado / disolución** al hacer scroll |
| Números que impresionan (potencia, duración, ahorro) | **Contadores** y barras animadas |
| Cuánto tarda en verse el resultado | **Línea de tiempo** que se dibuja al bajar |
| Todo lo que reemplaza | **Grilla que colapsa** en un solo producto |

Mapeo rápido por categoría (punto de partida, no camisa de fuerza):

- Suplemento en cápsula o gomita → órbita
- Polvo, bebida, colágeno → llenado del vaso + disolución
- Skincare → slider antes/después + línea de tiempo
- Mascotas → slider antes/después + huellas que recorren la sección
- Cocina y limpieza → slider de suciedad + contador de tiempo ahorrado
- Gadget y tecnología → hotspots sobre la foto + contadores de specs
- Fitness → barras de progreso + línea de tiempo
- Automotriz → hotspots + antes/después
- Bebé → revelado suave, sin parpadeos ni rojo urgente
- Moda → galería con cambio de contexto + zoom de textura

## Reglas duras

- **Nunca autoplay de audio.** Videos siempre `muted loop playsinline`.
- **Respetar `prefers-reduced-motion`**: al final del CSS, apagar animaciones.
  ```css
  @media (prefers-reduced-motion:reduce){
    .pfx *,.pfx *::before,.pfx *::after{animation:none!important;transition:none!important}
  }
  ```
- Nada de librerías. SVG con `animateMotion`/`animateTransform`, CSS y unas líneas de JS.
- Animar solo `transform` y `opacity`. Animar `width`, `top` o `box-shadow` en bucle traba el celular.
- Toda animación que ocupe una sección debe verse completa en 390px de ancho. Si no cabe, en móvil se convierte en grilla estática.
- Máximo un elemento parpadeando en toda la página.

---

## Recetas

### 1. Revelado al hacer scroll (siempre)

```css
.pfx .rv{opacity:0;transform:translateY(26px);transition:opacity .7s ease,transform .7s ease}
.pfx .rv.on{opacity:1;transform:none}
```
```js
var io=new IntersectionObserver(function(es){
  es.forEach(function(e){ if(e.isIntersecting){ e.target.classList.add('on'); io.unobserve(e.target); } });
},{threshold:.15});
document.querySelectorAll('.pfx .rv').forEach(function(el){io.observe(el)});
```

### 2. Marquee infinito

Duplicar el contenido dos veces y desplazar el 50%.

```css
.pfx .mq{overflow:hidden;position:relative;padding:16px 0}
.pfx .mq-track{display:flex;width:max-content;animation:pfx-mq 32s linear infinite}
.pfx .mq:hover .mq-track{animation-play-state:paused}
.pfx .mq-track span{padding:0 26px;white-space:nowrap;font-weight:800;text-transform:uppercase;letter-spacing:1.4px}
@keyframes pfx-mq{0%{transform:translateX(0)}100%{transform:translateX(-50%)}}
```

### 3. Órbita de beneficios alrededor del producto

Protagonista para explicar composición. Producto flotando al centro, activos en círculo encendiéndose por turnos.

```css
.pfx .orb{position:relative;width:min(580px,86%);margin:76px auto 96px;aspect-ratio:1}
.pfx .orb-stage{position:absolute;inset:15%;display:flex;align-items:center;justify-content:center}
.pfx .orb-stage svg{position:absolute;inset:0;width:100%;height:100%;overflow:visible}
.pfx .orb-halo{position:absolute;inset:8%;border-radius:50%;background:radial-gradient(circle,rgba(255,154,60,.3),transparent 70%);animation:pfx-halo 5s ease-in-out infinite}
.pfx .orb-img{position:relative;z-index:2;width:74%;animation:pfx-float 5s ease-in-out infinite;filter:drop-shadow(0 26px 46px rgba(0,0,0,.5))}
.pfx .orb-node{position:absolute;transform:translate(-50%,-50%);width:150px;text-align:center}
.pfx .orb-dot{width:52px;height:52px;margin:0 auto 8px;border-radius:50%;background:rgba(255,255,255,.09);border:1.5px solid rgba(255,255,255,.24);display:flex;align-items:center;justify-content:center;font-size:22px;animation:pfx-orb 9s linear infinite}
.pfx .o1{left:50%;top:0}   .pfx .o2{left:93.3%;top:25%}
.pfx .o3{left:93.3%;top:75%} .pfx .o4{left:50%;top:100%}
.pfx .o5{left:6.7%;top:75%}  .pfx .o6{left:6.7%;top:25%}
.pfx .o2 .orb-dot{animation-delay:1.5s} .pfx .o3 .orb-dot{animation-delay:3s}
.pfx .o4 .orb-dot{animation-delay:4.5s} .pfx .o5 .orb-dot{animation-delay:6s}
.pfx .o6 .orb-dot{animation-delay:7.5s}
@keyframes pfx-float{0%,100%{transform:translateY(0)}50%{transform:translateY(-12px)}}
@keyframes pfx-halo{0%,100%{transform:scale(1);opacity:.85}50%{transform:scale(1.08);opacity:1}}
@keyframes pfx-orb{
  0%{transform:scale(1);box-shadow:none;background:rgba(255,255,255,.09);border-color:rgba(255,255,255,.24)}
  6%{transform:scale(1.18);box-shadow:0 0 28px rgba(255,154,60,.65);background:linear-gradient(135deg,var(--acc),var(--acc-l));border-color:var(--acc-l)}
  20%,100%{transform:scale(1);box-shadow:none;background:rgba(255,255,255,.09);border-color:rgba(255,255,255,.24)}
}
@media(max-width:820px){
  .pfx .orb{width:100%;aspect-ratio:auto;margin:34px auto 0}
  .pfx .orb-stage{position:relative;inset:auto;width:min(300px,74vw);aspect-ratio:1;margin:0 auto}
  .pfx .orb-nodes{position:static;display:grid;grid-template-columns:1fr 1fr;gap:11px;margin-top:26px}
  .pfx .orb-node{position:static;transform:none;width:auto;background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.14);border-radius:16px;padding:15px 11px}
}
```
Anillo giratorio con punto viajero (dentro de `.orb-stage`):
```html
<svg viewBox="0 0 400 400">
  <defs><linearGradient id="pfx-g" x1="0" y1="0" x2="1" y2="1">
    <stop offset="0%" stop-color="#FF9A3C"/><stop offset="100%" stop-color="#C77BFF"/></linearGradient></defs>
  <circle cx="200" cy="200" r="168" fill="none" stroke="rgba(255,255,255,.16)" stroke-width="2" stroke-dasharray="5 9"/>
  <circle cx="200" cy="200" r="168" fill="none" stroke="url(#pfx-g)" stroke-width="4" stroke-linecap="round" stroke-dasharray="190 870">
    <animateTransform attributeName="transform" type="rotate" from="0 200 200" to="360 200 200" dur="9s" repeatCount="indefinite"/>
  </circle>
  <circle r="9" fill="#FF9A3C">
    <animateMotion dur="9s" repeatCount="indefinite" path="M200,32 A168,168 0 1,1 199.99,32"/>
  </circle>
</svg>
```
El nodo de arriba y el de abajo sobresalen del contenedor: dejar `margin` vertical generoso o se encima con el texto vecino.

### 4. Ciclo circular (círculo vicioso del problema)

Igual que la órbita pero con 4 nodos y texto en el centro. Sirve para mostrar un problema que se repite: estrés → se gasta el mineral → no duermes → más estrés. Radio 132, `dur` 8s, nodos en top/derecha/abajo/izquierda con retrasos de 2s.

### 5. Slider antes/después

Protagonista para limpieza, piel, pelo de mascota, orden.

```css
.pfx .ba{position:relative;max-width:560px;margin:0 auto;border-radius:20px;overflow:hidden;aspect-ratio:4/3;touch-action:none;user-select:none}
.pfx .ba img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.pfx .ba .after{clip-path:inset(0 0 0 50%)}
.pfx .ba-h{position:absolute;top:0;bottom:0;left:50%;width:3px;background:#fff;box-shadow:0 0 14px rgba(0,0,0,.4)}
.pfx .ba-h::after{content:'↔';position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:40px;height:40px;border-radius:50%;background:#fff;color:#111;display:flex;align-items:center;justify-content:center;font-weight:900}
.pfx .ba-t{position:absolute;top:12px;padding:5px 12px;border-radius:20px;font-size:11px;font-weight:900;background:rgba(0,0,0,.65);color:#fff}
```
```js
document.querySelectorAll('.pfx .ba').forEach(function(b){
  var af=b.querySelector('.after'), h=b.querySelector('.ba-h'), on=false;
  function set(x){
    var r=b.getBoundingClientRect(), p=Math.min(100,Math.max(0,(x-r.left)/r.width*100));
    af.style.clipPath='inset(0 0 0 '+p+'%)'; h.style.left=p+'%';
  }
  b.addEventListener('pointerdown',function(e){on=true;set(e.clientX)});
  window.addEventListener('pointermove',function(e){if(on)set(e.clientX)});
  window.addEventListener('pointerup',function(){on=false});
  b.addEventListener('pointermove',function(e){if(!on&&e.pointerType==='mouse')set(e.clientX)});
});
```
Al entrar en pantalla, animar el divisor de 50% a 75% y volver, para que se note que se arrastra.

### 6. Hotspots numerados sobre la foto

Protagonista para gadgets, dispositivos, repuestos.

```css
.pfx .hs{position:relative;max-width:620px;margin:0 auto}
.pfx .hs-p{position:absolute;transform:translate(-50%,-50%);width:34px;height:34px;border-radius:50%;background:var(--acc);color:#fff;font-weight:900;display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:14px}
.pfx .hs-p::after{content:'';position:absolute;inset:0;border-radius:50%;border:2px solid var(--acc);animation:pfx-ping 2.2s ease-out infinite}
.pfx .hs-p.on{background:var(--pri)}
.pfx .hs-txt{max-width:520px;margin:18px auto 0;text-align:center;min-height:64px}
@keyframes pfx-ping{0%{transform:scale(1);opacity:.9}100%{transform:scale(2.4);opacity:0}}
```
JS: cada punto tiene `data-t` con su texto; al hacer clic (y automáticamente cada 3.5s) se muestra en `.hs-txt`.

### 7. Contadores animados

```js
function count(el){
  var end=parseFloat(el.dataset.n), dec=(el.dataset.dec|0), t0=null, dur=1400;
  requestAnimationFrame(function step(t){
    if(!t0)t0=t;
    var p=Math.min(1,(t-t0)/dur), e=1-Math.pow(1-p,3);
    el.textContent=(end*e).toFixed(dec);
    if(p<1)requestAnimationFrame(step);
  });
}
```
Dispararlo con el mismo IntersectionObserver del revelado. Úsalo para "+2.800 clientes", "8 horas de batería", "30 minutos ahorrados".

### 8. Barras de progreso al entrar en pantalla

```css
.pfx .pb{height:10px;background:rgba(0,0,0,.07);border-radius:8px;overflow:hidden}
.pfx .pb i{display:block;height:100%;width:0;border-radius:8px;background:linear-gradient(90deg,var(--acc),var(--acc-l));transition:width 1.6s cubic-bezier(.2,.8,.2,1)}
.pfx .pb.on i{width:var(--w)}
```
Comparar producto vs. alternativa: dos barras, la del competidor mucho más corta.

### 9. Línea de tiempo que se dibuja

```css
.pfx .tl{position:relative;padding-left:28px}
.pfx .tl::before{content:'';position:absolute;left:9px;top:0;width:2px;height:100%;background:rgba(0,0,0,.1)}
.pfx .tl::after{content:'';position:absolute;left:9px;top:0;width:2px;height:0;background:var(--acc);transition:height 1.4s ease}
.pfx .tl.on::after{height:100%}
.pfx .tl-i{position:relative;margin-bottom:18px}
.pfx .tl-i::before{content:'';position:absolute;left:-24px;top:6px;width:12px;height:12px;border-radius:50%;background:var(--acc)}
```

### 10. Llenado / disolución (polvos y líquidos)

Vaso o frasco que se llena a medida que la sección entra en pantalla.

```css
.pfx .fill{position:relative;width:200px;margin:0 auto;aspect-ratio:2/3;border:3px solid var(--pri);border-top:none;border-radius:0 0 26px 26px;overflow:hidden}
.pfx .fill i{position:absolute;left:0;right:0;bottom:0;height:0;background:linear-gradient(180deg,var(--acc-l),var(--acc));transition:height 1.8s cubic-bezier(.3,.8,.3,1)}
.pfx .fill.on i{height:78%}
.pfx .fill i::after{content:'';position:absolute;top:-9px;left:0;width:200%;height:18px;background:radial-gradient(circle,var(--acc-l) 40%,transparent 41%) 0 0/18px 18px;animation:pfx-wave 2.4s linear infinite}
@keyframes pfx-wave{to{transform:translateX(-18px)}}
```

### 11. Tarjeta que acepta foto o video en la misma casilla

Muy útil: el usuario pega una foto o una URL de video y la tarjeta se adapta sola.

```html
<div class="pfx-media" data-src="URL_O_TOKEN"><img src="URL_O_TOKEN" alt=""></div>
```
```js
document.querySelectorAll('.pfx-media').forEach(function(m){
  var s=(m.getAttribute('data-src')||'').trim();
  if(!/\.(mp4|webm|mov|m4v)(\?|$)/i.test(s))return;
  var i=m.querySelector('img'); if(i)i.remove();
  var v=document.createElement('video');
  v.src=s; v.autoplay=v.muted=v.loop=v.playsInline=true;
  v.setAttribute('muted','');v.setAttribute('playsinline','');
  m.insertBefore(v,m.firstChild);
});
```

### 12. Contador de oferta y barra sticky

Contador de 2 horas guardado en `sessionStorage` para que no se reinicie en cada scroll. Barra sticky inferior que aparece pasados 600px con precio y botón. En categorías sensibles (bebé, salud infantil) omitir el contador.
