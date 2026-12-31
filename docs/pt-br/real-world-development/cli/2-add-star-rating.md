---
title: "Lição 2 - Adicionar classificações por estrelas: uma vitória rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cards dos jogos, revise-a em um navegador encaminhado e mescle-a como sua primeira pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e experimentou uma conversa, é hora de fazer sua primeira alteração no projeto. Começaremos com algo pequeno: os jogos já têm uma classificação por estrelas nos dados, mas os cards dos jogos na página inicial ainda não a exibem. Você pedirá ao agente que a mostre, revisará a alteração e a mesclará como sua primeira pull request.

Nesta lição, você irá:

- iniciar uma conversa focada no Copilot em um branch de recurso.
- pedir ao agente que faça uma pequena alteração no projeto.
- revisar a alteração com `/diff`.
- executar o aplicativo para confirmar a alteração em um navegador encaminhado.
- abrir e mesclar sua primeira pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma classificação por estrelas, que já aparece na página de detalhes do jogo. Porém, os cards dos jogos na página inicial mostram apenas o título, a categoria, a editora e a descrição. Como aquecimento, você fará o agente exibir a classificação existente em cada card — uma alteração pequena e autocontida, perfeita para sua primeira sessão.

## Anatomia de uma conversa

Uma **conversa** é o espaço onde você trabalha com o Copilot CLI em uma tarefa. Diferente do aplicativo Copilot, uma conversa normal no CLI usa o repositório e o branch Git que estiverem ativos no terminal, em vez de criar um worktree dedicado. As conversas salvas permitem retornar à mesma discussão posteriormente, enquanto os arquivos e o branch continuam sendo estado Git comum no disco.

Dentro de uma conversa, você verá três coisas: seus prompts e as respostas do Copilot, a atividade das ferramentas enquanto ele explora e edita arquivos e as alterações que você pode inspeccionar com `/diff`.

## Iniciar uma conversa e solicitar nossa alteração

Vamos iniciar uma nova conversa para começar a implementar o recurso.

1. Retorne ao seu Codespace.
2. Se o terminal não estiver aberto desde a etapa anterior, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Se ainda não estiver aberto, inicie o Copilot com o seguinte comando:

   ```bash
   copilot --yolo
   ```

4. Garanta que uma nova sessão seja iniciada usando o comando de barra `/new` e pressionando <kbd>Enter</kbd>.
5. Use o prompt a seguir para solicitar a alteração:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

O Copilot explora o projeto, localiza os arquivos usados para exibir detalhes dos jogos e cria o código necessário. Agora você adicionou um novo recurso com o Copilot CLI!

## Revisar o diff

Todas as alterações geradas por IA merecem revisão antes da mesclagem, mesmo as pequenas. Vamos examinar as alterações diretamente no Copilot CLI.

1. Digite `/diff` e inspecione todos os arquivos alterados.
2. Confirme que o card do jogo mostra a classificação numérica quando ela existe e `No rating yet` quando `starRating` é `null`.
3. Confirme que os testes abrangem os dois estados.
4. Revise os resultados das verificações executadas pelo Copilot e peça que ele corrija eventuais falhas.
5. Depois de concluir a revisão, pressione <kbd>Esc</kbd> para sair da tela de diff.

> [!NOTE]
> Como o Copilot, assim como todas as ferramentas de IA generativa, é probabilístico e não determinístico, seu código exato pode variar. Revise o comportamento em vez de esperar uma implementação exata.

## Verificar as alterações

É claro que não devemos apenas ler o código e assumir que ele funciona. Vamos pedir ao Copilot que inicia o site para examinar a interface atualizada no navegador encaminhado pelo Codespaces.

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Confirme que os cards dos jogos exibem suas classificações em uma escala de cinco.
4. Retorne ao Copilot e peça que ele interrompa o servidor iniciado:

   ```plaintext
   Stop the development server you started.
   ```

## Abrir e mesclar sua primeira pull request

Você criou o recurso! Agora é hora de criar uma pull request (PR) para mesclar o novo código ao projeto.

1. Peça ao agente padrão que confirme a alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Digite `/pr create`. O Copilot CLI envia o commit existente ao criar a PR e mostra a URL da PR.
3. Abra a PR mantendo pressionadas as teclas <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando a URL exibida pelo Copilot CLI.
4. Revise os arquivos alterados e as verificações.
5. Quando estiver pronto, selecione **Merge pull request** e confirme a mesclagem.
6. Retorne ao Codespace e saia do Copilot CLI com `/exit`.
7. Atualize seu `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Parabéns! Você entregou sua primeira alteração usando o GitHub Copilot CLI! Mais especificamente, você:

- iniciou uma conversa focada no Copilot em um branch de recurso.
- orientou o agente a fazer uma pequena alteração nos cards dos jogos.
- revisou a alteração com `/diff`.
- executou o aplicativo para confirmar a classificação por estrelas em um navegador encaminhado.
- abriu e mesclou sua primeira pull request.

Em seguida, você [começará pela issue de filtragem e usará os modos Plan e Autopilot][next-lesson] para criar um recurso maior.

## Recursos

- [Sobre o GitHub Copilot CLI][about-copilot-cli]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
