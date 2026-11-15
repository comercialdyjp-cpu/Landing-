# 07 — Generar el editor de fotos

El editor es el segundo entregable y es lo que hace que el usuario no dependa de nadie para cambiar imágenes. Se genera **siempre**, salvo que el usuario diga que ya tiene todas las URLs y las haya entregado.

## Qué hace

Un solo archivo HTML que el usuario abre en su navegador (doble clic, sin internet ni instalaciones). Muestra las casillas rotuladas de todas las imágenes de la landing, con nombre, descripción de dónde aparece y formato recomendado. El usuario arrastra la foto o pega una URL, ve el preview en vivo en móvil y escritorio, y descarga la landing final con todo adentro.

## Cómo se construye

Partir de `assets/editor-shell.html` y sustituir cinco marcadores:

| Marcador | Qué poner |
|---|---|
| `__TITULO__` | Nombre del producto |
| `__PRI__` | Color primario de la landing (hex) |
| `__ACC__` | Color de acento (hex) |
| `__SLOTS__` | Arreglo JS con las casillas |
| `__FALLBACK__` | Objeto JS con los placeholders de respaldo |
| `__TEMPLATE__` | La landing con las URLs reemplazadas por tokens |

## Paso 1 — Tokenizar la landing

Cada URL de placeholder de la landing se reemplaza por un token `{{NOMBRE}}`. Si la misma imagen se usa en dos lugares (por ejemplo la foto principal y su miniatura), ambas llevan el mismo token: una sola casilla actualiza las dos.

Convención de nombres de token:

- `IMG1`…`IMGn` — imágenes normales
- `VID1`…`VIDn` — URLs de video
- `POS1`…`POSn` — portadas (poster) de esos videos
- Nombres temáticos cuando ayudan a entender: `HERO`, `BEFORE`, `AFTER`, `PACK1`

Verificar que después de tokenizar no quede ninguna URL de placeholder suelta y que ningún token quede sin casilla.

## Paso 2 — Definir las casillas

```js
var SLOTS = [
 {g:'1 · Galería del producto', k:'IMG1', t:'Foto principal', w:'Imagen grande del hero. Ideal <b>cuadrada 1000×1000</b>.'},
 {k:'IMG2', t:'Etiqueta / producto de lado', w:'Miniatura 2. Cuadrada.'},
 {g:'2 · Antes y después', k:'BEFORE', t:'Foto ANTES', w:'Misma toma, mismo encuadre. Horizontal 4:3.'},
 {k:'AFTER', t:'Foto DESPUÉS', w:'Misma toma después de usar el producto.'},
 {g:'3 · Videos', k:'VID1', v:1, t:'Video 1 — demostración', w:'URL directa .mp4, formato <b>9:16</b>.'},
 {k:'POS1', t:'Portada del video 1', w:'Vertical 450×800. <i>Opcional</i>.'}
];
```

`g` abre un grupo nuevo (solo en la primera casilla del grupo). `v:1` marca las casillas de video, que solo aceptan URL. `w` describe dónde aparece y con qué formato: es lo que evita que el usuario tenga que preguntar.

## Paso 3 — Placeholders de respaldo

```js
var FALLBACK = {
  IMG1:'https://placehold.co/1000x1000/4A2A82/FFFFFF?text=FOTO+PRINCIPAL',
  VID1:'', POS1:'https://placehold.co/450x800/2E1857/FFFFFF?text=VIDEO+1'
};
```
Deben ser exactamente los mismos que trae la landing, con los colores de la paleta del producto. Así la landing sin editar se ve coherente y las casillas vacías no rompen el diseño.

## Paso 4 — Insertar la plantilla

La landing tokenizada va dentro del `<textarea id="tpl">`. Antes de insertarla hay que escapar dos cosas:

- `&` → `&amp;`
- `</textarea` → `&lt;/textarea`

Sin ese escape, el JavaScript de la landing (que suele traer `&&`) se corrompe.

Conviene hacerlo con un script corto de Python o Node en vez de a mano.

## Verificación obligatoria

Antes de entregar, comprobar:

1. `build()` no deja ningún `{{TOKEN}}` sin sustituir.
2. El número de casillas coincide con el número de tokens únicos.
3. Escribir una URL de prueba en una casilla actualiza el preview.
4. La consola no arroja errores (las imágenes de placehold.co pueden fallar sin conexión: eso no es un error del editor).
5. El botón de descargar genera un archivo con la landing completa.

## Notas para el usuario final

- Las URLs de la tienda son la mejor opción: la landing queda liviana.
- Arrastrar el archivo incrusta la imagen en base64: cómodo para probar, pesado para producción. El medidor avisa cuando pasa de 1,5 MB.
- Los PNG conservan la transparencia; el resto se convierte a JPEG con calidad 0.82.
- El progreso se guarda en el navegador: puede cerrar y seguir después.
