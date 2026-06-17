# M10 — Deploy · Concepto
#concepto #deploy

---

## Conceptos clave

- **`npm run build` siempre antes del primer push.** El build de producción aplica ESLint estrictamente. Variables no usadas, imports innecesarios y errores de TypeScript que en local se ignoran rompen el deploy. Si falla en local, fallará en Vercel.
- **Las variables de entorno no viajan a Vercel.** El `.env` local no se sube a GitHub. Hay que añadirlas manualmente en el panel de Vercel (Settings → Environment Variables).
- **Root Directory en Vercel: `app`.** El proyecto Next.js vive en `app/`, no en la raíz. Sin esta configuración Vercel no encuentra `package.json` y el build falla.
- **El botón de redeploy puede no funcionar** en el plan gratuito de Vercel. La solución es hacer un commit y push a GitHub para disparar el deploy automáticamente.
- **Smoke test en producción, no en local.** Verificar el flujo completo de usuario en la URL de Vercel antes de dar el módulo por cerrado.
- **Datos maestros del sistema** (ej. catálogo de logros) se insertan directamente en la BD con SQL — no son datos de usuario, son configuraciones del sistema que deben existir desde el inicio.
- **Las apps en Vercel son públicas pero no indexadas.** Cualquiera con la URL puede acceder; nadie la encontrará en buscadores. Password Protection solo en planes de pago.

---

## Decisiones de diseño

- Configurar Root Directory correctamente en Vercel antes del primer deploy.
- Decidir qué variables de entorno son mínimas para el deploy: `DATABASE_URL` y `JWT_SECRET` son obligatorias; otras (claves de servicios externos) se añaden cuando se necesiten.
- Para juegos: decidir si insertar el catálogo de logros como seed en este módulo o en un módulo posterior.

---

## Patrones y comandos

**Configuración de Vercel:**
1. vercel.com → Add New Project → importar repositorio
2. Build & Development Settings:
   - Framework Preset: Next.js
   - Root Directory: `app`
3. Environment Variables: añadir `DATABASE_URL` y `JWT_SECRET`
4. Deploy

**Variables mínimas para cualquier proyecto:**
| Variable | Para qué |
|---|---|
| `DATABASE_URL` | Conexión a la base de datos (Neon) |
| `JWT_SECRET` | Firmar y verificar tokens JWT |

**Smoke test mínimo (verificar en la URL de producción):**
- [ ] La URL carga sin error
- [ ] Registro de usuario nuevo funciona
- [ ] Login con credenciales creadas funciona
- [ ] Pantalla principal carga con datos reales
- [ ] Una acción principal funciona
- [ ] Cierre de sesión funciona
- [ ] Rutas protegidas redirigen al login sin token

**Para juegos — smoke test adicional:**
- [ ] Login → partida completa → game over → puntuación guardada → rankings actualizados → perfil con datos correctos

**Verificar rutas protegidas en producción:**
```bash
curl -X GET https://tu-proyecto.vercel.app/api/[recurso]
# Respuesta esperada: {"success":false,"error":"Authentication required"}
```

**Ver logs en Vercel si el deploy falla:**
Panel de Vercel → Deployments → deploy más reciente → Functions → seleccionar la función → logs con error exacto

**Errores comunes de ESLint en producción:**
```
// Variable no usada → renombrar con prefijo _
const [_error, setError] = useState()
// Import no usado → eliminar el import
```

**Seed de datos maestros (ej. logros) en Neon:**
```sql
INSERT INTO "Achievement" (id, name, description, icon) VALUES
(gen_random_uuid(), 'Primera partida', 'Juega tu primera partida', '🎮'),
(gen_random_uuid(), 'Explorador', 'Juega en todos los tableros', '🗺️');
```

**Comandos de referencia:**
```bash
cd app && npm run build        # verificar antes de push
git push origin main           # disparar deploy automático
curl -X GET https://[url]/api/[ruta]  # verificar ruta protegida en producción
```

---

## Errores comunes

- No ejecutar `npm run build` en local antes del push — el deploy fallará por errores que en local no aparecen.
- No configurar Root Directory en Vercel — Vercel no encontrará `package.json` y el build fallará.
- Olvidar añadir las variables de entorno en Vercel (`DATABASE_URL`, `JWT_SECRET`) — la app arranca pero no puede conectar con la BD ni generar tokens.
- Hacer el smoke test en localhost en lugar de en la URL de producción — el entorno de producción puede tener diferencias.
- Variables declaradas pero no usadas rompen el build — ESLint en producción es más estricto. Prefijo `_` para variables que deben declararse pero no usarse.
- El botón de redeploy en Vercel no funciona en plan gratuito — hacer commit y push para disparar el deploy.

---

## Checklist rápido

- [ ] `npm run build` en local sin errores antes del primer push
- [ ] Repositorio GitHub actualizado con todos los cambios del proyecto
- [ ] Vercel configurado: Root Directory `app`, Framework Next.js
- [ ] Variables de entorno añadidas en Vercel: `DATABASE_URL` y `JWT_SECRET`
- [ ] Primer deploy en verde en el panel de Vercel
- [ ] Smoke test completo en la URL de producción: registro → login → acción principal → cierre de sesión
- [ ] Rutas protegidas devuelven 401 en producción (verificado con curl)
- [ ] Preview Deployment verificado en al menos una PR antes de mergear a main
- [ ] Datos maestros del sistema insertados en BD si es necesario
- [ ] Commit: `chore: deploy inicial en Vercel verificado`
