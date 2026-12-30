---
title: "Lección 3 - Modos de agente: Plan y Piloto automático"
description: "Usa Plan para acordar un enfoque, Piloto automático para crear filtros a partir de un problema e Interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una característica pequeña a nuestro proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para integrarse en el flujo de trabajo existente de una organización y garantizar que creemos las cosas correctas de la forma adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso de desarrollo típico dirigido por agentes: comenzarás usando un problema para generar una característica nueva, te asegurarás de que el código sea válido, comprobarás que la característica se comporta como se espera y, finalmente, la fusionarás correctamente en el proyecto.

> [!NOTE]
> Continuarás con la misma conversación y rama mientras avanzas por el flujo de la característica. Normalmente tendrías ramas o solicitudes de extracción distintas para los diferentes tipos de archivos, pero usaremos este atajo para centrarnos en los conceptos principales.

Para empezar, en esta lección:

- iniciarás una conversación nueva de Copilot a partir de un problema de GitHub.
- definirás los requisitos en el modo Plan.
- implementarás la característica nueva en el modo Piloto automático.
- revisarás el código.
- validarás la característica manualmente en un navegador reenviado.

A medida que continúes con esta característica, actualizarás las instrucciones del repositorio, personalizarás la habilidad `quality-checks`, añadirás validación con MCP, crearás un agente de control de calidad y abrirás la solicitud de extracción de la característica.

## Escenario

El catálogo de Tailspin Toys está creciendo y los visitantes necesitan reducir los juegos por categoría y editor. El problema pendiente describe la característica, pero algunos detalles, como la combinación de categorías, necesitan acuerdo antes de escribir código. Usarás el modo Plan para resolver estas decisiones y, después, autorizarás una implementación limitada con Piloto automático.

## Contexto

Introducir agentes de programación con IA en el flujo de desarrollo no cambia los fundamentos. Si acaso, ¡los hace aún más importantes! La mayoría de los desarrolladores sigue un flujo similar:

1. Empezar con un problema registrado que describe lo que hay que hacer.
2. Crear un plan de lo que hay que desarrollar.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de extracción (PR).
7. Una vez que el código haya sido revisado y el proceso de integración continua haya terminado correctamente, fusionar el código.

> [!NOTE]
> Según tu equipo y organización, los detalles exactos pueden variar, pero la mayoría será una adaptación del proceso anterior.

Al seguir este enfoque estándar, te aseguras de que el código generado por IA cumple los requisitos establecidos y pasa por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar entre modos:

- **Interactive**: Tú y el agente trabajáis juntos. El agente propone cambios y espera tu respuesta antes de continuar.
- **Plan**: El agente crea primero un plan y no puede editar los archivos del proyecto.
- **Autopilot**: El agente trabaja de forma autónoma: escribe código, ejecuta pruebas y repite el proceso hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y, después, usa el modo Piloto automático para implementarlo.

## Comienza a partir del problema

Antes de empezar el trabajo de filtrado, vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén listos.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de la puntuación con estrellas está fusionada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todos los problemas.
8. Usa las flechas para seleccionar el problema titulado **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir el problema a la solicitud y volver a la pestaña **Session**.

Observa que la solicitud comienza ahora con `#7` (o un número similar). El `#` permite incorporar el contexto de un problema o una solicitud de extracción (PR) de GitHub.

## Planifica la característica de filtrado

La planificación te permite definir el enfoque para implementar una característica o realizar tareas antes de entregarla a Copilot. Para cualquier trabajo complejo, es recomendable dedicar tiempo a planificar. Vamos a cambiar al modo Plan y pedir a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador de modo situado debajo de la solicitud muestra **Plan**.
2. Después de la referencia al problema añadida en el paso anterior, introduce la siguiente solicitud:

   ```plaintext
   Create a plan for implementing this feature.
   ```

¡Copilot se pondrá a trabajar en el plan! Primero explorará el proyecto y, después, determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre cómo deben funcionar las capacidades de filtrado. Respóndelas según tus preferencias. ¡Aquí no hay respuestas incorrectas!
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprueba el Piloto automático

Con el plan escrito y revisado, ¡ha llegado el momento de implementarlo! Vamos a dejar que Copilot haga su trabajo usando el Piloto automático.

Piloto automático permitirá a Copilot iterar sobre el problema hasta que considere que está completo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar en tu versión instalada.
2. Confirma que el indicador de modo situado debajo de la solicitud muestra **Autopilot**.
3. Observa cómo Copilot itera siguiendo el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de que faltan dependencias o de un conflicto de puerto, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

Una vez generado el código, debe revisarse antes de fusionarse, como ocurre con cualquier otro código. Vamos a revisar el código y ejecutar el sitio para asegurarnos de que todo se muestra correctamente.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactivo. Confirma que el indicador de modo ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` y revisa la implementación del filtrado y las pruebas.
3. Compara el resultado con el problema y las decisiones que tomaste durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista del diff.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva funcionalidad

Vale, el código parece correcto, ¿pero funciona? Vamos a iniciar la aplicación como antes y abrir el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Abrir en el navegador**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el comportamiento de restablecimiento y de resultados vacíos coincide con el problema y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y próximos pasos

Has usado diferentes modos de conversación para crear y revisar una característica. En esta lección:

- iniciaste una conversación nueva de Copilot a partir de un problema de GitHub.
- definiste los requisitos en el modo Plan.
- implementaste la característica nueva con el modo Piloto automático.
- revisaste el código.
- validaste la característica manualmente en un navegador reenviado.

Ahora profundizaremos un poco más en cómo se genera el código para asegurarnos de que siga las prácticas documentadas, [usando instrucciones personalizadas][next-lesson].

## Recursos

- [Piloto automático en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
