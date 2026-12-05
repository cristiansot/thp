# THP Web Site 2.0

Sitio web de **Total Home Propiedades**: corredora de propiedades con catálogo de casas,
departamentos, oficinas y parcelas en venta y arriendo.

El proyecto es un sitio **SPA** cuyo catálogo se alimenta en tiempo real desde la API de
**MercadoLibre**. Incluye filtros, vista de mapa, formulario de contacto protegido con
captcha y notificaciones por correo cuando cambia el estado de una propiedad.

---

## 🧱 Stack

**Frontend (`client/`)**
- React 19 + Vite 6
- React Bootstrap 5
- Axios
- Leaflet / React Leaflet (mapa)
- Framer Motion (animaciones)
- Formik + Yup (formulario de contacto)
- `@marsidev/react-turnstile` (Cloudflare Turnstile)

**Backend (`server/`)**
- Node.js 20 + Express 5 (ES Modules)
- Axios
- Nodemailer (SMTP)
- Helmet + CORS

**Integraciones externas**
- API de MercadoLibre (OAuth 2.0)
- Cloudflare Turnstile (captcha)
- API del CMF (valor de la UF)
- SMTP (correos del formulario y notificaciones)

**Infraestructura**
- Frontend: AWS Amplify
- Backend: AWS Elastic Beanstalk (`api.thp.cl`)

> No hay base de datos. Los tokens OAuth y el estado de las propiedades se guardan en
> archivos JSON dentro de `server/`.

---

## ⚙️ Requisitos

- Node.js **20.x**
- npm

---

## 🚀 Instalación

```bash
git clone git@github.com:cristiansot/thp.git
cd thp
```

Instalar dependencias del backend y del frontend:

```bash
cd server && npm install
cd ../client && npm install
```

---

## 🔐 Variables de entorno

El proyecto usa un único archivo **`.env` en la raíz** del repositorio
(no se versiona, está en `.gitignore`).

### Backend

| Variable | Descripción |
| --- | --- |
| `ML_CLIENT_ID` | Client ID de la aplicación de MercadoLibre |
| `ML_CLIENT_SECRET` | Client Secret de MercadoLibre |
| `ML_REDIRECT_URI` | URL de callback OAuth (ej. `https://api.thp.cl/oauth/callback`) |
| `USER_ID` | ID del vendedor en MercadoLibre |
| `PORT` | Puerto del servidor (por defecto `3001`) |
| `NODE_ENV` | `development` o `production` |
| `FRONTEND_URL` | URL del frontend |
| `EMAIL_HOST` | Host SMTP |
| `EMAIL_PORT` | Puerto SMTP |
| `EMAIL_USER` | Usuario SMTP |
| `EMAIL_PASSWORD` | Contraseña SMTP |
| `EMAIL_FROM` | Remitente de los correos |
| `EMAIL_TO` | Destinatario de los correos |
| `TURNSTILE_SECRET_KEY` | Secret key de Cloudflare Turnstile |

### Frontend

| Variable | Descripción |
| --- | --- |
| `VITE_BACKEND_URL` | URL base del backend (ej. `https://api.thp.cl`) |
| `VITE_TURNSTILE_SITE_KEY` | Site key pública de Turnstile |
| `VITE_CMF_API_KEY` | API key de la CMF para el valor de la UF |

> ⚠️ **Importante:** `dotenv` busca el `.env` en el directorio desde el que se ejecuta el
> proceso. Si el archivo está en la raíz, inicia el backend desde la raíz
> (`node server/index.js`) o copia el `.env` a `server/`.
> En producción (Elastic Beanstalk) las variables se configuran en la consola del entorno.

---

## ▶️ Ejecución local

**Backend** (desde la raíz, para que cargue el `.env`):

```bash
node server/index.js
```

o, si tienes el `.env` dentro de `server/`:

```bash
cd server
node index.js        # o: npm run dev (nodemon)
```

**Frontend:**

```bash
cd client
npm run dev
```

El frontend corre en `http://localhost:10000` y hace proxy de `/api` hacia
`https://api.thp.cl`. Para apuntar a un backend local, define
`VITE_BACKEND_URL=http://localhost:3001`.

### Scripts

| Ubicación | Comando | Descripción |
| --- | --- | --- |
| `server` | `npm start` | Inicia el backend |
| `server` | `npm run dev` | Inicia con nodemon |
| `client` | `npm run dev` | Servidor de desarrollo Vite |
| `client` | `npm run build` | Build de producción |
| `client` | `npm run preview` | Previsualiza el build |
| `client` | `npm run lint` | ESLint |

---

## 🗂️ Estructura

```text
thp/
├── client/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   │   ├── css/                # Estilos por componente
│   │   │   └── img/
│   │   │       ├── carousel/
│   │   │       └── icons/
│   │   ├── components/
│   │   │   ├── Carousel.jsx
│   │   │   ├── ContainerCards.jsx
│   │   │   ├── Filters.jsx
│   │   │   ├── Footer.jsx          # Formulario de contacto + Turnstile
│   │   │   ├── MapView.jsx
│   │   │   ├── NavBar.jsx          # Incluye valor de la UF
│   │   │   ├── PropertyCard.jsx
│   │   │   ├── ProtectedRoute.jsx
│   │   │   ├── SeoSection.jsx
│   │   │   └── Whatsapp.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── App.css
│   │   └── index.css
│   ├── index.html
│   ├── vite.config.js
│   ├── amplify.yml                 # Config de build en AWS Amplify
│   └── package.json
│
├── server/
│   ├── data/
│   │   └── propertyStatus.json     # Estado previo de propiedades (generado)
│   ├── oauth/
│   │   ├── login.js                # Redirige a MercadoLibre
│   │   ├── callback.js             # Guarda access/refresh token
│   │   └── tokenStorage.js         # Lee/escribe tokens.json
│   ├── routes/
│   │   ├── auth.js                 # /oauth/check
│   │   ├── contact.js              # /api/contact (Turnstile + honeypot)
│   │   └── properties.js           # /api/properties/detailed
│   ├── services/
│   │   ├── authManager.js          # Valida y refresca tokens
│   │   ├── mail.js                 # Envío de correos
│   │   ├── propertyStatusStore.js
│   │   └── turnstile.js
│   ├── scraping/
│   │   └── priceChecker.js         # Scraper de precios (actualmente comentado)
│   ├── index.js                    # Entry point del servidor
│   ├── Procfile                    # `web: npm start` (Elastic Beanstalk)
│   └── package.json
│
├── .env                            # Variables de entorno (no versionado)
├── package.json
└── README.md
```

---

## 🔌 API del backend

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/health` | Health check |
| `GET` | `/test` | Prueba simple (`Test OK`) |
| `GET` | `/api/properties` | IDs de propiedades del vendedor en MercadoLibre |
| `GET` | `/api/properties/detailed` | Propiedades activas con detalle completo |
| `POST` | `/api/contact` | Formulario de contacto (requiere token Turnstile) |
| `GET` | `/oauth/login` | Inicia el flujo OAuth con MercadoLibre |
| `GET` | `/oauth/callback` | Callback OAuth: guarda los tokens |
| `GET` | `/oauth/check` | Verifica si hay tokens guardados |

### Flujo de propiedades

1. `GET /api/properties/detailed` obtiene un access token válido (lo refresca si expiró).
2. Consulta los ítems del vendedor y luego el detalle de cada uno.
3. Mapea atributos: dormitorios, baños, superficie, geolocalización, operación, etc.
4. Compara el estado con `data/propertyStatus.json` y envía un correo si cambió.
5. Devuelve únicamente las propiedades con estado `active` (orden invertido).

### Formulario de contacto

- El frontend exige completar el captcha antes de habilitar el envío.
- El backend verifica el token con Cloudflare, descarta bots por honeypot (`website`),
  valida campos y patrones anti-spam, y envía el correo por SMTP.

---

## ☁️ Despliegue

**Frontend — AWS Amplify**

`client/amplify.yml` define el build:

- Node 20
- `npm ci`
- `npm run build`
- artefacto: `dist/`

**Backend — AWS Elastic Beanstalk**

- `server/Procfile`: `web: npm start`
- Variables de entorno configuradas en el entorno de Elastic Beanstalk.
- CORS habilitado para `thp.cl`, `www.thp.cl`, `api.thp.cl`, la URL de Amplify y localhost.

---

## 📝 Notas

- `server/scraping/priceChecker.js` está comentado en su totalidad (scraper de precios no activo).
- El estado y los tokens se guardan en JSON: en Elastic Beanstalk el sistema de archivos es
  efímero, por lo que un redeploy puede borrarlos.
- `ProtectedRoute.jsx`, `amplify_outputs.json` y dependencias de Amplify Gen2 no se usan
  actualmente en el flujo principal.
- La ruta `/oauth/check` y el callback muestran información de los tokens; conviene revisarlo
  antes de exponer el backend públicamente.
