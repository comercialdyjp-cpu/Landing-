---
name: landing-pro
description: Crea landing pages de venta profesionales, adaptadas al producto, para GemPages / Shopify / cualquier page builder. Analiza la colorimetría del empaque, elige la estructura y las animaciones según la categoría del producto, escribe el copy y entrega dos archivos - la landing en HTML y un editor visual para cargar las fotos. Usar cuando pidan "crear una landing", "landing de producto", "página de ventas", "landing para Shopify o GemPages", "landing de dropshipping", o cuando entreguen la foto o los datos de un producto para vender online.
---

# Landing Pro — landing de venta adaptada al producto

Este skill produce **dos archivos**:

1. `landing-[producto].html` — la landing completa, autocontenida, lista para pegar en GemPages o cualquier page builder.
2. `editor-fotos-[producto].html` — un editor visual que el usuario abre en su navegador, arrastra sus fotos a casillas rotuladas, ve el preview en vivo y descarga la landing final con las imágenes ya puestas.

La regla que gobierna todo: **la landing se adapta al producto**. Una gomita de magnesio, un shampoo para perros y un organizador de cocina no comparten ni paleta, ni secciones, ni animaciones. Nunca copiar una plantilla anterior tal cual.

---

## Flujo de trabajo

### Paso 1 — Descubrimiento (obligatorio antes de escribir código)

Leer `references/01-descubrimiento.md` y hacer las preguntas mínimas. Si hay una foto del producto, analizarla primero y llegar con hipótesis, no con preguntas en blanco.

No avanzar sin: qué es el producto, a quién le duele qué, precios de los paquetes, país/moneda y método de pago.

### Paso 2 — Colorimetría

Leer `references/02-colorimetria.md`. Extraer la paleta del empaque, definir los tokens CSS y decidir fondo claro u oscuro. Anunciar la paleta elegida al usuario en una línea antes de construir.

### Paso 3 — Estructura

Leer `references/03-estructura.md`. Elegir los bloques obligatorios más los específicos de la categoría. Escribir el orden de secciones y mostrárselo al usuario antes de programar (es más barato corregir una lista que un HTML de 1.500 líneas).

### Paso 4 — Animaciones

Leer `references/04-animaciones.md`. Elegir **una animación protagonista** que explique el mecanismo del producto, más 2 o 3 de apoyo. Nunca más de 4 en total. La protagonista se elige por categoría, no por gusto.

### Paso 5 — Copy

Leer `references/06-copy.md` para tono, urgencia honesta y reglas legales según la categoría.

### Paso 6 — Construir la landing

Leer `references/05-css-base.md` (sistema de tokens y componentes) y armar el HTML. Reglas duras:

- **Prefijo único de 3 letras** para TODAS las clases y `@keyframes` (ej. `.bmg`, `@keyframes bmg-float`). Evita que el tema de Shopify rompa la landing.
- Un solo archivo: `<style>` + `<div class="prefijo">` + `<script>`.
- Todas las imágenes con placeholder de color y comentario `<!-- REEMPLAZAR: ... -->`.
- Responsive real: nada de anchos fijos; probar mentalmente a 390px.
- Sin librerías externas. SVG y CSS puro.

### Paso 7 — Construir el editor de fotos

Leer `references/07-editor-fotos.md` y usar `assets/editor-shell.html`. Se sustituyen tres marcadores: la lista de casillas, los placeholders de respaldo y la landing tokenizada.

### Paso 8 — Verificar y entregar

Leer `references/08-qa-entrega.md`. Correr la checklist. Entregar los dos archivos y explicar en pocas líneas qué hacer con ellos.

---

## Principios que no se negocian

**Adaptación real, no maquillaje.** Cambiar solo los colores de una plantilla es el error más común. Si el producto es un limpiador, la sección estrella es el antes/después; si es un suplemento, es la composición; si es un gadget, son los hotspots sobre la foto. La estructura cambia con el producto.

**La animación explica, no decora.** Cada animación debe comunicar algo: qué lleva adentro, cómo funciona, cuánto tiempo toma, qué pasa si no lo compras. Una animación bonita que no dice nada se elimina.

**Menos texto, más visual.** Bloques de más de 3 líneas seguidas se convierten en tarjetas con foto, iconos o diagrama. La gente escanea.

**Urgencia honesta.** Escasez y contadores sí; inventar enfermedades, curas o resultados médicos no. Ver las reglas por categoría en `references/06-copy.md`.

**Español neutro con tuteo.** Nada de voseo ("podés", "tenés", "pagás"). Modismos locales solo si el usuario confirma el país.

**Mobile primero.** 70–85% del tráfico de dropshipping es celular. Si algo se ve bien en escritorio pero se rompe en 390px, se rediseña.

---

## Archivos de referencia

| Archivo | Cuándo leerlo |
|---|---|
| `references/01-descubrimiento.md` | Antes de cualquier cosa |
| `references/02-colorimetria.md` | Al definir la paleta |
| `references/03-estructura.md` | Al elegir secciones |
| `references/04-animaciones.md` | Al elegir animaciones |
| `references/05-css-base.md` | Al escribir el CSS |
| `references/06-copy.md` | Al escribir textos |
| `references/07-editor-fotos.md` | Al generar el editor |
| `references/08-qa-entrega.md` | Antes de entregar |
| `assets/editor-shell.html` | Plantilla del editor |
