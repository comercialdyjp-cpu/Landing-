# Landing Pro — guía de instalación y uso

Este paquete contiene un skill para Claude (Cowork) que crea landing pages de venta profesionales, adaptadas a cada producto, más un editor visual para cargar las fotos sin tocar código.

---

## Qué recibes cuando lo usas

1. **La landing en HTML** — un solo archivo, listo para pegar en GemPages, Shogun, PageFly o cualquier constructor de páginas de Shopify.
2. **El editor de fotos** — un archivo que abres en tu navegador, arrastras tus fotos a casillas rotuladas, ves el preview en vivo y descargas la landing final ya armada.

---

## Instalación (opción A: como skill)

1. Descarga el archivo `landing-pro.zip`.
2. Abre un chat en Cowork.
3. Sube el `.zip` al chat y escribe: **"instala este skill"**.
4. Listo. A partir de ahí, en cualquier chat basta con pedir *"créame una landing para este producto"* y adjuntar la foto.

Si tu cuenta no permite instalar skills, usa la opción B.

## Uso sin instalar (opción B: prompt maestro)

1. Abre `PROMPT-MAESTRO.md`.
2. Copia todo el contenido.
3. Pégalo en un chat nuevo de Cowork, junto con la foto de tu producto.

Funciona igual, solo que tienes que pegarlo cada vez que empiezas un chat nuevo.

---

## Cómo pedirla bien

Entre más contexto des, menos preguntas te hará y mejor queda. El mínimo que conviene tener listo:

- Foto del producto (o del empaque)
- Qué es y para qué sirve
- El problema principal de tu cliente
- Precios de 1, 2 y 3 unidades, y el precio tachado
- País y método de pago (contra entrega, carrito de Shopify, etc.)

Ejemplo de mensaje:

> Quiero una landing para este producto. Es un shampoo en seco para perros, el problema es que bañar al perro es un lío y queda oliendo mal a los dos días. Precios: 1 por $69.900, 2 por $109.900, 3 por $139.900. Precio normal $119.900. Colombia, pago contra entrega con Releasit.

Va a hacerte 3 o 4 preguntas de opción múltiple, te va a proponer la paleta y la estructura, y luego construye.

---

## Cómo usar el editor de fotos

1. Descarga el archivo del editor y ábrelo con doble clic (se abre en tu navegador, no necesita internet).
2. Verás las casillas, cada una con su nombre y el formato recomendado.
3. Arrastra la foto de tu carpeta a la casilla, o pega la URL si ya subiste las imágenes a tu tienda.
4. Mira el preview a la derecha, en móvil y escritorio.
5. Clic en **Descargar landing final**.
6. En GemPages: agrega un elemento **HTML / Liquid**, pega el código, guarda.

Recomendación: sube las fotos a tu tienda (Configuración → Archivos en Shopify) y pega las URLs. La página queda mucho más liviana que si incrustas las imágenes.

---

## Qué NO va a hacer

- No inventa que un producto cura enfermedades. Si tu proveedor promete eso, el copy se reformula a lenguaje de apoyo. Es lo que evita que te tumben la cuenta publicitaria.
- No usa la misma plantilla para todos. Un suplemento, un gadget y un producto para mascotas tienen estructura, colores y animaciones distintas.
- No promete resultados garantizados ni pérdida de peso en X días.

---

## Contenido del paquete

```
landing-pro/
├── SKILL.md                        instrucciones principales
├── references/
│   ├── 01-descubrimiento.md        qué preguntar antes de construir
│   ├── 02-colorimetria.md          paleta a partir del empaque
│   ├── 03-estructura.md            secciones por categoría
│   ├── 04-animaciones.md           catálogo con código
│   ├── 05-css-base.md              sistema de componentes
│   ├── 06-copy.md                  textos y reglas legales
│   ├── 07-editor-fotos.md          cómo se genera el editor
│   └── 08-qa-entrega.md            checklist final
└── assets/
    └── editor-shell.html           plantilla del editor
```
