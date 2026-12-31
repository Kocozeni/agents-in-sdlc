---
title: "Exercício 2 - Adicionar funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo uma atualização simples em um aplicativo normalmente exige alterações em vários arquivos e a execução de testes. O modo agente do Copilot foi criado para atuar com mais autonomia no IDE: explorar o projeto, fazer atualizações coordenadas, executar tarefas como testes e corrigir erros encontrados.

> [!NOTE]
> O modo agente atua no IDE e permite ciclos rápidos de feedback e interação. O agente de nuvem trabalha de forma assíncrona como um membro da equipe, por issues e pull requests.

Neste exercício, você aprenderá como:

- o modo agente explora o projeto, identifica arquivos relevantes e coordena alterações;
- o modo agente implementa recursos na interface e na camada de dados;
- revisar alterações e testes gerados antes da mesclagem.

## Cenário

A Tailspin Toys quer permitir a filtragem por categoria e editora. O helper de editoras já foi criado e agora você concluirá a camada de dados, a interface e os testes com o modo agente.

## Executar o site da Tailspin Toys

Antes das alterações, explore o site. Ele é uma plataforma de financiamento coletivo para jogos de tabuleiro. É um único aplicativo Astro que renderiza HTML estático; as páginas consultam SQLite diretamente no frontmatter por meio do Drizzle ORM. Helpers reutilizáveis ficam em `src/lib/`, e a interatividade usa scripts Astro limitados e APIs DOM padrão.

1. Retorne ao codespace e confirme que está em `main`.
2. Abra um novo terminal.
3. Crie um branch para a filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   O servidor exibirá uma URL semelhante a `http://localhost:4321`.

5. Abra o endereço pelo terminal. Em um codespace, ele pode ser redirecionado para `https://<nome-do-codespace>-4321.app.github.dev/`.

## Explorar o site

- **Página inicial**: lista jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes**: mostra título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> Abra o painel do Copilot Chat e selecione **New Chat**.

1. Selecione **Agent** no seletor de agentes.

   ![Captura de tela do seletor de modo no Copilot Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione um modelo disponível, por exemplo **Claude Sonnet 4.5**.

> [!CAUTION]
> Os autores não indicam preferência por um modelo específico. O workshop usa Claude Sonnet 4.5 para consistência, mas os resultados podem variar porque modelos de linguagem são probabilísticos.

3. Peça ao Copilot que liste o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando e revisar a lista gerada.

## Revisar os arquivos de instruções

Antes de iniciar o agente, revise o arquivo de instruções da interface em `.github/instructions/ui.instructions.md`. Ele contém a arquitetura, princípios de componentes, testabilidade e acessibilidade e links para instruções específicas de Astro, Tailwind CSS e Drizzle.

## Implementar a filtragem

Concluir a filtragem exige atualizar a lógica de dados em `src/lib/`, os testes e a página de listagem.

1. Mantenha a conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, depois **Instructions** e a instrução **ui**.

   ![Captura de tela da seleção do arquivo de instruções da interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** está selecionado.
4. Envie este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Observe o Copilot localizar os helpers, a interface e os testes, modificar arquivos e executar testes.

> [!NOTE]
> O processo pode levar alguns minutos e gerar pausas ou testes com falha. Isso é normal; o Copilot pode iterar entre geração de código e testes até concluir a tarefa.

6. Selecione **Continue** quando solicitado para executar testes.
7. Revise o código gerado.
8. Confirme a filtragem no navegador.
9. Selecione **Keep** no Copilot Chat após revisar as alterações.

> [!CAUTION]
> Sempre revise o código gerado por Copilot ou qualquer ferramenta de IA.

## Resumo e próximos passos

Parabéns! Neste exercício, você usou o modo agente para adicionar novos recursos ao site da Tailspin Toys.

Agora [teste o recurso com o servidor Playwright MCP][next-lesson] e abra uma pull request.

### Exploração opcional: implementar paginação

Use o que aprendeu para pedir ao Copilot que implemente paginação na lista de jogos. Considere se a pessoa usuária poderá escolher o tamanho da página ou se ele será fixo.

## Recursos

- [Modos perguntar, editar e agente do Copilot: diferenças e usos][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
