# M6A — Motor de Videojuego · Concepto
#concepto #motor

---

## Conceptos clave

- **`GAMEDESIGN.md` antes de escribir una sola línea de motor.** Sin constantes físicas concretas la IA produce valores distintos en cada sesión y el juego se siente inconsistente.
- **Phaser no es un componente React.** Es un motor que toma el control de un `<canvas>`. Se instancia dentro de un `useEffect` y se destruye en el `return` del mismo para evitar duplicados. El componente `GameCanvas.tsx` actúa de puente.
- **Importación dinámica obligatoria.** Phaser no funciona en servidor (SSR). Usar `dynamic(() => import(...), { ssr: false })` para la página que carga el canvas.
- **BaseScene — patrón de herencia para niveles.** Toda la lógica común (física, controles, marcador, game over) va en `BaseScene`. Cada tablero extiende `BaseScene` y añade solo lo específico. Evita repetir código.
- **Constantes físicas centralizadas en `physics.ts`.** Nunca hardcodear valores en escenas u objetos. Si `GRAVITY` cambia, cambia en un solo lugar.
- **Arcade Physics vs Matter.js:**
  - **Arcade:** rápido y simple, solo maneja rectángulos y círculos alineados con los ejes. Los cuerpos estáticos NO rotan físicamente con `setAngle()`.
  - **Matter.js:** física completa y realista. Los cuerpos estáticos SÍ respetan la rotación. Soporta polígonos, constraints y bisagras. Necesario para rampas inclinadas y flippers con pivote real.
  - Para un pinball completo, Matter.js es el sistema correcto pero requiere ajustar la gravedad (valores 1-5, no 800) y todas las velocidades (escalan diferente).
- **Arquitectura durante la partida:** toda la lógica ocurre en el cliente (Phaser) sin llamadas al servidor. Solo al terminar la partida se llama a `/api/scores`.
- **Verificar jugando, no leyendo logs.** Los errores físicos son inmediatos y visibles.

---

## Decisiones de diseño

- Elegir el sistema de física **antes** de implementar el primer elemento: Arcade (simple, sin rotación física) vs. Matter.js (completo, necesario para rampas y flippers con pivote real). Cambiar después es una migración costosa.
- Si se usa Matter.js: la gravedad cambia de 800 a ~1-3 y todas las velocidades escalan de forma diferente. Ajustar `GAMEDESIGN.md` antes de empezar.
- Decidir la estructura de escenas: BootScene → MenuScene → [Tablero]Scene → GameOverScene. Cada tablero es una escena que extiende BaseScene.
- Para flippers con pivote real en Matter.js: usar constraints de bisagra (`scene.matter.add.constraint()`). En Arcade Physics el origen de rotación funciona visualmente pero el cuerpo físico no lo respeta.

---

## Patrones y comandos

**Estructura de archivos:**
```
app/
├── components/game/GameCanvas.tsx    ← puente React ↔ Phaser
└── game/
    ├── config/
    │   ├── physics.ts                ← constantes físicas exportadas
    │   └── gameConfig.ts             ← configuración de Phaser.Game
    ├── scenes/
    │   ├── BaseScene.ts              ← lógica común
    │   ├── BootScene.ts
    │   ├── MenuScene.ts
    │   ├── [Tablero]Scene.ts         ← extiende BaseScene
    │   └── GameOverScene.ts          ← envía puntuación al backend
    └── objects/
        ├── Ball.ts / Bumper.ts / Wall.ts
        ├── FlipperLeft.ts / FlipperRight.ts
        └── Ramp.ts
```

**GameCanvas.tsx — puente React ↔ Phaser:**
```typescript
'use client'
import { useEffect, useRef } from 'react'

export default function GameCanvas() {
  const containerRef = useRef<HTMLDivElement>(null)
  useEffect(() => {
    import('@/game/config/gameConfig').then(({ gameConfig }) => {
      const Phaser = require('phaser')
      const game = new Phaser.Game({ ...gameConfig, parent: containerRef.current })
      return () => game.destroy(true)
    })
  }, [])
  return <div ref={containerRef} />
}
```

**Página que usa el canvas (importación dinámica con ssr:false):**
```typescript
const GameCanvas = dynamic(() => import('@/components/game/GameCanvas'), { ssr: false })
```

**physics.ts — constantes centralizadas:**
```typescript
export const GRAVITY = 800        // Arcade: px/s² | Matter.js: ~1-3
export const BALL_RADIUS = 10
export const BALL_BOUNCE = 0.6
export const BALL_MAX_SPEED = 1200
export const FLIPPER_ANGLE_REST = 30
export const FLIPPER_ANGLE_ACTIVE = -30
export const BUMPER_FORCE = 250
```

**Origen de rotación para flippers:**
```typescript
flipperLeft.setOrigin(0, 0.5)    // pivote en extremo izquierdo
flipperRight.setOrigin(1, 0.5)   // pivote en extremo derecho
```

**Constraint de bisagra en Matter.js:**
```typescript
scene.matter.add.constraint(flipperBody, null, 0, 1, {
  pointA: { x: -47.5, y: 0 },  // pivote en el cuerpo
  pointB: { x: pivotX, y: pivotY }, // punto fijo en el mundo
  stiffness: 1, length: 0
})
```

**Revertir migración fallida:**
```bash
git reset --hard [hash-del-commit-checkpoint]
git push --force
```

**Instalación:**
```bash
npm install phaser
```

---

## Errores comunes

- No destruir la instancia de Phaser en el `return` del `useEffect` — provoca instancias duplicadas al navegar.
- Mezclar código React (hooks) dentro de escenas Phaser — el motor tiene su propio ciclo de vida independiente.
- Hardcodear constantes físicas en las escenas en lugar de importarlas de `physics.ts` — inconsistencias entre tableros.
- Con Arcade Physics: intentar rampas inclinadas con `setAngle()` — el cuerpo físico permanece axis-aligned aunque el visual rote.
- Usar GRAVITY=800 en Matter.js — la bola cae en 3 frames. Los valores de Matter.js escalan de forma completamente diferente.
- Controles táctiles: `update()` llamando a `deactivate()` en cada frame anula el `activate()` del botón táctil. Solución: flags booleanos `leftActive` y `rightActive`.
- Intentar migrar de Arcade a Matter.js sin hacer commit de checkpoint primero.
- Importar Phaser en componentes que no lo usan directamente.

---

## Checklist rápido

- [ ] `GAMEDESIGN.md` con constantes físicas concretas antes de escribir código
- [ ] Sistema de física elegido: Arcade (simple) o Matter.js (rampas/flippers reales)
- [ ] Motor instalado (`npm install phaser`)
- [ ] `physics.ts` con todas las constantes de `GAMEDESIGN.md`
- [ ] `GameCanvas.tsx` con instanciación en `useEffect` y destrucción en su `return`
- [ ] Página `/play` con importación dinámica (`ssr: false`)
- [ ] `BaseScene` con lógica común: física, controles, marcador, game over
- [ ] Cada nivel extiende `BaseScene` y añade solo lo específico
- [ ] Controles de teclado y táctiles funcionando sin conflicto
- [ ] `GameOverScene` enviando puntuación a `/api/scores`
- [ ] Verificar jugando 2 minutos después de cada sesión
- [ ] `GAMEDESIGN.md` actualizado si cambiaron valores físicos durante el desarrollo
- [ ] `docs/architecture.md` actualizado con estructura de archivos del motor
- [ ] Commits con prefijo `game:` por cada bloque completado
