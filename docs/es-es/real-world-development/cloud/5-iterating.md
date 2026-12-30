---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisión del trabajo

Durante este laboratorio has trabajado con GitHub Copilot en varias tareas orientadas a mejorar la experiencia de usuario y añadir funcionalidad. Has pedido documentación, una característica de juegos relacionados y funciones de accesibilidad con modos de alto contraste y claro. Ahora revisarás los cambios y, si hace falta, proporcionarás comentarios a Copilot.

### Escenario

Los fundamentos del diseño de software y de DevOps no cambian con la IA generativa. Siempre debes revisar el código generado y seguir el proceso habitual de DevOps. Con esa idea, revisaremos las propuestas de Copilot antes de abrirlas al resto del equipo.

## Seguridad y agente en la nube de Copilot

Como el agente en la nube trabaja de forma asincrónica y sin supervisión directa, existen restricciones de seguridad:

- Copilot tiene acceso de lectura al repositorio y escritura solo en la rama que utiliza para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions en un entorno separado y temporal.
- Los flujos de trabajo de GitHub Actions requieren la aprobación de una persona antes de ejecutarse.
- El acceso a recursos externos está limitado de forma predeterminada, incluidos los servidores MCP.

## Revisar la documentación generada

1. Vuelve al repositorio en github.com y abre la pestaña **Pull Requests**.
2. Abre la PR titulada de forma similar a **Add missing documentation**.
3. Si aparece la marca **[WIP]**, espera a que Copilot termine la tarea.
4. Selecciona **Files changed** y revisa los comentarios TSDoc, las convenciones de TypeScript y los encabezados de archivo.
5. Vuelve a la pestaña **Conversation** y aprueba los flujos de trabajo que estén pendientes con **Approve and run workflows**.
6. Espera a que terminen las comprobaciones y confirma que pasan en la aplicación Astro.

## Solicitar cambios a GitHub Copilot

Puedes comentar en una PR o en una línea de código, etiquetar a Copilot con `@copilot` y empezar una nueva sesión para incorporar los cambios solicitados. Puedes pedir, por ejemplo:

- añadir encabezados descriptivos al principio de cada archivo;
- añadir comentarios TSDoc a archivos de TypeScript y Astro;
- crear un README con la estructura de la aplicación Astro.

1. Añade un comentario con un cambio solicitado y etiqueta a **@copilot**.
2. Selecciona **View session** para seguir el trabajo.
3. Cuando Copilot termine, revisa el nuevo commit en la pestaña **Files changed**.
4. Continúa iterando hasta que estés satisfecho; después, cambia la PR de borrador a lista para revisión y fusiónala.

## Revisar la característica de juegos relacionados

1. Abre la PR titulada de forma similar a **Show related games on the game details page**.
2. Selecciona **Files changed** y revisa el código generado.
3. Aprueba los flujos de trabajo pendientes si aparecen.
4. Opcionalmente, cambia a la rama creada por Copilot en tu codespace:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Puedes solicitar cambios mediante un comentario en la pestaña **Conversation**, por ejemplo para ajustar cuántos juegos relacionados se muestran o añadir comentarios TSDoc y encabezados.

## Revisar las características de accesibilidad

Abre la PR titulada de forma similar a **Add high contrast mode to website** y comprueba:

- los componentes de la interfaz para cambiar de modo;
- el uso de almacenamiento local para conservar las preferencias;
- los estilos para los modos de alto contraste y claro;
- los atributos de accesibilidad, como las etiquetas ARIA y la navegación por teclado;
- el código JavaScript/TypeScript que gestiona el cambio de modo.

Aprueba los flujos de trabajo pendientes y, opcionalmente, prueba la rama en tu codespace:

```bash
git fetch origin
git checkout <branch-name>
```

Después inicia la aplicación y prueba que los controles y preferencias funcionan y persisten al recargar.

## Ejercicio opcional: sigue delegando

Asigna otros elementos reales del backlog al agente en la nube. Por ejemplo:

- crea un formulario de interés de patrocinadores en la página de detalles;
- implementa paginación en la lista de juegos;
- añade validación y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. Durante estas lecciones:

- inspeccionaste los archivos de instrucciones;
- asignaste problemas al agente en la nube y observaste su trabajo asincrónico;
- creaste y usaste un agente personalizado de accesibilidad;
- supervisaste y orientaste la sesión desde Mission control;
- revisaste e iteraste sobre las PR, etiquetando a `@copilot` y aprobando flujos de trabajo.

## Revisar y próximos pasos

Si quieres seguir explorando:

- 🖥️ **[Recorrido de VS Code](../../vscode/)** — usa el modo de agente de Copilot Chat y MCP desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)** — realiza dos cambios revisados desde el terminal con los modos Plan y Piloto automático, habilidades de agente, un agente de control de calidad, Playwright MCP y Agent Merge.

En tu propio repositorio puedes probar:

- asignar al agente en la nube una tarea de refactorización o mejora de cobertura;
- crear un agente personalizado para otro ámbito;
- configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar problemas de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
