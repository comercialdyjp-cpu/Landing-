# 05 — CSS base y componentes

Sustituir `pfx` por el prefijo único de 3 letras de cada landing. Los colores salen de los tokens definidos en `02-colorimetria.md`.

## Esqueleto del archivo

```
<style>  → tokens, reset, animaciones, componentes, responsive
<div class="pfx"> → todo el HTML
</div>
<div class="pfx-sticky"> → barra fija (fuera del wrapper)
<script> → galería, contador, revelado, interacciones
```

Nada de `<html>`, `<head>` ni `<body>`: es un bloque para pegar dentro de un page builder.

## Reset y base

```css
.pfx *{margin:0;padding:0;box-sizing:border-box}
.pfx{font-family:'Poppins',-apple-system,Segoe UI,Arial,sans-serif;background:var(--bg);color:var(--ink);line-height:1.55;overflow-x:hidden;-webkit-font-smoothing:antialiased}
.pfx img{max-width:100%;height:auto;display:block}
.pfx a{text-decoration:none;color:inherit}
.pfx button{font-family:inherit;cursor:pointer;border:none}
.pfx .wrap{max-width:1120px;margin:0 auto;padding:0 18px}
.pfx section{padding:58px 0}
.pfx h2{font-size:31px;font-weight:900;line-height:1.18;letter-spacing:-.6px;color:var(--pri-d)}
.pfx .kicker{font-size:12px;font-weight:800;letter-spacing:2.4px;text-transform:uppercase;color:var(--acc);margin-bottom:9px}
.pfx .lead{font-size:15px;color:var(--ink2);max-width:660px;margin:13px auto 0}
```

## Botón principal

```css
.pfx .cta{display:block;width:100%;text-align:center;background:linear-gradient(135deg,var(--acc),var(--acc-l));color:#fff;font-size:17px;font-weight:900;letter-spacing:.6px;padding:18px 24px;border-radius:60px;text-transform:uppercase;position:relative;overflow:hidden;box-shadow:0 12px 28px rgba(0,0,0,.18);animation:pfx-pulse 2.6s ease-in-out infinite}
.pfx .cta::after{content:'';position:absolute;inset:0;background:linear-gradient(90deg,transparent,rgba(255,255,255,.3),transparent);background-size:200% 100%;animation:pfx-shine 2.6s linear infinite}
@keyframes pfx-pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.03)}}
@keyframes pfx-shine{0%{background-position:-200% 0}100%{background-position:200% 0}}
```
Variantes: `.cta.alt` (primario) para CTAs secundarios, `.cta.wht` (fondo blanco, texto primario) sobre secciones oscuras.

## Galería del hero

Imagen grande con `aspect-ratio:1/1` y `object-fit:cover`, dos etiquetas flotantes en las esquinas, y 5 miniaturas debajo en grilla. La miniatura activa lleva borde del color primario.

```js
thumbs.addEventListener('click',function(e){
  var b=e.target.closest('button'); if(!b)return;
  main.src=b.dataset.src;
  thumbs.querySelectorAll('button').forEach(x=>x.classList.remove('on'));
  b.classList.add('on');
});
```

## Paquetes

Tres tarjetas de igual alto (`display:flex;flex-direction:column` y el botón con `margin-top:auto`). La del medio: borde de acento, fondo con degradado suave, etiqueta flotante "Más vendido" en `top:-14px`, ahorro en porcentaje y precio por unidad. Al hacer clic, la tarjeta se marca como seleccionada.

Debajo, barra de escasez:
```css
.pfx .stk{height:9px;background:#EFE7DA;border-radius:8px;overflow:hidden}
.pfx .stk i{display:block;height:100%;width:83%;background:linear-gradient(90deg,var(--bad),#FF7A7A)}
```

## Comparativa de dos columnas

```css
.pfx .vs{max-width:760px;margin:34px auto 0;background:#F4F4F5;border-radius:26px;padding:14px;display:grid;grid-template-columns:1fr 1fr}
.pfx .vs-col{padding:26px 18px 28px;text-align:center}
.pfx .vs-col.win{background:#fff;border-radius:20px;box-shadow:0 10px 34px rgba(36,26,51,.1)}
.pfx .vs-col.lose img{filter:grayscale(1);opacity:.6}
.pfx .vs-r{padding:15px 6px;border-top:1px solid #E7E7EA}
.pfx .vs-ic{width:26px;height:26px;border-radius:50%;margin:0 auto 8px;display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:900;color:#fff;background:#111}
.pfx .vs-t{font-size:12.5px;font-weight:700;color:#3A3A42}
.pfx .vs-col.lose .vs-t{color:#8E8E96;font-weight:600}
```
Máximo 8 filas. Los textos deben ser específicos del producto, nunca "buena calidad" contra "mala calidad".

## Tarjetas de reseña

Foto arriba (`height:170px;object-fit:cover`), avatar con la inicial en degradado, nombre, ciudad y oficio, estrellas, texto en cursiva y sello de "compra verificada". Incluir siempre una reseña de 4 estrellas con una pega menor: sube la credibilidad del conjunto.

## Videos verticales

```css
.pfx .vid{position:relative;border-radius:20px;overflow:hidden;aspect-ratio:9/16;background:#111}
.pfx .vid video{width:100%;height:100%;object-fit:cover}
.pfx .vid .cap{position:absolute;left:0;right:0;bottom:0;padding:16px 14px;background:linear-gradient(0deg,rgba(0,0,0,.9),transparent);color:#fff;font-size:12.5px;font-weight:700}
@media(max-width:560px){
  .pfx .vid-row{display:flex;overflow-x:auto;gap:12px;scroll-snap-type:x mandatory}
  .pfx .vid{flex:0 0 68%;scroll-snap-align:center}
}
```
Al tocar una tarjeta, alternar el sonido (`video.muted=!video.muted`).

## FAQ

`<details class="faq">` con `summary` y el marcador nativo oculto; el `::after` muestra `+` y `–` según `[open]`. Sin JS.

## Barra sticky

```css
.pfx-sticky{position:fixed;left:0;right:0;bottom:0;z-index:9999;background:rgba(255,255,255,.97);backdrop-filter:blur(8px);border-top:1px solid var(--line);padding:10px 16px;display:flex;align-items:center;gap:14px;justify-content:center;transform:translateY(120%);transition:transform .35s ease}
.pfx-sticky.show{transform:translateY(0)}
```

## Puntos de corte

`1000px` (grillas de 4 a 2 y animaciones grandes a versión compacta), `900px` (hero y paquetes a una columna, grillas de 3 a 1), `560px` (tipografías, carruseles horizontales, ocultar detalles secundarios).

Verificar siempre que `document.documentElement.scrollWidth` no supere el ancho de la ventana: un solo elemento que se desborde arruina el scroll en celular.

## Botón de checkout

**Contra entrega con Releasit (Shopify):** los hooks van dentro de un contenedor oculto y los botones propios lo activan.
```html
<div class="cod-zone" id="pfx-cod" aria-hidden="true">
  <script type="text/plain" class="product-json" id="product-json{{product.id}}">{{ product | json }}</script>
  <div class="_rsi-cod-form-is-gempage"></div>
  <div class="_rsi-cod-form-gempages-button-hook"></div>
  <div id="_rsi-cod-form-embed-custom-hook"></div>
</div>
```
```css
.pfx .cod-zone{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);opacity:0;pointer-events:none}
```
```js
function pfxCOD(){
  var z=document.getElementById('pfx-cod');
  var b=z&&z.querySelector('button, a, [role="button"]');
  if(b){b.click();return;}
  var alt=document.querySelector('[class*="_rsi-cod-form"] button, [id*="_rsi-cod-form"] button');
  if(alt){alt.click();return;}
  document.getElementById('pfx-packs').scrollIntoView({behavior:'smooth'});
}
```

**Carrito de Shopify:** `<a href="/cart/VARIANT_ID:1">`, un variant por paquete.
**Sin integración:** todos los botones hacen scroll a la sección de paquetes.
