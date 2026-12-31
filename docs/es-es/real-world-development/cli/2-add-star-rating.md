---
title: "Lección 2 - Añadir valoraciones con estrellas: una mejora rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y combinarlo como primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, es el momento de realizar el primer cambio en el proyecto. Será pequeño: los juegos ya tienen una valoración en sus datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una conversación de Copilot centrada en una rama de características;
- pedirás al agente que realice un cambio pequeño;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para comprobarlo en un navegador reenviado;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Empieza una conversación

1. Vuelve al codespace.
2. Abre el terminal si está cerrado.
3. Inicia Copilot con:

   ```bash
   copilot --yolo
   ```

4. Crea una rama de características y pide al agente que muestre `starRating` en las tarjetas.

## Revisa el cambio

Utiliza `/diff` para ver los archivos modificados. Ejecuta la aplicación y abre la URL reenviada para comprobar que aparece la valoración.

## Crea la solicitud de incorporación de cambios

Revisa el cambio una vez más, crea la solicitud de incorporación de cambios y combínala después de que superen las comprobaciones requeridas.
