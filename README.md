# PMF Tours Website

**Última actualización:** 2026-12-17  
Sitio web oficial (landing one-page) de **PMF Tours** — transporte privado y tours auténticos en Panamá.

- **Producción actual (Cloudflare Workers):** https://pmftours.aidigitalstudio-pa.workers.dev/
- **Repositorio oficial:** https://github.com/aidigitalstudio/pmftours (rama `main`)

---

## 🚀 Características Principales

- Diseño responsive (móvil, tablet y desktop) en HTML5, CSS3 y JavaScript vanilla.
- Soporte bilingüe (**Español / Inglés**) integrado en `js/pmf-bundle.js`.
- Tarifas y servicios cargados dinámicamente desde `data/precios.json`.
- Testimonios en tiempo real conectados a **Firebase Firestore** (`js/firebase-testimonios.js`).
- Botones de reserva directa por **WhatsApp** (`+507 6534-7412`).
- Meta etiquetas **Open Graph** y **Twitter Cards** con `image/og-image.png` (`1200×630` PNG) para vistas previas nítidas en WhatsApp y redes sociales.
- **SEO & Analytics:** `sitemap.xml`, Schema.org (`LocalBusiness`) y **Google Analytics 4** (`G-JHZYTEX7LX`).
- Soporte **PWA / Offline** (`site.webmanifest`, `service-worker.js`, `offline.html`).

---

## 📦 Estructura del Proyecto

```plaintext
pmftours-website/
├── css/
│   ├── styles.css
│   └── kia-animation.css
├── data/
│   └── precios.json            # Precios y datos de tours/servicios
├── image/
│   ├── favicon/                # Iconos para navegadores y dispositivos
│   ├── gallery/                # Fotos de galería
│   ├── testimonios/            # Avatares locales de testimonios fijos
│   ├── tours/                  # Imágenes de tarjetas de tours
│   └── og-image.png            # Imagen Open Graph (1200x630 PNG) para WhatsApp/redes
├── js/
│   ├── pmf-bundle.js           # Lógica principal, traducciones ES/EN y UI
│   ├── firebase-testimonios.js # Lectura y envío de reseñas en Firebase Firestore
│   └── 3d-card-effect.js       # Efecto hover 3D en tarjetas
├── .assetsignore               # Archivos excluidos del despliegue en Cloudflare
├── .gitignore
├── index.html                  # Página principal (one-page)
├── offline.html                # Página fallback sin conexión
├── package.json
├── service-worker.js
├── site.webmanifest
├── sitemap.xml
└── wrangler.jsonc              # Configuración de despliegue en Cloudflare Workers
```

---

## ☁️ Despliegue en Cloudflare Workers

El sitio se despliega como **Static Assets** en Cloudflare Workers mediante Wrangler:

- **Configuración:** `wrangler.jsonc` (`name: "pmftours"`, `assets.directory: "./"`).
- **Exclusiones:** `.assetsignore` evita subir archivos internos (`README.md`, `estructura.txt`, `probe-trans.js`, `GOOGLE_ANALYTICS_SETUP.md`, `package.json`, `.git/`, `.vscode/`, etc.).

### Desplegar manualmente desde terminal
```bash
npx wrangler deploy
```
Si el proyecto está conectado en **Cloudflare Dashboard → Workers & Pages**, cada `git push` a la rama `main` también dispara un despliegue automático.

---

## 🌐 Guía de Migración a Dominio Propio y Nueva Cuenta Cloudflare

Cuando el propietario adquiera su dominio propio y se cree su cuenta personal de Cloudflare:

1. **En Cloudflare (nueva cuenta):**
   - Crear un Worker/Pages conectado al repositorio `aidigitalstudio/pmftours` (rama `main`) o desplegar con `npx wrangler deploy` autenticado en la nueva cuenta.
   - Ir a **Workers & Pages → pmftours → Settings → Domains & Routes** y vincular el dominio propio.
2. **Actualizar la URL en el código:**
   - En `index.html`: reemplazar `https://pmftours.aidigitalstudio-pa.workers.dev/` en las etiquetas `og:url`, `og:image`, `twitter:image` y en el bloque JSON-LD (`Schema.org`) por el nuevo dominio (por ejemplo, `https://tudominio.com/`).
   - En `sitemap.xml`: actualizar `<loc>` con el nuevo dominio y la fecha `<lastmod>`.
3. **Limpiar caché de vista previa en WhatsApp/Meta:**
   - Pasar la nueva URL por el [Sharing Debugger de Meta](https://developers.facebook.com/tools/debug/) y pulsar **Volver a extraer (Scrape Again)**.

---

## 🔥 Servicios Externos Conectados

| Servicio | Uso | Identificador / Ubicación |
| :--- | :--- | :--- |
| **Firebase Firestore** | Base de datos de reseñas/testimonios | Proyecto `pmftours-testimonios`, colección `reviews` (configurado en `js/firebase-testimonios.js`) |
| **Google Analytics 4** | Medición de tráfico y clics en WhatsApp | ID `G-JHZYTEX7LX` (en `index.html` y `GOOGLE_ANALYTICS_SETUP.md`) |
| **WhatsApp** | Canal de reservas y contacto directo | `+507 6534-7412` |

---

## 💻 Desarrollo Local y Respaldo

### Vista previa local
```bash
# Clonar el repositorio
git clone https://github.com/aidigitalstudio/pmftours.git
cd pmftours

# Levantar servidor local (opción Python)
python -m http.server 8000
```
Luego abre `http://localhost:8000` en el navegador (o usa la extensión **Live Server** en VS Code).

### Crear respaldo completo en `.zip` (incluyendo `.git`)
Para entregar una copia de seguridad completa (con todo el historial de Git) a otra persona:
```powershell
Compress-Archive -Path C:\pmftours-website -DestinationPath C:\pmftours-website-backup.zip -Force
```
*(Guardar el `.zip` fuera del repositorio, por ejemplo en Google Drive o USB, nunca dentro de la carpeta subida a Git).*

---

## 📞 Contacto

- **PMF Tours (Pierre Flores):** [@pmftours](https://instagram.com/pmftours) · WhatsApp [+507 6534-7412](https://wa.me/50765347412)
- **Desarrollo y mantenimiento:** A&I Digital Studio (`aidigitalstudio.pa@gmail.com`)
