# M11 — Capacitor · Concepto
#concepto #capacitor

---

## Conceptos clave

- **Capacitor empaqueta la app web tal cual dentro de un WebView nativo.** No hay que reescribir nada. El frontend web existente es la app móvil. Es el sucesor moderno de Cordova.
- **Prerequisitos obligatorios:** Responsive (M7) y PWA (M8) completados, app publicada en Vercel (M10). Capacitor empaqueta lo que ya tienes — si el responsive no está hecho, la app nativa tampoco lo estará.
- **Arquitectura híbrida recomendada:** la app móvil es una build estática de Next.js (`output: 'export'`). Las rutas API no se incluyen en la build. La app llama directamente a `https://proyecto.vercel.app/api/...`.
- **`server.url` en `capacitor.config.ts`:** Capacitor abre la URL de Vercel en lugar de archivos locales. Esto garantiza que la app móvil siempre tiene la versión más actualizada sin actualizar la app en la tienda.
- **Con `output: 'export'` las rutas API de Next.js no se incluyen.** Todas las llamadas fetch deben apuntar a la URL completa de Vercel, no a rutas relativas `/api/...`.
- **CORS en Capacitor.** Las llamadas a la API de Vercel desde Capacitor pueden tener problemas de CORS. Añadir el origen de Capacitor en los headers de las rutas API: `capacitor://localhost`.
- **`npx cap sync` después de cada cambio en el código web.** Sin este paso los cambios no llegan a la app nativa.
- **Diferencia con React Native:** Capacitor empaqueta la web existente. React Native implica desarrollar una app nueva en un lenguaje diferente. Para proyectos que ya tienen frontend web, Capacitor es la opción correcta.

---

## Decisiones de diseño

- Elegir entre cargar la URL de Vercel (recomendado: siempre actualizado, requiere internet) vs. archivos locales (sin internet, más complejo).
- Definir el Bundle ID (ej. `com.tudominio.nombreapp`) — debe ser único y no cambiarse después de publicar en tiendas.
- Decidir qué plugins de Capacitor instalar según las necesidades del proyecto (splash screen, status bar, haptics, screen orientation).

---

## Patrones y comandos

**Configuración de Next.js para exportación estática:**
```javascript
// next.config.mjs
const nextConfig = {
  output: 'export',
  trailingSlash: true,
  images: { unoptimized: true },
}
```

**Cambiar rutas relativas a URL completa:**
```typescript
// Antes — no funciona en build estática
const res = await fetch('/api/proyectos')

// Después — apunta directamente a Vercel
const res = await fetch('https://tu-proyecto.vercel.app/api/proyectos')
```

**Instalación de Capacitor:**
```bash
cd app
npm install @capacitor/core @capacitor/cli
npx cap init                    # pregunta App name y App ID
npm install @capacitor/ios @capacitor/android
```

**`capacitor.config.ts`:**
```typescript
import type { CapacitorConfig } from '@capacitor/cli'

const config: CapacitorConfig = {
  appId: 'com.tudominio.nombreapp',
  appName: 'Nombre de la App',
  webDir: 'out',
  server: {
    url: 'https://tu-proyecto.vercel.app',
    cleartext: false,
  },
}
export default config
```

**Flujo completo de instalación:**
```bash
npm run build          # genera /out con la build estática
npx cap add ios        # añadir plataforma iOS
npx cap add android    # añadir plataforma Android
npx cap sync           # copia /out a los proyectos nativos

# Si falla en Android por carpeta assets:
mkdir -p android/app/src/main/assets
npx cap sync android

npx cap open ios       # abrir en Xcode
npx cap open android   # abrir en Android Studio
```

**Safe Area en `layout.tsx` (iOS con notch):**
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

**CORS para orígenes de Capacitor:**
```typescript
// En cada route.ts que tenga problemas de CORS
headers.set('Access-Control-Allow-Origin', 'capacitor://localhost')
```

**Flujo de actualizaciones post-publicación:**
```
Cambio en código web → npm run build → npx cap sync →
Xcode/Android Studio → Archive/Generate Signed Bundle → subir a tienda
```

**Plugins útiles:**
| Plugin | Para qué |
|---|---|
| `@capacitor/splash-screen` | Pantalla de carga al abrir la app |
| `@capacitor/status-bar` | Controlar la barra de estado |
| `@capacitor/haptics` | Vibración (ej. al golpear bumpers en un juego) |
| `@capacitor/screen-orientation` | Bloquear orientación portrait |

**Cuentas necesarias para publicar:**
| Plataforma | Coste | Para qué |
|---|---|---|
| Apple Developer | $99/año | App Store y prueba en dispositivo real |
| Google Play | $25 único | Google Play |

---

## Errores comunes

- No cambiar las rutas `/api/...` a la URL completa de Vercel antes de hacer la build estática — las llamadas fallarán.
- No ejecutar `npx cap sync` tras cambios en el código web — la app nativa no recibe los cambios.
- `npx cap sync android` falla por carpeta `assets` inexistente — crearla manualmente con `mkdir -p android/app/src/main/assets`.
- Contenido debajo del notch en iPhone — añadir safe area en `layout.tsx` y `globals.css`.
- CORS bloqueando llamadas a la API desde Capacitor — añadir `capacitor://localhost` y `http://localhost` a los headers CORS de las rutas API.
- Intentar publicar en tiendas sin cuenta de desarrollador — necesaria para prueba en dispositivo real y publicación.
- Para juegos: Phaser funciona correctamente en WebView de Capacitor sin cambios — los controles táctiles y Scale Manager funcionan igual que en el navegador.

---

## Checklist rápido

**Configuración:**
- [ ] `next.config.mjs` con `output: 'export'`
- [ ] Todas las llamadas fetch apuntan a la URL completa de Vercel (no rutas relativas `/api/...`)
- [ ] `capacitor.config.ts` con `appId`, `appName`, `webDir: 'out'` y `server.url`

**iOS:**
- [ ] `npx cap add ios` ejecutado
- [ ] `npm run build && npx cap sync ios` sin errores
- [ ] App carga en simulador iOS en Xcode
- [ ] Safe area configurada correctamente para iPhone con notch

**Android:**
- [ ] `npx cap add android` ejecutado
- [ ] Carpeta `android/app/src/main/assets` creada si era necesario
- [ ] `npm run build && npx cap sync android` sin errores
- [ ] App carga en emulador Android en Android Studio

**Verificación:**
- [ ] Flujo completo de usuario verificado en ambos simuladores
- [ ] Cuentas de publicación decididas: Apple Developer ($99/año) y/o Google Play ($25 único)
- [ ] Commit: `feat: Capacitor iOS y Android configurados`
