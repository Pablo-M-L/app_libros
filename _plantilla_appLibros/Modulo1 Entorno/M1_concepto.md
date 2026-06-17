# M1 — Entorno · Concepto
#concepto #entorno

---

## Conceptos clave

- **Los archivos de contexto son el proyecto.** El código se puede reescribir; los archivos de contexto son las decisiones. Sin ellos la IA genera código genérico en cada sesión.
- **`AGENTS.md` y `CLAUDE.md` son los archivos de contexto principales.** `AGENTS.md` lo carga automáticamente Antigravity, Cursor y OpenCode al abrir la carpeta. `CLAUDE.md` lo carga Claude Code. `CLAUDE.md` delega en `AGENTS.md` como instrucción primaria y añade lecturas de `docs/`. `.cursorrules` es un archivo complementario (su comportamiento en Claude Code está por verificar).
- **Orden de creación:** `AGENTS.md` + `CLAUDE.md` → `docs/requirements.md` → `docs/architecture.md` → `docs/coding-standards.md` → `.cursorrules` → `CHANGELOG.md`. En proyectos de juego se añade `GAMEDESIGN.md`.
- **`GAMEDESIGN.md` (solo juegos):** contiene las constantes físicas concretas del juego (gravedad, velocidades, ángulos). Sin él la IA produce una física diferente en cada sesión. Es el archivo más importante de cualquier proyecto de juego.
- **GitHub se vincula justo después de crear los archivos de contexto,** no al final del módulo. Primer commit: `chore: estructura inicial y archivos de contexto`.
- **Sin Docker:** usar Neon (BD en la nube) elimina la necesidad de Docker y simplifica el entorno, especialmente en MacBook M2.
- **Verificar que la IA lee los archivos** antes de cerrar el módulo — no asumir que funciona.

---

## Decisiones de diseño

- Definir el stack completo antes de crear los archivos de contexto (las versiones exactas van en `STACK.md` para que la IA no use APIs antiguas).
- Decidir las convenciones de nomenclatura de una vez: `kebab-case` para archivos, `PascalCase` para componentes, `camelCase` para variables, `UPPER_SNAKE` para constantes.
- En proyectos de juego: elegir el motor (Phaser 3) y el sistema de física (Arcade vs. Matter.js) antes de crear el entorno — esta decisión va en `STACK.md` y `GAMEDESIGN.md`.
- Decidir el sistema de autenticación.
- Si es el caso, decidir si el token JWT va en `localStorage` o en cookie HttpOnly (afecta a cómo se implementa la autenticación en módulos posteriores).

---

## Patrones y comandos

**Estructura de archivos de contexto — app:**
```
nombre-proyecto/
├── AGENTS.md           ← contexto principal (Antigravity / Cursor / OpenCode)
├── CLAUDE.md           ← contexto principal (Claude Code); delega en AGENTS.md
├── .cursorrules        ← reglas complementarias para la IA
├── CHANGELOG.md        ← historial vivo del proyecto
│
└── docs/
    ├── requirements.md     ← qué hace la app y sus límites
    ├── architecture.md     ← mapa técnico del sistema
    ├── coding-standards.md ← nomenclatura y estilo de código
    ├── api.md              ← documentación de endpoints
    └── deployment.md       ← configuración de deploy
```

**Estructura adicional para juego:**
```
└── GAMEDESIGN.md       ← física, comportamiento y diseño del juego
```

**Qué incluye `AGENTS.md` siempre (sección Documentation):**
```
## Documentation

Read:
- ./docs/requirements.md
- ./docs/architecture.md
- ./docs/coding-standards.md
```
Añadir también las reglas imperativas: preguntar antes de inventar, nunca truncar archivos, no instalar librerías sin avisar, errores con prefijo `[ERROR_NOMBREPROYECTO]`, actualizar `CHANGELOG.md` al cerrar cada tarea.

**Qué incluye `CLAUDE.md` siempre:**
```
Follow AGENTS.md as the primary project instruction file.

Before generating code:
- Read AGENTS.md.
- Read ./docs/requirements.md
- Read ./docs/architecture.md
```

**Vincular GitHub — opción A (Antigravity / Cursor):**
Source Control → Publish to GitHub → elegir nombre y visibilidad

**Vincular GitHub — opción B (terminal):**
```bash
git init
git add .
git commit -m "chore: estructura inicial y archivos de contexto"
git branch -M main
git remote add origin https://github.com/USUARIO/proyecto.git
git push -u origin main
```

**Prompt de verificación de fin de módulo:**
```
¿Puedes leer los archivos de contexto del proyecto y confirmarme
qué tecnologías usamos, qué convenciones de código seguimos
y cuál es el propósito principal de la app?
```

**Extensiones recomendadas en Antigravity:**
Prisma, ESLint, GitLens, DotENV — instalar siempre la versión estable.

---

## Errores comunes

- Crear los archivos de contexto vacíos y no rellenarlos antes de trabajar — sin contenido no sirven de nada.
- Instalar dependencias antes de tener los archivos de contexto listos.
- No verificar que la herramienta realmente lee `AGENTS.md` o `CLAUDE.md` antes de avanzar.
- Tener `AGENTS.md` y `CLAUDE.md` desincronizados — deben reflejar las mismas reglas de proyecto.
- Vincular GitHub al final del módulo en lugar de justo después de crear los archivos de contexto.
- En juegos: no crear `GAMEDESIGN.md` o dejarlo sin valores concretos — valores vagos producen física inconsistente entre sesiones.
- Instalar variantes "Insider" o "Nightly" de las extensiones — usar siempre la versión estable.

---

## Checklist rápido

- [ ] Carpeta del proyecto creada con nombre definitivo
- [ ] Proyecto abierto en el editor (Antigravity / Cursor / Claude Code)
- [ ] 4 extensiones instaladas: Prisma, ESLint, GitLens, DotENV (versión estable)
- [ ] `AGENTS.md` creado y rellenado (contexto principal + sección Documentation apuntando a `docs/`)
- [ ] `CLAUDE.md` creado con delegación a `AGENTS.md` y lecturas de `docs/`
- [ ] Carpeta `docs/` creada con archivos rellenados en orden: requirements → architecture → coding-standards
- [ ] `.cursorrules` creado como complemento (reglas imperativas adicionales)
- [ ] `CHANGELOG.md` creado
- [ ] Si es juego: `GAMEDESIGN.md` con constantes físicas concretas
- [ ] Carpeta `_guia/` añadida al `.gitignore`
- [ ] Herramienta confirma que lee `AGENTS.md` / `CLAUDE.md` correctamente (verificar con prompt)
- [ ] Repositorio GitHub creado y vinculado
- [ ] Primer commit realizado: `chore: estructura inicial y archivos de contexto`
