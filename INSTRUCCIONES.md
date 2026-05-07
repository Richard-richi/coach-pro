# Coach Pro — Instrucciones de instalación

## Archivos incluidos
- `index.html` — La app completa
- `manifest.json` — Configuración PWA
- `icon-192.png` / `icon-512.png` — Iconos de la app

---

## PASO 1 — Sube la app a GitHub Pages (gratis)

1. Ve a **github.com** y crea una cuenta si no tienes
2. Pulsa **"New repository"**
3. Llámalo `coach-pro` y márcalo como **Public**
4. Sube los 4 archivos: `index.html`, `manifest.json`, `icon-192.png`, `icon-512.png`
5. Ve a **Settings → Pages → Source → main branch → / (root)**
6. En 1-2 minutos tendrás tu URL: `https://TU-USUARIO.github.io/coach-pro`

---

## PASO 2 — Instala en tu iPhone

1. Abre **Safari** en tu iPhone (debe ser Safari, no Chrome)
2. Ve a tu URL: `https://TU-USUARIO.github.io/coach-pro`
3. Pulsa el botón **Compartir** (cuadrado con flecha ↑)
4. Selecciona **"Añadir a pantalla de inicio"**
5. Ponle el nombre "Coach Pro" y pulsa **Añadir**
6. Ya tienes el icono en tu pantalla de inicio como una app nativa

---

## PASO 3 — Activar el coach IA

1. Abre la app → ve a **Ajustes** (icono engranaje)
2. Entra en **console.anthropic.com** y crea una cuenta gratuita
3. Ve a **API Keys → Create Key**
4. Copia la clave y pégala en la app
5. Pulsa **Guardar API Key**
6. El coach IA está activo con todos tus datos

---

## PASO 4 — Conectar Strava

1. Ve a **strava.com/settings/api** (inicia sesión primero)
2. Crea una nueva app: nombre "Coach Pro", tipo "Data Importer"
3. Copia tu **Client ID** y **Client Secret**
4. En Coach Pro → Entrenos → Conectar → pega las claves
5. Autoriza el acceso cuando te redirija a Strava

---

## PASO 5 — Conectar Garmin

1. Ve a **developer.garmin.com/health-api**
2. Solicita acceso gratuito (tarda 1-2 días en aprobar)
3. Una vez aprobado, recibes tu **Consumer Key**
4. Pégala en Coach Pro → Entrenos → Conectar

---

## Notas

- Todos tus datos se guardan **solo en tu iPhone** (localStorage)
- La API key de Anthropic nunca sale de tu dispositivo
- La app funciona offline (sin coach IA, los datos siguen accesibles)
- Para actualizar la app, sube el nuevo `index.html` a GitHub y refresca en Safari
