# Prompts — referencia y prompts fijos

---

## Entrada de prompt

## [agente] — [contexto en una línea]
⭐ _(marcar si es reutilizable tal cual)_

**Prompt:**
```
[prompt exacto]
```

---

---

## Prompts fijos del flujo

### Cierre de sesión
> Pegar al final de cada sesión de Claude Code.

```
Cierra esta sesión. Lee los archivos que creaste o modificaste
y genera un bloque para añadir al log con este formato exacto:

## Sesión N — [título breve de lo que se hizo]

### Entregables
- [archivo o funcionalidad — una línea]

### Decisiones no obvias
- [solo las que no se derivan del plan inicial ni del stack]

### Breaking changes
| Paquete | Cambio |
|---|---|

Si no hubo decisiones no obvias o breaking changes, escribe "—".
No incluyas explicaciones fuera del bloque.
```

---

### Cierre de módulo
> Pegar en una sesión final de Claude Code que lee el log completo.

```
Lee el log completo de este módulo y el estado actual del código.
Genera el bloque de cierre del módulo con este formato exacto:

## Cierre del módulo

### Entregables totales
- [consolidado sin duplicados]

### Decisiones permanentes
- [las que afectan al proyecto a largo plazo]

### Breaking changes acumulados
| Paquete | Cambio |
|---|---|

### Para el próximo proyecto
- [aprendizajes que trascienden este proyecto]
```
