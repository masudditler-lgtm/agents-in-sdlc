---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Requisitos previos][previous-lesson] · [Siguiente: Modo agente →][next-lesson]

El contexto es clave al trabajar con IA generativa. Los [archivos de instrucciones][instruction-files] permiten indicar no solo qué debe hacer Copilot, sino cómo debe hacerlo.

## Instrucciones del proyecto

Tailspin Toys mantiene directrices como:

- las funciones exportadas deben tener documentación TSDoc/JSDoc;
- los componentes reutilizables deben documentar sus propiedades;
- los comentarios deben explicar decisiones no evidentes;
- deben mantenerse el formato y el lint existentes.

Los archivos disponibles son:

- `.github/copilot-instructions.md`: instrucciones globales del repositorio.
- `.github/instructions/*.instructions.md`: instrucciones por lenguaje, ruta o tarea.
- `AGENTS.md`: instrucciones adicionales compatibles con algunos entornos.

## Explora las instrucciones

1. Abre `.github/copilot-instructions.md` y revisa su descripción del proyecto y los estándares de programación.
2. Abre `.github/instructions`.
3. Revisa `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
4. Revisa `.github/instructions/astro.instructions.md` y los enlaces a otros archivos y ejemplos del proyecto.

> [!NOTE]
> Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] si necesitas usar otro formato o entorno.

## Añade un estándar

1. Abre `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting guidance**.
3. Añade al final de la sección:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

4. Guarda el archivo.

## Comprueba el efecto

Abre Copilot Chat, cambia al modo **Agent** y pide a Copilot que revise o mejore una función exportada. A continuación, usa el panel de cambios para comprobar que la implementación nueva sigue las instrucciones, los comentarios explican el comportamiento y no se han introducido cambios innecesarios.

## Resumen y próximos pasos

Has explorado las instrucciones del repositorio y las instrucciones con ámbito por ruta, y has añadido un estándar de documentación. El siguiente ejercicio utilizará el modo agente para implementar una característica.

## Recursos

- [Instrucciones personalizadas para GitHub Copilot][instruction-files]
- [Buenas prácticas para instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
