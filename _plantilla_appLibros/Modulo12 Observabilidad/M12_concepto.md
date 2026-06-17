# M12 — Observabilidad · Concepto
#concepto #observabilidad

---

## Conceptos clave

- **Observabilidad** = saber qué pasa en producción sin tener que reproducirlo localmente
- **Sentry** captura errores de runtime con stack trace, contexto de usuario y breadcrumbs — tanto frontend (JS) como backend (API routes)
- **Vercel Analytics** — datos de tráfico y Core Web Vitals sin cookies, compatible con GDPR
- **Vercel Speed Insights** — métricas de rendimiento real (LCP, FID, CLS) por dispositivo y geografía
- Sin observabilidad el deploy es ciego — los usuarios experimentan errores que tú no ves

---

## Decisiones de diseño

- ¿Sentry o solo logs de Vercel? → Sentry si el proyecto tiene usuarios reales. Los logs de Vercel no capturan contexto de usuario ni agrupan errores
- ¿Activar alertas de Sentry? → Sí, al menos para errores nuevos — una alerta por email por error nuevo es suficiente para empezar
- ¿Analytics con cookies o sin? → Vercel Analytics es cookieless — no requiere banner de consentimiento

---

## Patrones y comandos

```tsx
// app/layout.tsx
import { Analytics } from '@vercel/analytics/react'
import { SpeedInsights } from '@vercel/speed-insights/next'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
        <SpeedInsights />
      </body>
    </html>
  )
}
```

```ts
// Capturar error manual en Sentry
import * as Sentry from '@sentry/nextjs'

try {
  // operación arriesgada
} catch (error) {
  Sentry.captureException(error)
}
```

| Acción | Comando |
|---|---|
| Instalar Sentry (wizard automático) | `npx @sentry/wizard@latest -i nextjs` |
| Instalar Analytics | `npm install @vercel/analytics @vercel/speed-insights` |

---

## Errores comunes

- `SENTRY_DSN` no añadida en Vercel → errores capturados en local pero no en producción
- No verificar con error de prueba antes de dar por configurado Sentry
- Analytics instalado pero `<Analytics />` no añadido en `layout.tsx` → sin datos

---

## Checklist rápido

- [ ] Sentry configurado con wizard oficial (`npx @sentry/wizard@latest -i nextjs`)
- [ ] `SENTRY_DSN` en `.env` y en variables de entorno de Vercel
- [ ] Error de prueba capturado y visible en dashboard de Sentry
- [ ] Vercel Analytics activado en el panel de Vercel
- [ ] `<Analytics />` y `<SpeedInsights />` añadidos en `layout.tsx`
- [ ] Deploy realizado y datos visibles en los paneles de Vercel
- [ ] Commit: `feat: observabilidad con Sentry y Vercel Analytics`
