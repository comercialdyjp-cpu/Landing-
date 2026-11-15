# 08 — Verificación y entrega

## Checklist antes de entregar

**Estructura**
- [ ] Entre 12 y 16 secciones, con los 10 bloques obligatorios
- [ ] Primer CTA antes de los 600px de scroll
- [ ] Entre 6 y 9 CTAs en total
- [ ] Precio visible al menos tres veces
- [ ] La comparativa tiene textos específicos del producto, no genéricos

**Técnico**
- [ ] Prefijo único de 3 letras en todas las clases y `@keyframes`
- [ ] Ningún `<html>`, `<head>` ni `<body>` en el archivo de la landing
- [ ] Sin librerías externas ni `<link>` a CSS de terceros (salvo la fuente)
- [ ] Sin `localStorage` para datos críticos; el contador puede usar `sessionStorage`
- [ ] `prefers-reduced-motion` respetado
- [ ] Todas las imágenes con comentario `<!-- REEMPLAZAR: ... -->`
- [ ] Videos con `muted loop playsinline`
- [ ] Sin scroll horizontal a 390px de ancho
- [ ] Los elementos absolutos que sobresalen (nodos de órbita, etiquetas flotantes) tienen margen suficiente y no se encima nada

**Copy**
- [ ] Español neutro con tuteo, cero voseo
- [ ] Sin claims médicos ni promesas de resultados garantizados
- [ ] Aviso legal según la categoría
- [ ] Reseñas con nombre, ciudad, oficio y situación concreta; una de 4 estrellas
- [ ] Cifras coherentes entre sí (precios, ahorros, porcentajes, duración del producto)

**Aritmética de los paquetes** — el error más frecuente. Verificar con calculadora:
- Precio tachado del paquete = precio unitario × cantidad
- Ahorro en pesos = precio tachado − precio del paquete
- Porcentaje de descuento = ahorro ÷ precio tachado
- Precio por unidad = precio del paquete ÷ cantidad
- Costo por día o por uso, si se menciona

**Editor**
- [ ] Una casilla por token, ningún token huérfano
- [ ] El preview carga y responde a los cambios
- [ ] Descargar genera la landing completa

## Cómo verificar

Si el entorno tiene navegador headless disponible, abrir el archivo, tomar captura a 1280px y a 390px, contar los elementos clave y revisar la consola. Es la forma más rápida de detectar un bloque roto o un solapamiento.

Sin navegador: releer el HTML buscando etiquetas sin cerrar, y comprobar la aritmética a mano.

## Cómo entregar

Dos archivos:
- `landing-[producto].html`
- `editor-fotos-[producto].html`

Y un mensaje corto que cubra:
1. La paleta que se usó y de dónde salió
2. La animación protagonista y qué explica
3. Las secciones específicas que se eligieron para esa categoría y por qué
4. Qué tiene que hacer el usuario ahora: abrir el editor, cargar fotos, descargar, pegar en el page builder
5. Las dos o tres decisiones que tomaste y que puede querer cambiar (precios, ángulo, método de pago)

No describir sección por sección: el usuario puede verlo. Explicar las decisiones, no el contenido.

## Errores frecuentes

- Copiar la estructura de una landing anterior sin adaptarla a la categoría
- Poner cinco animaciones porque quedan bonitas
- Textos de comparación genéricos
- Olvidar el aviso legal en suplementos y cosmética
- Precios tachados que no cuadran con las cantidades
- Nodos u etiquetas absolutas que se encima con el texto vecino en móvil
- Entregar la landing sin el editor
