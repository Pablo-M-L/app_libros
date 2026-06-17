# M5 — Frontend · Concepto
#concepto #frontend

---

## Conceptos clave

- **Tres fases en orden estricto:** (1) definir pantallas, (2) construir con datos mock, (3) conectar con APIs reales, (4) refinado visual. Mezclar fases genera más errores y es más difícil de depurar. El diseño visual siempre va al final.
- **App Router de Next.js:** cada carpeta dentro de `app/` es una ruta; `page.tsx` es la pantalla. Route Groups con paréntesis `(auth)` agrupan pantallas sin afectar las URLs.
- **Server Components vs Client Components:** por defecto son Server Components. Añadir `'use client'` solo cuando el componente usa hooks, eventos del usuario o APIs del navegador.
- **Gestión del token JWT:** si está en `localStorage`, leerlo directamente falla en la primera carga. El hook `useAuth` espera a que el componente esté montado antes de leer el token. Si está en cookie HttpOnly, el cliente no puede leerla — necesita un endpoint `/api/auth/me`.
- **El prefijo `Bearer` es obligatorio.** El middleware espera `Authorization: Bearer TOKEN`. Sin el prefijo el token es ignorado.
- **`window.location.href` vs `router.push`.** Para redirecciones post-login, `window.location.href` es más fiable porque fuerza una recarga completa y garantiza que el estado de autenticación se actualiza.
- **shadcn/ui genera `globals.css` incompatible con Tailwind 3** (usa `tw-animate-css`). Si ocurre, sustituir por una versión limpia con solo las directivas de Tailwind.
- **Iconos con Lucide React, nunca emojis** en pantallas de app — definirlo en `.cursorrules`.

---

## Decisiones de diseño

- Definir todas las pantallas necesarias (rutas, qué muestran, si requieren auth) antes de construir ninguna.
- Decidir el orden de construcción: de la puerta de entrada (login) hacia el interior (dashboard, listados, detalles).
- Decidir dónde vive el token: `localStorage` (más simple, hook `useAuth`) vs cookie HttpOnly (más seguro, endpoint `/api/auth/me` + cookie en el servidor).
- Para juegos: las pantallas de app (login, rankings, perfil) son componentes React estándar; el canvas de Phaser es un componente separado con importación dinámica (`ssr: false`).

---

## Patrones y comandos

**Estructura de carpetas:**
```
app/app/
├── (auth)/
│   ├── login/page.tsx
│   └── register/page.tsx
├── dashboard/page.tsx
├── [recurso]/
│   ├── page.tsx
│   └── [id]/page.tsx
└── layout.tsx
components/
├── ui/              ← componentes shadcn (generados automáticamente)
└── [nombre].tsx     ← componentes propios
```

**Formulario con React Hook Form + Zod:**
```typescript
'use client'
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const schema = z.object({
  email: z.string().email('Email inválido'),
  password: z.string().min(6, 'Mínimo 6 caracteres'),
})
type FormData = z.infer<typeof schema>

export function LoginForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<FormData>({
    resolver: zodResolver(schema)
  })
  const onSubmit = async (data: FormData) => { /* llamada a la API */ }
  return <form onSubmit={handleSubmit(onSubmit)}>...</form>
}
```

**Llamada a la API desde el cliente:**
```typescript
const res = await fetch('/api/[recurso]', {
  headers: { 'Authorization': `Bearer ${token}`, 'Content-Type': 'application/json' }
})
const data = await res.json()
if (!data.success) throw new Error(data.error)
```

**globals.css limpio para Tailwind 3 + shadcn:**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root { --background: ...; --foreground: ...; --radius: 0.5rem; }
}
```

**Instalar componentes shadcn:**
```bash
npx shadcn@latest add button card dialog input label badge toast
npm install lucide-react
npm install react-hook-form @hookform/resolvers
```

**Cookies HttpOnly — guardar token en el servidor:**
```typescript
// En route.ts de login
response.cookies.set('token', jwt, { httpOnly: true, secure: true, sameSite: 'lax' })
```

---

## Errores comunes

- Aplicar el refinado visual antes de que toda la funcionalidad esté verificada — obliga a retrabajar componentes.
- Construir dos pantallas en la misma sesión — una pantalla por sesión.
- El agente coloca `page.tsx` en `app/` en lugar de en `app/app/` — moverlos a mano antes de continuar.
- `jsonwebtoken` en lugar de `jose` en el middleware — falla en Edge Runtime.
- Token en `localStorage` cuando el middleware solo lee cookies — el token nunca llega al servidor.
- Formulario de login recarga la página — añadir `e?.preventDefault()` o usar `handleSubmit` de React Hook Form.
- shadcn instala `tw-animate-css` incompatible con Tailwind 3 — sustituir `globals.css` por versión limpia.
- Zod no aparece en `docs/architecture.md` aunque esté en `.cursorrules` — las tecnologías deben estar documentadas en ambos sitios.

---

## Checklist rápido

- [ ] Librerías instaladas al inicio: `lucide-react`, `shadcn/ui`, `react-hook-form`, `@hookform/resolvers`
- [ ] Todas las pantallas definidas (rutas, qué muestran, auth requerida) antes de construir ninguna
- [ ] Cada pantalla construida con datos mock primero, conectada a API después
- [ ] Pantallas construidas en orden: login → register → interior de la app
- [ ] Token JWT gestionado correctamente (hook `useAuth` o cookie HttpOnly)
- [ ] Formularios validando con Zod, errores mostrándose con toast (no `alert()`)
- [ ] Iconos usando Lucide, no emojis
- [ ] Flujo completo de usuario verificado de principio a fin
- [ ] Refinado visual aplicado como último paso
- [ ] Commit por cada pantalla o bloque funcional completado
- [ ] `docs/architecture.md` actualizado con pantallas y componentes creados
