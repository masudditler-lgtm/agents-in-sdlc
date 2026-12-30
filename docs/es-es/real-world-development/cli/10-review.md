---
title: "Lección 10 - Conclusión y próximos pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de extracción, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has usado GitHub Copilot CLI en un flujo de trabajo continuo con Tailspin Toys. Has:

- preparado un Codespace, instalado Copilot CLI, explorado el proyecto y encontrado el problema de filtrado preparado.
- añadido puntuaciones con estrellas, revisado el resultado en un navegador reenviado y fusionado manualmente tu primera solicitud de extracción (PR).
- comenzado con el problema de filtrado, definido el enfoque en el modo Plan, creado la característica en el modo Piloto automático y revisado el resultado en el modo Interactivo.
- guiado al agente con instrucciones personalizadas y, después, personalizado la habilidad existente `quality-checks` y usado las pruebas unitarias, el lint y las comprobaciones de tipos.
- añadido el servidor de Model Context Protocol (MCP) de Playwright y usado para explorar el filtrado en un navegador real.
- creado y seleccionado un agente personalizado de control de calidad (QA) para evaluar los requisitos, la cobertura, los resultados de la habilidad y las pruebas del navegador.
- revisado el cambio completo de filtrado y autorizado Agent Merge para la PR de filtrado.
- explorado comandos de barra para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Lo que has publicado

El taller tiene dos hitos de PR, cada uno en su propia rama creada a partir de `main` actualizado:

1. **Puntuaciones con estrellas:** muestra la propiedad existente `starRating` y un estado explícito de «sin puntuación» en las tarjetas de juegos.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la característica, personaliza el informe de `quality-checks`, crea un perfil de control de calidad e incluye las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su PR, has usado la misma conversación y rama. Hemos combinado ese trabajo en una sola PR para agilizar el taller.

## Distintos tipos de verificación

Has comprobado el código de varias maneras: pruebas automatizadas, tu propia inspección en el navegador y la exploración del navegador realizada por Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos, y mostró los resultados en el formato nuevo. El control de calidad reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas antes de crear la PR.

Las pruebas añadidas deben cubrir lagunas reales; una ejecución de control de calidad que no necesita nuevas pruebas puede ser correcta. Revisa el código y las pruebas antes de autorizar la fusión y actualiza las pruebas afectadas después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de control de calidad y configurado un servidor MCP. Reutiliza estas personalizaciones en varias conversaciones y ajústalas a las necesidades cambiantes de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especialistas y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Adapta el **modo y el modelo** a la tarea. Usa **Plan** para pensar el enfoque antes de crear la característica, **Interactive** para mantener el control en cambios centrados y **Autopilot** para tareas bien definidas. Elige un modelo más rápido para las ediciones rutinarias y uno más potente para el trabajo complejo.

El contexto sigue siendo tan importante como la infraestructura. Explicar claramente *qué* quieres crear, *por qué* y *cómo* cambia de manera significativa el resultado.

## Más por explorar

Ya has cubierto el flujo principal. Estas son algunas características adicionales de la CLI que merece la pena consultar:

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para conversar sobre un problema y obtener otra perspectiva.
- `/fleet` para coordinar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea independiente.
- `/delegate` para enviar una tarea al agente en la nube de Copilot.

## Próximos pasos

¡La mejor manera de mejorar con cualquier herramienta es seguir usándola! Utilízala en código de producción, en proyectos personales y en esa pequeña aplicación que llevas años teniendo en mente, pero que nunca has llegado a crear. Comparte tus aprendizajes con el equipo y aprende de los suyos. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente en la nube de Copilot][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de extracción][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
