---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Los agentes personalizados permiten convertir experiencia específica en perfiles reutilizables. Se definen en Markdown dentro de `.github/agents/` o en el directorio global `~/.copilot/agents`.

## Escenario

El equipo quiere que una revisión de accesibilidad sea uniforme. Creará un agente especializado que compruebe los criterios WCAG, el contraste, las etiquetas ARIA y la navegación por teclado.

## Revisa el agente de accesibilidad

1. Abre `.github/agents/accessibility.md`.
2. Revisa el frontmatter `name` y `description`.
3. Inspecciona las responsabilidades, buenas prácticas y restricciones del perfil.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

## Crea una tarea

1. Crea un problema titulado `Add high contrast mode to website`.
2. Describe el cambio y indica que la preferencia debe guardarse en el almacenamiento local del navegador.
3. Selecciona el agente de accesibilidad al asignar la tarea a Copilot.

Ejemplo de descripción:

```plaintext
We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
```

## Ejecuta el agente

Abre Copilot Chat y selecciona el agente personalizado. Pide que revise la implementación y explique sus comprobaciones. Revisa los cambios antes de aceptarlos.

## Resumen y próximos pasos

Has creado y usado un perfil especializado para aplicar buenas prácticas de accesibilidad. Continúa con [Ejercicio 5 - Gestionar agentes][next-lesson].

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparar agentes personalizados en una organización][org-custom-agents]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
