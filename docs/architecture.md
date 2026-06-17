# lookBook — Architecture

## Resumen
App 100% cliente. Next.js como framework de frontend (App Router), no como backend.
Todo el estado persiste en localStorage.

## Estructura de carpetas

lookbook/

├── app/

│   ├── layout.tsx

│   ├── page.tsx                  ← búsqueda y listado principal

│   ├── ubicaciones/page.tsx      ← gestión de ubicaciones

│   └── libros/

│       ├── nuevo/page.tsx        ← formulario nuevo libro

│       └── [id]/page.tsx         ← detalle y edición

├── components/

│   ├── ui/                       ← componentes genéricos

│   └── libros/

│       ├── BookCard.tsx

│       ├── BookForm.tsx

│       └── BookSearch.tsx

├── lib/

│   ├── storage.ts                ← único punto de acceso a localStorage

│   ├── types.ts                  ← tipos TypeScript del dominio

│   └── utils.ts

└── public/

├── manifest.json

└── icons/

## Modelo de datos

Clave localStorage "lookbook_ubicaciones" → Ubicacion[]
Clave localStorage "lookbook_libros" → Libro[]

```typescript
type Ubicacion = {
  id: string           // crypto.randomUUID()
  nombre: string       // ej: "Salón"
  balda: string        // ej: "Estantería A / Balda 3"
  creadaEn: string     // ISO date string
}

type Libro = {
  id: string
  titulo: string
  autor: string
  ubicacionId: string
  editorial: string
  anio: number | null
  genero: string
  isbn: string
  resumen: string
  fotoPortada: string | null   // base64 o null
  fotoLomo: string | null      // base64 o null
  notas: string
  creadoEn: string
  actualizadoEn: string
}
```

## Capa de datos
Toda lectura/escritura pasa por lib/storage.ts. Los componentes nunca llaman a localStorage directamente.

## Decisiones de arquitectura
- Sin Context API ni Zustand. Estado leído desde localStorage en hooks locales.
- Fotos como base64. Limitación conocida: localStorage ~5MB.
- UUIDs con crypto.randomUUID().
- Next.js sin API routes — no se crean rutas en /app/api/.
