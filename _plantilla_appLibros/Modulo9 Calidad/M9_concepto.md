# M9 — Calidad · Concepto
#concepto #calidad

---

## Conceptos clave

- **El orden de bloques importa y no debe alterarse:** Limpieza → Refactorización → Seguridad → Actualizar archivos de contexto. No tiene sentido asegurar código que luego vas a refactorizar, ni actualizar la documentación antes de que el código esté limpio.
- **Deuda técnica:** logs de depuración olvidados, código duplicado, valores hardcodeados y validaciones ausentes. Este módulo es el momento de pagarla antes de publicar.
- **Análisis de seguridad con categorías específicas.** Una pregunta genérica ("analiza la seguridad") produce resultados vagos. Pedir análisis por categorías produce resultados accionables: validación, autorización, secretos, headers, rate limiting.
- **Rate limiting en memoria vs Redis.** El `Map` en memoria funciona con una sola instancia de servidor. En producción con escalado horizontal, cada instancia tiene su propio contador — permite más intentos de los previstos. La solución correcta para producción es Redis (Upstash).
- **Git como red de seguridad.** Commit del estado funcional antes de empezar el módulo. Si algo se rompe, hay dónde volver.
- **Mantener `console.error` con prefijo del proyecto.** Son errores reales. Eliminar solo los `console.log` temporales de depuración.
- **Revisar el contenido generado por la IA** antes de aplicarlo a documentación y archivos de contexto — puede introducir errores factuales (versiones incorrectas, nombres erróneos).
- **`npm run build` antes de hacer push.** El build de producción aplica ESLint estrictamente; detecta errores que en local no aparecen.

---

## Decisiones de diseño

- Decidir el alcance de las correcciones de seguridad: cuáles aplicar ahora vs. cuáles quedan para iteraciones futuras (ej. refresh tokens, CSP completo, sanitización de inputs).
- Para producción con múltiples instancias: planificar la migración de rate limiting en memoria a Redis (Upstash) si el proyecto escala.

---

## Patrones y comandos

**JWT sin fallback — patrón correcto:**
```typescript
// Incorrecto — vulnerabilidad crítica
const secret = process.env.JWT_SECRET ?? 'default_secret_change_me'

// Correcto — falla explícitamente
if (!process.env.JWT_SECRET) {
  throw new Error('[ERROR_PROYECTO] JWT_SECRET no está configurado')
}
const secret = process.env.JWT_SECRET
```

**Headers de seguridad en `next.config.mjs`:**
```javascript
async headers() {
  return [{
    source: '/(.*)',
    headers: [
      { key: 'X-Frame-Options', value: 'DENY' },
      { key: 'X-Content-Type-Options', value: 'nosniff' },
      { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
      { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
    ],
  }]
}
```

**Rate limiting en memoria:**
```typescript
// lib/ratelimit.ts
const attempts = new Map<string, { count: number; resetAt: number }>()

export function checkRateLimit(ip: string): boolean {
  const now = Date.now()
  const record = attempts.get(ip)
  if (!record || record.resetAt < now) {
    attempts.set(ip, { count: 1, resetAt: now + 15 * 60 * 1000 })
    return true
  }
  if (record.count >= 5) return false
  record.count++
  return true
}
```

**Rate limiting para producción escalable:**
```bash
npm install @upstash/ratelimit @upstash/redis
```

**Git — comandos de recuperación:**
```bash
git log --oneline                              # ver historial
git checkout COMMIT -- ruta/al/archivo.ts     # recuperar un archivo concreto
git revert HEAD                                # deshacer último commit (seguro, no borra historial)
git reset --hard COMMIT                        # ⚠️ drástico, borra commits posteriores
```

**Validación Zod en APIs (con límites):**
```typescript
const schema = z.object({
  points: z.number().int().positive().max(999999),
  board: z.enum(['COSMOS', 'HAUNTED', 'CYBER']),
})
```

**Prompt de análisis de seguridad por categorías:**
```
Analiza el proyecto en busca de vulnerabilidades. Revisa:
1. Gestión de secretos: JWT_SECRET sin fallback, variables de entorno
2. Validación: endpoints sin Zod, campos sin límites
3. Autorización: rutas sin protección de middleware
4. Headers: headers de seguridad HTTP ausentes
5. Rate limiting: endpoints de autenticación sin protección
Para cada problema: archivo, severidad (crítico/alto/medio) y solución concreta.
```

---

## Errores comunes

- Asegurar código antes de refactorizar — el orden de bloques importa.
- Eliminar `console.error` junto con `console.log` — los errores con prefijo del proyecto son reales y deben mantenerse.
- Aplicar el CHANGELOG generado por la IA sin revisar — puede contener errores factuales (versiones incorrectas, nombres equivocados).
- Rate limiting en memoria en producción con múltiples instancias — cada instancia tiene su propio contador; usar Redis para producción escalable.
- Hacer `git reset --hard` sin verificar que hay commits recientes del estado funcional.
- No ejecutar `npm run build` antes de push — ESLint en producción es más estricto que en desarrollo.
- Variables declaradas pero no usadas (`_error` si debe declararse pero no usarse) — renombrar con prefijo `_`.

---

## Checklist rápido

**Limpieza:**
- [ ] Commit del estado funcional antes de empezar
- [ ] `console.log` de depuración eliminados (mantener `console.error` con prefijo)
- [ ] Código comentado o muerto eliminado
- [ ] Imports no usados eliminados

**Refactorización:**
- [ ] Código duplicado extraído a funciones o métodos compartidos
- [ ] Valores hardcodeados centralizados en constantes
- [ ] `npm run build` sin errores de ESLint o TypeScript

**Seguridad:**
- [ ] JWT sin fallback inseguro
- [ ] Todos los endpoints validando con Zod (con límites en campos numéricos)
- [ ] Rutas protegidas devuelven 401 sin token
- [ ] Headers de seguridad configurados en `next.config.mjs`
- [ ] Rate limiting en endpoints de autenticación (login/register)

**Accesibilidad y rendimiento:**
- [ ] Imágenes con `alt` descriptivo
- [ ] Contraste de color suficiente (ratio mínimo 4.5:1)
- [ ] Navegación posible con teclado (Tab + Enter)
- [ ] Botones e inputs con `aria-label` si no tienen texto visible
- [ ] Lighthouse Performance > 90 y Accessibility > 90 en producción

**Archivos de contexto:**
- [ ] `docs/architecture.md` con versiones reales del stack (de `package.json`) y estructura real del proyecto
- [ ] `CHANGELOG.md` con resumen completo de todos los módulos
- [ ] Todo el contenido generado por la IA revisado antes de aplicar
