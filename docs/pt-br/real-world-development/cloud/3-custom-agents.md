---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou domínios específicos do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções focadas, melhores práticas, padrões de código e conhecimento específico que orientam determinados tipos de trabalho. As equipes podem codificar sua expertise em agentes reutilizáveis — um agente de acessibilidade que aplica [WCAG][wcag], um agente de segurança que segue práticas de codificação segura ou um agente de testes que mantém padrões consistentes.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` no projeto ou globalmente em `~/.copilot/agents`. Cada arquivo possui frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados comparados com skills de agentes

Há certa sobreposição lógica entre agentes personalizados e [skills de agentes][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e indicam à IA como executar operações. A divisão mais clara é: um **agente personalizado** é o trabalhador, e as **skills** são ferramentas.

Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme as diretrizes de acessibilidade; para isso, pode chamar skills como uma skill de fluxo de pull request ou outra que executa e gerencia testes.

> [!NOTE]
> Não existe uma única maneira “correta” de criar um agente personalizado. Como em qualquer uso de IA, teste e faça iterações para descobrir o que funciona em seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Neste exercício, você explorará agentes personalizados para:

- entender como são definidos;
- atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys está comprometida em tornar sua plataforma de financiamento coletivo acessível a todos os usuários, independentemente de suas capacidades ou preferências visuais. Comentários recentes de usuários indicaram que alguns usuários têm dificuldade com o tema escuro atual devido ao contraste insuficiente entre texto e fundo. Para resolver essa questão, a equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é crítica, você quer garantir que ela seja implementada rapidamente. Usará um agente personalizado para gerar essa funcionalidade.

## Revisar o agente personalizado de acessibilidade

Já existe um agente personalizado de acessibilidade criado para você. Vamos revisar seu conteúdo para entender como ele orientará o Copilot.

Retorne ao codespace e revise o arquivo do agente:

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Examine as próximas seções, que destacam:
   - responsabilidades principais ao gerar código para um site acessível;
   - melhores práticas de acessibilidade;
   - exemplos de código em HTML, CSS e JavaScript;
   - uma lista de armadilhas e erros comuns.

## Criar e atribuir uma issue

O mission control é o local central para trabalhar com todos os agentes do ambiente. Você pode atribuir tarefas ao agente de nuvem do Copilot, acompanhar tarefas e redirecioná-las.

1. Acesse seu repositório.
2. Selecione a guia Issues.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Add high contrast mode to website`.
6. Defina a descrição como:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.
9. Selecione **Accessibility agent** na lista de agentes personalizados.

    ![Captura de tela da atribuição ao agente de nuvem, com agente personalizado e acessibilidade destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**. O Copilot começará a trabalhar na tarefa em segundo plano.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] do GitHub Copilot, assistentes especializados adaptados a tarefas e domínios específicos. Com agentes personalizados, você pode codificar a expertise e os padrões da equipe em agentes reutilizáveis que orientam o Copilot.

Com o Copilot trabalhando no modo de alto contraste, agora podemos [acompanhar e orientar a sessão do agente][next-lesson] a partir do mission control.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados em sua organização][org-custom-agents]
- [Preparar o uso de agentes personalizados em sua empresa][enterprise-custom-agents]

---

| [← Lição anterior: agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
