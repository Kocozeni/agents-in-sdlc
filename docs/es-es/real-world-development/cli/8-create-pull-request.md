---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios"
description: "Revisa el filtrado, las instrucciones, la habilidad, el perfil de QA y las pruebas; después crea una solicitud de incorporación de cambios y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora revisa todos los cambios juntos y abre una solicitud de incorporación de cambios. Esta vez permitirás que **Agent Merge** gestione el ciclo de la solicitud.

## Introducción a Agent Merge

**Agent Merge** puede corregir comprobaciones de integración continua bloqueantes, responder a comentarios de revisión y realizar rebases. Cuando el repositorio lo permite, también puede activar la combinación automática.

## Gestiona la solicitud

1. Abre el diálogo del agente con `/agent`.
2. Selecciona **Default**.
3. Crea la solicitud con `/pr create`.
4. Activa la combinación con `/pr agentmerge`.
5. Espera a que finalicen las comprobaciones y revisa el resultado antes de autorizar la combinación.
