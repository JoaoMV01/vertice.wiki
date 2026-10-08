# Regras de Trabalho e Contribuição

Este documento define as regras que devem ser seguidas por todos os integrantes durante o desenvolvimento do projeto. O objetivo é manter o código organizado, evitar conflitos e facilitar o trabalho em equipe utilizando Git e GitHub.

---

## 1. Organização das Branches

O projeto utilizará duas branches principais:

* `main`: versão estável do projeto.
* `develop`: branch de integração das funcionalidades em desenvolvimento.

As demais branches serão criadas para funcionalidades, correções ou tarefas específicas.

### Padrão de branches

Para novas funcionalidades:

```text
feature/nome-da-funcionalidade
```

Exemplo:

```text
feature/login
feature/cadastro-usuario
feature/criar-projeto
```

Para correção de problemas:

```text
fix/nome-do-problema
```

Exemplo:

```text
fix/erro-login
fix/validacao-email
```

Para refatorações:

```text
refactor/nome-da-alteracao
```

Exemplo:

```text
refactor/usuario-service
```

Para documentação:

```text
docs/nome-da-documentacao
```

Exemplo:

```text
docs/readme
```

### Regras

* Não desenvolver diretamente na `main`.
* Não desenvolver diretamente na `develop`.
* Cada tarefa deve possuir sua própria branch.
* Os nomes das branches devem seguir os padrões definidos.
* Uma branch deve representar uma tarefa ou funcionalidade específica.
* Evitar colocar várias funcionalidades independentes na mesma branch.

---

# 2. Fluxo de Desenvolvimento

O fluxo padrão será:

```text
Issue/Tarefa
     ↓
Criar branch
     ↓
Desenvolver
     ↓
Commit
     ↓
Push
     ↓
Pull Request
     ↓
Code Review
     ↓
Merge em develop
     ↓
Testes
     ↓
Pull Request
     ↓
main
```

Nenhuma funcionalidade deve ser adicionada diretamente à `main`.

---

# 3. Criação de Branch

Antes de começar uma nova tarefa, atualizar a branch `develop`:

```bash
git switch develop
git pull origin develop
```

Depois criar uma nova branch:

```bash
git switch -c feature/nome-da-funcionalidade
```

Exemplo:

```bash
git switch -c feature/login
```

A partir desse momento, o desenvolvimento da tarefa deverá ser realizado nessa branch.

---

# 4. Commits

Os commits devem ser claros e representar uma alteração específica.

Evitar commits genéricos como:

```text
alterações
mudanças
teste
coisas
final
```

Preferir mensagens que expliquem o que foi feito.

### Padrão

```text
tipo: descrição
```

Tipos principais:

```text
feat:     nova funcionalidade
fix:      correção de problema
refactor: alteração estrutural sem mudar o comportamento
docs:     documentação
style:    formatação/estilo
test:     testes
chore:    configuração ou manutenção
```

### Exemplos

```text
feat: adiciona tela de login
feat: implementa cadastro de usuário
fix: corrige validação de email
refactor: reorganiza UsuarioService
docs: atualiza documentação do projeto
test: adiciona testes para autenticação
chore: atualiza configuração do projeto
```

### Regras

* Cada commit deve representar uma alteração coerente.
* Evitar colocar várias funcionalidades diferentes em um único commit.
* Não utilizar mensagens vagas.
* Não enviar arquivos desnecessários para o repositório.

---

# 5. Pull Request

Toda alteração que entrar em `develop` ou `main` deverá passar por um Pull Request.

Um Pull Request deve explicar:

* O que foi desenvolvido.
* Qual problema foi resolvido.
* Quais arquivos ou partes do sistema foram alterados.
* Como a alteração foi testada.

### Antes de abrir um Pull Request

Verifique:

* O código funciona localmente.
* Não existem erros conhecidos.
* Não existem arquivos desnecessários.
* A branch está atualizada.
* Os conflitos foram resolvidos.
* A alteração está relacionada à tarefa proposta.

---

# 6. Code Review

Todo Pull Request deve ser revisado por pelo menos outro integrante da equipe.

Quem estiver revisando deve verificar:

* Organização do código.
* Possíveis erros.
* Segurança.
* Padrões utilizados no projeto.
* Compatibilidade com o restante do sistema.
* Se a funcionalidade realmente atende à tarefa.
* Se existem alterações desnecessárias.

O objetivo da revisão não é procurar culpados, mas melhorar a qualidade do projeto.

---

# 7. Branch `develop`

A `develop` será utilizada para integrar as funcionalidades desenvolvidas pela equipe.

As funcionalidades devem seguir:

```text
feature/*
     ↓
Pull Request
     ↓
develop
```

Não deve ser realizado push direto na `develop`.

Antes de fazer o merge, o Pull Request deve ser revisado e aprovado.

---

# 8. Branch `main`

A `main` representa a versão estável do projeto.

Ela será protegida contra alterações diretas.

O fluxo será:

```text
develop
   ↓
Pull Request
   ↓
Revisão
   ↓
Aprovação
   ↓
main
```

### Não é permitido:

* Push direto na `main`.
* Force push na `main`.
* Excluir a `main`.
* Fazer merge sem a revisão necessária.

A `main` deve conter somente versões consideradas estáveis pela equipe.

---

# 9. Atualização da Branch

Antes de começar uma tarefa, sempre atualizar a `develop`:

```bash
git switch develop
git pull origin develop
```

Depois criar a branch da tarefa.

Durante um desenvolvimento longo, também é importante manter a branch atualizada para reduzir conflitos.

---

# 10. Conflitos de Merge

Quando ocorrer um conflito, o integrante responsável pela branch deve resolver o conflito com atenção.

Não deve simplesmente apagar as alterações de outro integrante.

Após resolver:

```bash
git add .
git commit
```

Depois verificar novamente se o sistema continua funcionando.

Em caso de dúvida sobre uma alteração conflitante, conversar com o responsável pelo código antes de removê-la.

---

# 11. Issues

As tarefas do projeto devem ser registradas no GitHub Issues sempre que possível.

Uma Issue deve apresentar:

* Título objetivo.
* Descrição do problema ou tarefa.
* Objetivo.
* Responsável.
* Informações necessárias para implementação.

Exemplo:

```text
Título:
Implementar sistema de login

Descrição:
Criar a funcionalidade de autenticação dos usuários.

Responsável:
João

Branch:
feature/login
```

As Issues devem ser utilizadas para organizar o trabalho e acompanhar o progresso do projeto.

---

# 12. Responsabilidade dos Integrantes

Cada integrante é responsável por:

* Manter seu código organizado.
* Seguir os padrões definidos.
* Testar suas alterações.
* Manter suas branches atualizadas.
* Criar commits claros.
* Criar Pull Requests corretamente.
* Participar das revisões de código.
* Comunicar problemas que possam afetar outros integrantes.

Ninguém deve realizar alterações propositalmente que prejudiquem o trabalho de outro integrante.

---

# 13. Arquivos e Informações que não devem ser enviados

Não devem ser enviados para o GitHub:

* Senhas.
* Chaves de API.
* Tokens.
* Credenciais de banco de dados.
* Arquivos `.env` contendo informações reais.
* Arquivos temporários.
* Arquivos gerados automaticamente que não sejam necessários.
* Dados pessoais desnecessários.

Informações sensíveis devem ser armazenadas de maneira segura e nunca diretamente no código.

---

# 14. Organização do Código

Cada integrante deve respeitar a arquitetura e os padrões definidos para o projeto.

Antes de criar uma nova estrutura, classe, tabela ou tecnologia que possa afetar outras partes do sistema, discutir a alteração com a equipe.

Evitar:

* Código duplicado sem necessidade.
* Variáveis com nomes sem significado.
* Funções excessivamente grandes.
* Arquivos desnecessariamente complexos.
* Alterações que não possuem relação com a tarefa atual.

---

# 15. Alterações em Código de Outros Integrantes

É permitido alterar código desenvolvido por outro integrante quando necessário.

Entretanto, quando a alteração for significativa, deve-se comunicar o responsável pela parte afetada.

Não realizar grandes alterações em uma parte do sistema sem informar a equipe.

---

# 16. Regras de Comunicação

Problemas que possam afetar o desenvolvimento devem ser comunicados à equipe.

Exemplos:

* Alteração de banco de dados.
* Mudança na estrutura de uma API.
* Alteração de uma classe utilizada por várias funcionalidades.
* Mudança em uma regra de negócio.
* Alteração que possa quebrar outra funcionalidade.

A comunicação antecipada evita conflitos e retrabalho.

---

# 17. Regra Geral

Antes de enviar qualquer alteração para o projeto, o integrante deve se perguntar:

> Minha alteração está organizada, testada e segue os padrões definidos pela equipe?

Se a resposta for sim, a alteração poderá seguir o fluxo de Pull Request e revisão.

O objetivo dessas regras é manter o projeto organizado e permitir que os nove integrantes trabalhem simultaneamente sem comprometer o código dos demais.

