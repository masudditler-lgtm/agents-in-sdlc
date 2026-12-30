---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los ejercicios anteriores pediste al agente en la nube de Copilot que asumiera tres tareas diferentes para mejorar la experiencia de usuario y añadir funcionalidad. Aunque el agente está diseñado para trabajar de forma asincrónica y autónoma, supervisar esas tareas sigue siendo importante.

Dispones de varias herramientas para gestionar las tareas asignadas al agente en la nube, incluida [la página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes ver todas las tareas de agentes que tienen solicitudes de extracción abiertas, revisar las operaciones realizadas e incluso orientar una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube;
- orientarás una sesión en curso para solicitar funcionalidad adicional.

## Escenario

Después de asignar al agente la creación del modo de alto contraste, el equipo consideró apropiado añadir también un modo claro. Como ya se estaban modificando los estilos del sitio y añadiendo controles de conmutación, parecía lógico incluir esta funcionalidad. Orientarás el trabajo del agente para que añada tanto el modo claro como el de alto contraste.

## Revisa las tareas del agente en la nube de Copilot

Vamos a comprobar el estado actual de todas las tareas asignadas.

1. Navega hasta la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas en el panel principal y en el panel izquierdo. Deberías ver las tareas asignadas a Copilot, entre ellas:
   - actualizar la documentación del código;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste al sitio web.
3. Selecciona una tarea en ejecución y revisa las operaciones realizadas por Copilot. Pueden incluir:
   - registrar el código del repositorio;
   - crear el entorno de trabajo;
   - configurar servidores MCP;
   - ejecutar los pasos necesarios para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo de Copilot y el enfoque que haya utilizado.

4. Fíjate también en el panel de solicitudes de extracción (PR) que aparece a la derecha. Permite supervisar la PR y los archivos modificados.

## Orientar al agente en la nube

Ahora que has visto las tareas activas, vamos a pedir a Copilot que incluya el control de modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la adición del modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

   ![Sesión de accesibilidad en Mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y empezado el trabajo.
3. En el diálogo **Steer active session while Copilot is working**, añade la siguiente solicitud:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarea del agente en la nube en la página de agentes con el diálogo de orientación destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la solicitud.
5. Observa cómo Copilot reconoce la solicitud y la incorpora a su flujo de trabajo.

## Deja que Copilot haga su trabajo

Como antes, Copilot continuará trabajando en la tarea actualizada. Incorporará la nueva solicitud a su flujo después de completar el paso concreto en el que se encontraba cuando enviaste el mensaje.

Como la ejecución puede tardar varios minutos, puedes aprovechar para reflexionar sobre todo lo aprendido.

## Resumen y próximos pasos

Esta lección ha explorado la página de agentes de Copilot, tu centro principal para supervisar y orientar las tareas del agente en la nube de GitHub Copilot. Desde Mission control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o aportar indicaciones adicionales.

Has aprendido a:

- explorar Mission control y la página de agentes para supervisar las tareas del agente en la nube;
- redirigir una sesión en curso para solicitar funcionalidad adicional.

Mientras Copilot termina las características de accesibilidad, podemos pasar a [iterar sobre las solicitudes de extracción creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
