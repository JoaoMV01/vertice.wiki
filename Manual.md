# Manual de Organização e Desenvolvimento

Este documento define como os integrantes devem utilizar o GitHub durante o desenvolvimento do projeto.

O objetivo é manter o projeto organizado, facilitar a comunicação entre os integrantes, evitar conflitos e garantir que todas as alterações sejam revisadas antes de serem integradas.

---

# 1. Ferramentas utilizadas

O projeto utilizará os seguintes recursos do GitHub:

- **Issues:** registro de tarefas, funcionalidades, bugs e problemas.
- **Projects:** acompanhamento visual do andamento das tarefas.
- **Branches:** desenvolvimento isolado de cada tarefa.
- **Commits:** registro das alterações realizadas.
- **Pull Requests:** envio de alterações para revisão.
- **Code Review:** revisão do código antes do merge.
- **Labels:** classificação das Issues.
- **Milestones:** agrupamento de tarefas relacionadas a uma etapa do projeto.
- **Wiki:** documentação, regras e informações do projeto.

---

# 2. Fluxo de trabalho

Todas as tarefas devem seguir, sempre que possível, o seguinte fluxo:

```text
Issue
  ↓
Project
  ↓
Branch
  ↓
Desenvolvimento
  ↓
Commit
  ↓
Push
  ↓
Pull Request
  ↓
Code Review
  ↓
Review/QA
  ↓
Merge
  ↓
Done
```

Cada etapa possui uma finalidade específica e deve ser utilizada corretamente.

---

# 3. GitHub Projects

O GitHub Projects será utilizado para acompanhar o andamento das tarefas.

O quadro do projeto possui quatro etapas:

```text
Sprint Backlog → In Progress → Review/QA → Done
```

## 3.1 Sprint Backlog

Contém as tarefas selecionadas para a Sprint atual que ainda não começaram.

Uma tarefa permanece em `Sprint Backlog` até que um integrante comece efetivamente a trabalhar nela.

## 3.2 In Progress

Contém as tarefas que estão sendo desenvolvidas atualmente.

Quando um integrante começar uma tarefa, ela deve ser movida para `In Progress`.

A tarefa deve possuir um responsável definido.

## 3.3 Review/QA

Representa tarefas que terminaram o desenvolvimento e estão aguardando revisão e testes.

Devem ser verificados:

- Funcionamento da funcionalidade.
- Requisitos da Issue.
- Qualidade do código.
- Possíveis erros.
- Impactos em outras funcionalidades.
- Pull Request.
- Code Review.

Caso sejam encontrados problemas, a tarefa pode retornar para `In Progress`.

## 3.4 Done

Uma tarefa só deve ser movida para `Done` quando estiver realmente concluída.

Para isso:

- A implementação deve estar concluída.
- O código deve ter sido revisado.
- Os testes devem ter sido realizados.
- O Pull Request deve ter sido aprovado.
- A alteração deve ter sido integrada ao projeto.
- Não devem existir pendências relacionadas à tarefa.

---

# 4. Issues

As Issues serão utilizadas para registrar o que precisa ser feito no projeto.

Uma Issue pode representar:

- Nova funcionalidade.
- Correção de bug.
- Melhoria.
- Tarefa técnica.
- Documentação.
- Alteração no banco de dados.

## 4.1 Criando uma Issue

Acesse:

`Issues → New Issue`

Utilize um título objetivo.

Exemplo:

`Implementar sistema de login`

A descrição deve explicar claramente o que precisa ser feito.

Exemplo:

```markdown
## Objetivo

Implementar o sistema de autenticação dos usuários.

## Requisitos

- Criar formulário de login.
- Validar email e senha.
- Verificar usuário no banco de dados.
- Criar sessão do usuário.

## Critérios de conclusão

- [ ] Interface criada
- [ ] Validação implementada
- [ ] Integração com banco realizada
- [ ] Funcionalidade testada
- [ ] Pull Request aprovado
```

---

# 5. Responsável pela Issue

Toda tarefa que estiver sendo desenvolvida deve possuir um responsável.

Utilize o campo `Assignees`.

Isso permite identificar rapidamente quem está trabalhando na tarefa.

Evite que duas pessoas desenvolvam a mesma tarefa sem comunicação prévia.

---

# 6. Labels

As Labels serão utilizadas para classificar as Issues.

Sugestão de Labels:

- `feature`
- `bug`
- `enhancement`
- `documentation`
- `frontend`
- `backend`
- `database`

Também podem ser utilizadas Labels de prioridade:

- `priority-high`
- `priority-medium`
- `priority-low`

Exemplo:

```text
Implementar cadastro de usuário

Labels:
feature
frontend
backend
priority-high
```

As Labels devem ser utilizadas de forma consistente durante todo o projeto.

---

# 7. Issues e Projects

Issues e Projects possuem funções diferentes.

### Issue

Representa:

> O que precisa ser feito?

### Project

Representa:

> Em que estado está essa tarefa?

Exemplo:

```text
Issue #25
Implementar sistema de login
        ↓
Sprint Backlog
        ↓
In Progress
        ↓
Review/QA
        ↓
Done
```

Não é necessário criar uma nova Issue para cada mudança de status.

---

# 8. Branches

Cada tarefa deve ser desenvolvida em uma branch própria.

Não desenvolver diretamente nas branches principais:

- `main`
- `develop`

## 8.1 Funcionalidades

Utilizar:

`feature/nome-da-funcionalidade`

Exemplos:

- `feature/login`
- `feature/cadastro-usuario`
- `feature/busca-projetos`
- `feature/comentarios`

## 8.2 Correções

Utilizar:

`fix/nome-do-problema`

Exemplos:

- `fix/erro-login`
- `fix/validacao-email`

## 8.3 Refatorações

Utilizar:

`refactor/nome-da-alteracao`

Exemplo:

`refactor/usuario-service`

## 8.4 Documentação

Utilizar:

`docs/nome-da-documentacao`

Exemplo:

`docs/readme`

---

# 9. Criando uma Branch

Antes de começar uma tarefa, atualize a `develop`:

```bash
git switch develop
git pull origin develop
```

Depois crie uma nova branch:

```bash
git switch -c feature/nome-da-funcionalidade
```

Exemplo:

```bash
git switch -c feature/login
```

Verifique a branch atual:

```bash
git branch
```

A branch marcada com `*` é a branch atual.

---

# 10. Commits

Os commits devem representar alterações específicas e coerentes.

Utilizar o seguinte padrão:

`tipo: descrição`

Tipos recomendados:

- `feat`: nova funcionalidade
- `fix`: correção de bug
- `refactor`: refatoração
- `docs`: documentação
- `test`: testes
- `style`: formatação
- `chore`: manutenção ou configuração

Exemplos:

```text
feat: adiciona tela de login
feat: implementa cadastro de usuario
fix: corrige validacao de senha
refactor: reorganiza UsuarioService
docs: atualiza manual do projeto
test: adiciona testes de autenticacao
```

Evitar mensagens genéricas como:

```text
mudanças
teste
alterações
final
coisas
commit 1
```

---

# 11. Fazendo um Commit

Verifique as alterações:

```bash
git status
```

Adicione os arquivos:

```bash
git add .
```

Ou adicione um arquivo específico:

```bash
git add caminho/arquivo.php
```

Crie o commit:

```bash
git commit -m "feat: adiciona sistema de login"
```

---

# 12. Push

Depois de realizar os commits, envie a branch para o GitHub.

Na primeira vez:

```bash
git push -u origin feature/login
```

Nas próximas vezes:

```bash
git push
```

---

# 13. Pull Request

O Pull Request será utilizado para enviar uma alteração para revisão antes de integrá-la ao projeto.

Depois de terminar uma tarefa, envie sua branch para o GitHub e acesse:

`Pull Requests → New Pull Request`

Para uma funcionalidade normal:

```text
base: develop
compare: feature/login
```

O fluxo será:

```text
feature/login
      ↓
Pull Request
      ↓
develop
```

---

# 14. Descrição do Pull Request

Todo Pull Request deve explicar o que foi realizado.

Exemplo:

```markdown
## Descrição

Implementado o sistema de login dos usuários.

## Alterações

- Criada tela de login.
- Implementada validação dos dados.
- Implementada autenticação.
- Criada sessão do usuário.

## Testes

- [x] Login com dados válidos
- [x] Login com senha incorreta
- [x] Login com usuário inexistente

## Issue relacionada

Closes #25
```

O `Closes #25` relaciona o Pull Request à Issue correspondente.

---

# 15. Code Review

Todo Pull Request deve passar por revisão antes de ser integrado.

O revisor deve verificar:

- Funcionamento da alteração.
- Organização do código.
- Possíveis erros.
- Segurança.
- Padrões utilizados no projeto.
- Impactos em outras funcionalidades.
- Código desnecessário.
- Atendimento aos requisitos da Issue.

O objetivo do Code Review é melhorar a qualidade do projeto e encontrar problemas antes da integração.

---

# 16. Review/QA

Depois que o desenvolvimento terminar, a tarefa deve passar para:

`In Progress → Review/QA`

Nessa etapa devem ser realizados testes e revisão.

Se forem encontrados problemas:

`Review/QA → In Progress`

Depois das correções:

`In Progress → Review/QA`

A tarefa só deve avançar quando estiver aprovada.

---

# 17. Merge

Depois que o Pull Request for aprovado, ele poderá ser integrado.

Para funcionalidades:

```text
feature/*
      ↓
develop
```

A `develop` será utilizada para integrar e testar as funcionalidades desenvolvidas pela equipe.

Quando uma versão estiver pronta:

```text
develop
      ↓
main
```

A `main` representa a versão estável do projeto.

---

# 18. Proteção das Branches

As branches principais devem ser protegidas.

## Main

Não é permitido:

- Push direto.
- Force push.
- Exclusão da branch.
- Merge sem as revisões necessárias.

## Develop

Também deve possuir proteção contra alterações diretas.

As alterações devem passar pelo fluxo de Pull Request.

---

# 19. Milestones

Milestones podem ser utilizados para agrupar Issues relacionadas a uma determinada etapa ou objetivo.

Exemplo:

`Milestone: Versão 1.0`

Pode conter:

- Cadastro
- Login
- Perfil
- Projetos
- Comentários
- Busca

Isso permite acompanhar o progresso de uma etapa maior do projeto.

---

# 20. Comunicação da equipe

O GitHub e o Discord terão funções diferentes.

## Discord

Utilizar para:

- Conversas rápidas.
- Dúvidas.
- Reuniões.
- Comunicação cotidiana.
- Discussões que não precisam ficar registradas no projeto.

## GitHub

Utilizar para registrar:

- Tarefas.
- Bugs.
- Decisões importantes.
- Discussões relacionadas ao código.
- Pull Requests.
- Revisões.
- Documentação.
- Alterações do projeto.

Informações importantes decididas no Discord devem ser registradas no GitHub quando forem relevantes para o desenvolvimento futuro.

---

# 21. Comentários nas Issues

Os comentários das Issues devem ser utilizados para discutir a tarefa.

Exemplo:

> Foi identificada uma dependência com o módulo de usuários. Será necessário finalizar a autenticação antes de concluir esta tarefa.

Evitar comentários que não acrescentem informações:

- `ok`
- `blz`
- `feito`
- `vou fazer`

Sempre que possível, utilizar os comentários para registrar informações úteis para a equipe.

---

# 22. Atualização do Project

Cada integrante deve manter o status de suas tarefas atualizado.

### Ao começar

`Sprint Backlog → In Progress`

### Ao terminar o desenvolvimento

`In Progress → Review/QA`

### Após aprovação e integração

`Review/QA → Done`

O Project deve representar o estado real das tarefas.

---

# 23. Antes de começar uma tarefa

Verifique:

- [ ] A Issue está criada.
- [ ] Entendi os requisitos.
- [ ] A tarefa possui responsável.
- [ ] Verifiquei se alguém está trabalhando em algo relacionado.
- [ ] Atualizei a `develop`.
- [ ] Criei minha branch.
- [ ] Movi a tarefa para `In Progress`.

---

# 24. Antes de criar um Pull Request

Verifique:

- [ ] A funcionalidade foi implementada.
- [ ] O código foi testado.
- [ ] Não existem arquivos desnecessários.
- [ ] Os commits estão organizados.
- [ ] A branch está atualizada.
- [ ] Os conflitos foram resolvidos.
- [ ] A Issue está relacionada.
- [ ] A descrição do Pull Request foi preenchida.

---

# 25. Antes de finalizar uma tarefa

Verifique:

- [ ] Pull Request aprovado.
- [ ] Code Review concluído.
- [ ] Testes realizados.
- [ ] Alterações integradas.
- [ ] Issue encerrada.
- [ ] Tarefa movida para `Done`.

---

# 26. Problemas e conflitos

Quando ocorrer um conflito de código, não apagar automaticamente as alterações de outro integrante.

Primeiro:

1. Identifique quais alterações estão em conflito.
2. Verifique o motivo do conflito.
3. Converse com o integrante responsável, se necessário.
4. Resolva o conflito.
5. Teste novamente o sistema.
6. Só então continue o processo.

Em caso de dúvida, peça ajuda antes de realizar uma alteração que possa afetar o trabalho de outro integrante.

---

# 27. Arquivos que não devem ser enviados

Nunca enviar para o repositório informações sensíveis, como:

- Senhas.
- Tokens.
- Chaves de API.
- Credenciais de banco de dados.
- Arquivos `.env` contendo informações reais.
- Dados pessoais desnecessários.

Utilize mecanismos apropriados para armazenar informações sensíveis.

---

# 28. Responsabilidade dos integrantes

Cada integrante é responsável por:

- Seguir o fluxo definido neste manual.
- Manter seu código organizado.
- Criar commits claros.
- Atualizar suas tarefas.
- Testar suas alterações.
- Criar Pull Requests corretamente.
- Participar das revisões.
- Comunicar problemas que possam afetar outros integrantes.
- Evitar alterações desnecessárias em partes do sistema.

---

# 29. Organização das informações

O GitHub deve permitir que qualquer integrante consiga responder rapidamente:

| Pergunta | Onde verificar |
|---|---|
| O que precisa ser feito? | Issue |
| Quem está fazendo? | Assignee |
| Qual é o tipo da tarefa? | Labels |
| Em que estado está? | Project |
| Onde o código está sendo desenvolvido? | Branch |
| O que foi alterado? | Commit |
| Quem revisou? | Pull Request |
| A tarefa foi concluída? | Project + Issue |

---

# 30. Fluxo oficial do projeto

```text
                 ┌──────────────┐
                 │    ISSUE     │
                 │  O que fazer │
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │    PROJECT   │
                 │ Sprint Backlog
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │    BRANCH    │
                 │ Onde trabalhar
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │ DESENVOLVIMENTO
                 │   + COMMITS  │
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │ PULL REQUEST │
                 │    Revisão   │
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │ CODE REVIEW  │
                 │  + TESTES    │
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │    MERGE     │
                 │   develop    │
                 └──────┬───────┘
                        ↓
                 ┌──────────────┐
                 │     DONE     │
                 └──────────────┘
```

# Regra final

> Uma tarefa não é considerada concluída apenas porque o código foi escrito.

> Para ser considerada concluída, a tarefa deve passar pelo fluxo de **Issue → Desenvolvimento → Pull Request → Code Review → Testes → Merge → Done**.
