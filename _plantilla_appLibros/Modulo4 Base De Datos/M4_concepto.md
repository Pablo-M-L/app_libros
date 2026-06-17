# M4 — Base de Datos · Concepto
#concepto #basedatos

---

## Conceptos clave

- **Diseñar en papel antes de tocar el schema.** Definir todos los modelos, campos y relaciones antes de abrir Antigravity. Cambiar modelos una vez hay datos tiene coste creciente.
- **Escala de riesgo al cambiar modelos:**
  - Añadir campo opcional → bajo riesgo
  - Añadir modelo nuevo → bajo-medio
  - Cambiar tipo de campo → medio-alto (puede romper datos existentes)
  - Eliminar campo o modelo → alto (solo si no hay datos dependientes)
- **Enums para campos con valores fijos.** Un enum garantiza que `status` solo puede ser `PENDING`, `IN_PROGRESS` o `DONE`. Evitan errores tipográficos y hacen el código más seguro.
- **`createdAt` y `updatedAt` en todos los modelos.** Son gratuitos en Prisma y muy útiles para ordenar y depurar.
- **Relaciones muchos a muchos necesitan modelo intermedio** (ej. `ProjectMember` conecta `User` con `Project`). La restricción `@@unique([userId, projectId])` evita duplicados.
- **Rankings no necesitan tabla propia.** Se calculan con queries sobre la tabla de puntuaciones.
- **Actualizar `STACK.md` si Prisma instala una versión distinta a la prevista.** Los archivos de contexto deben reflejar la realidad, no el plan inicial.

---

## Decisiones de diseño

Antes de generar el schema, responder para cada entidad:
- ¿Qué campos son obligatorios y cuáles opcionales?
- ¿Qué campos tienen valores fijos? → candidatos a enum
- ¿Con qué otros modelos se relaciona? ¿Tipo de relación (1:1, 1:N, N:M)?
- ¿Necesito saber cuándo se creó o modificó?

**Modelos típicos de una app de gestión (FocusDesk):**
User, Project, Task (con enums de status y priority), Note, Image (límite 3 por tarea), ProjectMember (tabla intermedia con roles).

**Modelos típicos de un juego (RetroPin):**
User, Profile (1:1 con User, contiene nivel/XP/stats), Score (con enum Board), Achievement (catálogo del sistema), UserAchievement (logros desbloqueados por usuario).

---

## Patrones y comandos

**Estructura básica del schema:**
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  // URL va en prisma.config.ts (Prisma 6+)
}

model NombreModelo {
  id        String   @id @default(cuid())
  campo     String
  opcional  String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

enum NombreEnum {
  VALOR1
  VALOR2
}
```

**Relación 1:N (Project → Task):**
```prisma
model Project { id String @id; tasks Task[] }
model Task { id String @id; projectId String; project Project @relation(fields: [projectId], references: [id]) }
```

**Relación 1:1 (User → Profile):**
```prisma
model User { id String @id; profile Profile? }
model Profile { id String @id; userId String @unique; user User @relation(fields: [userId], references: [id]) }
```

**Tabla intermedia N:M:**
```prisma
model ProjectMember {
  userId    String
  projectId String
  @@unique([userId, projectId])
}
```

**Comandos:**
```bash
npx prisma db push          # aplicar schema a Neon
npx prisma generate         # regenerar cliente Prisma
npx prisma studio           # ver tablas en consola visual
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"  # generar JWT_SECRET
```

**Prompt para diseñar modelos con Claude app:**
```
Basándote en docs/requirements.md, ayúdame a diseñar los modelos de datos.
Para cada entidad: campos con tipos, cuáles son opcionales, qué campos
deberían ser enums, y relaciones con tipo (1:1, 1:N, N:M).
No generes código Prisma todavía, solo el diseño en texto.
```

---

## Errores comunes

- Cambiar tipos de campos después de tener datos reales en producción — coste alto; planificar bien desde el inicio.
- No usar enums para campos como `status`, `role`, `board` — texto libre genera errores tipográficos difíciles de depurar.
- Olvidar `@@unique` en tablas intermedias — un usuario puede aparecer duplicado en el mismo proyecto/logro.
- En Prisma 7: no instalar `pg` y `@prisma/adapter-pg` — necesarios para la conexión con PostgreSQL.
- No actualizar `STACK.md` cuando Prisma instala una versión diferente a la prevista.
- Mezclar la sesión de schema con la de autenticación — usar una sesión por tarea.
- En juegos: crear una tabla de rankings — los rankings se calculan con queries sobre `Score`, no necesitan tabla propia.

---

## Checklist rápido

- [ ] Modelos diseñados en papel (con Claude app) antes de abrir Antigravity
- [ ] Relaciones identificadas: 1:1, 1:N, N:M
- [ ] Enums identificados y definidos para todos los campos con valores fijos
- [ ] Schema de Prisma generado y revisado antes de aplicar
- [ ] `npx prisma db push` sin errores
- [ ] Tablas verificadas (en Neon dashboard o `npx prisma studio`)
- [ ] Estrategia de migraciones decidida: `db push` en desarrollo, `migrate deploy` en producción
- [ ] `JWT_SECRET` generado y añadido a `.env`, `.env.example` y Vercel
- [ ] `docs/architecture.md` actualizado con los modelos definidos
- [ ] `docs/architecture.md` actualizado si la versión de Prisma instalada difiere de la prevista
- [ ] Commit: `chore: schema de base de datos definido`
