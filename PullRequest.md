# Criação de PullRequest

### Requisitos necessários:

* Na criação do PullRequest devem-se descrever as seguintes exigências:
    - [x] Foram cumpridas todas as exigências propostas na issue correspondente?
    - [x] Todos os problemas alistados foram resolvidos?
    - [x] Modificações feitas comparadas à versão anterior.
    - [x] Testes devidamente feitos?

```
PS: As descrições devem ser em inglês.
```


### Reviewers

* Todo PullRequest deverá conter ao menos um Reviewer que não seja o criador do próprio PullRequest. Caso o Reviewer ache necessário que algo seja arrumar alguma coisa, deve-se comentar na própria página do PR.


### Aceitação
* É **terminantemente** proibido aceitar o próprio PullRequest.
* Após a aceitação do PullRequest, a branch original deve ser apagada.
____

__Exemplo__:
```console
$  base: <oldBranch>: US#XX
$  compare: <newBranch>: US#YY
$  delete <oldBranch>
```

