# HidrApp — Listado de módulos

Los módulos se corresponden con el alcance del MVP. Los de prioridad *Alta* conforman el núcleo implementado en la entrega final; el resto queda documentado como trabajo futuro.

| Módulo | Descripción | Prioridad | Estado |
|---|---|---|---|
| Autenticación y Usuarios | Registro e inicio de sesión de usuarios; gestión de sesión. | Alta | Implementado |
| Gestión de Puntos de Interés | ABM de puntos: alta, edición, baja y consulta por tipo/zona. | Alta | Implementado |
| Mapa Interactivo | Visualización de puntos sobre mapa, filtros por tipo, estado y superficie. | Alta | Implementado |
| Reportes Colaborativos | Carga de reportes de estado por la comunidad y actualización del estado vigente del punto. | Alta | Implementado |
| Geolocalización y Proximidad | Cálculo de puntos cercanos a la posición del usuario mediante consultas espaciales. | Media | Trabajo futuro |
| Tiempo Real | Propagación en vivo de cambios de estado a todos los clientes conectados. | Media | Trabajo futuro |
| Notificaciones | Alertas al usuario cuando se aproxima a un punto de interés. | Baja | Trabajo futuro |

**Criterio de prioridad:** *Alta* = núcleo sin el cual la app no funciona; *Media* = diferencial del producto, se implementa una vez estable el núcleo; *Baja* = mejora que depende de módulos anteriores.

## Componentes técnicos por módulo

| Módulo | Componentes |
|---|---|
| Autenticación y Usuarios | Express + JWT + bcrypt, tabla `usuarios` |
| Gestión de Puntos de Interés | API REST, tabla `puntos_interes` |
| Mapa Interactivo | React + Leaflet.js |
| Reportes Colaborativos | API REST (transacción con bloqueo de fila), tabla `reportes_estado` |
| Geolocalización y Proximidad | PostGIS (`ST_DWithin`) — futuro |
| Tiempo Real | Socket.io — futuro |
| Notificaciones | Web Notifications API, tabla `notificaciones` — futuro |

## Decisiones de implementación

- **Baja de puntos:** se realiza como eliminación física (`DELETE`); sus reportes se eliminan en cascada. La historia de un punto no se conserva una vez eliminado.
- **Estado vigente:** cada reporte actualiza `puntos_interes.estado_actual` dentro de la misma transacción, bloqueando la fila del punto (`SELECT ... FOR UPDATE`) para que reportes simultáneos no dejen un estado inconsistente.

## Ubicación en el repositorio

```
backend/src/
  ├── auth/       (Autenticación y Usuarios)
  ├── puntos/     (Gestión de Puntos de Interés)
  └── reportes/   (Reportes Colaborativos)

frontend/src/
  ├── api/        (cliente HTTP)
  ├── auth/       (Autenticación y Usuarios)
  └── mapa/       (Mapa Interactivo, alta de puntos y reportes)
```

Las carpetas de los módulos futuros (`geolocalizacion`, `notificaciones`, `realtime`) se crearán al implementarlos.
