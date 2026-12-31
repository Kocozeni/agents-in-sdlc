---
title: "Exercício 3 - Testar o recurso com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você criou o recurso de filtragem no modo agente. Antes de abrir uma pull request, confirme que ele funciona no navegador. Conecte o **servidor Playwright MCP** e deixe o Copilot controlar um navegador real para testar o recurso.

Neste exercício, você irá:

- aprender o que é o Model Context Protocol (MCP);
- adicionar o servidor Playwright MCP ao workspace;
- pedir ao Copilot que teste a filtragem no navegador;
- publicar o branch e abrir uma pull request.

## O que é Model Context Protocol (MCP)?

O MCP permite que o Copilot converse com ferramentas e serviços externos por meio de um padrão. Um servidor MCP atua como ponte entre o agente e essas ferramentas.

![Diagrama do modo agente e sua interação com contexto, LLM e ferramentas MCP](../../../_images/ex1-mcp-diagram.png)

Servidores populares incluem:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: gerencia repositórios, issues e pull requests.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)**: controla navegadores usando Playwright.

> [!CAUTION]
> Trate servidores MCP como dependências. Revise o código-fonte, confirme o publicador e avalie as implicações de segurança antes de usá-los.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores disponíveis neste workspace.

1. Abra `.vscode/mcp.json`.
2. Confirme que o servidor `github` já está configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

O servidor GitHub remoto não exige instalação local. O VS Code se conecta a ele por HTTP e solicita autenticação na primeira utilização de uma ferramenta.

## Adicionar o Playwright MCP

1. Em `.vscode/mcp.json`, adicione o servidor `playwright`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

`playwright` é um servidor local iniciado pelo VS Code com `npx @playwright/mcp@latest`. A opção `--headless` executa o navegador sem uma janela visível.

> [!NOTE]
> O projeto já usa Playwright para testes ponta a ponta. Se faltar um navegador, peça ao Copilot que execute `npx playwright install chromium`.

## Iniciar e autorizar o servidor

O VS Code inicia servidores MCP sob demanda. Na primeira utilização, ele pode solicitar confirmação de confiança.

1. Selecione **Start** acima da entrada `playwright`.
2. Confirme que confia no servidor, caso solicitado.

## Testar a filtragem

Com o servidor conectado e o aplicativo em execução, peça ao Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot navegará no navegador e informará o que encontrou. Revise o resumo contra os critérios da issue. Corrija eventuais problemas antes de abrir a PR.

## Publicar o branch e criar a pull request

Agora que confirmou o recurso, publique o branch `filtering-vscode`.

1. Abra o painel **Source Control** e revise as alterações.
2. Prepare os arquivos selecionando **+**.
3. Gere a mensagem de commit com o botão **Sparkle**.

   ![Painel Source Control com alterações](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish**.

No Copilot Chat, selecione **New Chat**, confirme que **Agent** está ativo e peça:

```plaintext
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

Revise a PR gerada, mas não mescle-a ainda.

## Resumo e próximos passos

Neste exercício, você:

- aprendeu o que é MCP;
- adicionou o Playwright MCP ao workspace;
- usou-o para testar a filtragem no navegador;
- publicou o branch e abriu uma pull request.

Em seguida, [crie um agente personalizado][next-lesson] para tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
