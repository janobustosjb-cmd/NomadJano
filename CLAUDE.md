# NomadJano

Web personal y de servicios de Jano (nomadjano.com): presencia digital, automatizaciones e IA para hoteles, hostels, bares y cafés. Este repo también guarda las automatizaciones (flujos de n8n) que usa la web o que sirven de base para clientes.

## Stack

- HTML, CSS y JavaScript vanilla. Sin frameworks ni proceso de build: lo que está en el repo es lo que se publica.
- Desplegado en Vercel desde `main`. `vercel.json` hace proxy de `/masajes/` al proyecto de cliente `masajesjano.vercel.app`.
- Tipografías de Google Fonts: Space Grotesk, Fraunces e Inter.

## Estructura

```
index.html          Home: hero, portfolio, configurador "Tu pack", contacto
servicios.html      Página de servicios
viaje.html          "El viaje" (estética vikinga, vídeo de fondo)
assets/css/         styles.css (un solo archivo, tokens en :root)
assets/js/main.js   Animaciones, campo de runas, configurador del pack
assets/js/i18n.js   Traducciones ES / EN / PT / IT
assets/video/       Vídeos de fondo y sus posters
assets/runes/       Glifos rúnicos en PNG
automations/        Flujos de n8n y su documentación (ver automations/README.md)
sitemap.xml, robots.txt
```

## Reglas para trabajar en el repo

- **Textos en 4 idiomas.** Todo texto visible lleva `data-i18n="clave"` y la clave se agrega en los cuatro bloques de `assets/js/i18n.js` (es, en, pt, it). El HTML tiene el texto en español como respaldo.
- **Solo datos reales.** No inventar precios, métricas, testimonios ni resultados de clientes. Si falta un dato, preguntarle a Jano o dejar la sección oculta.
- **Precios** del configurador: viven en los atributos `data-price` de `index.html` y en sus textos traducidos; cambiarlos en ambos lados.
- **Estilo:** reutilizar las variables CSS de `:root` (colores violeta y plata, radios, fuentes) en lugar de valores sueltos.
- **Páginas nuevas:** copiar `<head>`, nav y footer de una página existente, y agregarlas a `sitemap.xml`.
- **Secretos:** nunca commitear claves, tokens ni credenciales de n8n, Google o WhatsApp. Las URLs de webhook públicas sí pueden ir en el front.

## Ver la web en local

Cualquier servidor estático sirve, por ejemplo `npx serve .` o `python3 -m http.server`, y abrir `http://localhost:3000` o `:8000`.
