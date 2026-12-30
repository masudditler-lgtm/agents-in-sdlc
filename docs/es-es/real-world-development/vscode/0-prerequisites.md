---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios de VS Code, debes preparar todo. Crearás una copia del repositorio Tailspin Toys, iniciarás un [codespace][codespaces] y confirmarás que GitHub Copilot Chat funciona en el editor.

## Configurar el repositorio del laboratorio

1. En una ventana nueva del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Selecciona **Use this template** y después **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las indicaciones de los responsables. En caso contrario, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

   ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio creado (**nombre-de-organizacion-o-usuario/nombre-del-repositorio**).

## Crear un codespace

[GitHub Codespaces][codespaces] permite escribir, ejecutar y depurar código desde el navegador.

1. Navega al repositorio recién creado.
2. Selecciona el botón verde **Code**.

   ![Botón Code](../../../_images/ex0-code-button.png)

3. Selecciona **Codespaces** y después el botón **+**.

   ![Crear un codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Volverás al codespace en un ejercicio posterior. Déjalo abierto por ahora.

> [!NOTE]
> El taller puede ejecutarse en un codespace o en un [dev container][dev-containers] local. Si trabajas localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando se te solicite.

## Resumen

Has creado una copia del repositorio y un codespace preparado para las prácticas de VS Code.

## Siguiente paso

Continúa con [Ejercicio 1 - Instrucciones personalizadas][next-lesson].

## Recursos

- [Introducción a GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/
