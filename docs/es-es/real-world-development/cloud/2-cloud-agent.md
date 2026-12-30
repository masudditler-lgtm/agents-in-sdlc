---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Son pocas, si existen, las organizaciones que no tienen deuda técnica. Puede ser deuda por vulnerabilidades sin resolver, código heredado que necesita actualizaciones o solicitudes de características que llevan mucho tiempo en la lista de pendientes porque nunca hay tiempo para implementarlas. El agente en la nube de GitHub Copilot está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, genera una PR en borrador lista para que un desarrollador humano la revise. Así puede descargar trabajo tedioso, acelerar el desarrollo y liberar a las personas para que se concentren en tareas de mayor alcance.

Explorarás los siguientes aspectos:

- personalizar el entorno para generar código;
- garantizar operaciones seguras;
- la importancia de definir problemas con precisión;
- asignar problemas a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica que quiere resolver. Los contratistas que crearon la primera versión dejaron la documentación en un estado poco adecuado; de hecho, apenas existe. Como primer paso, quieren añadir comentarios TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quieren que la página de detalles de cada juego muestre títulos relacionados de la misma categoría para facilitar la navegación. No necesitan una implementación pulida: quieren algo utilizable para realizar pruebas de aceptación de la experiencia de usuario.

## Presentación del agente en la nube

El [agente en la nube de GitHub Copilot][copilot-agents] puede realizar tareas en segundo plano, igual que una persona desarrolladora. Puede trabajar de varias formas, incluida [la asignación de un problema de GitHub a Copilot][assign-issue]. Una vez asignado, Copilot crea una solicitud de extracción en borrador, prepara un entorno y comienza la tarea. Puedes consultar la sesión mientras está en curso o después de finalizar. Cuando esté lista para revisión, te notificará en la solicitud de extracción.

## La importancia de unas instrucciones bien definidas

GitHub Copilot no sustituye el pensamiento. Incluso las operaciones aparentemente sencillas tienen complejidad. [Define las tareas del agente en la nube con precisión][cloud-agent-best-practices]. Trátalo como a una pareja de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por la incorporación de IA generativa.

## Instrucciones personalizadas del repositorio

Antes de asignar trabajo, revisa los archivos de instrucciones incluidos en el repositorio:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que aplica las instrucciones a archivos `**/*.test.ts`.

Cuando asignes el problema `Code lacks documentation`, revisa en la PR resultante los comentarios TSDoc, las convenciones de TypeScript y los encabezados de archivo.

## Configuración del entorno de desarrollo

Crear código suele requerir un entorno específico y scripts de configuración. El agente en la nube usa [GitHub Actions][github-actions] y puede personalizarse mediante el flujo de trabajo especial `.github/workflows/copilot-setup-steps.yml`.

Este flujo de trabajo se ejecuta antes de que Copilot empiece y permite acceder a las herramientas y dependencias necesarias. En el laboratorio ya está configurado para proporcionar Node.js, las dependencias del proyecto, los binarios de Playwright para las pruebas de extremo a extremo y la base de datos SQLite migrada y poblada.

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Migrate + seed the local SQLite database
        run: npm run db:setup
```

El disparador `workflow_dispatch` permite ejecutar el flujo manualmente desde la pestaña **Actions** para probarlo antes de esperar a que lo ejecute Copilot.

## Añadir documentación

La documentación suele quedar obsoleta o no existir. Asignaremos un problema para que Copilot genere la documentación necesaria.

1. Navega al repositorio en github.com.
2. Selecciona la pestaña **Issues** y después **New issue**.
3. Selecciona **Blank issue**.
4. Establece el título como `Code lacks documentation`.
5. Establece la descripción como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Crea el problema y selecciona **Assign to Copilot**.
7. Selecciona **Assign**.
8. Abre la solicitud de extracción en borrador generada, titulada como `[WIP]: Code lacks documentation`.
9. Revisa la lista de tareas y sigue la sesión de Copilot desde **View session**.

> [!CAUTION]
> El trabajo puede tardar varios minutos. Copilot debe preparar el entorno, analizar el proyecto y determinar el enfoque.

## Añade una sección de juegos relacionados

El agente en la nube permite dividir el trabajo: puedes crear una tarea mientras Copilot trabaja en otra.

1. Crea un problema titulado `Show related games on the game details page`.
2. Usa esta descripción:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. Crea el problema y selecciona **Assign to Copilot**.
4. Después de asignarlo, volverás a ver la reacción con 👀 en el primer comentario, lo que indica que Copilot está trabajando.

## Resumen y próximos pasos

Esta lección ha explorado el [agente en la nube de GitHub Copilot][copilot-agents]. Puedes asignar problemas a Copilot para que trabaje de forma asincrónica y resuelva deuda técnica, cree características o migre código.

Ahora pasarás a crear y usar agentes personalizados. El [agente en la nube también puede usar servidores MCP][cloud-agent-mcp].

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar problemas de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[github-actions]: https://docs.github.com/actions
