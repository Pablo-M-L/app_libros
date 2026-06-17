# M8 — PWA · Concepto
#concepto #pwa

---

## Conceptos clave

- **Prerequisito obligatorio: M7 Responsive.** Una PWA instalada en móvil que no es responsive se verá mal. El orden es: Web → Responsive → PWA → Capacitor.
- **Los tres pilares de una PWA:** (1) Web App Manifest — le dice al navegador cómo comportarse al instalarse; (2) Service Worker — gestiona caché y comportamiento offline; (3) HTTPS — Vercel ya lo provee automáticamente.
- **El Service Worker no funciona en desarrollo.** Verificar siempre en producción (URL de Vercel), no en local.
- **Qué se puede cachear y qué no:** se cachean assets estáticos (JS, CSS, imágenes, fuentes, páginas). No se pueden cachear llamadas a `/api/...` que acceden a la BD en tiempo real.
- **Android vs iOS:** Android (Chrome) muestra banner automático de instalación. iOS (Safari) no — el usuario debe ir manualmente a "Añadir a pantalla de inicio". Mostrar un banner de instrucciones la primera vez.
- **Los iconos son obligatorios.** Sin iconos correctos el navegador no muestra el prompt de instalación.
- **`start_url`** define qué ruta abre la app al lanzarla desde el icono (puede ser `/` para apps o `/play` para juegos).
- **`display: "standalone"`** elimina la barra del navegador — experiencia de pantalla completa.
- Para juegos: añadir `"orientation": "portrait"` en el manifest para bloquear la orientación.

---

## Decisiones de diseño

- Definir `start_url`: la pantalla de inicio al abrir la app instalada (para juegos: `/play`; para apps: `/` o `/dashboard`).
- Definir `theme_color`: el color de la barra de estado del sistema operativo.
- Decidir si mostrar banner de instalación para iOS y en qué condiciones (primera visita, no instalada, en Safari).

---

## Patrones y comandos

**Iconos necesarios en `app/public/icons/`:**
| Archivo | Tamaño | Para qué |
|---|---|---|
| `icon-192.png` | 192x192px | Android e icono estándar |
| `icon-512.png` | 512x512px | Splash screen y alta resolución |
| `apple-touch-icon.png` | 180x180px | iOS al añadir a pantalla de inicio |

**`app/public/manifest.json`:**
```json
{
  "name": "Nombre completo de la app",
  "short_name": "Nombre corto",
  "description": "Descripción breve",
  "start_url": "/",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#ffffff",
  "theme_color": "#000000",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

**Instalación de `next-pwa`:**
```bash
npm install next-pwa
```

**Configuración en `next.config.mjs`:**
```javascript
import withPWA from 'next-pwa'

const nextConfig = withPWA({
  dest: 'public',
  disable: process.env.NODE_ENV === 'development',
  register: true,
  skipWaiting: true,
})({ /* resto de la configuración de Next.js */ })

export default nextConfig
```

**Meta tags en `layout.tsx`:**
```html
<link rel="manifest" href="/manifest.json" />
<meta name="theme-color" content="#000000" />
<meta name="apple-mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
<link rel="apple-touch-icon" href="/icons/apple-touch-icon.png" />
```

**Banner de instalación para iOS:**
```typescript
'use client'
import { useEffect, useState } from 'react'

export function IOSInstallBanner() {
  const [show, setShow] = useState(false)
  useEffect(() => {
    const isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent)
    const isStandalone = window.matchMedia('(display-mode: standalone)').matches
    const dismissed = localStorage.getItem('ios-banner-dismissed')
    setShow(isIOS && !isStandalone && !dismissed)
  }, [])
  if (!show) return null
  return (
    <div>
      Para instalar: pulsa el botón compartir y selecciona "Añadir a pantalla de inicio"
      <button onClick={() => { localStorage.setItem('ios-banner-dismissed', 'true'); setShow(false) }}>
        Cerrar
      </button>
    </div>
  )
}
```

**Herramientas de verificación:**
| Herramienta | Qué verificar |
|---|---|
| Chrome DevTools → Application | Service Worker activo, manifest correcto |
| Chrome Lighthouse → PWA | Puntuación debe ser > 90 |
| Chrome DevTools → Network → Offline | Assets cacheados cargan sin internet |

---

## Errores comunes

- Verificar el Service Worker en local en lugar de en producción — no funciona en desarrollo por defecto.
- No crear los tres iconos (192px, 512px, 180px para iOS) — sin iconos no aparece el prompt de instalación.
- Cachear rutas `/api/...` — las llamadas a la BD requieren conexión y no deben estar en el caché.
- En iOS: asumir que el prompt de instalación aparece automáticamente como en Android — no existe; hay que mostrar instrucciones manualmente.
- En iOS: el caché del Service Worker se borra si la app no se usa durante 7 días.
- Lighthouse por debajo de 90 — revisar que el manifest tiene todos los campos obligatorios y los iconos existen en las rutas referenciadas.

---

## Checklist rápido

- [ ] M7 Responsive completado antes de este módulo
- [ ] Iconos creados: 192px, 512px y 180px (iOS) en `app/public/icons/`
- [ ] `manifest.json` creado en `app/public/` con todos los campos
- [ ] `next-pwa` instalado y configurado en `next.config.mjs` (desactivado en development)
- [ ] Meta tags añadidos en `layout.tsx`
- [ ] Deploy en Vercel realizado (Service Worker solo funciona en producción)
- [ ] Service Worker activo en Chrome DevTools → Application
- [ ] Comportamiento offline verificado: assets estáticos cargan sin internet
- [ ] Puntuación Lighthouse PWA > 90
- [ ] Prompt de instalación aparece en Android (Chrome)
- [ ] Banner de instrucciones visible en iOS (Safari)
- [ ] Commit: `feat: PWA configurada e instalable`
