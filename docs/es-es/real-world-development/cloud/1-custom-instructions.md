---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: agente en la nube de Copilot →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una manera concreta —o hay información de contexto que Copilot debe conocer— debes asegurar que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esas indicaciones para que Copilot entienda no solo *qué* debe hacer, sino *cómo* quiere que se haga.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos de instrucciones con ámbito por ruta;
- añadirás un nuevo estándar global del repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los entornos de VS Code y la CLI, aquí no ejecutarás una comparación antes/después: el agente en la nube de Copilot trabaja de forma asincrónica en problemas de GitHub, por lo que el efecto es más difícil de demostrar en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de extracción que genere el agente.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo. Incluyen:

- la capa de datos siempre necesita pruebas unitarias;
- la UI debe usar el modo oscuro y tener un aspecto moderno;
- la documentación debe añadirse al código mediante comentarios TSDoc;
- debe añadirse un bloque de comentarios al principio de cada archivo que describa su finalidad.

Mediante los archivos de instrucciones garantizarás que Copilot tenga la información necesaria para realizar las tareas conforme a estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias para que Copilot comprenda mejor tu estilo de programación y tus requisitos. Puedes especificar convenciones, bibliotecas preferidas y tipos de comentarios. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos.

Hay dos tipos de archivos:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot con **todas** las solicitudes del repositorio. Debe contener información general del proyecto.
- Los archivos `.github/instructions/*.instructions.md`, que proporcionan directrices para lenguajes, tipos de archivos o tareas concretas.

> [!NOTE]
> Copilot Chat, Copilot CLI y el agente en la nube de Copilot usan tanto las instrucciones del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.

### Buenas prácticas para gestionar archivos de instrucciones

- Mantén centradas las instrucciones globales en la descripción del proyecto, su estructura y los estándares generales.
- Usa `*.instructions.md` para instrucciones específicas de tipos de archivos o tareas.
- Usa lenguaje natural, indica ejemplos claros y proporciona contraejemplos cuando sea útil.

> [!TIP]
> Los proyectos que usan GitHub Copilot deberían disponer de una colección sólida de archivos de instrucciones. También puedes explorar [awesome-copilot][awesome-copilot] para encontrar plantillas, agentes personalizados y otros recursos.

[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses

## Explora los archivos de instrucciones del proyecto

Abre estas rutas en el editor o en la interfaz web de GitHub:

1. Abre `.github/copilot-instructions.md`.
2. Revisa su descripción del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y explora las instrucciones para Astro, Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`, que determina qué archivos cumplen el patrón; por ejemplo, `**/*.test.ts`.
5. Revisa las instrucciones específicas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** establece los estándares de programación, pero todavía no exige documentación dentro del código. En los siguientes pasos añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Añade un estándar nuevo al repositorio

El único cambio de edición en este ejercicio añade una regla global: la documentación debe incluirse en el código mediante comentarios TSDoc y un encabezado a nivel de archivo.

1. Desde el terminal del codespace, crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md`.
3. Localiza la sección **Code formatting requirements**, cerca de la línea 27.
4. Justo debajo de los estándares existentes, añade:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Guarda el archivo.

## Confirma, envía y fusiona la actualización

El agente en la nube lee los archivos de instrucciones desde la rama que indique el problema. Cuando asignes un problema en el siguiente ejercicio, Copilot se ramificará desde `main`, así que los cambios deben llegar a `main`.

1. Añade y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de extracción desde `custom-instructions-cloud` hacia `main` en github.com y fusiónala.

> [!TIP]
> Si prefieres trabajar directamente sobre `main` para este taller, puedes omitir la rama y confirmar los cambios directamente.

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has añadido un estándar global a `.github/copilot-instructions.md`. Verás aplicado ese estándar en las solicitudes de extracción que genere el agente en la nube.

Ahora, [asignarás tu primer problema al agente en la nube de Copilot][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
