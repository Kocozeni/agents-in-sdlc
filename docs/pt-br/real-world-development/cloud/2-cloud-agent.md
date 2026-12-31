---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente poucas organizações, ou nenhuma, não enfrentam dívidas técnicas. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo para implementá-las. O agente de nuvem do GitHub Copilot foi criado para executar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir seu trabalho, o agente gera uma PR em rascunho pronta para revisão por uma pessoa desenvolvedora. Assim, é possível delegar tarefas tediosas e acelerar o desenvolvimento, permitindo que as pessoas desenvolvedoras se concentrem em itens de maior impacto.

Neste exercício, você explorará o agente de nuvem do Copilot para:

- personalizar o ambiente de geração de código;
- garantir que as operações sejam realizadas com segurança;
- entender a importância de issues com escopo claro;
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys deseja resolver parte de sua dívida técnica. Os contratados que criaram a primeira versão do site deixaram a documentação em estado inadequado — na verdade, ela está completamente ausente. Como primeiro passo, a equipe deseja que comentários TSDoc sejam adicionados a todas as funções exportadas do aplicativo.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Eles desejam que a página de detalhes de cada jogo mostre jogos relacionados — outros títulos da mesma categoria — para que as pessoas possam continuar navegando. Não precisam de uma implementação finalizada, apenas de algo utilizável para testes de aceitação da experiência. Esse é um bloqueio atual, mas há outros issues com prioridade maior no momento.

Ambas são tarefas que podem ser facilmente adiadas e são adequadas para o agente de nuvem do Copilot. Ele poderá trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora se concentre em outras atividades e retorne para revisar o trabalho do Copilot.

## Apresentando o agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, de forma semelhante à de uma pessoa desenvolvedora. Assim como no trabalho humano, isso pode ser feito de várias maneiras, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria uma pull request em rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar na tarefa. Você pode acompanhar a sessão enquanto ela está em andamento ou depois da conclusão e será mencionado na pull request quando estiver pronta para revisão.

## A importância de instruções bem definidas

Não há mágica no GitHub Copilot — a reflexão continua necessária. Até operações aparentemente simples têm complexidade. Portanto, [defina bem o escopo das tarefas para o agente de nuvem][cloud-agent-best-practices]. Trate-o como um(a) programador(a) parceiro(a) de IA: trabalhe em etapas, aprenda, experimente e adapte-se. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram as instruções personalizadas e como elas orientam o Copilot. Antes de atribuir trabalho ao agente de nuvem, faça uma leitura rápida dos arquivos de instruções já incluídos no repositório.

Abra os arquivos a seguir na interface web do GitHub ou em um codespace:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as expectativas de convenções TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que direciona estas instruções a arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` ao agente de nuvem, observe na pull request os comentários TSDoc, convenções TypeScript e cabeçalhos de comentário que vêm desses arquivos.

## Configurar o ambiente de desenvolvimento do agente de nuvem

Criar código exige um ambiente específico e scripts de configuração. Isso também vale ao atribuir tarefas ao Copilot. O agente de nuvem usa [GitHub Actions][github-actions] para seu ambiente e pode ser configurado por um [fluxo de configuração especial][setup-workflow] em `.github/workflows/copilot-setup-steps.yml`, executado antes do trabalho. Esse fluxo já está pré-configurado no laboratório para garantir acesso a Node.js, dependências do projeto, navegadores Playwright e banco SQLite migrado e preparado:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Migrate + seed the local SQLite database
        run: npm run db:setup
```

O arquivo se parece com outros fluxos do GitHub Actions, mas contém um único job chamado `copilot-setup-steps`, executado antes o Copilot começar a trabalhar na pull request. O gatilho `workflow_dispatch` permite executar o fluxo manualmente pela guia **Actions**.

## Adicionar documentação

Documentação desatualizada ou ausente é uma forma comum de dívida técnica. Felizmente, o Copilot é eficaz na criação de documentação e esta issue é adequada ao agente de nuvem.

1. Em uma nova guia, acesse seu repositório no github.com.
2. Selecione **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Code lacks documentation`.
6. Defina a descrição como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

  ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.
10. Selecione **Pull Requests** e abra a pull request criada, com título semelhante a `[WIP]: Code lacks documentation`.
11. Aguarde alguns minutos até o Copilot criar uma lista de tarefas.
12. Revise a lista e as tarefas planejadas.
13. Observe a linha do tempo até o Copilot iniciar o trabalho.
14. Selecione **View session**.

  ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

O trabalho pode levar vários minutos. O agente de nuvem permite executar tarefas de forma assíncrona, liberando você para realizar outras atividades.

## Adicionar uma seção de jogos relacionados à página de detalhes

O agente de nuvem permite dividir o trabalho. Enquanto ele adiciona documentação, você pode atribuir outro conjunto de tarefas.

1. Retorne ao repositório no github.com.
2. Selecione **Issues** e depois **New issue**.
3. Selecione **Blank issue**.
4. Defina o título como `Show related games on the game details page`.
5. Defina a descrição como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

6. Selecione **Create**.
7. À direita, selecione **Assign to Copilot** e depois **Assign**.

Em seguida, você verá indicadores de que o Copilot está trabalhando na issue.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Com ele, você pode atribuir issues ao Copilot para execução assíncrona, resolver dívidas técnicas, criar novos recursos ou migrar código entre frameworks.

Com o agente trabalhando em segundo plano, podemos agora criar e usar agentes personalizados. [O agente de nuvem também pode usar servidores MCP][cloud-agent-mcp] e possui instruções personalizadas disponíveis.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
