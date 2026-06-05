# ProfeSoft

Proyecto Astro con backend Express, Prisma y las dependencias solicitadas.

## Estructura del proyecto

- `src/`: frontend Astro
- `src/components/`: componentes reutilizables
- `src/layouts/`: layout principal
- `server/`: backend Express + Prisma

## Comandos

### Frontend

```bash
npm install
npm run dev
```

Abre el navegador en `http://localhost:4321`.

- Dashboard: `http://localhost:4321/`
- Login visual: `http://localhost:4321/login`

### Backend

```bash
cd server
npm install
npm run dev
```

Abre `http://localhost:4000/api/health` para verificar el backend.

## Funcionalidad añadida

- Integración de Tailwind CSS
- Endpoint de prueba en `server/index.js`
- Componente `HealthCheck` en el frontend que consulta el backend
- Configuración de ESLint y Prettier
- Prisma inicializado con `server/prisma/schema.prisma`

## Notas

- Si usas `server/index.js`, asegúrate de crear `server/.env` a partir de `server/.env.example`.
- El componente `HealthCheck` intenta conectarse al backend en `http://localhost:4000/api/health`.

## Dependencias principales

Frontend:
- Astro
- Tailwind CSS
- Axios
- SweetAlert2
- Chart.js
- Zod
- date-fns
- @tabler/icons
- @tanstack/table-core

Backend:
- Express
- CORS
- dotenv
- morgan
- multer
- jsonwebtoken
- bcryptjs
- pg
- exceljs
- puppeteer
- cloudinary
- Prisma

## Siguientes pasos recomendados

1. Añadir rutas de autenticación (`/api/auth`)
2. Configurar Prisma con PostgreSQL o Neon
3. Crear páginas de panel y tablas con TanStack Table
4. Integrar subida de archivos a Cloudinary
