---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] permitem criar assistentes especializados para tarefas ou domínios específicos. Ao definir agentes em Markdown na pasta `.github/agents`, você fornece ao Copilot instruções focadas, melhores práticas e padrões de código. Eles podem representar expertise reutilizável, como acessibilidade, segurança ou testes.

Cada agente tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define seu comportamento e instruções.

> [!NOTE]
> Não existe uma única maneira correta de criar um agente personalizado. Teste e faça iterações para encontrar o que funciona em seus ambientes.

Neste exercício, você irá:

- revisar um agente personalizado de acessibilidade;
- usar o agente no Copilot Chat para implementar o modo de alto contraste.

## Cenário

A Tailspin Toys quer garantir que sua plataforma seja acessível a todos. A equipe recebeu feedback de que o tema escuro atual dificulta a leitura por falta de contraste. Solicitaram um modo de alto contraste que possa ser ativado e desativado.

## Revisar o agente de acessibilidade

Retorne ao codespace e crie um branch novo a partir de `main`:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe os campos `name` e `description` no frontmatter.

> [!CAUTION]
> `name` e `description` são obrigatórios.

3. Revise as responsabilidades principais, boas práticas, exemplos em HTML/CSS/JavaScript e armadilhas comuns.

## Usar o agente no Copilot Chat

No Copilot Chat, selecione **Agent** e depois **Accessibility agent** no seletor de agentes.

Envie:

```plaintext
Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
```

O agente explorará o projeto, proporá alterações e aplicará edições aos arquivos. Revise cada diff e acompanhe o indicador **Files changed**.

> [!NOTE]
> O processo pode levar alguns minutos. O agente pode editar componentes Astro, CSS e testes.

## Resumo e próximos passos

Você explorou agentes personalizados e usou o agente de acessibilidade no modo agente do Copilot Chat. Em seguida, [monitore e oriente o trabalho do agente][next-lesson], incluindo um modo claro.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]

| [← Lição anterior: Testar o recurso com Playwright MCP][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
