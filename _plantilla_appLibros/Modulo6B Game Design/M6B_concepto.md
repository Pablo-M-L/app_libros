# M6B — Game Design · Concepto
#concepto #gamedesign

---

## Conceptos clave

- **`GAMEDESIGN.md` es el archivo de contexto más importante de un proyecto de juego.** Sin valores físicos concretos la IA inventa números diferentes en cada sesión. Con él, todas las sesiones parten de la misma base.
- **Durante la partida no hay llamadas al servidor.** Toda la lógica (física, colisiones, puntuación) ocurre en el motor del cliente. Solo al terminar la partida se llama al backend para guardar el resultado.
- **Catálogo de logros vs. logros de usuario:** `Achievement` es el catálogo del sistema (datos fijos, no del usuario). `UserAchievement` son los logros desbloqueados por cada jugador. La lógica de desbloqueo va en el endpoint de puntuación, no en el cliente.
- **Rankings sin tabla propia.** Los rankings se calculan con queries sobre la tabla de puntuaciones — no necesitan tabla dedicada.
- **Pantallas de app (login, rankings, perfil) son React/Next.js estándar.** El canvas del juego es Phaser. Son dos capas visuales con implementaciones diferentes.
- **Cookie HttpOnly para el JWT.** El middleware verifica el token en la cookie, no en `localStorage`. El cliente no puede leer cookies HttpOnly — necesita `/api/auth/me` para verificar si hay sesión activa.
- **Endpoint `/api/auth/logout`** elimina la cookie de sesión del servidor.

---

## Decisiones de diseño

**Contenido mínimo de `GAMEDESIGN.md`:**
- Constantes físicas con valores concretos y realistas (gravedad, velocidades, fuerzas, ángulos, rebotes)
- Descripción de cada nivel/tablero con sus elementos especiales y paleta de colores
- Sistema de puntuación: puntos por elemento golpeado, multiplicadores, bonificaciones
- Reglas: vidas por partida, condición de derrota, límites
- Catálogo inicial de logros con condiciones de desbloqueo

**Rangos de valores (Arcade Physics):**
| Constante | Rango típico |
|---|---|
| GRAVITY | 600–1000 px/s² |
| BALL_BOUNCE | 0.5–0.8 |
| BALL_MAX_SPEED | 800–1500 px/s |
| BUMPER_FORCE | 200–400 |
| FLIPPER_SPEED | 10–15 rad/s |

**Tipos de ranking:**
- Leaderboard por tablero: top N de `Score` filtrado por `board`. Se muestra al terminar la partida.
- Ranking global: suma o acumulado de las mejores puntuaciones del jugador en todos los tableros. Se muestra en el perfil.

---

## Patrones y comandos

**GAMEDESIGN.md — estructura mínima:**
```markdown
## Constantes físicas
| Constante | Valor | Descripción |
| GRAVITY | 800 | Fuerza de gravedad en px/s² |

## Niveles / tableros
| Nivel | Nombre | Paleta | Elemento especial |

## Sistema de puntuación
- Bumper → 10 puntos
- Condición especial → multiplicador x2

## Reglas
- Vidas por partida: 3
- Condición de derrota: la bola cae fuera del canvas

## Logros disponibles
| Nombre | Condición |
```

**Endpoint de puntuación — estructura:**
```typescript
// app/api/scores/route.ts
export async function POST(request: NextRequest) {
  // 1. Verificar JWT (cookie o header Authorization: Bearer TOKEN)
  // 2. Validar datos con Zod (points: número, board: enum)
  // 3. Guardar Score en BD
  // 4. Actualizar perfil (gamesPlayed, bestScore, xp)
  // 5. Verificar y desbloquear logros (skipDuplicates en createMany)
  // 6. Devolver { success: true, data }
}
```

**Validación Zod para puntuaciones:**
```typescript
const scoreSchema = z.object({
  points: z.number().int().positive().max(999999),
  board: z.enum(['COSMOS', 'HAUNTED', 'CYBER']),
})
```

**Desbloqueo de logros (en /api/scores):**
```typescript
await prisma.userAchievement.createMany({
  data: [{ userId, achievementId: achievement.id }],
  skipDuplicates: true,  // evita error si ya está desbloqueado
})
```

**Insertar catálogo de logros en Neon (SQL Editor):**
```sql
INSERT INTO "Achievement" (id, name, description, icon) VALUES
(gen_random_uuid(), 'Primera partida', 'Juega tu primera partida', '🎮'),
(gen_random_uuid(), 'Centenario', 'Consigue 100 puntos en una partida', '💯');
```

**Pantallas de app necesarias para un juego:**
- `/login` y `/register` (cookie HttpOnly, no localStorage)
- `/rankings` (tabs por tablero + ranking global)
- `/profile` (datos del usuario, historial de partidas, logros)
- NavBar global: verificar sesión vía `/api/auth/me` (no vía `document.cookie`)

**Aleatoriedad en el juego:**
```typescript
// Velocidad inicial de la bola
const velX = Phaser.Math.Between(-300, 300)
// Factor aleatorio para bumpers
const factor = Phaser.Math.FloatBetween(0.8, 1.4)
```

---

## Errores comunes

- No definir `GAMEDESIGN.md` antes de implementar — la IA producirá constantes inconsistentes entre sesiones.
- Implementar lógica de desbloqueo de logros en el cliente (Phaser) en lugar del backend — los logros deben verificarse en el servidor.
- Enviar el token como `Authorization: jwt` en lugar de `Authorization: Bearer TOKEN` — el middleware ignora el token sin el prefijo `Bearer`.
- Token en `localStorage` cuando el middleware verifica cookies — la puntuación no se guarda porque el servidor no recibe el token.
- Formulario de login recargando la página — falta `e?.preventDefault()` en el handler.
- `document.cookie` para leer cookies HttpOnly — inaccesibles desde JavaScript por diseño. Usar el endpoint `/api/auth/me`.
- No usar `skipDuplicates: true` en `createMany` para logros — error si el jugador ya tiene el logro.
- shadcn/ui generando `globals.css` incompatible con Tailwind 3 — sustituir por versión limpia.

---

## Checklist rápido

- [ ] `GAMEDESIGN.md` completado: constantes físicas, niveles, puntuación, reglas, logros
- [ ] Endpoint `/api/scores` implementado (valida JWT, Zod, actualiza perfil y desbloquea logros)
- [ ] Catálogo de logros insertado en la BD (SQL directo en Neon)
- [ ] Rankings implementados: por tablero y global (queries sobre `Score`, sin tabla propia)
- [ ] Pantallas de app: login (cookie HttpOnly), register, rankings, perfil
- [ ] NavBar con verificación de sesión vía `/api/auth/me`
- [ ] Endpoint `/api/auth/logout` eliminando la cookie
- [ ] Flujo completo verificado: login → partida → puntuación guardada → rankings actualizados
- [ ] Logros visibles en perfil (desbloqueados y disponibles)
- [ ] `GAMEDESIGN.md` actualizado si cambiaron valores durante el desarrollo
- [ ] Commits con prefijo `game:`
