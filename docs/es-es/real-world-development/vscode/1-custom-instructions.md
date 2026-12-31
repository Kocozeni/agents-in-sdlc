---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las instrucciones personalizadas permiten proporcionar a Copilot el contexto y las preferencias del proyecto.

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
4. Abre los archivos de instrucciones de Astro y Drizzle.

> [!NOTE]
> Los archivos de instrucciones solo se aplican a Copilot Chat y a la generación de código, no a las sugerencias automáticas de finalización.

## Añade un estándar

Añade las reglas siguientes a la sección **Code formatting requirements** de `.github/copilot-instructions.md`:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Confirma el cambio en tu rama.

## Siguiente paso

Continúa con el [Ejercicio 2: Modo agente][next-lesson].

[next-lesson]: ../2-agent-mode/
