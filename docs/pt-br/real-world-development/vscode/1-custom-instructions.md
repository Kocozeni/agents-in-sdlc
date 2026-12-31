---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Há várias formas de compartilhar contexto específico com o Copilot. Uma das principais é usar [arquivos de instruções][instruction-files], que orientam a geração de código.

Neste exercício, você irá:

- explorar como contexto do projeto, diretrizes de codificação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas e arquivos com escopo de caminho;
- gerar a primeira parte dos dados de filtragem com as instruções atuais;
- adicionar um novo padrão amplo em `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o novo padrão no código;
- confirmar as instruções e a parte da filtragem em `main`.

> [!CAUTION]
> O código gerado pode divergir dos padrões definidos. O Copilot é probabilístico. O objetivo é observar a tendência de mudança após atualizar as instruções, não reproduzir exatamente o resultado.

## Arquivos de instruções

### Cenário

A Tailspin Toys possui diretrizes de desenvolvimento que incluem:

- a camada de dados sempre precisa de testes unitários;
- a interface deve usar modo escuro e uma aparência moderna;
- o código deve incluir documentação TSDoc;
- cada arquivo deve começar com comentários que descrevam sua finalidade.

Os arquivos de instruções garantem que o Copilot tenha as informações certas para seguir essas práticas.

### Instruções personalizadas

Há dois tipos principais:

- `.github/copilot-instructions.md` fornece contexto amplo em todas as solicitações ao repositório;
- `.github/instructions/*.instructions.md` fornece orientação a linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> Arquivos de instruções são usados para geração de código no Copilot Chat, não para conclusão de código ou sugestões de próxima edição. O Copilot também suporta padrões como AGENTS.md e CLAUDE.md.

### Explorar os arquivos deste projeto

1. Abra `.github/copilot-instructions.md` e examine a descrição do projeto, padrões de código, scripts e estrutura do repositório.
2. Abra `.github/instructions` e examine as instruções de Astro, Drizzle, testes e outros componentes.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
4. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outras instruções e arquivos existentes.

> [!NOTE]
> A seção **Code formatting requirements** ainda não exige documentação no código. Você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Criar um branch

1. Retorne ao codespace.
2. Abra um novo terminal.
3. Crie e selecione um novo branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> Abra o painel do Copilot Chat e selecione **New Chat** antes das próximas etapas.

1. Feche as abas abertas anteriormente.
2. Abra `src/lib/publishers.ts`.
3. Selecione **Agent** no seletor de agentes.

   ![Captura de tela do seletor de modo no Copilot Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie o prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e poderá alterar o helper e os testes.
6. Observe que o helper pode usar um cliente `db` e que o código ainda pode não possuir comentários TSDoc ou cabeçalho de arquivo.

## Adicionar um novo padrão ao repositório

1. Abra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, próxima da linha 27.
3. Adicione estas linhas imediatamente abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

## Executar novamente o prompt

1. Selecione **New Chat** no Copilot Chat.
2. Abra novamente `src/lib/publishers.ts`.
3. Envie o mesmo prompt usado anteriormente.
4. Observe que o arquivo deve começar com um bloco de comentário e que a função deve incluir um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## Confirmar as instruções e enviar o branch

1. Verifique as alterações:

   ```bash
   git status
   ```

2. Prepare e confirme:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envie o branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e mesclar uma pull request

Com o branch enviado, peça ao Copilot que encontre a issue relacionada, crie uma PR e mescle-a:

```plaintext
Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
```

Depois que a PR existir, peça ao Copilot que a mescle e retorne ao branch `main` local:

```plaintext
Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
```

Revise todas as solicitações de autorização antes de permitir ações no GitHub ou comandos no shell.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções e observou como um novo padrão de repositório altera o código proposto. Em seguida, use essas instruções no [modo agente][next-lesson].

## Recursos

- [Instruções de personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções][copilot-instructions-five-tips]
- [Instruções personalizadas individuais][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
