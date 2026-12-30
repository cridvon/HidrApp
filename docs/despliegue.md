# HidrApp — Guía de despliegue

Orden: **1) Base de datos (Supabase) → 2) Backend (Railway) → 3) Frontend (Vercel) → 4) Ajustar CORS → 5) Verificar.**
Cada paso necesita un dato del anterior, por eso el orden importa.

> Las credenciales (cadena de conexión, `JWT_SECRET`) se cargan **solo** en el panel de cada plataforma. Nunca en el repositorio ni en el chat.

## 1. Base de datos — Supabase

1. Crear una cuenta en https://supabase.com y un proyecto nuevo (*New project*). Elegir región cercana (South America – São Paulo) y guardar la contraseña de la base.
2. Abrir **SQL Editor → New query**, pegar todo el contenido de `database/schema.sql` y ejecutar. Crea la extensión PostGIS, las tablas y los tipos de punto iniciales.
3. Verificar en **Table Editor** que existen `usuarios`, `tipos_punto` (con 3 filas), `puntos_interes`, `reportes_estado` y `notificaciones`.
4. Obtener la cadena de conexión: botón **Connect → Session pooler** (modo *Session*, puerto 5432). Reemplazar `[YOUR-PASSWORD]` por la contraseña. Se usa en el paso 2 como `DATABASE_URL`.

> Se usa el *Session pooler* porque la conexión directa de Supabase es solo IPv6 y muchas plataformas de hosting no la alcanzan.

## 2. Backend — Railway

1. Crear cuenta en https://railway.com e iniciar sesión con GitHub.
2. **New Project → Deploy from GitHub repo →** `cridvon/HidrApp`.
3. En el servicio creado, **Settings**:
   - **Root Directory:** `backend`
   - **Build Command:** `npm run build`
   - **Start Command:** `npm start`
4. En **Variables**, cargar:

   | Variable | Valor |
   |---|---|
   | `DATABASE_URL` | Cadena del Session pooler de Supabase (paso 1.4) |
   | `DATABASE_SSL` | `true` |
   | `JWT_SECRET` | Valor aleatorio largo (ver abajo) |
   | `NODE_ENV` | `production` |
   | `CORS_ORIGIN` | `*` por ahora; se ajusta en el paso 4 |

   Para generar el `JWT_SECRET`:
   ```bash
   node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
   ```
   Railway define `PORT` por su cuenta; no hay que cargarlo.
5. En **Settings → Networking → Generate Domain** para obtener la URL pública (ej. `https://hidrapp-production.up.railway.app`).
6. Probar en el navegador: `https://<tu-url>/api/health` debe responder `{"status":"ok"}` y `https://<tu-url>/api/tipos` debe listar Bebedero, Baño y Sombra.

> **Alternativa gratuita: Render.** *New → Web Service*, mismo repositorio, Root Directory `backend`, Build `npm install && npm run build`, Start `npm start`, y las mismas variables. En el plan gratuito el servicio se duerme tras 15 min sin uso y la primera petición tarda ~1 minuto: conviene "despertarlo" antes de grabar el video o de la defensa.

## 3. Frontend — Vercel

1. Crear cuenta en https://vercel.com con GitHub.
2. **Add New → Project →** importar `cridvon/HidrApp`.
3. Configurar:
   - **Root Directory:** `frontend`
   - **Framework Preset:** Vite (se detecta solo; build `npm run build`, salida `dist`)
4. En **Environment Variables** agregar:
   - `VITE_API_URL` = `https://<tu-url-del-backend>/api` (con `/api` al final y sin barra final)
5. **Deploy.** Vercel entrega una URL del tipo `https://hidrapp.vercel.app`.

> `VITE_API_URL` se incorpora al compilar. Si se cambia más tarde, hay que hacer **Redeploy**.

**Alternativa: Cloudflare Pages.** *Workers & Pages → Create → Pages → Connect to Git*, Root directory `frontend`, Build command `npm run build`, Output directory `dist`, y la misma variable `VITE_API_URL`.

## 4. Ajustar CORS

Volver a Railway → Variables y cambiar `CORS_ORIGIN` por la URL exacta del frontend, sin barra final:

```
CORS_ORIGIN=https://hidrapp.vercel.app
```

Si se usan varios orígenes (por ejemplo producción y *preview*), se separan con coma. Railway redespliega solo.

## 5. Verificación (checklist)

- [ ] `/api/health` responde `ok` desde la URL pública del backend.
- [ ] La URL del frontend abre el mapa (se ven las teselas de OpenStreetMap).
- [ ] Registro de un usuario nuevo y sesión iniciada ("Hola, …").
- [ ] Alta de un punto tocando el mapa; aparece el pin.
- [ ] Reporte "Roto" cambia el pin a rojo; al recargar la página se mantiene.
- [ ] Sin sesión se ven los puntos pero no se puede reportar ni eliminar.
- [ ] Los datos aparecen en **Supabase → Table Editor** (`usuarios`, `puntos_interes`, `reportes_estado`).
- [ ] Completar los enlaces en la sección *Despliegue* del `README.md`.

## Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| El front carga pero no hay datos y la consola muestra error de CORS | `CORS_ORIGIN` no coincide con la URL del front | Copiar la URL exacta, sin barra final |
| Las llamadas van a `/api` del propio dominio y devuelven 404 | Falta `VITE_API_URL` o no se redesplegó el front | Cargar la variable y hacer *Redeploy* |
| El backend no arranca: `Falta la variable de entorno JWT_SECRET` | Variable no cargada | Agregarla en Railway |
| `ENETUNREACH` / timeout al conectar a la base | Se usó la conexión directa (IPv6) | Usar la cadena del *Session pooler* |
| `SSL` o `no pg_hba.conf entry` | `DATABASE_SSL` ausente | Poner `DATABASE_SSL=true` |
| `type "geography" does not exist` | PostGIS quedó en el esquema `extensions` y el rol no lo ve | En el SQL Editor: `ALTER DATABASE postgres SET search_path TO "$user", public, extensions;` y redesplegar el backend |
| Primera petición muy lenta | Hosting gratuito dormido (Render) | Esperar o abrir `/api/health` antes de usar la app |
