# lookBook — Contexto del Agente

## Proyecto
lookBook es una PWA personal para localizar libros físicamente en casa.
Sin backend. Sin login. Sin sync. Todo el estado vive en localStorage del navegador.

## Stack
- Next.js 14 (App Router)
- TypeScript (strict mode)
- Tailwind CSS
- localStorage como única capa de datos
- PWA (configuración con next-pwa)

## Reglas imperativas
1. Preguntar antes de inventar. Si necesitas información que no está en los docs, pregunta. No asumas ni rellenes con valores genéricos.
2. Nunca truncar archivos. Si un archivo es largo, muéstralo completo o edita solo el fragmento pedido. Nunca uses `// ... resto del código`.
3. No instalar librerías sin avisar. Propón primero, espera confirmación antes de añadir cualquier dependencia a package.json.
4. Prefijo de errores: cualquier error en consola relacionado con lookBook lleva el prefijo [ERROR_LOOKBOOK].
5. Actualizar CHANGELOG.md al cerrar cada tarea con el formato ya establecido en ese archivo.
6. localStorage es la única fuente de verdad. No proponer soluciones que impliquen backend, base de datos externa o sincronización entre dispositivos.
7. Sin Docker. El entorno local no usa contenedores.

## Convenciones de código
- Archivos y carpetas: kebab-case
- Componentes React: PascalCase
- Variables y funciones: camelCase
- Constantes: UPPER_SNAKE_CASE
- Comentarios en español
- Tailwind para todo el estilo — sin CSS módulos ni styled-components

## Documentation

Read:
- ./docs/requirements.md
- ./docs/architecture.md
- ./docs/coding-standards.md
