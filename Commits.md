# Como contribuir?

### Reportando um Bug

* Esse projeto segue um padrão de [_Issues_](https://github.com/Desenho-2018-2/Documents/issues/). Caso algum bug venha a ser localizado, esclareça o problema nas _Issues_ do projeto. As issues encontradas devem ser esclarecidas em inglês e marcadas com a tag _(label)_ __bug__ .

### Montando uma Issue

* O padrão de montagem de Issue pode ser encontrado [aqui](Issue)

### Adicionando e/ou modificando alguma funcionalidade

* Após realizadas as mudanças, as alterações devem ser submetidas através de [_Pull Requests_](https://github.com/Desenho-2018-2/Documents/compare). Os Pull Requests devem seguir o template disponível em: [_Pull Requests Template_](PullRequest).


# Padrão de _Commit_

* Os _commits_ devem ser todos em __inglês__;

* A mensagem dos _commits_ devem esclarecer o que a alteração descreve

* Para enviar um commit feito através de pareamento, siga o comando:

```console
$ git commit -s 
  <commitMessage>
  Co-authored-by: user.name <user.email>  
```

__Exemplo:__

```console
$ git commit -s
    Updating Login Page 
    Inserting Google and Facebook API

    Co-authored-by: Gustavo Carvalho
    <gustavocarvalho1002@gmail.com> 
```

# Política de _Branchs_

* __master__ - Branch principal do repositório onde será permitida somente a integração de software consolidado e testado. Essa branch será exclusiva para a entrega de Realeases, ou seja, um conjunto maior de funcionalidades que integram o software, aqui estará a versão _**stable**_ do software.

* __development__ - Branch para integração de novas funcionalidades, onde será permitido a entrega das features desenvolvidas e que estão em um estágio avançado de completude. Será o branch base para o início do desenvolvimento das features e da correção de bugs. Aqui também serão _mergeadas_ as releases.

* __US/#nºUS__ - Branch utilizada para o desenvolvimento de novas features do _Product Backlog_. O número da US deve conter o mesmo número que estará localizado no Kanban do Zenhub.

* __feature/<featureName>/trelloCardNumber__ - A Branch utilizada para o desenvolvimento de novas features do _Product Backlog_. O número da US deve conter o mesmo número que estará localizado no Trello. (Aplicado à PickEat Backend API)

# Zenhub

Para acessar o Kanban e visualizar informações, tais como Product Backlog, é necessário instalar a extensão Zenhub, disponível na _GoogleChrome Store_