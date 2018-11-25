|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|11/11/2018|0.1|Criação da primeira versão|[Filipe Dias](https://github.com/filypsdias)|
|14/11/2018|0.2|Adicionando propriedades Spring|[Filipe Dias](https://github.com/filypsdias)|
|15/11/2018|0.3|Atualizando NFR|[Filipe Dias](https://github.com/filypsdias)|
|16/11/2018|0.3|Atualizando Padrões GOF|[Filipe Dias](https://github.com/filypsdias)|
|21/11/2018|0.4|Criando esqueleto das visões arquiteturais e adicionando instruções da documentação para a equipe|[Felipe Borges](https://github.com/Bumbleblo)|
|21/11/2018|0.5|Adicionando esqueleto do artefato com as visões|[Felipe Borges](https://github.com/Bumbleblo)|
|21/11/2018|0.6|Adicionando diagrama de classes do Tasker|[Felipe Borges](https://github.com/Bumbleblo)|
|21/11/2018|0.7|Adicionando diagrama de estados do Tasker|[Felipe Borges](https://github.com/Bumbleblo)|
|22/11/2018|0.8|Atualizando Visão Lógica do Microserviço Menu|[Filipe Dias](https://github.com/filypsdias) e [Amanda Pires](https://github.com/pAmanda)|
|23/11/2018|0.9|Incluindo padrões de projeto usados no Menu|[Amanda Pires](https://github.com/pAmanda) e [Filipe Dias](https://github.com/filypsdias)|
|23/11/2018|1.0|Incluindo diagramas do microservice product type|[Amanda Pires](https://github.com/pAmanda) e [Filipe Dias](https://github.com/filypsdias)|
|23/11/2018|1.1|Incluindo diagramas do microservice product|[Amanda Pires](https://github.com/pAmanda) e [Filipe Dias](https://github.com/filypsdias)|
|23/11/2018|1.2|Incluindo diagramas do logger e handle exception|[Amanda Pires](https://github.com/pAmanda) e [Filipe Dias](https://github.com/filypsdias)|
|23/11/18|1.3|Inserindo diagrama de componentes do sistema|[Cleber junior](https://github.com/cjjcastro)|
|23/11/18|1.3|Inserindo diagrama de casos de uso|[Cleber junior](https://github.com/cjjcastro)|
|23/11/18|1.3|Inserindo diagrama de pacotes do Tasker|[Felipe Borges](https://github.com/Bumbleblo)|
|23/11/18|1.4|Organizando diagramas de pacotes que deveriam estar na visão de desenvolvimento|[Felipe Borges](https://github.com/Bumbleblo) e [Cleber junior](https://github.com/cjjcastro)|
|23/11/18|1.5|Adicionando novas referências|[Felipe Borges](https://github.com/Bumbleblo) e [Cleber junior](https://github.com/cjjcastro)|
|23/11/18|1.6|Adicionando diagrama de classes do Orders|[Mateus Nóbrega](https://github.com/mateusnr)|
|23/11/18|1.7|Adicionando secção sobre nossos estilos arquiteturais| [Felipe Borges](https://github.com/Bumbleblo) e [Cleber junior](https://github.com/cjjcastro)|
|23/11/18|2.0|Formatando documento| [Felipe Borges](https://github.com/Bumbleblo) e [Cleber junior](https://github.com/cjjcastro)|


<br/>

Sumário

* [Introdução](#1)
* [Estilos Arquiteturais](#2)
* [Padrões de Projeto](#3)
* [Requisitos e Restrições Arquiteturais](#4)
* [Visões Arquiteturais](#5)
   * [Visão de casos de uso](#5_1)
   * [Visão lógica](#5_2)
   * [Visão de desenvolvimento](#5_3)

## 1: <a name="1">Introdução </a>
### 1.1	Finalidade
Este documento visa apresentar uma visão geral da arquitetura que será usada no desenvolvimento do projeto PickEat e permite um maior entendimento do sistema do próprio, tal qual como irá se comportar e como irá se comunicar com as outras aplicações que compõem o projeto. Será possível, com este documento, entender a arquitetura do nosso sistema.

### 1.2	Escopo
PickEat é um sistema desenvolvido para restaurantes, cujo objetivo é facilitar o gerenciamento de comandas e cardápios. Espera-se que, com o PickEat, gerenciar um estabelecimento se torne uma atividade mais fácil. Tal documento apresentará a parte arquitetural para o desenvolvimento do PickEat, com o objetivo de tornar claro as características do software.

### 1.3	Definições, acrônimos e abreviações
|Abreviação|Definição|
|-------|---------|
|UnB|Universidade de Brasília|
|MVC| Model View Controler|
|MVT| Model View Template|

## 2: <a name="2" > Estilos arquiteturais </a>

Nosso projeto trabalhou com dois estilos arquiteturais, em um nível macro utilizamos a arquitetura orientada a microserviços que será justificada a frente, e a arquitetura MTV utilizando *Django Rest Framework* e *Java Sprint Boot*.

### 2.1 Microservices.

Nosso sistema foi modelado utilizando a orientação a microserviços, a escolha desse sistema se deu por conta da reusabilidade que este tipo de arquitetura provêm. A modelagem final contava com três microserviços que realizavam a sua comunicação via *API* *REST* além de ficarem idependentemente empacotados utilizando o *Docker*.

Os três microserviços e seus respectivos repositório são:

* [Tasker](https://github.com/Desenho-2018-2/Tasker), um gerenciador de comandas que é responsável pela interação gaçom/cozinha e realiza notificações de pedidos prontos bem como a organização das filas.
* [Menu](https://github.com/Desenho-2018-2/Menu), um serviço de cardapio responsável por fornercer os items do cardápio.
* [Orders](https://github.com/Desenho-2018-2/Orders), realiza a integração da fila com o menu. Esse microserviço é a concretizaçao do auto **Garçom** especificado em nossos requisitos.

### 2.2 MTV

PickEat será desenvolvido através da arquitetura padrão da framework Python Django, a qual está baseada no conceito MVC (__Model__, __View__ & __Controller__). Por se tratar de uma aplicação web, PickEat irá se integrar facilmente com a arquitetura padrão do Django, no qual utiliza o conceito de MVC adaptando o mesmo para um padrão conhecido como MTV (__Model__ __Template__ & __View__).

Alguns microserviços do software serão desenvolvidos utlizando a framework Spring Boot, a qual é baseada no conceito de MVC (__Model__, __View__ & __Controller__), porém, diferindo do Django, não está adaptada para nenhum outro tipo de conceito.

#### 2.2.1 Análise MTV vs MVC

##### MVC

<img src="image/mvc.png" width="300px">

__M__: MODEL. Representa as entidades do sistema; ou seja, é a maneira na qual os dados serão persistidos no banco.

__V__: VIEW. Parte responsável pela apresentação dos dados aos usuários do sistema. Através da __View__ pode-se dar ao usuário uma interface de interação na qual as requisições ao BackEnd são geradas.

__C__: CONTROLLER. Responsável por controlar o fluxo de informações entre a camada Model e View. Através da Controller, as requisições são tratadas, facilitando a comunicação entre ambas.

##### MTV

<img src="image/mtv.png" width="300px">

__M__: MODEL. Representa as entidades do sistema; ou seja, é a maneira na qual os dados serão persistidos no banco.

__T__: TEMPLATE. Assim como a View no [MVC](https://github.com/Desenho-2018-2/Documentation/wiki/Documento-Arquitetura#21-mvc), a camada Template contém questões relacionadas à apresentação. Nessa camada é descrito como o conteúdo é apresentado na tela e como as requisições são realizadas.

__V__:  VIEW. A View no MTV exerce a mesma funcionalidade que a __Controller__ no [MVC](https://github.com/Desenho-2018-2/Documentation/wiki/Documento-Arquitetura#21-mvc), cujo objetivo é controlar o fluxo das informações. É responsável por implementar a lógica que auxliia a comunicação entra a Model e a Template.

## 3: <a name="3"> Padrões de Projeto </a>

As tables abaixos apresentam os padrões arquiteturais que implementamos no projeto, alguns padrões como *decorator*, *adapters*, *mediadores*, etc; foram utilizados diretamente dos respectivos *frameworks*.

### 3.1 Padrões de Projeto
|Padrão GOFs|Forma Aplicada|Repositório Aplicado|Aplicação|
|-----------|--------------|---------------|----|
|Builder|Criação de um objeto de erro Exception Response|[Menu](https://github.com/Desenho-2018-2/Menu)|[handler-exception](https://github.com/Desenho-2018-2/Menu/blob/master/handler-exception/src/main/java/br/com/menu/handle/exception/dto/ExceptionResponse.java)|
|Façade|Fachada para acesso a métodos de CRUD|[Menu](https://github.com/Desenho-2018-2/Menu)|[menu-microservice-product-type](https://github.com/Desenho-2018-2/Menu/blob/master/menu-microservice-product-type/src/main/java/br/com/menu/microservice/product/type/controller/ProductTypeController.java) e [menu-microservice-product](https://github.com/Desenho-2018-2/Menu/blob/master/menu-microservice-product/src/main/java/br/com/menu/microservice/product/controller/ProductController.java)|
|Factory Method| Fábrica para criação de logger|[Menu](https://github.com/Desenho-2018-2/Menu)|[standard-logging](https://github.com/Desenho-2018-2/Menu/blob/master/standard-logging/src/main/java/br/com/menu/standard/logging/MenuLoggerFactory.java)|
|Template Method| Template para criação de logger|[Menu](https://github.com/Desenho-2018-2/Menu)|[standard-logging](https://github.com/Desenho-2018-2/Menu/blob/master/standard-logging/src/main/java/br/com/menu/standard/logging/MenuLogger.java)|
|Composite|Criação de um cardápio de vários produtos|[Menu](https://github.com/Desenho-2018-2/Menu)|[Composite](https://github.com/Desenho-2018-2/Documentation/wiki/Design-Patterns#forma-adaptada)
|Observer|Utilizamos o observer para notificar o termino da preparação de um item do menu através de microserviços|Tasker|[view/observer.py](https://github.com/Desenho-2018-2/Tasker/blob/devel/tasker/Orders/views/observer.py)|
|State|O state foi utilizado em conjunto com o **template method** para realizar a transição entre os estados das ordens da fila|Tasker|[views/state.py](https://github.com/Desenho-2018-2/Tasker/blob/devel/tasker/Orders/views/state.py)|
|Chain Of Responsability| A cadeia de responsabilidade foi utilizada tanto para dirigir a responsabilidade para a classe do **State** correta quanto para gerenciar a atualização ou o cancelamento de uma ordem da fila| Tasker | [views/chain.py](https://github.com/Desenho-2018-2/Tasker/blob/devel/tasker/Orders/views/chain.py)
|Adapter| O adapter foi utilizado por meio das classes de Serialização do *Django rest_framework* para transformar requisição HTTP para objetos da model no *Django*.| Tasker| [serializer.py](https://github.com/Desenho-2018-2/Tasker/blob/devel/tasker/Orders/serializers.py)
|Template Method| O template foi utilizado em conjunto com o **State** para definir o algoritmo de atualização dos estados: busca, modificação e persistencia| Tasker | [views/state.py](https://github.com/Desenho-2018-2/Tasker/blob/devel/tasker/Orders/views/state.py)|  

### 3.2 GRASP

|GRASP|Descrição|
|----|------|
|Polimorfismo|Uso de relações de classes pais e filhas com reaproveitamento por semelhança|
|Alta coesão|Destinar responsabilidade única para cada classe e realizar isso de maneira satisfatória.|

## 4: <a name="4"> Requisitos e Restrições Arquiteturais </a>
### 4.1 Pickeat
|Requisito|Ferramenta/Solução|
|---------|------------------|
|Linguagem|Python 3.7.0, Java 1.8.1|
|Framework|Django 2.1.2, Spring Boot|
|Plataforma|Navegadores Google Chrome, Safari e Firefox|

## 5: <a name="5"> Visões Arquiteturais</a>
____
## 5.1 - <a name="5_1"> Visão de Casos de Usos </a>

<!-- Coloque os casos de uso -->
![Diagrama de Casos de Uso Versão 3](image/use_case_final.jpg)

- [Especificação de casos de uso](https://github.com/Desenho-2018-2/Documentation/wiki/Especificacao-de-caso-de-uso)
- [Cenários](https://github.com/Desenho-2018-2/Documentation/wiki/scenario)

## 5.2 - <a name="5_2"> Visão lógica</a>

### 5.2.1 Tasker

O microserviço de gerenciamento de ordens nomeado de *Tasker* provê a implementação da fila de um restaurante bem como o serviço de notificação de pedidos prontos.

O **Tasker** é implementando utilizando o estilo arquitetural *MTV* no *framework* django_restful. Como estamos falando de uma *REST API*, o **Tasker** não possui a camada de *Template*.

Este microserviço utiliza dos padrões arquiteturais *Template Method* e *State* para gerenciar a transição entre os pedidos bem como o padrão arquitetural *Observer* para realizar a notificação quando um pedido transita do estado *Cooking* para *Done*. Mais detalhes sobre a transição dos estados na fila está detalhado no *Diagrama de estados* do microserviço.

#### 5.2.1.1 Diagrama de estados de uma Ordem da fila

![Diagrama de Estados](image/tasker_architecture/state_diagram_tasker.png)


#### 5.2.1.2 Diagrama de classes da camada de modelos

![Diagrama de classes da camada model](image/tasker_architecture/class_diagram_tasker_model.png)

#### 5.2.1.3 Diagrama de classes da camada de visualização
<!-- deixe esta tag assim, geralmente ninguém consegue ver o diagrama e dessa forma irá ocupar o máximo possível da tela -->
![Diagrama de classes da camada view](image/tasker_architecture/class_diagram_tasker_view.png)

### 5.2.2 Menu

*Menu* apresenta dois microserviços: *menu-microservice-product* e *menu-microservice-product-type*. Ambos proveem a implementação de um cadastro de produtos e seus respectivos cardápios em um restaurante.

**Menu** é implementado utilizando o estilo arquitetural *MVC*, apresentado pela *framework* Spring Boot. Por se tratar de uma *REST API*, a camada de *VIEW* não é implementada.

Estes micro-serviços utilizam dos padrões arquiteturais *Composite* para a criação de Cardápios (composto de vários Produtos hierarquicamente iguais), *Factory Method*, *Template Method*, *Facade* e *Builder*  na criação de *Loggers*, os quais que, por sua vez, permitem criar relatórios para o gerenciamento do Restaurante.

O product type é responsável pelo CRUD de tipos de produtos (suco, petiscos, refeição etc) e o product é responsável pelo CRUD de produtos (suco de laranja, porção de carne de sol etc).

Há duas bibliotecas para utilizadas por esses micro-serviços, o standard logging que é responsável por todos os tipos de loggers e o handler exception pque trata de exceções customizadas.

##### 5.2.2.1 Menu microservice product

* Diagrama de classe

![Diagrama de classe product](image/menu/diagrama-classe-product.png)

* Diagrama de componente

![Diagrama de component product](image/menu/product-modulo.png)


##### 5.2.2.2 Menu microservice product type

Diagrama de classe

![Diagrama de classe product type](image/menu/diagrama-classe-product-type.png)

* Diagrama de componente

![Diagrama de component product type](image/menu/product-type-modulo.png)

##### 5.2.2.3 Handler exception

* Diagrama de classe

![Diagrama de classe handler exception](image/menu/diagrama-classe-handler-exception.png)

##### 5.2.2.4 Menu logger

* Diagrama de classe

![Diagrama de classe logger](image/menu/diagrama-classe-logger.png)

### 5.2.3 Orders

O *Orders* é responsável por gerenciar as comandas e todos os pedidos feitos dentro do estabelecimento. O mesmo faz comunicação com os outros microserviços existentes na aplicação (como o Tasker e o Product) para conseguir gerar pedidos e mandá-los para fila, por exemplo

O **Orders** é implementando utilizando o estilo arquitetural *MTV* no *framework* django_restful. Como estamos falando de uma *REST API*, o **Orders** não possui a camada de *Template*.

Esse microserviço faz uso do padrão arquitetural Adapter, com o intuito de permitir que um conjunto de itens pedidos pelo cliente (por exemplo: refrigerante e sanduíche) sejam registrados.

* Diagrama de classe

![Diagrama de classe orders](image/order_class_diagram.png)

## 5.3 - <a name="5_3"> Visão de Desenvolvimento </a>

### 5.3.1 - Diagrama de componentes
<!-- Coloquem os diagramas de pacotes e aqui também se encaixa o diagrama de componente do sistema -->

![component_diagram](image/components_diagram.jpg)

### 5.3.2 Diagrama de pacotes

### 5.3.3 - Diagramas de pacotes: Tasker

![Tasker package](image/package_tasker.png)

### 5.3.4 Diagrama de Pacote: Product Type

![Diagrama de pacote product type](image/menu/diagrama-pacote-product-type.png)

### 5.3.5 Diagrama de Pacote: Product

![Diagrama de pacote product](image/menu/diagrama-pacote-product.png)

### Referências
____________________

* CHUNG, Lawrence et al. Non-functional requirements in software engineering. Springer Science & Business Media, 2012.

* 2018-1, Requisitos. Avaiable in: https://github.com/gabrielziegler3/Requisitos-2018-1/wiki

* UML Diagrams. Avaiable in: https://www.uml-diagrams.org/

* KRUCHTEN, Philippe B. The 4+ 1 view model of architecture. IEEE software, v. 12, n. 6, p. 42-50, 1995.

* FAKHROUTDINOV, Kirill. UML Diagrams, Components. Disponível em: https://www.uml-diagrams.org/. Acesso em: 23/11/2018
