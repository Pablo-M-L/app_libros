# M0 — Mentalidad y Definición · Concepto

#concepto #mentalidad #definicion

---

## Conceptos clave

- **Tú eres el Director, la IA es el músico.** La IA no toma decisiones, ejecuta las tuyas. Instrucciones vagas producen invenciones; instrucciones precisas producen exactamente lo que necesitas.
- **Contexto vs. memoria.** La memoria es temporal y tiene límite dentro de una sesión. El contexto es información que tú proporcionas explícitamente (archivos, resúmenes). Los archivos de contexto del proyecto son la memoria permanente de la IA. El contexto puede ser inyectado automáticamente por el editor según la herramienta: Claude Code carga `CLAUDE.md`; Antigravity, Cursor y OpenCode cargan `AGENTS.md` (y `GEMINI.md` tiene precedencia sobre `AGENTS.md` si existe). Verifica qué carga tu herramienta antes de asumir que tienes que pegarlo tú.
- **Una sesión = una tarea.** Sesiones largas degradan la calidad: la IA pierde convenciones, mezcla estilos, contradice decisiones anteriores. Sesiones cortas y concretas son lo que separa proyectos que terminan de proyectos que se abandonan.
- **El prompt tiene estructura:** `ROL + CONTEXTO + TAREA + RESTRICCIONES`. En proyectos de juego se añade `COMPORTAMIENTO FÍSICO`.
- **Verificar antes de continuar.** Tras cada tarea: ¿funciona?, ¿hizo algo que no pediste?, ¿entiendes qué hizo? Un error no detectado en el módulo 4 puede romper todo en el módulo 5.
- **Arquitectura cliente-pesado** (específico de juegos): la lógica del juego vive en el cliente (motor); el servidor solo persiste datos al terminar la partida.
- **Definición antes del código.** El módulo de definición produce `REQUIREMENTS.md`, que es la fuente de verdad del propósito del proyecto. Todo lo que la app NO hace debe estar tan claro como lo que sí hace.
- **Funcionalidades core vs. opcionales.** Las core son las que hacen que el producto tenga sentido; las opcionales pueden esperar. En caso de duda, es opcional.

---

## Decisiones de diseño

- Decidir desde el inicio si el proyecto es una app estándar (lógica en servidor) o un juego (arquitectura cliente-pesado) — cambia cómo se estructura el contexto.
- Definir `REQUIREMENTS.md` completo (qué hace, qué no hace, quién lo usa, MVP) antes de tocar ninguna tecnología.
- Establecer el flujo de actores del proyecto: Claude app para planificación → tú como director → agente de código (OpenCode/Antigravity/Cursor) para ejecución → Claude Code para análisis de bugs complejos.
- Verificar qué archivo carga automáticamente la herramienta al iniciar sesión (`CLAUDE.md` en Claude Code; `AGENTS.md` en Antigravity/Cursor/OpenCode) — esto define cuánto contexto manual necesitas en cada sesión.

---

## Patrones y comandos

> ⚠️ Si tu editor (Antigravity u otro) inyecta automáticamente los archivos de contexto del proyecto, el arranque de sesión se reduce a una línea con la tarea del día. Verifica qué carga tu editor antes de usar estos prompts completos.

|Prompt|¿Siempre necesario?|
|---|---|
|Arranque de sesión|Solo si el editor no inyecta contexto|
|Mini-contexto|Solo si el editor no inyecta contexto|
|Anti-alucinaciones|✅ Siempre al tocar código existente|
|Contrato de verificación|✅ Siempre en tareas críticas|
|Checkpoint de contexto|✅ Siempre en sesiones largas (+15 mensajes)|

**Prompt de arranque de sesión** _(solo si el editor no inyecta contexto)_:

```
Contexto: proyecto [nombre], stack [tecnologías].
Convenciones en AGENT.md y docs/. Hoy implementamos [tarea concreta].
```

**Mini-contexto en cada prompt** _(solo si el editor no inyecta contexto)_:

```
APP: nombre | TECH: stack | TAREA: descripción concreta | RESTRICCIÓN: lo más relevante del .cursorrules
```

**Si el editor inyecta contexto automáticamente**, el arranque de sesión es simplemente:

```
Hoy implementamos [tarea concreta].
```

**Frase de control anti-alucinaciones** _(añadir al final de prompts sobre código existente)_:

```
Si encuentras algún problema o necesitas hacer cambios no previstos, detente y explícamelo antes de proceder.
```

**Contrato de verificación para tareas críticas:**

```
Antes de aplicar cualquier cambio, dime:
1. Qué archivos vas a modificar
2. Qué efectos secundarios puede haber
3. Si hay algún paso que no puedas hacer sin más información
Espera mi confirmación antes de proceder.
```

**Checkpoint de contexto (tras +15 mensajes):**

```
Resume en 5 puntos qué hemos implementado y cuál es el estado actual.
```

---

## Errores comunes

- Dar dos tareas en un mismo prompt — cada tarea es una sesión.
- Continuar construyendo sobre código que la IA generó sin pedir permiso (se desvió, inventó).
- No hacer commit antes de pedir un cambio grande — sin punto de retorno.
- Pegar archivos enteros como contexto cuando bastan 2-3 líneas relevantes.
- Pegar el stack trace completo en vez del error exacto + contexto mínimo.
- Saltar la definición del proyecto y empezar a codificar — `REQUIREMENTS.md` no es opcional.
- Asumir que funciona sin verificar — ver `// ... resto igual` en código generado indica archivo incompleto.
- En juegos: no definir `GAMEDESIGN.md` antes de implementar física — la IA inventará valores distintos en cada sesión.
- Pegar contexto manualmente que el editor ya inyecta automáticamente — contamina la ventana de contexto con información duplicada y consume tokens innecesarios.

---

## Checklist rápido

- [ ] Leer este módulo antes de arrancar cualquier proyecto
- [ ] Verificar qué archivos inyecta automáticamente el editor al iniciar sesión
- [ ] Explorar la idea con Claude app antes de abrir el agente de código
- [ ] Definir datos del proyecto: nombre, problema que resuelve, tipo, usuario objetivo, necesita login, funciona en móvil/offline, integraciones
- [ ] Separar funcionalidades core (sin ellas no tiene sentido) de opcionales
- [ ] Definir explícitamente qué NO hace el proyecto
- [ ] Producir `REQUIREMENTS.md` cerrado antes de pasar a M1
- [ ] Decidir la arquitectura: app estándar vs. cliente-pesado (juego)
- [ ] Si es juego: planificar `GAMEDESIGN.md` con valores físicos concretos
- [ ] Establecer el hábito de sesiones cortas con una sola tarea
- [ ] Verificar cada resultado antes de continuar al siguiente paso