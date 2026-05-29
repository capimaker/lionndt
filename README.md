# Lion NDT — Sitio web corporativo

Sitio web de marketing de una sola página (single-page) para **Lion NDT**, empresa de
consultoría en Ensayos No Destructivos (NDT / END) para clientes de aviación e industria.
Presenta sus servicios, información de la empresa y un formulario de contacto.

🌐 Dominio de producción: `https://lionndt.com/`

---

## 🧱 Tecnologías usadas

| Área | Tecnología | Para qué |
|------|------------|----------|
| Estructura | HTML estático (`index.html`) | Toda la página en un solo archivo |
| Lógica | JavaScript vanilla (`main.js`) | i18n, carrusel, menú móvil, formulario |
| Estilos | [Tailwind CSS](https://tailwindcss.com/) v3.4 | Framework de utilidades CSS |
| Plugin CSS | `@tailwindcss/forms` | Estilos base para los inputs del formulario |
| Prefijos CSS | `autoprefixer` + `postcss` | Compatibilidad con Safari/iOS, etc. |
| Formulario | [EmailJS](https://www.emailjs.com/) (vía CDN) | Envío de correos sin backend |
| Tipografías | Google Fonts: Orbitron (títulos), Roboto (texto) + Material Icons | |
| Imágenes | Formato **WebP** | Optimización de peso/carga |

> **No hay framework de JS ni backend.** Es un sitio 100% estático: se puede servir desde
> cualquier hosting de archivos estáticos (Netlify, Vercel, GitHub Pages, S3, Live Server…).

---

## 📂 Estructura del proyecto

```
ndt/
├── index.html              # Página completa (header, hero, servicios, about, contacto, footer)
├── main.js                 # Toda la lógica JS (traducciones, carrusel, menú, EmailJS)
├── package.json            # Dependencias y scripts de build + browserslist
├── postcss.config.js       # Configura tailwindcss + autoprefixer
├── tailwind.config.js      # Tema personalizado (colores, fuentes)
├── src/
│   └── input.css           # Entrada de Tailwind (@tailwind base/components/utilities)
└── assets/
    ├── tailwind.css        # ⚙️ CSS COMPILADO (generado, no editar a mano)
    ├── 2–9.webp, drone.webp # Imágenes del carrusel del hero (2560px)
    ├── pc.webp             # Imagen de la sección "About" (1600px)
    ├── logo.webp           # Logo (favicon, footer, datos sociales)
    ├── logolion2.webp      # Logo del header
    └── icons/
        ├── tool.webp, et.webp   # Iconos rasterizados de servicios
        ├── nadcap.svg           # Icono NADCAP
        └── iconosvg/            # Iconos SVG de servicios (Asset 1–26.svg)
```

---

## 🚀 Puesta en marcha

### 1. Instalar dependencias (solo para compilar el CSS)

```bash
npm install
```

### 2. Compilar el CSS de Tailwind

El navegador **no usa Tailwind en tiempo real**: lee `assets/tailwind.css`, que es un archivo
**compilado**. Hay que regenerarlo cada vez que cambien las clases en `index.html` o `main.js`.

```bash
# Compilar una vez (minificado, para producción)
npm run build:css

# Modo watch (recompila al guardar, para desarrollo)
npm run dev:css
```

> ⚠️ **Importante:** si editas clases de Tailwind y olvidas recompilar, los cambios de estilo
> no se verán. `autoprefixer` corre automáticamente en este paso y añade prefijos de navegador
> (p. ej. `-webkit-backdrop-filter` para Safari/iOS) según el `browserslist` de `package.json`.

### 3. Ver el sitio

Al ser estático, basta con abrir `index.html` con cualquier servidor estático:

- **VS Code:** extensión *Live Server* → "Go Live"
- **Python:** `python3 -m http.server 4173`
- **Node:** `npx serve`

---

## 🌍 Internacionalización (EN / ESP)

- Los textos traducibles llevan el atributo `data-i18n="clave"` en el HTML.
- Las traducciones viven en el objeto `translations` al inicio de `main.js` (idiomas `en` y `es`).
- La función `applyTranslations(lang)` intercambia textos, `<title>` y metaetiquetas SEO
  (description, Open Graph, Twitter).
- El idioma elegido se guarda en `localStorage` (clave `preferredLang`) y se aplica al recargar.
- Por defecto: inglés (`en`).

**Para añadir o cambiar un texto:** edita ambos idiomas en `translations` (`en` y `es`) usando
la misma clave, y asegúrate de que el elemento HTML tenga el `data-i18n` correspondiente.

---

## 🖼️ Carrusel del hero

- Definido en `startHeroRotation()` dentro de `main.js`.
- Rota 9 imágenes WebP cada **7 segundos** con un fundido cruzado de 2 capas.
- Las imágenes se precargan para evitar parpadeos.
- La lista de imágenes está en el array `heroImages` (rutas a `assets/*.webp`).

---

## 📧 Formulario de contacto (EmailJS)

Configurado en `main.js`. Al enviar, dispara **dos** correos a la vez (`Promise.all`):

| Plantilla | ID | Destino |
|-----------|----|---------|
| Auto-respuesta al cliente | `template_gvre3bm` | El visitante recibe un "responderemos lo antes posible" |
| Notificación interna | `template_k2rgyex` | El responsable de Lion NDT recibe el mensaje del cliente |

Credenciales (en `main.js`):
- `SERVICE_ID = "service_d3p5kvs"`
- `PUBLIC_KEY = "5SIQdvZnQLQ2ZEdVI"`

> 🔐 **Recordatorio de seguridad:** la `PUBLIC_KEY` es pública por diseño (va en el cliente).
> Para evitar abuso, en el panel de EmailJS conviene restringir los **dominios permitidos**
> (allowed origins) a `lionndt.com` y, si hay mucho tráfico, activar reCAPTCHA.

El SDK de EmailJS se carga de forma diferida (lazy-load) solo cuando se necesita,
mediante la función `ensureEmailJs()`.

---

## 🎨 Personalización del tema

En `tailwind.config.js`:

- **Color principal:** `primary = #1d6c9e` (azul corporativo)
- **Fondos:** `background-light = #ffffff`, `background-dark = #0f172a`
- **Fuentes:** `display` = Orbitron (títulos), `body` = Roboto (texto)
- **Modo oscuro:** activado por clase (`darkMode: "class"`)

Tras cualquier cambio aquí, recuerda recompilar con `npm run build:css`.

---

## 🗜️ Optimización de imágenes

Todas las imágenes están en **WebP** para reducir peso y acelerar la carga
(los assets pasaron de ~135 MB a ~12 MB).

Para añadir o regenerar una imagen optimizada se usó [`cwebp`](https://developers.google.com/speed/webp/docs/cwebp)
(parte de la herramienta `webp`; en macOS: `brew install webp`):

```bash
# Foto del hero: redimensionar a 2560px de ancho y comprimir
cwebp -q 82 -resize 2560 0 origen.jpg -o assets/destino.webp

# Imagen de contenido más pequeña (about): 1600px
cwebp -q 82 -resize 1600 0 origen.jpg -o assets/destino.webp
```

> Los SVG (iconos de servicios) **no** se convierten: ya son vectoriales y ligeros.

---

## 📜 Scripts de npm

| Script | Acción |
|--------|--------|
| `npm run build:css` | Compila y minifica `assets/tailwind.css` (producción) |
| `npm run dev:css` | Compila en modo watch (desarrollo) |

---

## ✅ Checklist al retomar el proyecto

1. `npm install` para reinstalar dependencias.
2. `npm run dev:css` mientras trabajas (recompila el CSS al guardar).
3. Servir con Live Server / `npx serve` para ver los cambios.
4. Antes de publicar: `npm run build:css` (versión minificada y con prefijos).
5. Subir todo **menos** `node_modules/` (ya está en `.gitignore`).
