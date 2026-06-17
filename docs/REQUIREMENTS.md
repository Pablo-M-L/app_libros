# lookBook — Requirements

## Propósito
App web personal para saber dónde está cada libro físico en casa.
El problema que resuelve: buscar un libro y no recordar en qué estantería está.

## MVP — Funcionalidades incluidas

### Catálogo de ubicaciones
- Crear, editar y eliminar ubicaciones (estantería + balda)
- Ejemplo: "Salón / Estantería A / Balda 3"
- Las ubicaciones son jerárquicas: contenedor → balda

### Registro de libros
- Añadir libro con: título (obligatorio), autor (obligatorio), ubicación asignada (obligatorio), editorial (opcional), año de publicación (opcional), género (opcional), ISBN (opcional), resumen (opcional), foto portada (opcional, desde dispositivo), foto lomo (opcional, desde dispositivo), notas libres (opcional)
- Editar y eliminar libros
- Las fotos se almacenan en localStorage como base64

### Búsqueda
- Buscar por título o autor (búsqueda textual simple)
- Filtrar por ubicación

### PWA
- Instalable en iOS y Android como app de pantalla de inicio
- Funciona offline (datos en localStorage)

## Fuera del MVP — No implementar
- Login o autenticación
- Lectura automática de ISBN
- Sincronización entre dispositivos
- Backend o base de datos externa
- Compartir catálogo con otros usuarios

## Usuario objetivo
Una sola persona en su propio dispositivo. Sin roles ni permisos.

## Módulos de desarrollo

**Activos en MVP:**
- M1 — Entorno
- M5 — Frontend
- M7 — Responsive
- M8 — PWA
- M9 — Calidad

**Fuera de MVP:**
- M2 — Infraestructura
- M3 — Backend
- M4 — Base de Datos
- M5B — Testing
- M10 — Deploy
- M11 — Capacitor
- M12 — Observabilidad
