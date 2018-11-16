|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|16/11/2018|0.1|Criação da primeira versão|[Filipe Dias](https://github.com/filypsdias)|

## 1: Introdução
### 1.1	Finalidade
Tal documento objetiva apresentar uma visão geral dos padrões de projeto que foram aplicados no PickEat. Com a aplicação dos próprios, pode-se melhorar a performance do software e facilitar futuras manutenções. 

### 1.2 Escopo
Os padrões serão apresentados em sua forma original e em sua forma adaptada ao software. Após isso, terá uma explicação de como o próprio foi aplicado no software.

## 2: Padrões
### Composite

#### Forma original:

<img src="image/designpatterns/OriginalComposite.png" width="500px">

#### Forma adaptada:

<img src="image/designpatterns/Composite.png" width="500px">

#### Explicação:

O padrão de projeto Composite nada mais é do que uma composição de objetos que possuem um mesmo nível hierárquico. Sabe-se que um cardápio é uma composição de vários produtos. Com isso, pode-se aplicar o Composite no PickEat ao desenvolver o Cardápio (Menu). 
Nota-se que a interface *__Product__* define a operação que todos os variados produtos deverão implementar. Observa-se também que a classe __Menu__ possui uma lista (List<Products>) de vários produtos. Caso seja necessário inserir um produto no cardápio, basta ulitizar uma operação de __add__. Para remover, __remove__. 

