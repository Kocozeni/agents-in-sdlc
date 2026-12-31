---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

El agente de GitHub Copilot en la nube puede realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, genera una solicitud de incorporación de cambios en borrador para que una persona la revise.

## Escenarios

Tailspin Toys quiere reducir su deuda técnica y mejorar el descubrimiento de juegos. Por ejemplo, se puede asignar al agente en la nube la tarea de añadir comentarios TSDoc a las funciones exportadas o crear una sección de juegos relacionados en la página de detalles.

## Presentación del agente en la nube

[El agente en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede trabajar en segundo plano como lo haría un desarrollador. Cuando asignas una incidencia, crea una solicitud de incorporación de cambios en borrador, configura un entorno y comienza a trabajar. Puedes seguir su sesión y revisar la solución propuesta.

## Instrucciones claras

No hay una forma automática de evitar el razonamiento. Las tareas complejas requieren instrucciones con un alcance claro. Trata al agente como a una pareja de programación asistida por inteligencia artificial y divide el trabajo en etapas.

## Asigna las incidencias

1. Abre el repositorio en GitHub.
2. Selecciona la pestaña **Incidencias** y crea una incidencia nueva.
3. Establece el título como `Code lacks documentation`.
4. Describe que las funciones y los métodos deben incluir comentarios TSDoc cuando sean útiles.
5. Selecciona **Asignar a Copilot**.
6. Observa la solicitud de incorporación de cambios y sigue la sesión hasta que esté lista para revisión.

Después asigna una segunda incidencia:

- título: `Show related games on the game details page`;
- añade una ayuda de acceso a datos en `src/lib/` que devuelva juegos de la misma categoría;
- muestra una sección **Related games** en la página de detalles;
- gestiona el caso en que no existan juegos relacionados;
- añade pruebas unitarias y confirma que todas las pruebas pasan.

## Recursos

- [Acerca del agente de GitHub Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Configuración del entorno del agente en la nube][setup-workflow]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
