---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Revisa los cambios generados por Copilot antes de aprobarlos.

### Seguridad

El agente en la nube trabaja de forma asincrónica y cuenta con restricciones de seguridad:

- Copilot solo puede leer el repositorio y escribir en la rama que utiliza;
- el agente se ejecuta dentro de GitHub Actions;
- los flujos de trabajo deben recibir la aprobación de una persona;
- el acceso a recursos externos está limitado de forma predeterminada.

## Revisa la documentación generada

1. Abre la solicitud de incorporación de cambios generada para añadir documentación.
2. Selecciona **Archivos modificados** y revisa los comentarios TSDoc, las convenciones de TypeScript y las cabeceras de archivos.
3. Vuelve a **Conversación** y aprueba los flujos de trabajo si están esperando aprobación.

> [!NOTE]
> La etiqueta **[WIP]** indica que Copilot sigue trabajando. Espera a que termine antes de revisar el resultado definitivo.

## Solicita cambios

Puedes comentar en la solicitud de incorporación de cambios y mencionar a `@copilot`. Copilot iniciará otra sesión para atender las solicitudes.

## Revisa las demás funcionalidades

Revisa la sección de juegos relacionados y las funciones de accesibilidad. Comprueba el alternador de modo, el almacenamiento local, los atributos ARIA y la navegación con el teclado.

> [!NOTE]
> Si los cambios no son adecuados, solicita nuevas modificaciones mediante comentarios en la solicitud de incorporación de cambios.

## Ejercicio opcional: seguir delegando

Asigna otras incidencias reales, por ejemplo:

- crear un formulario de interés de usuarios;
- implementar paginación;
- añadir validación de entradas y gestión de errores.

## Resumen

Has asignado incidencias, supervisado una sesión, creado y utilizado agentes personalizados y revisado las solicitudes de incorporación de cambios generadas.

[previous-lesson]: ../4-managing-agents/
