# HidrApp — Arquitectura del proyecto

## Estilo arquitectónico

Arquitectura **cliente-servidor** con una SPA como cliente y una **API REST** como servidor, organizada en **capas**. La comunicación en tiempo real (WebSocket) está prevista como evolución y no forma parte de esta entrega.

```
┌──────────────────────┐        HTTPS / REST         ┌────────────────────────────┐
│  Frontend (SPA)      │ ◄─────────────────────────► │  Backend (Node + Express)  │
│  React + TypeScript  │                             │                            │
│  Leaflet (mapa)      │                             │  routes → controllers      │
│                      │                             │  → services → models       │
└──────────────────────┘                             └─────────────┬──────────────┘
                                                                   │ SQL
                                                     ┌─────────────▼──────────────┐
                                                     │ PostgreSQL + PostGIS       │
                                                     └────────────────────────────┘
```

Autenticación: el cliente envía un **JWT** en el encabezado `Authorization: Bearer`; un middleware lo valida y las operaciones de modificación verifican que el usuario sea el creador del recurso (403 en caso contrario).

## Capas del backend

| Capa | Responsabilidad |
|---|---|
| Rutas (`routes`) | Define los endpoints REST y los asocia a un controlador |
| Controladores (`controllers`) | Reciben la solicitud, validan datos de entrada y devuelven la respuesta |
| Servicios (`services`) | Contienen la lógica de negocio (por ejemplo, actualizar el estado vigente de un punto al recibir un reporte) |
| Modelos (`models`) | Acceso a datos: consultas SQL sobre PostgreSQL/PostGIS |

Cada módulo implementado (`auth`, `puntos`, `reportes`) replica esta organización dentro de su propia carpeta. El middleware de errores traduce las validaciones (zod) a 400 y las violaciones de restricciones de PostgreSQL a 409/400.

## Frontend

SPA basada en **componentes** de React, organizada por módulo funcional (`api`, `auth`, `mapa`). Se comunica con el backend por REST mediante un cliente HTTP único que adjunta el token de sesión. El mapa se dibuja con Leaflet sobre teselas de OpenStreetMap y la interfaz se adapta a pantallas de celular.

## Tecnologías definitivas

| Capa | Tecnología |
|---|---|
| Frontend | React + TypeScript + Vite |
| Mapas | Leaflet.js |
| Backend | Node.js + Express |
| Base de datos | PostgreSQL + PostGIS |
| Validación y seguridad | zod · JWT · bcrypt |
| Pruebas | node:test (backend, contra PostGIS real) · vitest (frontend) |
| Despliegue | Vercel (frontend) · Railway (backend) · Supabase (base de datos) |

## Justificación de decisiones técnicas

- **PostgreSQL + PostGIS (y no una base documental):** el sistema depende de consultas geoespaciales, como encontrar puntos a menos de 100 m del usuario. PostGIS las resuelve de forma nativa (`ST_DWithin`) y con índices espaciales (GIST).
- **Transacciones:** el alta de un reporte y la actualización del estado vigente del punto se hacen en una sola transacción con bloqueo de fila, para evitar inconsistencias ante reportes simultáneos.
- **Modelo relacional:** las entidades (usuarios, puntos, reportes, notificaciones) tienen relaciones claras y se benefician de claves foráneas y restricciones de integridad.
- **React + TypeScript + Vite:** tecnologías ya conocidas por el equipo; el tipado reduce errores y Vite agiliza el desarrollo.
- **Node.js + Express:** API REST simple, mismo lenguaje (TypeScript/JavaScript) que el frontend, lo que facilita el trabajo en equipo.
- **Leaflet.js:** librería de mapas gratuita, sin necesidad de API key paga.
- **Vercel + Railway + Supabase:** capas gratuitas suficientes para el proyecto académico; Supabase ofrece PostgreSQL con PostGIS.

## Evolución prevista (trabajo futuro)

- **Geolocalización y proximidad:** consulta de puntos cercanos con `ST_DWithin` sobre el índice GIST ya existente.
- **Tiempo real:** canal Socket.io para propagar cambios de estado a los clientes conectados.
- **Notificaciones:** alertas de proximidad mediante Web Notifications / PWA, registradas en la tabla `notificaciones` (ya incluida en el esquema).
