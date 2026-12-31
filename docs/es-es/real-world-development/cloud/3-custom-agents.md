---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados de GitHub Copilot para tareas o ámbitos concretos del flujo de desarrollo. Se definen mediante archivos Markdown en la carpeta `.github/agents` del repositorio o de forma global en `~/.copilot/agents`.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Comprueba el resultado y realiza iteraciones según tu entorno y tus escenarios.

## Escenario

Tailspin Toys quiere mejorar la accesibilidad de su plataforma. El equipo de diseño solicita un modo de alto contraste que las personas puedan activar y desactivar.

## Revisa el agente personalizado de accesibilidad

1. Abre `.github/agents/accessibility.md`.
2. Revisa los campos `name` y `description` del frontmatter.
3. Consulta sus responsabilidades, buenas prácticas, ejemplos y errores habituales.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios.

## Crea y asigna una incidencia

1. Navega al repositorio y crea una incidencia nueva.
2. Pon como título `Add high contrast mode to website`.
3. Describe que debe haber un conmutador, que la preferencia se conserve en el almacenamiento local y que el modo sea accesible.
4. Asigna la incidencia a Copilot.
5. Selecciona **Accessibility agent** en la lista de agentes personalizados.

El agente trabajará en segundo plano mientras tú continúas con otras tareas.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparar el uso de agentes personalizados en una organización][org-custom-agents]

---

| [← Lección anterior: Agente de GitHub Copilot en la nube][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
