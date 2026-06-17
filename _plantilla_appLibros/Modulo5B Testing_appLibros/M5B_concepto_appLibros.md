# M5B — Testing · Concepto
#concepto #testing

---

## Conceptos clave

- **Pirámide de tests:** unitarios (base, rápidos, muchos) → integración (endpoints con BD real) → E2E (flujos completos, lentos, pocos pero críticos)
- **Vitest** es el estándar en proyectos Next.js/Vite — compatible con Jest API, más rápido
- **Testing Library** — testea comportamiento del usuario, no implementación interna. Nunca testees clases CSS ni estructura del DOM
- **Playwright** para E2E — headless por defecto, soporte multi-browser, grabación de tests con `codegen`
- **Tests de integración con Prisma** — usar BD de test separada o transacciones que se revierten al finalizar
- El objetivo no es 100% de cobertura — es cubrir los flujos y funciones donde un fallo tiene impacto real

---

## Decisiones de diseño

- ¿BD real o mock en tests de integración? → BD real (test separada o transacciones). Los mocks de BD ocultan errores de migración
- ¿Qué testear con E2E? → Solo flujos críticos: registro/login, acción principal, rutas protegidas. No testear cada botón
- ¿Dónde poner los archivos de test? → Junto al archivo que testean (`componente.test.ts`) o en carpeta `__tests__/`

---

## Patrones y comandos

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config'
export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
  },
})
```

```ts
// Test unitario básico
import { describe, it, expect } from 'vitest'
import { validateEmail } from '@/lib/utils'

describe('validateEmail', () => {
  it('acepta email válido', () => expect(validateEmail('a@b.com')).toBe(true))
  it('rechaza email sin @', () => expect(validateEmail('invalido')).toBe(false))
})
```

```ts
// Test E2E con Playwright
import { test, expect } from '@playwright/test'

test('login correcto', async ({ page }) => {
  await page.goto('/login')
  await page.fill('[name=email]', 'test@test.com')
  await page.fill('[name=password]', 'password123')
  await page.click('button[type=submit]')
  await expect(page).toHaveURL('/dashboard')
})
```

| Acción | Comando |
|---|---|
| Instalar Vitest | `npm install -D vitest @testing-library/react @testing-library/jest-dom` |
| Instalar Playwright | `npx playwright install` |
| Ejecutar tests | `npm run test` |
| Cobertura | `npm run test -- --coverage` |
| E2E | `npx playwright test` |

---

## Errores comunes

- Testear implementación en lugar de comportamiento — si refactorizas y el test falla sin que el comportamiento cambie, el test está mal escrito
- Usar `db push` en tests sin limpiar datos entre tests — usar transacciones o BD dedicada
- E2E demasiado frágiles — evitar selectores por clases CSS o posición, usar `data-testid` o roles ARIA
- No limpiar estado entre tests — cada test debe ser independiente y reproducible

---

## Checklist rápido

- [ ] Vitest instalado y configurado con `jsdom` environment
- [ ] Tests unitarios para funciones de validación y utilidades (objetivo: >80% funciones críticas)
- [ ] Tests de integración para todos los endpoints: auth + principales del proyecto
- [ ] Rutas protegidas verificadas: devuelven 401 sin token
- [ ] Playwright instalado y configurado
- [ ] E2E para flujo registro → login → pantalla principal
- [ ] E2E para acción principal del proyecto
- [ ] E2E para redirect a login sin token
- [ ] `npm run test` pasa en verde
- [ ] Commit: `test: cobertura de tests unitarios, integración y E2E`
