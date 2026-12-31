---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI incluye comandos de barra que exponen funciones avanzadas y opciones de configuración.

En esta lección:

- usarás `/context` y `/compact` para gestionar el contexto;
- usarás `/model` para consultar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás opciones para trabajo paralelo, worktrees y delegación al agente en la nube.

## Explora el contexto

1. Desde la raíz del repositorio, inicia Copilot CLI.
2. Ejecuta:

   ```plaintext
   /context
   ```

3. Revisa el modelo, el uso de tokens y el espacio disponible.
4. Ejecuta `/compact`.
5. Vuelve a ejecutar `/context` y compara el resultado.
