|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|11/11/2018|0.1|Criação da primeira versão|[Filipe Dias](https://github.com/filypsdias)|
|14/11/2018|0.2|Adicionando propriedades Spring|[Filipe Dias](https://github.com/filypsdias)|
|15/11/2018|0.3|Atualizando NFR|[Filipe Dias](https://github.com/filypsdias)|
|16/11/2018|0.3|Atualizando Padrões GOF|[Filipe Dias](https://github.com/filypsdias)|

## 1: Introdução
### 1.1	Finalidade
Tal documento visa apresentar uma visão geral da arquitetura que será usada no desenvolvimento do projeto PickEat e permite um maior entendimento do sistema do próprio, tal qual como irá se comportar e como irá se comunicar com as outras aplicações que compõem o projeto. Será possível, com este documento, entender a arquitetura do nosso sistema.

### 1.2	Escopo
PickEat é um sistema desenvolvido para restaurantes, cujo objetivo é facilitar o gerenciamento de comandas e cardpáios. Espera-se que, com o PickEat, gerenciar um estabelecimento se torne uma atividade mais fácil. Tal documento apresentará a parte arquitetural para o desenvolvimento do PickEat, com o objetivo de tornar claro as características do software.
 
### 1.3	Definições, acrônimos e abreviações
|Abreviação|Definição|
|-------|---------|
|UnB|Universidade de Brasília|

## 2: Representação Arquitetural
PickEat será desenvolvido através da arquitetura padrão da framework Python Django, a qual está baseada no conceito MVC (__Model__, __View__ & __Controller__). Por se tratar de uma aplicação web, PickEat irá se integrar facilmente com a arquitetura padrão do Django, no qual utiliza o conceito de MVC adaptando o mesmo para um padrão conhecido como MTV (__Model__ __Template__ & __View__).

Alguns microserviços do software serão desenvolvidos utlizando a framework Spring Boot, a qual é baseada no conceito de MVC (__Model__, __View__ & __Controller__), porém, diferindo do Django, não está adaptada para nenhum outro tipo de conceito.

### 2.1 MVC

<img src="image/mvc.png" width="500px">

__M__: MODEL. Representa as entidades do sistema; ou seja, é a maneira na qual os dados serão persistidos no banco.

__V__: VIEW. Parte responsável pela apresentação dos dados aos usuários do sistema. Através da __View__ pode-se dar ao usuário uma interface de interação na qual as requisições ao BackEnd são geradas.

__C__: CONTROLLER. Responsável por controlar o fluxo de informações entre a camada Model e View. Através da Controller, as requisições são tratadas, facilitando a comunicação entre ambas.

### 2.2 MTV

<img src="image/mtv.png" width="500px">

__M__: MODEL. Representa as entidades do sistema; ou seja, é a maneira na qual os dados serão persistidos no banco.

__T__: TEMPLATE. Assim como a View no [MVC](https://github.com/Desenho-2018-2/Documentation/wiki/Documento-Arquitetura#21-mvc), a camada Template contém questões relacionadas à apresentação. Nessa camada é descrito como o conteúdo é apresentado na tela e como as requisições são realizadas.

__V__:  VIEW. A View no MTV exerce a mesma funcionalidade que a __Controller__ no [MVC](https://github.com/Desenho-2018-2/Documentation/wiki/Documento-Arquitetura#21-mvc), cujo objetivo é controlar o fluxo das informações. É responsável por implementar a lógica que auxliia a comunicação entra a Model e a Template.

## 3: Padrões de Projeto
### 3.1 Padrões de Projeto
|Padrão GOFs|Forma Aplicada|Repositório Aplicado|Aplicação|
|-----------|--------------|---------------|----|
|Builder|x|x|x|
|Façade|x|x|x|
|Observer|x|x|x|
|State|x|x|x|
|Composite|Criação de um cardápio de vários produtos|[Menu](https://github.com/Desenho-2018-2/Menu)|[Composite](https://github.com/Desenho-2018-2/Documentation/wiki/Design-Patterns#forma-adaptada) 

### 3.2 GRASP

## 4: Requisitos e Restrições Arquiteturais
### 4.1 Pickeat
|Requisito|Ferramenta/Solução|
|---------|------------------|
|Linguagem|Python 3.7.0, Java 1.8.1|
|Framework|Django 2.1.2, Spring Boot|
|Plataforma|Navegadores Google Chrome, Safari e Firefox|

## 5:	Visão Lógica
### 5.1	Visão Geral: Pacotes e Camadas
<!-- Colocar Diagrama de Pacotes -->

#### Django

<!-- __apps__: cada app tem uma pasta com as suas models, views, formulários, testes, templates e arquivos estáticos. Além disso, também há um arquivo URLs que será incluso no URLs global.

__migrations__ : pasta com as migrações para o banco de dados.

__static__ : pasta com arquivos CSS, JavaScript e imagens.

__tests__ : arquivos de testes refente ao app.

__templates__ : arquivos html do app.

__locale__ : traduções referentes ao app.

__models__ : arquivos de models do app.

__views__ : arquivos de views do app.

__forms__ : arquivos de formulários do app.

__admin__ : arquivo de conexão do app com o admin.

__urls.py__ : arquivo que mapeia as as views com templates de cada app

__init__ : arquivo que transforma o app em um pacote python.

__apps__ : mapeia a pasta que o contém como um app.

__utils__ : arquivos de validação dos apps.

__config__ : pasta com as configurações do projeto Django.

__urls.py__ : inclui todos os URLs.py dos apps.

__init__ : arquivo que transforma as configurações em um pacote python.

__settings__ : arquivos com as configurações básicas da aplicação.

__wsgi__ : especificação para uma interface simples e universal entre servidores web e aplicações web.

__manage.py__ : arquivo criado automaticamente pelo Django para gerênciamento de comandos.

__docs__ : documentação da aplicação.

__compose__ : pasta com arquivos do docker.

__utility__ : arquivos para o auxílio na instalação do software.

__requirements__ : organiza todos os pacotes/componentes que a aplicação utiliza em arquivos. -->

#### Spring Boot

### 5.2	Visão Geral: Classes


<!-- Colocar diagrama de classes -->

Modelagem do Sistema

## 5.3	Visão Geral: Requisitos não-funcionais
NFR é um framework conceitual orientado aos requisitos não funcionais, os quais são considerados “cidadãos” de primeira ordem. O modelo utilizado no NFR Framework é chamado Softgoal Interdependency Graph (SIG). O SIG é abstraído em um diagrama formado por Softgoal (requisito de qualidade), argumentação, impactos, legenda e operacionalização. Abaixo está a versão mais atualizada do NFR do PickEat. Para visualizar versões anteriores, clique [aqui](https://github.com/Desenho-2018-2/Documentation/wiki/nfr). 

<img src="https://raw.githubusercontent.com/wiki/Desenho-2018-2/Documentation/artefacts/nfr/image/nfr2.jpg" width="500px">


## Referências
____________________
* CHUNG, Lawrence et al. Non-functional requirements in software engineering. Springer Science & Business Media, 2012.

* https://github.com/gabrielziegler3/Requisitos-2018-1/wiki