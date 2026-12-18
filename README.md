# LB. Digital — Leandro Benjamin | Soluciones Digitales Zona Sur

Landing page pública de **LB. Digital — Leandro Benjamin | Soluciones Digitales Zona Sur**, con demos interactivas de los servicios para comercios de Quilmes y Berazategui: catálogos digitales con pedido a WhatsApp, Agentes IA 24/7, optimización de Google Maps y webs modernas. Se publica con GitHub Pages y todo vive en un solo archivo HTML.

**Sitio en vivo:** https://leandrobenjaminl.github.io/PageDemoPlanesLBDIGITAL/

## Qué contiene el repo

| Archivo | Qué es |
|---------|--------|
| `index.html` | La landing completa en un solo archivo autocontenido: estilos, demos y lógica en el mismo HTML. Sin build, sin bundler, sin dependencias locales. |
| `README.md` | Esta documentación. |

Únicas peticiones externas al cargar la página: Google Fonts (Inter y Plus Jakarta Sans), el CDN de Tailwind CSS y los enlaces a `wa.me` (WhatsApp).

## Las 4 demos interactivas

Todas son de muestra y se personalizan al 100% con la marca, colores y productos de cada negocio. Los precios que aparecen dentro de las demos ($18.500, $13.500, $1.800, etc.) son datos de ejemplo de las simulaciones, no precios del servicio.

1. **Catálogo Digital con Pedido Armado a WhatsApp** (Demo 1) — 3 rubros locales (🥐 Panadería & Miga, 🍕 Pizzería & Rotisería, 🎂 Pastelería a Pedido), carrito en vivo y el mensaje del pedido listo para enviar por WhatsApp, sin comisiones.
2. **Agente IA Conversacional 24/7 (Entrenable en vivo)** (Demo 2) — chat en lenguaje natural (no es un bot de botones rígidos) con panel "Cerebro de la IA" para enseñarle promos o reglas nuevas y ver al instante cómo responde con eso aprendido.
3. **Google Maps: Antes vs. Después + QR de Reseñas** (Demo 3) — comparador entre una ficha abandonada y la "Ficha Pro Verificada" (ejemplo: *La Masa Madre — Panadería, Miga & Catering*), más el **Cartel QR de Reseñas 5★** de mostrador.
4. **AURA — Web Futurista & Panel en Tiempo Real** (Demo 4) — web futurista (*AURA — Craft Coffee & Bakery*) con 3 temas y panel del dueño para editar nombre, promo, precios y stock en vivo, con tablero de pedidos entrantes.

## Servicios y precios

Sección "Servicios y Precios (Pago Único)": sin abonos escondidos ni comisiones por venta.

| Pack | Servicio | Precio |
|------|----------|--------|
| **Pack 1 · Pago único** | Google Maps Pro — ficha verificada, palabras clave locales (Quilmes / Berazategui) y cartel QR de mostrador | **$50.000** ARS · pago único |
| **Pack 2 · Pago único** ★ MÁS ELEGIDO | Catálogo Digital a WhatsApp — incluye Google Maps Pro + Cartel QR, catálogo mobile-first con carrito y pedido armado a tu WhatsApp | **$120.000** ARS · pago único |
| **Pack 3 · IA 24/7** | Agente IA & Automatización WhatsApp — agente conversacional entrenado con tus precios, horarios, envíos y promos | **$160.000** ARS · armado |
| **Pack 4 · A Medida** | Web Futurista & Sistema a Medida — sitio con diseño exclusivo y dominio propio (.com.ar), panel autoadministrable y tablero de pedidos | **Desde $250.000** ARS |

## Cómo trabajo

1. **Charla y seña del 50%** — Definimos tu paquete, me pasás tus precios/fotos y reservamos fecha con el 50% de seña.
2. **Armado rápido** — Desarrollo tu catálogo, ficha de Maps o Agente IA en 48 a 72 hs y te muestro avances en tu celular.
3. **Entrega y 50% restante** — Lo dejamos funcionando, te explico todo en 5 minutos y recién ahí abonás el 50% final.

## Contacto

- **WhatsApp: 11 7165-9714** — https://wa.me/5491171659714 (trato directo, sin intermediarios)
- Medios de pago: transferencia bancaria, Mercado Pago / billeteras virtuales sin recargo o efectivo en visitas presenciales en Quilmes y Berazategui.

## Cómo actualizar el sitio

1. Editá `index.html` (todo el contenido, precios y demos están ahí).
2. Commiteá los cambios y hacé `git push` a la rama `main`.
3. GitHub Pages reconstruye solo el sitio desde la rama `main`, carpeta `/` (legacy build), en aproximadamente un minuto.

El remote usa SSH (`git@github.com:LeandroBenjaminL/PageDemoPlanesLBDIGITAL.git`), así que los pushes no piden contraseña.
