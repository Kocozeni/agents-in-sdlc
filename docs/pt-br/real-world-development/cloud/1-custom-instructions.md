---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser feita de forma específica — ou houver informações gerais que o Copilot deve conhecer — você precisa garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] são a forma de fornecer essa orientação, para que o Copilot compreenda não apenas *o que* você quer, mas *como* deseja.

Neste exercício, você irá:

- explorar como contexto específico do projeto, diretrizes de codificação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho;
- adicionar um novo padrão amplo do repositório em `.github/copilot-instructions.md`.

> [!NOTE]
> Diferente dos workshops do VS Code e do CLI, você não executará um prompt de antes/depois aqui — o agente de nuvem do Copilot trabalha de forma assíncrona no GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções mais adiante neste workshop ao revisar as pull requests criadas pelo agente de nuvem.

## Arquivos de instruções

### Cenário

Como toda boa empresa de desenvolvimento, a Tailspin Toys possui um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- a camada de dados sempre precisa de testes unitários;
- a interface deve usar modo escuro e uma aparência moderna;
- a documentação deve ser adicionada ao código na forma de comentários TSDoc;
- um bloco de comentários deve ser adicionado no início de cada arquivo, descrevendo o que ele faz.

Ao usar arquivos de instruções, você garantirá que o Copilot tenha as informações certas para executar as tarefas alinhadas às práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de codificação e seus requisitos. Esse recurso poderoso ajuda a orientar o Copilot a fornecer sugestões e trechos de código mais relevantes. Você pode especificar convenções de codificação, bibliotecas e até os tipos de comentários que deseja incluir no código. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos para dar contexto a uma tarefa.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo de instruções enviado ao Copilot em **todas** as solicitações feitas ao repositório. Esse arquivo deve conter informações do projeto relevantes para a maioria das solicitações de chat ou CLI enviadas ao Copilot.
- arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos. Use-os para fornecer diretrizes a linguagens específicas, como TypeScript ou Astro, ou a tarefas como criar um componente de interface ou um novo conjunto de testes unitários.

> [!NOTE]
> No IDE, os arquivos de instruções são usados para geração de código no Copilot Chat — não para conclusão de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam arquivos em nível de repositório e `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> Por fim, o Copilot [suporta arquivos de instruções que usam outros padrões][custom-instructions-support], incluindo arquivos AGENTS.md e CLAUDE.md.

### Melhores práticas para gerenciar arquivos de instruções

Uma conversa completa sobre como criar arquivos de instruções está além do escopo deste workshop. Os exemplos fornecidos no projeto de exemplo mostram uma abordagem representativa. Em linhas gerais:

- mantenha as instruções de `copilot-instructions.md` concentradas em orientação do projeto, como uma descrição do que está sendo criado, a estrutura do projeto e os padrões globais de codificação;
- use arquivos `*.instructions.md` para fornecer instruções específicas a tipos de arquivo (testes unitários, componentes Astro, camada de dados) ou tarefas específicas;
- use linguagem natural e seja claro. Forneça exemplos de como o código deve e não deve ser.

Não há uma única maneira correta de criar arquivos de instruções, assim como não há uma única maneira correta de usar IA. Por meio de experimentação, você descobrirá o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa o GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, você encontrará instruções para muitos tipos de tarefa, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada ambiente oferece essa opção de maneira diferente, como **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI.
>
> Procura modelos ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório repleto de arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções personalizadas deste projeto

Leia os arquivos de instruções fornecidos pelo repositório — há um `copilot-instructions.md` central e uma coleção de arquivos `*.instructions.md` para várias tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo e observe a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada para **GitHub Actions Workflows**. Ela se aplica a todas as interações com o Copilot.
3. Abra a pasta `.github/instructions` e examine-a. Há instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob relativo à raiz do repositório que determina quais arquivos recebem as instruções. Por exemplo, qualquer arquivo de teste TypeScript correspondente a `**/*.test.ts` será incluído.
5. Observe as instruções específicas para criar testes unitários neste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o fim. Observe os links para outros arquivos de instruções e arquivos existentes do projeto. Isso permite dividir conjuntos maiores de instruções em arquivos menores e reutilizáveis e apontar o Copilot para exemplos.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de codificação do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de comentário no início dos arquivos.

## Adicionar um novo padrão ao repositório

O próximo passo é a única edição deste exercício: adicionar uma regra ampla de projeto que exige documentação no código como comentários TSDoc e um cabeçalho de comentário no nível do arquivo. O agente de nuvem adotará essa orientação ao trabalhar nas issues atribuídas a ele posteriormente.

Antes de editar, configure um branch:

1. No terminal do codespace, crie e selecione um novo branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Conforme destacado anteriormente, `.github/copilot-instructions.md` fornece informações em nível de projeto ao Copilot. Vamos garantir que os padrões de codificação do repositório estejam documentados para melhorar as sugestões de código.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, próxima da linha 27.
3. Adicione estas linhas em Markdown imediatamente abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Arquivos de instruções podem ser criados no nível do repositório (`.github/copilot-instructions.md`) para orientação global ou como arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas.

## Confirmar, enviar e mesclar a atualização de instruções

O agente de nuvem lê os arquivos de instruções do branch alvo da issue. Ao atribuir uma issue ao Copilot no próximo exercício, ele criará o branch a partir de `main`; por isso, suas alterações devem chegar a `main`.

1. Prepare e confirme:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie o branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra uma pull request de `custom-instructions-cloud` para `main` no github.com e mescle-a. O agente de nuvem lerá essas instruções ao trabalhar nas issues atribuídas no próximo exercício.

> [!TIP]
> Se preferir trabalhar diretamente em `main` neste workshop, pode pular o branch e confirmar diretamente em `main`.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto de arquivos de instruções neste projeto e adicionou um novo padrão amplo em `.github/copilot-instructions.md`. Você verá esse padrão aplicado nas pull requests criadas pelo agente de nuvem durante o restante deste workshop.

Em seguida, você [atribuirá sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas do Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
