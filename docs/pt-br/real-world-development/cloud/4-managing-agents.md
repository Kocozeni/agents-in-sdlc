---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao agente de nuvem do Copilot que assumisse três tarefas separadas para melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente seja criado para operar de forma assíncrona e autônoma, acompanhar essas tarefas continua importante.

Há várias ferramentas para gerenciar tarefas atribuídas ao agente de nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. A partir desse mission control, você pode ver todas as tarefas de agentes com pull requests abertas, examinar as operações realizadas e orientar uma sessão em andamento.

Nesta lição, você irá:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- orientar uma sessão ativa para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe percebeu que seria interessante adicionar também um modo claro. Como o trabalho já incluía atualizar o estilo do site e adicionar controles, parecia natural incluir essa funcionalidade. Você orientará o agente para que ele adicione o modo claro além do modo de alto contraste.

## Revisar tarefas do agente de nuvem do Copilot

Vamos verificar o status de todas as tarefas atribuídas ao agente de nuvem.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você verá as tarefas atribuídas ao Copilot, incluindo:
    - atualizar a documentação do código;
    - gerar APIs para modificar jogos;
    - adicionar um modo de alto contraste ao site.
3. Selecione uma tarefa em execução e revise as operações realizadas pelo Copilot.

> [!NOTE]
> Os passos exatos variam conforme o estado do trabalho e a abordagem utilizada pelo Copilot.

4. Observe também o painel de pull request à direita. Ele permite acompanhar a PR e os arquivos alterados.

## Orientar o agente de nuvem

Agora que você viu as tarefas ativas, peça ao Copilot que inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão relacionada ao modo de alto contraste.

    ![Sessão de acessibilidade no mission control](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até indicar que a configuração terminou e o trabalho começou.
3. No diálogo **Steer active session while Copilot is working**, adicione este prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa na página de agentes com o diálogo de orientação destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe o reconhecimento do prompt e sua inclusão no fluxo.

## Deixar o Copilot trabalhar

Como antes, o Copilot continuará na tarefa atualizada! Ele incorporará a nova solicitação ao seu fluxo depois de concluir a etapa em andamento.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu central de monitoramento e orientação das tarefas do agente de nuvem. Nesse mission control, você pode acompanhar tarefas ativas e concluídas, revisar o trabalho e redirecionar sessões em andamento.

Com o Copilot concluindo os recursos de acessibilidade, agora podemos [iterar nas pull requests criadas pelo Copilot][next-lesson].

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
