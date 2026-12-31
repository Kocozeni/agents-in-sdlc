---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo agente, o Copilot trabalha autonomamente: explora o código, propõe alterações, edita arquivos e executa comandos. O Copilot Chat no VS Code mostra cada chamada de ferramenta e edição em tempo real. Você pode revisar, aceitar ou rejeitar alterações e orientar a conversa.

Neste exercício, você irá:

- monitorar o trabalho do agente de acessibilidade;
- revisar e aceitar edições propostas;
- orientar o agente para adicionar o modo claro junto ao alto contraste.

## Cenário

O agente está implementando o modo de alto contraste. A equipe agora também deseja um modo claro. Em vez de iniciar uma conversa nova, você orientará a sessão existente.

## Monitorar o progresso

1. Retorne ao Copilot Chat da lição anterior.
2. Observe as chamadas de ferramentas e os arquivos alterados.
3. Para cada diff:
    - selecione **Keep** para aceitar;
    - selecione **Undo** para reverter e pedir outra versão.
4. Abra **Files changed** para ver todos os arquivos modificados.

> [!NOTE]
> Se uma chamada exigir permissão, o agente exibirá **Allow**. Aprove somente comandos que você esteja confortável em executar.

## Orientar o agente para adicionar o modo claro

Continue a mesma conversa e envie:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

Revise cada nova edição. Use **Keep** ou **Undo**. Se o agente seguir uma direção indesejada, selecione **Stop** e envie uma mensagem de esclarecimento.

> [!TIP]
> Continue a sessão existente para ajustar ou ampliar o trabalho. Use prompts de acompanhamento para simplificar CSS, corrigir o caminho da solução ou adicionar integrações.

## Revisar o conjunto de alterações

1. Abra a visualização **Source Control**.
2. Revise todos os arquivos alterados.
3. Confirme padrões de acessibilidade: ARIA, navegação por teclado, HTML semântico e persistência em local storage.
4. Quando estiver satisfeito, prepare e confirme as alterações. Você publicará o trabalho na próxima lição.

## Resumo e próximos passos

Você monitorou e orientou uma sessão ativa, aceitando ou rejeitando edições e enviando prompts de acompanhamento sem perder o contexto.

No próximo exercício, você publicará o trabalho de acessibilidade em uma pull request e revisará as alterações produzidas pelo agente personalizado.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
