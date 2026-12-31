---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: agente de GitHub Copilot en la nube →][next-lesson]

El contexto es fundamental cuando se trabaja con inteligencia artificial generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información de contexto, debes asegurarte de que esa información esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esas indicaciones.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación;
- añadirás un estándar nuevo aplicable a todo el repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no ejecutarás un aviso de comparación antes/después: el agente en la nube trabaja de forma asincrónica en incidencias de GitHub.

## Archivos de instrucciones

Tailspin Toys dispone de directrices y requisitos para sus prácticas de desarrollo:

- La capa de datos siempre debe tener pruebas unitarias.
- La interfaz debe tener un tema oscuro y una apariencia moderna.
- La documentación debe incluirse en el código mediante comentarios TSDoc.
- Cada archivo debe comenzar con un bloque de comentarios que describa su finalidad.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, enviado a Copilot en todas las solicitudes del repositorio;
- `.github/instructions/*.instructions.md`, específicos para tareas o tipos de archivo.

> [!NOTE]
> Copilot CLI y el agente de Copilot en la nube utilizan los archivos de instrucciones del repositorio y los archivos con `applyTo` al generar código.

## Añade un estándar nuevo

Crea una rama y añade las siguientes líneas a la sección **Code formatting requirements** de `.github/copilot-instructions.md`:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Guarda el archivo. Confirma y envía la rama, abre una solicitud de incorporación de cambios y combínala en `main`.

```bash
git checkout -b custom-instructions-cloud
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

## Resumen

Has añadido un estándar nuevo aplicable a todo el repositorio. El agente en la nube lo tendrá en cuenta al generar solicitudes de incorporación de cambios.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
