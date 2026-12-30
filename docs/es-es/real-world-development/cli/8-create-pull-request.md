---
title: "Lección 8 - Crear y fusionar la PR de la característica"
description: "Revisa juntos el filtrado, las instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas; después, crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ha llegado el momento de revisarlos juntos y abrir una solicitud de extracción. Fusionaste tú mismo la solicitud de extracción (PR) de la puntuación con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente, separaríamos la característica, las actualizaciones de las instrucciones, la actualización de la habilidad y el agente de control de calidad en varias PR. Para agilizar el taller, hemos mantenido todo el flujo de filtrado y calidad en una conversación y una rama, y todo ese trabajo se incluirá en esta PR.

En esta lección:

- conocerás qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- revisarás el cambio completo de la característica y las pruebas de verificación.
- crearás la PR del filtrado.
- habilitarás Agent Merge solo después de la revisión y confirmarás que la PR se ha fusionado.

## Escenario

A lo largo del flujo de trabajo del filtrado, has usado Copilot para planificar, implementar y verificar una característica. Tailspin Toys quiere ahora automatizar el trabajo restante de la PR, pero mantener la autorización de la fusión bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de extracción. Cuando lo activas, Copilot resuelve los elementos que bloquean la PR —corrigiendo las comprobaciones fallidas de integración continua (CI), respondiendo a comentarios de revisión y haciendo un rebase cuando hace falta— y después habilita la fusión automática de GitHub cuando el repositorio lo permite.

Hasta ahora has seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitar Agent Merge.

## Usa Agent Merge para gestionar la PR

Con todo el código creado, vamos a revisarlo junto, crear la PR y permitir que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el diálogo del agente introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo haya terminado correctamente, realizará la fusión.
7. Comprueba que aparece un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita las aprobaciones obligatorias, las protecciones de rama, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si queda bloqueado, lee la razón indicada y completa tú la fusión revisada manualmente cuando el repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo, entre ellas la generación de código, las pruebas y validaciones, y ahora el proceso de solicitudes de extracción.:

- conociste qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- revisaste el cambio completo de la característica y las pruebas de verificación.
- creaste la PR del filtrado.
- habilitaste Agent Merge solo después de la revisión y confirmaste que se había fusionado la PR.

Ahora, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para contexto, modelos, uso compartido y delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de extracción con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
