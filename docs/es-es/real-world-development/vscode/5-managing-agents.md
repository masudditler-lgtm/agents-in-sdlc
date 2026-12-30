---
title: "Ejercicio 5 - Gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los agentes pueden realizar tareas largas o trabajar en segundo plano. Desde Mission control puedes supervisar sus sesiones, revisar solicitudes de extracción y proporcionar indicaciones adicionales.

## Escenario

El agente está implementando el modo de alto contraste y el equipo decide añadir también un modo claro. Orientarás la sesión activa para ampliar el alcance sin iniciar otra tarea independiente.

## Supervisa una sesión

1. Navega a la [página de agentes de Copilot][agents-page].
2. Revisa las tareas activas y completadas.
3. Selecciona la sesión relacionada con el modo de alto contraste.
4. Observa la preparación del entorno, las herramientas usadas y los cambios propuestos.

## Orienta el trabajo

Desde el diálogo de la sesión activa, añade:

```plaintext
While we are working on a high contrast mode, also add a light mode. There should be a switch for both modes, and users should be able to select their preferred display mode.
```

Copilot incorporará la nueva solicitud a su flujo de trabajo. Espera a que complete la etapa actual y revisa el nuevo alcance.

## Revisa la solicitud de extracción

En la PR resultante:

- revisa los archivos modificados;
- confirma el modo claro y el modo de alto contraste;
- comprueba el almacenamiento local;
- verifica las etiquetas ARIA y la navegación por teclado;
- aprueba los flujos de trabajo necesarios;
- espera a que pasen las comprobaciones.

Puedes solicitar cambios etiquetando a `@copilot` en un comentario o en una línea concreta del código.

## Resumen

Has supervisado una sesión de agente y orientado su trabajo mientras estaba en curso. Continúa revisando las solicitudes de extracción con los mismos estándares que aplicas al código escrito por personas.

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

[previous-lesson]: ../4-custom-agents/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
