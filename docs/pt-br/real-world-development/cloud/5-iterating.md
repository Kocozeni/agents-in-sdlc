---
title: "Exercício 5: Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Neste laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que adicionasse documentação, criasse o recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo modos de alto contraste e claro. Vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot.

### Cenário

Os fundamentos de design de software e DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir o processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot antes de habilitar a revisão para o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão, existem restrições de segurança:

- o Copilot tem acesso de leitura ao repositório e acesso de escrita somente ao branch usado para o código;
- o agente de nuvem é executado no GitHub Actions em um ambiente separado e temporário;
- qualquer fluxo do GitHub Actions exige aprovação humana;
- o [acesso a recursos externos é limitado por padrão][agent-firewall], incluindo servidores MCP.

## Revisar a documentação gerada

Comece explorando a primeira pull request gerada pelo agente de nuvem: a documentação do código. Realize esta tarefa pela interface padrão de PR no GitHub.com.

1. Retorne ao repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra uma PR com título semelhante a **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, a PR terá o indicador **[WIP]**. Aguarde a conclusão; isso pode levar alguns minutos.

4. Selecione a guia **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Examine o código atualizado, incluindo comentários TSDoc e outras documentações. Os resultados exatos podem variar.
6. Depois da revisão, volte à guia **Conversation**.
7. Aprove os fluxos de trabalho aguardando execução, quando solicitado.

    ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

8. Confirme que os fluxos entram na fila e que as verificações do aplicativo Astro passam.

## Solicitar alterações ao GitHub Copilot

O trabalho em uma pull request não precisa ser unilateral. Você pode mencionar o Copilot em comentários ou comentários inline. Ele iniciará uma nova sessão para atender ao pedido.

- adicione cabeçalhos de comentário no início de cada arquivo de código;
- adicione comentários TSDoc a arquivos TypeScript e Astro;
- crie um README descrevendo a estrutura do aplicativo Astro.

Depois que o Copilot concluir as alterações, revise o novo commit na guia **Files changed**. Continue iterando até ficar satisfeito, converta a PR de rascunho para pronta e mescle-a no branch principal.

![Converter a PR para pronta](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Retorne à PR criada para resolver a issue dos jogos relacionados.

1. Selecione a PR cujo título seja semelhante a **Show related games on the game details page**.
2. Revise os arquivos alterados.
3. Volte à guia **Conversation** e aprove os fluxos de trabalho aguardando execução.
4. Confirme que as verificações passam.
5. Opcionalmente, alterne para o branch no Codespace e execute:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Você pode solicitar mais alterações ao Copilot por meio de comentários na guia **Conversation**.

## Revisar os recursos de acessibilidade

Finalmente, revise os recursos de acessibilidade implementados pelo agente personalizado. Esta PR deve incluir o modo de alto contraste e o modo claro solicitado.

1. Selecione a PR com título semelhante a **Add high contrast mode to website**.
2. Revise a implementação, com atenção a:
   - componentes de interface para alternar modos;
   - uso de local storage para manter preferências;
   - alterações CSS dos modos;
   - atributos de acessibilidade, como ARIA e navegação por teclado;
   - código JavaScript/TypeScript que gerencia a troca de modos.
3. Aprove os fluxos de trabalho aguardando execução e confirme que as verificações passam.
4. Opcionalmente, teste os modos no Codespace:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Depois, inicie o aplicativo e teste as alternâncias de modo no navegador.

Se encontrar preocupações de acessibilidade, mencione `@copilot` em um comentário para solicitar alterações.

## Exercício opcional — continue delegando

Algumas ideias de issues adicionais:

- criar um formulário de interesse de apoiador na página de detalhes do jogo;
- implementar paginação na lista de jogos;
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o workshop do agente de nuvem. Ao longo destas lições, você:

- **Inspecionou os arquivos de instruções personalizados** fornecidos pelo repositório.
- **Atribuiu issues ao agente de nuvem** e acompanhou a configuração, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** de acessibilidade.
- **Usou a página de agentes do Copilot como mission control** para monitorar e orientar a sessão.
- **Reviu e iterou nas pull requests**, usando comentários para solicitar alterações e aprovar fluxos.

## Revisão e próximos passos

Para continuar, experimente os outros workshops:

- 🖥️ **[Workshop do VS Code](../../vscode/)** — modo agente do Copilot Chat e integração MCP no IDE.
- 💻 **[Workshop do CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal.

Em seu próprio repositório, experimente:

- atribuir uma issue de refatoração ou cobertura de testes;
- criar um agente personalizado para outro domínio;
- configurar `copilot-setup-steps.yml` para outra stack.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do fluxo de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
