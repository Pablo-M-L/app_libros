# M3 — Backend · Concepto
#concepto #backend

---

## Conceptos clave

- **Autenticación antes que rutas.** No crear endpoints de datos hasta tener el login funcionando. Construir rutas antes obliga a reescribirlas después.
- **JWT (JSON Web Token):** pase de acceso con fecha de caducidad (7 días habitual). Tres partes separadas por puntos: cabecera, payload y firma. La firma usa `JWT_SECRET`; si alguien manipula el token, la firma no coincide y el servidor lo rechaza.
- **bcrypt para contraseñas.** Nunca guardar contraseñas en texto plano. bcrypt las convierte en un hash irreversible. Al hacer login, compara la contraseña introducida con el hash sin descifrar.
- **`jose` en lugar de `jsonwebtoken`.** El middleware de Next.js corre en Edge Runtime, que no soporta módulos de Node.js. `jose` es compatible con Edge; `jsonwebtoken` no. Usar siempre `jose`.
- **Middleware — el guardián de rutas.** Intercepta todas las peticiones antes de que lleguen a la ruta. Las rutas públicas (login, register, `/api/auth`) se excluyen explícitamente.
- **Formato de respuesta estándar.** Todos los endpoints devuelven siempre el mismo formato:
  - Éxito: `{ success: true, data: { ... } }`
  - Error: `{ success: false, error: "Mensaje" }`
- **Zod para validación.** Valida datos de entrada antes de procesarlos. Evita que datos malformados lleguen a la base de datos.
- **Una sesión por tarea.** Autenticación en una sesión, cada endpoint en su propia sesión.

---

## Decisiones de diseño

- Decidir dónde guardar el token JWT: **`localStorage`** (accesible desde JS, vulnerable a XSS) vs. **cookie HttpOnly** (inaccesible desde JS, más seguro, requiere endpoint `/api/auth/me`).
- `JWT_SECRET` siempre desde `process.env`, nunca con fallback — si no existe, lanzar error explícito.
- Registro de usuario: decidir si crea solo el `User` o también un `Profile` asociado en la misma operación (en juegos, crear ambos en una transacción).
- En juegos: las rutas de puntuación (`/api/scores`) deben aceptar el token tanto de cookie como de header `Authorization: Bearer TOKEN`.

---

## Patrones y comandos

**Estructura de archivos:**
```
app/
├── lib/
│   ├── auth.ts       ← signJWT y verifyJWT con jose
│   ├── prisma.ts     ← instancia del cliente Prisma
│   └── response.ts   ← formato estándar de respuesta
├── app/api/
│   └── auth/
│       ├── register/route.ts
│       ├── login/route.ts
│       └── me/route.ts        ← si se usan cookies HttpOnly
└── middleware.ts               ← en la raíz de /app
```

**JWT sin fallback — patrón correcto:**
```typescript
if (!process.env.JWT_SECRET) {
  throw new Error('[ERROR_PROYECTO] JWT_SECRET no está configurado');
}
const secret = process.env.JWT_SECRET;
```

**Generar JWT_SECRET:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**Estructura de un endpoint:**
```typescript
export async function GET(request: NextRequest) {
  try {
    const data = await prisma.[modelo].findMany();
    return NextResponse.json({ success: true, data });
  } catch (error) {
    console.error('[ERROR_PROYECTO]', error);
    return NextResponse.json({ success: false, error: 'Error interno' }, { status: 500 });
  }
}
```

**Validación con Zod:**
```typescript
const schema = z.object({ email: z.string().email(), password: z.string().min(6).max(100) });
const result = schema.safeParse(await request.json());
if (!result.success) return NextResponse.json({ success: false, error: 'Datos inválidos' }, { status: 400 });
```

**Verificación con curl:**
```bash
# Registro
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"123456","name":"Test"}'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"123456"}'

# Ruta protegida sin token (debe devolver 401)
curl -X GET http://localhost:3000/api/[recurso]
```

**Patrones de rutas REST:**
| Ruta | Método | Para qué |
|---|---|---|
| `/api/[recurso]` | GET | Listar todos |
| `/api/[recurso]` | POST | Crear nuevo |
| `/api/[recurso]/[id]` | GET | Obtener uno |
| `/api/[recurso]/[id]` | PUT | Actualizar |
| `/api/[recurso]/[id]` | DELETE | Eliminar |

---

## Errores comunes

- Usar `jsonwebtoken` en lugar de `jose` — el middleware falla con "invalid token" en Edge Runtime.
- Guardar `JWT_SECRET` con fallback hardcodeado (`?? 'default'`) — vulnerabilidad crítica de seguridad.
- Colocar los archivos de rutas API en `app/` en lugar de en `app/app/api/` — la IA puede equivocarse con la estructura anidada; verificar ubicación.
- El formato `Authorization: Bearer TOKEN` es obligatorio — sin `Bearer` el middleware ignora el token.
- En Prisma 7: no instalar el adaptador `PrismaPg` — necesario para conectar con PostgreSQL. Si el agente instala Prisma 7, actualizar `STACK.md` para reflejar la realidad.
- No verificar cada endpoint con curl antes de pasar al siguiente — no acumular deuda de verificación.

---

## Checklist rápido

- [ ] `JWT_SECRET` generado y añadido a `.env`, `.env.example` (valor vacío) y Vercel
- [ ] Registro funcionando y verificado con curl
- [ ] Login devolviendo token JWT (tres partes separadas por puntos)
- [ ] La contraseña no aparece en la respuesta (bcrypt funcionando)
- [ ] Middleware protegiendo rutas: rutas sin token devuelven 401
- [ ] Endpoint `/api/auth/me` si se usan cookies HttpOnly
- [ ] Zod validando datos de entrada en todos los endpoints
- [ ] Todos los endpoints del proyecto implementados y verificados con curl
- [ ] Commit por cada bloque funcional completado
- [ ] `docs/architecture.md` actualizado con los archivos creados
