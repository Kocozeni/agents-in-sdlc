---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El agente de GitHub Copilot en la nube puede trabajar de forma asincrónica y autónoma, pero sigue siendo importante supervisar las tareas.

En esta lección:

- explorarás la página de agentes para supervisar las tareas;
- dirigirás una sesión activa para solicitar funcionalidades adicionales.

## Revisa las tareas del agente

1. Navega a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa las tareas asignadas, tanto en el panel principal como en el lateral.
3. Selecciona una tarea activa y revisa los pasos realizados por Copilot.
4. Utiliza el panel de solicitudes de incorporación de cambios para supervisar los archivos modificados.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo y el enfoque empleado por Copilot.

## Dirige una sesión activa

Para solicitar que el modo de alto contraste incluya también un modo claro:

1. Selecciona la sesión relacionada con el modo de alto contraste.
2. Espera a que indique que ha terminado la configuración y ha iniciado el trabajo.
3. En el diálogo **Steer active session while Copilot is working**, envía esta instrucción:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

4. Pulsa <kbd>Enter</kbd> para enviarla.
5. Comprueba cómo Copilot incluye la petición en su flujo de trabajo.

## Resumen

Has supervisado tareas activas y has dirigido una sesión en curso para ajustar su alcance.

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
