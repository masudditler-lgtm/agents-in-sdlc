---
title: "Lección 7 - Crear y usar un agente de control de calidad"
description: "Crea un agente personalizado de control de calidad que combine los requisitos del problema, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has usado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás esas capacidades en un agente personalizado con un proceso de control de calidad claramente definido.

En esta lección:

- explorarás cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP.
- crearás y revisarás un perfil reutilizable de control de calidad.
- seleccionarás el agente de control de calidad y revisarás sus resultados frente al problema de filtrado.

## Escenario

Tailspin Toys quiere realizar una revisión uniforme de los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento del navegador antes de abrir una solicitud de extracción (PR). Un agente personalizado puede coordinar ese proceso de control de calidad y proporcionar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito del agente, sus instrucciones y las herramientas disponibles. Para este taller, definirás una función de control de calidad en `.github/agents/qa.agent.md` y la seleccionarás en Copilot CLI.

Las personalizaciones que has usado tienen trabajos distintos. Las instrucciones del repositorio describen los estándares del equipo. La habilidad `quality-checks` empaqueta comprobaciones repetibles. Playwright MCP proporciona herramientas del navegador. El perfil de control de calidad indica a Copilot cómo usar esas capacidades para evaluar los requisitos e informar de los resultados. No los sustituye ni requiere otra conversación.

## Crea el perfil de control de calidad

Antes de abrir la PR de la característica, pedirás a Copilot que cree un perfil reutilizable de control de calidad. El perfil definirá tanto las comprobaciones que realiza el control de calidad como los límites que debe respetar.

1. Vuelve a tu Codespace y confirma que la conversación de filtrado está en el modo Interactivo.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Revisa el perfil

Antes de usar el nuevo agente, revisa su perfil para confirmar que Copilot ha capturado el flujo de trabajo y los límites previstos para el control de calidad. Así se evita que un agente incompleto o demasiado amplio modifique la característica cuando solo quieres verificarla.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. El campo `description` es obligatorio; `name` es opcional, pero incluirlo proporciona al agente un nombre claro en la interfaz.
3. Lee las instrucciones del perfil y confirma que el control de calidad empieza con los requisitos, sigue las instrucciones del repositorio, ejecuta la habilidad `quality-checks` y usa Playwright MCP.
4. Confirma que el control de calidad informa con pruebas de apoyo, pregunta antes de cambiar el código de implementación y no confirma cambios ni abre solicitudes de extracción.
5. Si al perfil generado le falta alguna de estas responsabilidades o límites, pide al agente predeterminado que lo revise antes de continuar.

## Ejecuta el control de calidad frente al problema

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la misma conversación de filtrado después de crear el perfil y, después, selecciona el control de calidad para que pueda usar el problema y las decisiones de planificación que ya están en el contexto.

1. Activa el agente con la siguiente solicitud:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, puede que no aparezca en la lista de agentes disponibles. Está creado y el comando anterior lo activará.

2. Usa la siguiente solicitud para pedir al agente de control de calidad que revise la característica:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. ¡El agente de control de calidad se pone a trabajar!
4. ¡Revisa el informe que proporciona cuando termina!

## Resumen y próximos pasos

Has añadido una función reutilizable de especialista al flujo de trabajo y has revisado su trabajo. En esta lección:

- exploraste cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP.
- creaste y revisaste un perfil reutilizable de control de calidad.
- seleccionaste el agente de control de calidad y revisaste sus resultados frente al problema de filtrado.

Ahora tienes lista para revisar la implementación, la actualización de la habilidad, el perfil de control de calidad, las pruebas y el informe de verificación. Ahora, [reunirás todo en una PR de característica y usarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
