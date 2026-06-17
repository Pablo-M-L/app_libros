# M7 — Responsive · Concepto
#concepto #responsive

---

## Conceptos clave

- **El responsive es prerequisito obligatorio para PWA y Capacitor.** Una app instalada en móvil que no es responsive se verá mal independientemente de la tecnología que la empaquete. El orden siempre es: Web → Responsive → PWA → Capacitor.
- **Mobile-first con Tailwind.** Las clases sin prefijo se aplican a todos los tamaños (diseño base = móvil). Los prefijos (`sm:`, `md:`, `lg:`) añaden estilos hacia arriba. No al revés.
- **Safe area en iPhone.** Los iPhones con notch/Dynamic Island tienen zonas reservadas. Sin `env(safe-area-inset-top/bottom)` el contenido queda oculto bajo el notch o los botones del sistema.
- **Para juegos con canvas fijo: Scale Manager de Phaser.** No se redimensiona el canvas sino que se escala manteniendo la proporción. `Phaser.Scale.FIT` es el modo correcto para juegos móvil con layout fijo.
- **Una pantalla por sesión.** No adaptar todas las pantallas en un solo prompt.
- **No cambiar la lógica, solo el layout.** El responsive no toca funcionalidad.
- **Probar en Safari además de Chrome.** Safari tiene restricciones adicionales, especialmente en iOS.
- **Orientación portrait para juegos verticales.** Bloquear orientación con meta tag y CSS media query.

---

## Decisiones de diseño

- Definir el comportamiento móvil de cada pantalla antes de tocar código: ¿qué cambia de layout en 375px?
- Empezar siempre por la NavBar — afecta a todas las pantallas y debe resolverse primero.
- Para juegos: el canvas no usa Tailwind — el responsive del canvas va en `gameConfig.ts` con Scale Manager, no en CSS.

---

## Patrones y comandos

**Breakpoints de Tailwind:**
| Prefijo | Tamaño mínimo | Dispositivo típico |
|---|---|---|
| Sin prefijo | 0px | Móvil (diseño base) |
| `sm:` | 640px | Móvil grande |
| `md:` | 768px | Tablet |
| `lg:` | 1024px | Escritorio |

**Patrones de grid:**
```html
<!-- Una columna en móvil, dos en tablet, tres en desktop -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">

<!-- Mostrar/ocultar por tamaño -->
<button class="block md:hidden">Menú</button>
<nav class="hidden md:flex">...</nav>

<!-- Ancho máximo y centrado -->
<div class="max-w-4xl mx-auto px-4 md:px-6 lg:px-8">
```

**NavBar con menú hamburguesa:**
```typescript
'use client'
import { useState } from 'react'
import { Menu, X } from 'lucide-react'

export function NavBar() {
  const [open, setOpen] = useState(false)
  return (
    <nav>
      <div className="hidden md:flex gap-4">...</div>
      <button className="md:hidden" onClick={() => setOpen(!open)}>
        {open ? <X /> : <Menu />}
      </button>
      {open && <div className="md:hidden flex flex-col gap-2 py-4">...</div>}
    </nav>
  )
}
```

**Safe area en `layout.tsx`:**
```typescript
export const viewport = {
  width: 'device-width',
  initialScale: 1,
  viewportFit: 'cover',
}
```
```css
body {
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
}
```

**Scale Manager de Phaser (canvas de juego):**
```typescript
// en gameConfig.ts
scale: {
  mode: Phaser.Scale.FIT,
  autoCenter: Phaser.Scale.CENTER_BOTH,
  parent: 'game-container',
}
```

**Contenedor del canvas (GameCanvas.tsx):**
```typescript
<div ref={gameContainerRef} id="game-container"
  style={{ width: '100%', height: '100vh', display: 'flex',
    alignItems: 'center', justifyContent: 'center' }} />
```

**Bloquear orientación portrait (juegos):**
```html
<meta name="screen-orientation" content="portrait" />
```
```css
@media (orientation: landscape) { body { display: none; } }
```

**Tablas con scroll horizontal en móvil:**
```html
<div class="overflow-x-auto">
  <table class="min-w-full">...</table>
</div>
```

---

## Errores comunes

- Hacer el responsive antes de verificar la funcionalidad completa — el responsive solo toca layout.
- No empezar por la NavBar — el menú hamburguesa afecta todas las pantallas y debe resolverse primero.
- Adaptar todas las pantallas en una sola sesión — una pantalla por sesión.
- No añadir safe area — el contenido queda oculto bajo el notch en iPhone.
- Para juegos: intentar hacer responsive del canvas con CSS en lugar de con Scale Manager de Phaser.
- Con Scale Manager activo: los botones táctiles de Phaser no necesitan compensación de escala — Phaser gestiona las coordenadas de input automáticamente.
- No probar en Safari — restricciones adicionales de WebKit pueden romper cosas que funcionan en Chrome.

---

## Checklist rápido

- [ ] Identificar todas las pantallas que necesitan adaptación
- [ ] NavBar con menú hamburguesa adaptado para móvil (primer paso siempre)
- [ ] Cada pantalla adaptada en sesión separada, verificada en DevTools
- [ ] Pantallas verificadas en 375px (iPhone SE)
- [ ] Pantallas verificadas en 768px (tablet)
- [ ] Tablas con scroll horizontal o rediseñadas como cards verticales en móvil
- [ ] Formularios con campos a ancho completo en móvil
- [ ] Safe area configurada en `layout.tsx` para iPhones con notch
- [ ] Para juegos: Scale Manager configurado en `gameConfig.ts`
- [ ] Verificación en Safari además de Chrome
- [ ] Commit: `feat: responsive design aplicado`
