# MundialPick 2026 ⚽

Torneo de pronósticos para la Copa del Mundo FIFA 2026.

## Cómo subir a Netlify (3 opciones)

---

### ✅ Opción A – Netlify Drop (la más rápida, sin cuenta GitHub)

1. Instalá dependencias y buildá localmente:
   ```bash
   npm install
   npm run build
   ```
2. Andá a **https://app.netlify.com/drop**
3. Arrastrá la carpeta `dist/` generada
4. ¡Listo! Netlify te da una URL pública al instante.

---

### ✅ Opción B – GitHub + Netlify (recomendada para producción)

1. Subí esta carpeta a un repo GitHub:
   ```bash
   git init
   git add .
   git commit -m "MundialPick 2026"
   git remote add origin https://github.com/TU_USUARIO/mundialpick.git
   git push -u origin main
   ```
2. En **https://app.netlify.com** → "Add new site" → "Import from Git"
3. Seleccioná tu repo
4. Netlify detecta automáticamente la config (`netlify.toml`):
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Deploy → URL pública lista en ~1 minuto
6. Cada `git push` redeploya automáticamente ✨

---

### ✅ Opción C – Netlify CLI

```bash
npm install -g netlify-cli
npm install
npm run build
netlify deploy --prod --dir=dist
```

---

## Configuración de AdSense

En `index.html`, descomentá y reemplazá tu Publisher ID:

```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
```

En `src/App.jsx`, buscá los comentarios `<ins className="adsbygoogle"...` y completá:
- `data-ad-client`: tu Publisher ID
- `data-ad-slot`: el ID de cada slot de anuncio

---

## Email diario automático

El sistema incluye configuración SMTP (panel Admin).  
Para envío automático cada noche, necesitás un backend o una función serverless.

### Con Netlify Functions (gratis):

Creá `netlify/functions/send-daily-mail.js`:

```js
const nodemailer = require('nodemailer');

exports.handler = async () => {
  const transporter = nodemailer.createTransporter({
    host: process.env.SMTP_HOST,
    port: process.env.SMTP_PORT,
    auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS }
  });
  // lógica de envío...
  return { statusCode: 200, body: 'ok' };
};
```

Configurá las variables de entorno en Netlify → Site settings → Environment variables:
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`

Usá **Netlify Scheduled Functions** para ejecutarlo automáticamente a las 23:59 todos los días.

---

## Admin

El email de admin es: **admin@mundial2026.com**  
Cambialo en `src/App.jsx` línea: `const ADMIN_EMAIL = "admin@mundial2026.com";`

## Desarrollo local

```bash
npm install
npm run dev
# → http://localhost:5173
```
