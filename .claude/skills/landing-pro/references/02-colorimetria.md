# 02 — Colorimetría a partir del producto

La landing debe verse como una extensión del empaque. Si el frasco es morado y naranja, la página es morada y naranja. Nunca usar una paleta genérica.

## Extracción de la paleta

De la foto del producto, sacar tres colores:

1. **Primario** — el color que domina el empaque. Va en titulares, fondos oscuros, iconos.
2. **Acento** — el color de contraste del empaque (normalmente el del logo o los sellos). Va en botones, precios, palabras destacadas.
3. **Neutro** — el fondo de la página. Casi siempre un derivado muy claro del primario (crema, gris cálido, blanco roto) o casi negro si es paleta oscura.

De ahí se derivan las variantes: primario oscuro (para degradados y secciones dramáticas), primario claro (para chips y bordes suaves), acento claro (para el segundo stop del degradado de los botones).

## Tokens obligatorios

```css
.pfx{
  --bg:#FFFDF8;        /* fondo principal */
  --bg2:#F6F0E7;       /* fondo alterno de secciones */
  --card:#FFFFFF;      /* tarjetas */
  --pri:#4A2A82;       /* primario */
  --pri-d:#2E1857;     /* primario oscuro */
  --pri-x:#150B26;     /* primario extra oscuro, para la sección dramática */
  --pri-l:#7B4FC0;     /* primario claro */
  --pri-soft:#F1EAFB;  /* primario translúcido */
  --acc:#F07020;       /* acento */
  --acc-l:#FF9A3C;     /* acento claro */
  --ink:#241A33;       /* texto principal */
  --ink2:#5F5670;      /* texto secundario */
  --ink3:#8C8499;      /* texto terciario */
  --ok:#1E9E6A; --bad:#E24545;
  --line:#EAE2D6;      /* bordes */
}
```

Todo el CSS usa estos tokens. Cambiar la paleta debe ser cambiar 15 líneas, no 400.

## Fondo claro u oscuro según la categoría

| Categoría | Base recomendada | Razón |
|---|---|---|
| Suplementos, salud, bebé, alimentos | Clara (crema/blanco roto) | Transmite limpieza y confianza clínica |
| Skincare y belleza | Clara con toques nude/pastel | El producto debe verse "limpio" |
| Tecnología, gaming, audio | Oscura | Hace brillar el producto y los acentos neón |
| Automotriz, herramientas | Oscura o gris carbón | Coincide con el contexto de uso |
| Fitness y deporte | Oscura con acento saturado | Energía y agresividad |
| Mascotas | Clara y cálida | Ternura, cercanía |
| Cocina y hogar | Clara | Higiene y orden |

Regla mixta muy efectiva: **base clara con dos o tres bloques oscuros** (dolor, mecanismo, garantía). Crea ritmo visual y hace que las secciones oscuras se sientan importantes.

## Reglas de contraste y legibilidad

- Texto de párrafo: nunca por debajo de 4.5:1 contra su fondo. Sobre fondo oscuro, usar blanco al 70–80% de opacidad, no gris puro.
- Los degradados de botón van del acento al acento claro, en 135°. Sombra del mismo color al 30–35% de opacidad, nunca negra.
- Sobre foto siempre va un degradado de protección antes del texto: `linear-gradient(0deg, rgba(fondo,.95), transparent 60%)`.
- El acento se reserva para lo accionable y lo destacado. Si todo es acento, nada resalta.
- Máximo dos familias de color en toda la página, más los semánticos (verde de check, rojo de precio/error).

## Fotos del producto sobre fondo de color

- Foto con fondo blanco sobre sección clara: `border-radius` + `drop-shadow`. Nunca `mix-blend-mode`.
- Foto con fondo blanco sobre sección oscura: pedir PNG sin fondo. Si no lo hay, `mix-blend-mode: lighten` funciona solo con fondos casi negros; en morado o azul ensucia el producto.
- PNG sin fondo: `filter: drop-shadow(0 24px 45px rgba(0,0,0,.45))` para anclarlo visualmente.
- Producto que "flota": la sombra debe crecer y encogerse con el mismo ritmo de la animación, si no parece pegado.

## Tipografía

Una sola familia para toda la página. Poppins, Inter, Manrope o Outfit cubren el 95% de los casos.
Escala: 40px titular / 30px títulos de sección / 15px párrafo / 12px etiquetas. En móvil bajar el titular a 27–31px.
Pesos: 900 para titulares, 700–800 para subtítulos y botones, 400–600 para cuerpo.
