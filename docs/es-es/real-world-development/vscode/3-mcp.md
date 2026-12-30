---
title: "Ejercicio 3 - Model Context Protocol"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Model Context Protocol (MCP) permite conectar Copilot con herramientas y servicios externos. En esta práctica configurarás MCP en VS Code y usarás herramientas del navegador para validar la aplicación.

## Escenario

Las pruebas automatizadas son importantes, pero la interfaz debe validarse mediante interacción real. Configurarás Playwright MCP para permitir que Copilot navegue por el sitio como lo haría una persona.

## Explora MCP

Un servidor MCP actúa como puente entre Copilot y herramientas externas. Cada servidor ofrece un conjunto de herramientas y recursos.

Ejemplos conocidos:

- **Servidor MCP de GitHub**: administra repositorios, problemas y solicitudes de extracción.
- **Servidor MCP de Playwright**: automatiza la interacción con navegadores.

> [!CAUTION]
> Revisa el origen y la publicación de cualquier servidor MCP antes de usarlo. Considera sus permisos y las implicaciones de seguridad.

## Añade Playwright MCP

1. Abre la paleta de comandos de VS Code.
2. Busca la opción para configurar servidores MCP.
3. Añade un servidor con:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

4. Reinicia o recarga Copilot Chat si se solicita.
5. Comprueba que las herramientas de Playwright aparecen disponibles.

## Valida la característica

Pide a Copilot que inicia la aplicación y usa Playwright para comprobar el comportamiento:

```plaintext
Start the app and use Playwright MCP to inspect the related games feature. Report what works and what does not, without changing implementation code.
```

Revisa el informe y prueba manualmente cualquier caso dudoso.

## Resumen y próximos pasos

Has configurado un servidor MCP y usado herramientas externas para validar una interfaz real. Continúa con [Ejercicio 4 - Agentes personalizados][next-lesson].

## Recursos

- [Servidores MCP en Visual Studio Code][vscode-mcp]
- [Servidor MCP de Playwright][playwright-mcp]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[vscode-mcp]: https://code.visualstudio.com/docs/copilot/chat/mcp-servers
[playwright-mcp]: https://github.com/microsoft/playwright-mcp
