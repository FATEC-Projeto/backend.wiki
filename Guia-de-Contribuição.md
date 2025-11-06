Essencial para garantir que todos os desenvolvedores sigam o mesmo padrão, facilitando a revisão de código e a manutenção do projeto.

**Crie uma nova página chamada `Guia de Contribuição` e cole o código abaixo:**

```markdown
# Guia de Contribuição

Obrigado pelo seu interesse em contribuir com o backend do **Workflow Fatec**! Para garantir a qualidade e a consistência do código, pedimos que você siga as diretrizes abaixo.

## Fluxo de Trabalho (Git Flow)

Utilizamos um fluxo de trabalho baseado em *feature branches*. Nenhuma alteração deve ser enviada diretamente para a branch `main`.

1.  **Crie uma Issue:** Antes de começar a trabalhar, verifique se existe uma *issue* no GitHub descrevendo a tarefa ou o bug. Se não houver, crie uma.

2.  **Crie uma Branch:** A partir da branch `main`, crie uma nova branch para a sua tarefa. Utilize um nome descritivo, como:
    - `feat/nome-da-funcionalidade` (para novas funcionalidades)
    - `fix/correcao-de-bug` (para correções de bugs)
    - `docs/documentacao-da-api` (para melhorias na documentação)

    ```bash
    # Certifique-se de que sua branch main está atualizada
    git checkout main
    git pull origin main

    # Crie sua nova branch
    git checkout -b feat/autenticacao-de-usuario
    ```

3.  **Desenvolva e Faça Commits:** Faça suas alterações e realize commits atômicos (pequenos e focados em uma única alteração).

4.  **Abra um Pull Request (PR):** Após concluir o desenvolvimento, envie sua branch para o repositório remoto e abra um Pull Request para a branch `main`.
    - No título do PR, seja claro e conciso.
    - Na descrição, explique **o que** foi feito e **por que**. Se o PR resolve uma issue, mencione-a com `Closes #123`.

5.  **Revisão de Código:** Um ou mais membros da equipe revisarão seu código. Esteja aberto a feedbacks e faça os ajustes necessários.

6.  **Merge:** Após a aprovação, seu PR será integrado (merged) à branch `main`.

## Padrões de Código

Para manter a qualidade do código, utilizamos as seguintes ferramentas:

- **[ESLint](https://eslint.org/ ):** Para análise estática e identificação de padrões problemáticos no código.
- **[Prettier](https://prettier.io/ ):** Para formatação automática do código, garantindo um estilo consistente.
- **[TypeScript](https://www.typescriptlang.org/ ):** Todo o código deve ser tipado para garantir a segurança e a clareza.

Antes de fazer um commit, certifique-se de que seu código está em conformidade com as regras, executando os seguintes comandos:

```bash
# Formata o código e corrige problemas de lint automaticamente
npm run lint

# Verifica se há erros de tipo no TypeScript
npm run typecheck
