# lookBook — Coding Standards

## Nomenclatura
- Archivos y carpetas: kebab-case (ej: book-card.tsx, book-form.tsx)
- Componentes React: PascalCase (ej: BookCard, BookForm)
- Variables y funciones: camelCase (ej: getLibros, ubicacionId)
- Constantes globales: UPPER_SNAKE_CASE (ej: STORAGE_KEY_LIBROS)
- Tipos e interfaces TypeScript: PascalCase (ej: Libro, Ubicacion)

## TypeScript
- Strict mode activado
- Sin uso de `any` — usar `unknown` si el tipo es realmente desconocido
- Todas las funciones tipadas explícitamente (parámetros y retorno)

## Componentes
- Functional components siempre, sin class components
- Props tipadas con type (no interface) salvo que se extienda
- Un componente por archivo

## Estilo
- Tailwind CSS exclusivamente
- Sin CSS módulos, sin styled-components, sin estilos inline salvo casos excepcionales justificados
- Comentarios en español

## localStorage
- Solo se accede desde lib/storage.ts
- Las claves de localStorage se definen como constantes UPPER_SNAKE_CASE en ese archivo
