# M2 — Infraestructura · Concepto
#concepto #infraestructura

---

## Conceptos clave

- **Los tres servicios:** GitHub (repositorio remoto), Neon (PostgreSQL serverless en la nube), Vercel (deploy automático en cada push a main).
- **Credenciales nunca en el código.** Viven en `app/.env` que no se sube a GitHub. Se documenta con `app/.env.example` (keys vacías) que sí va a GitHub.
- **Prisma como ORM.** Traduce TypeScript a SQL sin escribir SQL directamente. En este módulo se instala y verifica la conexión; los modelos se definen en M4.
- **Prisma 6/7 — diferencia clave:** en versiones anteriores la `DATABASE_URL` iba en `schema.prisma`. En Prisma 6+ va en `prisma.config.ts`. Si el agente genera `prisma.config.ts`, la URL va ahí.
- **El proyecto Next.js vive en `app/`** dentro de la raíz, no en la raíz misma. Los archivos de contexto quedan en la raíz. Si la IA crea el proyecto en la raíz, revertir al commit anterior antes de continuar.
- **Vercel y Root Directory.** Al importar el repositorio en Vercel, configurar Root Directory como `app` — sin esto el build falla porque no encuentra `package.json`.
- **Neon es serverless:** solo se activa cuando la app necesita datos, lo que lo hace gratuito para proyectos pequeños.

---

## Decisiones de diseño

- Usar Neon como BD en la nube desde el inicio (no Docker local) — simplifica el entorno y elimina problemas de arquitectura ARM en MacBook M2.
- Decidir si Vercel se configura en este módulo o se pospone (en el curso de webapp se pospuso al M5; en el de juego se configuró aquí).
- Un solo `.env` activo: el de `app/` — borrar el de la raíz si Prisma lo crea.
- La estructura interna de carpetas de `app/` se completa en `ARCHITECTURE.md` cuando el proyecto está creado, no antes.

---

## Patrones y comandos

**Estructura al cerrar este módulo:**
```
nombre-proyecto/
├── AGENTS.md
├── CLAUDE.md
├── .cursorrules
├── CHANGELOG.md
│
├── docs/
│   ├── requirements.md
│   ├── architecture.md     ← actualizar con estructura real de app/ al terminar M2
│   ├── coding-standards.md
│   ├── api.md
│   └── deployment.md
│
└── app/                     ← proyecto Next.js
    ├── prisma/
    │   └── schema.prisma
    ├── prisma.config.ts     ← conexión Neon (Prisma 6+)
    ├── .env                 ← credenciales reales (NUNCA a GitHub)
    ├── .env.example         ← keys vacías (SIEMPRE a GitHub)
    └── .gitignore
```

**Crear proyecto Next.js (prompt seguro):**
```
Lee ARCHITECTURE.md antes de continuar. El proyecto Next.js debe
crearse dentro de una subcarpeta llamada app/ dentro de la raíz.
Confirma que has entendido la estructura antes de ejecutar nada.
```
Solo después de la confirmación ejecutar la creación.

**Instalación y verificación de Prisma:**
```bash
cd app
npm install prisma @prisma/client
npx prisma init
npx prisma db push
```
Respuesta esperada: `The database is already in sync with the Prisma schema.`

**`prisma.config.ts` (Prisma 6+):**
```typescript
import "dotenv/config";
import { defineConfig } from 'prisma/config';

export default defineConfig({
  datasource: {
    url: process.env.DATABASE_URL,
  },
});
```

**Comandos de referencia:**
| Acción | Comando |
|---|---|
| Arrancar app en local | `cd app && npm run dev` |
| Instalar Prisma | `npm install prisma @prisma/client` |
| Inicializar Prisma | `npx prisma init` |
| Verificar conexión con Neon | `npx prisma db push` |
| Limpiar caché npm | `npm cache clean --force` |

---

## Errores comunes

- El agente crea el proyecto Next.js en la raíz en lugar de en `app/` — revertir al commit anterior y usar el prompt que pide confirmación previa.
- `.env` no está en `.gitignore` — verificar antes del primer push. Si las credenciales se suben, regenerarlas inmediatamente.
- No crear `.env.example` — documentar las keys vacías es obligatorio para que otros sepan qué variables configurar.
- Prisma genera su propia `DATABASE_URL` en `.env` al inicializarse — borrarla y dejar solo la de Neon.
- En Prisma 6+: poner la URL en `schema.prisma` en lugar de en `prisma.config.ts` — la extensión de Prisma mostrará un aviso.
- El botón de redeploy en Vercel puede no funcionar en plan gratuito — hacer un commit y push para disparar el deploy automáticamente.
- Olvidar añadir `DATABASE_URL` y `JWT_SECRET` en las variables de entorno de Vercel.

---

## Checklist rápido

- [ ] Cuenta Neon creada y proyecto configurado (región: Europe West)
- [ ] Connection string guardada en `app/.env`
- [ ] `.env` excluido en `app/.gitignore`
- [ ] `.env.example` creado con keys vacías
- [ ] Proyecto Next.js creado dentro de `app/` (no en la raíz)
- [ ] Prisma instalado y conexión con Neon verificada (`npx prisma db push`)
- [ ] App Next.js arrancando en local (`http://localhost:3000`)
- [ ] Push a GitHub con todos los cambios
- [ ] Vercel configurado: Root Directory `app`, Framework Next.js
- [ ] Variables de entorno añadidas en Vercel
- [ ] Primer deploy en verde en el panel de Vercel
- [ ] `docs/architecture.md` actualizado con la estructura real del proyecto
