---
title: "Ejercicio 2 - Modo agente"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El modo agente permite a Copilot trabajar en varias partes de un proyecto: explorar archivos, crear cambios, ejecutar herramientas y revisar resultados. En esta práctica usarás el modo agente para implementar una característica a partir de un problema de GitHub.

## Escenario

Tailspin Toys necesita mejorar el descubrimiento de juegos. Quieres que la página de detalles muestre juegos relacionados de la misma categoría.

## Crea una rama

Desde el terminal ejecuta:

```bash
git checkout main
git pull --ff-only
git checkout -b related-games-vscode
```

## Añade el problema al contexto

1. Abre Copilot Chat en VS Code.
2. Selecciona el modo **Agent**.
3. Añade el problema de GitHub que describe la característica.
4. Pide un plan breve antes de modificar el código.

Ejemplo:

```plaintext
Implement the related games feature described by this issue. Inspect the project, create a plan, add tests, and report any assumptions.
```

## Revisa el plan

Comprueba que el plan incluye:

- localizar el código de acceso a datos y la página de detalles;
- crear una función que excluya el juego actual;
- manejar el caso sin juegos relacionados;
- añadir pruebas;
- ejecutar las comprobaciones disponibles.

Pide a Copilot que revise el plan antes de empezar a editar.

## Implementa y verifica

1. Autoriza las modificaciones propuestas.
2. Revisa cada archivo cambiado en el panel de diferencias.
3. Ejecuta las pruebas y el lint.
4. Inicia la aplicación y comprueba la página de detalles.
5. Corrige cualquier error encontrado.

> [!NOTE]
> Revisa el comportamiento generado por IA; no aceptes automáticamente el primer resultado.

## Resumen y próximos pasos

Has usado el modo agente para convertir un problema en una implementación revisable y probada.

Continúa con [Ejercicio 3 - MCP][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
