---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao Copilot cloud agent que realizasse três tarefas diferentes para melhorar a experiência e adicionar funcionalidades. Embora o cloud agent trabalhe de forma assíncrona e autônoma, é importante poder monitorar essas tarefas.

Há várias ferramentas para gerenciar tarefas atribuídas ao cloud agent, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse painel de controle, você pode ver todas as tarefas de agente com pull requests (PRs) abertas. É possível explorar as operações realizadas e até orientar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar as tarefas do cloud agent.
- orientar uma sessão em andamento para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe percebeu que também seria uma boa oportunidade para adicionar um modo claro. Como o trabalho já envolvia atualizar o estilo do site e adicionar opções de alternância, pareceu lógico incluir esse recurso. Você orientará o agente para que ele implemente também o modo claro.

## Revisar as tarefas do Copilot cloud agent

Vamos conferir o status atual de todas as tarefas atribuídas ao Copilot cloud agent.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel à esquerda. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
    - Atualizar a documentação da base de código.
    - Gerar APIs para modificar jogos.
    - Adicionar um modo de alto contraste ao site.
3. Selecione uma tarefa em andamento. Revise as operações realizadas pelo Copilot, que podem incluir:
    - Clonar o código do repositório.
    - Criar o ambiente de trabalho do Copilot.
    - Configurar servidores MCP.
    - Executar várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exibidas variam conforme o andamento do trabalho do Copilot e a abordagem adotada.

4. Observe também o painel da pull request (PR), à direita. Nele, você pode ver a PR e os arquivos alterados para acompanhar o trabalho.

## Orientar o cloud agent

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua a opção de modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão referente à criação do modo de alto contraste. O título exato varia conforme o nome escolhido pelo Copilot e o andamento do trabalho.

    ![Sessão de acessibilidade no painel de controle](../../../_images/ex6-accessibility-session.png)

2. Acompanhe a sessão por alguns minutos, até que ela indique que a configuração foi concluída e o trabalho começou. Você verá mensagens parecidas com as mostradas abaixo.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa do cloud agent na página de agentes, com a caixa de diálogo de orientação da sessão ativa destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe que o Copilot reconhece o prompt e o inclui no fluxo de trabalho.

## Deixar o Copilot trabalhar

Como antes, o Copilot começará a trabalhar na tarefa atualizada! Ele incluirá a nova solicitação no fluxo de trabalho quando concluir a etapa que estava executando no momento em que você enviou a mensagem.

Isso também levará alguns minutos. Aproveite para fazer uma pausa e refletir sobre o que aprendeu e explorou até agora.

## Resumo e próximos passos

Nesta lição, você explorou a página de agentes do Copilot, o painel central para monitorar e orientar as tarefas do GitHub Copilot cloud agent. Nele, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientações adicionais.

Você explorou estes conceitos:

- usar o painel de controle e a página de agentes para monitorar tarefas do cloud agent.
- redirecionar uma sessão em andamento para solicitar funcionalidade adicional.

Enquanto o Copilot conclui o trabalho nos recursos de acessibilidade, vamos [iterar nas pull requests criadas por ele][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
