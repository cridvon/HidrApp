# HidrApp 💧

Red colaborativa de puntos de hidratación y servicios urbanos para runners, ciclistas y personas que entrenan al aire libre.

**Proyecto Final — Tecnicatura Universitaria en Programación a Distancia (TUPaD), UTN**

## Integrantes

- Chiavón Cristian
- Chiavón Facundo

## Docente tutor

Juan Ignacio Schiavonni

## Problemática

Quienes entrenan al aire libre no cuentan con información centralizada y en tiempo real sobre bebederos, baños accesibles, zonas de sombra y tipo de superficie en su recorrido, lo que dificulta planificar entrenamientos largos, especialmente en días de calor.

## Solución

Plataforma web colaborativa donde la comunidad mapea y mantiene actualizado el estado de puntos de hidratación y servicios urbanos. Los usuarios cargan puntos y reportan si un punto "funciona" o está "roto", generando un mapa confiable que refleja el último reporte de cada punto.

## Alcance

**Implementado en esta entrega (núcleo del MVP):**

- [x] Registro e inicio de sesión (JWT)
- [x] Mapa interactivo (Leaflet / OpenStreetMap) con filtros por tipo, estado y superficie
- [x] Alta, edición y baja de puntos (bebedero, baño, sombra) con ubicación, superficie y sombra
- [x] Estado colaborativo del punto (activo / roto) mediante reportes, con historial
- [x] Control de permisos: solo el creador edita o elimina su punto
- [x] Tests automáticos del backend (contra PostGIS real) y del cliente de la API

**Trabajo futuro (fuera de esta entrega):**

- Geolocalización y notificación de proximidad (consultas `ST_DWithin` + Web Notifications / PWA)
- Actualización en tiempo real del estado (Socket.io)
- Alertas por voz y geofencing avanzado

> La base de datos ya contempla la tabla `notificaciones` y el índice espacial GIST para incorporar estas funciones sin cambiar el modelo.

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | React + TypeScript + Vite |
| Mapas | Leaflet.js |
| Backend | Node.js + Express |
| Base de datos | PostgreSQL + PostGIS |
| Validación / Auth | zod · JWT · bcrypt |
| Tests | node:test (backend) · vitest (frontend) |
| Plataforma | Vercel (front) · Railway (back) · Supabase (BD) |

## Modelo de datos

Base relacional en PostgreSQL + PostGIS (ver diagrama ER completo en `docs/`):

| Entidad | Propósito |
|---|---|
| `usuarios` | Personas registradas que cargan puntos y reportan estados |
| `tipos_punto` | Catálogo de categorías (bebedero, baño, zona de sombra) |
| `puntos_interes` | Entidad central: ubicación geográfica, superficie, sombra, estado |
| `reportes_estado` | Historial colaborativo de reportes sobre el estado de un punto |
| `notificaciones` | Registro de alertas de proximidad (reservada para trabajo futuro) |

## Módulos

| Módulo | Descripción | Estado |
|---|---|---|
| Autenticación y Usuarios | Registro, login y gestión de sesión | Implementado |
| Gestión de Puntos de Interés | ABM de puntos y consulta por tipo/zona | Implementado |
| Mapa Interactivo | Visualización de puntos sobre mapa (Leaflet) | Implementado |
| Reportes Colaborativos | Carga de reportes de estado por la comunidad | Implementado |
| Geolocalización y Proximidad | Consultas espaciales (PostGIS `ST_DWithin`) | Trabajo futuro |
| Tiempo Real | Propagación en vivo de cambios (Socket.io) | Trabajo futuro |
| Notificaciones | Alertas de proximidad al usuario | Trabajo futuro |

## Estructura del repositorio

```
HidrApp/
├── backend/
│   ├── src/
│   │   ├── auth/          # registro, login, perfil
│   │   ├── puntos/        # ABM de puntos de interés
│   │   ├── reportes/      # reportes de estado
│   │   ├── middleware/    # autenticación y manejo de errores
│   │   └── app.ts, server.ts, db.ts, config.ts
│   └── tests/             # tests de integración de la API
├── frontend/
│   └── src/
│       ├── api/           # cliente HTTP
│       ├── auth/          # sesión y diálogo de acceso
│       └── mapa/          # mapa, alta de puntos, detalle y reportes
├── database/
│   └── schema.sql         # Esquema PostgreSQL + PostGIS (DDL + datos iniciales)
├── docs/
│   ├── arquitectura.md    # Arquitectura, tecnologías y justificación
│   ├── despliegue.md      # Guía de despliegue (Supabase, Railway, Vercel)
│   ├── er_hidrapp.png     # Diagrama entidad-relación
│   └── modulos.md         # Listado de módulos con prioridad y estado
└── README.md
```

## Repositorio

https://github.com/cridvon/HidrApp

## Despliegue

| Parte | Plataforma | Enlace |
|---|---|---|
| Frontend | Vercel | _(completar al desplegar)_ |
| Backend (API) | Railway | _(completar al desplegar)_ |
| Base de datos | Supabase (PostgreSQL + PostGIS) | — |

Paso a paso en [`docs/despliegue.md`](docs/despliegue.md). Variables de entorno: `backend/.env.example` y `frontend/.env.example`.

## Cómo correrlo en local

Requisitos: Node.js 20+ y PostgreSQL 15+ con PostGIS (local o Supabase).

```bash
# 1. Base de datos
createdb hidrapp
psql -d hidrapp -f database/schema.sql

# 2. Backend (http://localhost:3000/api)
cd backend
cp .env.example .env      # completar DATABASE_URL y JWT_SECRET
npm install
npm run dev

# 3. Frontend (http://localhost:5173)
cd ../frontend
npm install
npm run dev
```

Tests: `npm test` en `backend/` (requiere `TEST_DATABASE_URL`; vacía las tablas) y en `frontend/`.
Detalle de endpoints en `backend/README.md`.

## Entregables

- Informe final: _(completar)_
- Video demostrativo: _(completar)_

## Licencia

Proyecto académico — TUPaD, UTN. Uso educativo.
