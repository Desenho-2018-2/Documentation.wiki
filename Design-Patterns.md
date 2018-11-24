|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|16/11/2018|0.1|Criação da primeira versão|[Filipe Dias](https://github.com/filypsdias)|
|23/11/2018|0.2|Adição de Padrões de Projeto|[Filipe Dias](https://github.com/filypsdias) e [Amanda Pires](https://github.com/pAmanda)|
|23/11/2018|0.3|Adição de explicações de Padrões de Projeto|[Filipe Dias](https://github.com/filypsdias) e [Amanda Pires](https://github.com/pAmanda)|
|23/11/2018|0.4|Inserindo explicação do padrão de projeto state|[Cleber Junior](https://github.com/cjjcastro)

## 1: Introdução
### 1.1	Finalidade
Tal documento objetiva apresentar uma visão geral dos padrões de projeto que foram aplicados no PickEat. Com a aplicação dos próprios, pode-se melhorar a performance do software e facilitar futuras manutenções. 

### 1.2 Escopo
Os padrões serão apresentados em sua forma original e em sua forma adaptada ao software. Após isso, terá uma explicação de como o próprio foi aplicado no software.

## 2: Padrões
### 2.1 Composite

#### 2.11 Forma original:

<img src="image/designpatterns/OriginalComposite.png" width="500px">

#### 2.12 Forma adaptada:

<img src="image/designpatterns/Composite.png" width="500px">

#### 2.13 Explicação:

O padrão de projeto Composite nada mais é do que uma composição de objetos que possuem um mesmo nível hierárquico. Sabe-se que um cardápio é uma composição de vários produtos. Com isso, pode-se aplicar o Composite no PickEat ao desenvolver o Cardápio (Menu). 
Nota-se que a interface *__Product__* define a operação que todos os variados produtos deverão implementar. Observa-se também que a classe __Menu__ possui uma lista (List<Products>) de vários produtos. Caso seja necessário inserir um produto no cardápio, basta ulitizar uma operação de __add__. Para remover, __remove__. 

### 2.2 Builder

#### 2.21 Forma original:

<img src="image/designpatterns/OriginalBuilder.png" width="500px">

#### 2.22 Explicação:

O padrão Builder é um padrão de projeto de software comum que é usado para encapsular a lógica de construção de um objeto. 

No projeto, ele é usado no repositório Menu, na bilioteca handler-exception, para criar o objeto complexo Exception Response, que guarda as informações de uma exceção.

### 2.3 Factory Method

#### 2.31 Forma original:

<img src="image/designpatterns/OriginalFactoryMethod.png" width="500px">

#### 2.32 Explicação:

O Factory Method define uma interface para criar um objeto, mais deixa que as subclasses decidam qual classe instânciar. 

O repositório Menu utiliza esse padrão para a criação de Logger. Entende-se que podem ter diversos tipos de Logger, porém no projeto tem-se apenas um, inicialmente. Com isso, uma fábrica é utilizada na criação de um tipo de logger. 

### 2.4 Template Method

#### 2.41 Forma original:

<img src="image/designpatterns/OriginalTemplateMethod.png" width="500px">

#### 2.42 Explicação:

O padrão de projeto Template descreve uma ordem de execução de diversos métodos de um sistema. Em uma operação de *Logger*, entende-se que há uma importância na execução de métodos que definem como mensagens serão gravadas. Levando tal fato em consideração, pode-se utilizar o padrão de projeto Template para definir como e qual a ordem das mensagens que serão gravadas no *Logger*.

### 2.5 Facade

#### 2.51 Forma original:

<img src="image/designpatterns/facade.jpg" width="500px">

#### 2.52 Explicação:

O Padrão de Projeto Facade oculta toda a complexidade de uma ou mais classes através de uma Facade (Fachada). A intenção desse Padrão de Projeto é simplificar uma interface. 

As controllers dos micro-serviços no repositório Menu funcionam como uma fachada. Elas recebem uma requisição HTTP e enviam a mensagem para um serviço que irá executar toda a complexidade da ação e as regras de negócio.

### 2.6 State e Template Method

#### 2.6.1 Forma original
![state](image/state.gif)

O padrão state permite que um objeto altere o seu comportamento quando o seu estado interno muda. O objeto parecerá ter mudado de classe.

#### 2.6.2 Forma aplicada

![state_template](image/state_template.png)

O padrão state foi utilizado no microserviço Tasker para executar ações expecíficas que um pedido pode ter a depender do seu estado atual e pode ser encontrada [aqui](https://github.com/Desenho-2018-2/Tasker/blob/devel/tasker/Orders/views/state.py), como as ações executadas seguem um sequência o padrão de projeto Template Method também foi utilizado.