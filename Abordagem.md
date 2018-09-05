# Histórico de Revisões
|Autores|Data|Descrição|Versão|
|---|---|---|---|
|Matheus Costa|04/09/2018|Template inicial|0.1|
|Filipe Dias|05/09/2018|Edição e Complementação do Documento|0.2|


## Sumário

1. [Introdução](#1-introdução)

2. [Scrum](#2-scrum)

    2.1. [Definição](#21-definição)

    2.2. [Recursos Incorporados](#22-recursos-incorporados)

    2.3. [Justificativa](#23-justificativa)

3. [RUP](#3-rup)

    3.1. [Definição](#31-definição)

    3.2. [Recursos Incorporado](#32-recursos-incorporados)

    3.3. [Justificativa](#33-justificativa)

## 1. Introdução


<p align="justify">
Este documento tem como objetivo explorar e definir metodologias que serão composição da abordagem utilizada no projeto. Tal qual, será relacionado tanto suas definições quanto suas justificativas, visando destacar os recursos importantes incorporados que auxiliarão no andamento do projeto.
</p>

______

## 2. Scrum 🍔
### 2.1. Definição

<p align="justify">
Scrum é uma metodologia ágil para gestão e planejamento de projetos de software.
No Scrum, os projetos são dividos em ciclos (que no contexto do grupo será semanal) chamados de <strong>Sprints</strong>. A Sprint representa um período específico dentro do qual um conjunto de atividades deve ser executado.
</p>
<p align="justify">
As funcionalidades a serem implementadas em um projeto são mantidas em uma lista que é conhecida como <strong>Product Backlog</strong>. No início de cada <strong>Sprint</strong>, faz-se um <strong>Sprint Planning Meeting</strong>, que nada mais é do que uma reunião de planejamento na qual o <strong>Product Owner</strong> avalia e assim prioriza os itens do Product Backlog. Após isso, o <strong>Development Team</strong> seleciona as atividades que ele será capaz de implementar durante a <strong>Sprint</strong> que se inicia.
</p>
<p align="justify">
A cada dia de uma Sprint, a equipe faz uma breve reunião (normalmente de manhã), chamada <strong>Daily Meeting</strong>. 
</p>
<p align="justify">
Ao final de um Sprint, a equipe apresenta as funcionalidades implementadas em uma <strong>Sprint Review</strong>. Finalmente, faz-se uma <strong>Sprint Retrospective</strong> e a equipe parte para o planejamento do próximo Sprint. Assim reinicia-se o ciclo.
</p>

* **Scrum Master:** <p align="justify">
Atua como facilitador das Daily Meeting's e se torna responsável por remover os obstáculos que sejam levantados pela equipe durante essas reuniões. 
</p>

* **Product Owner:** <p align="justify">
O Product Owner é a pessoa que define os itens que compõem o Product Backlog e os prioriza na Sprint Planning. Ele é o responsável por manter uma comunicação direta com o cliente do projeto.
</p>

* **Development Team:** <p align="justify">
É a equipe de desenvolvimento. Não há uma divisão funcional interna através de papéis tradicionais, tais como programador, designer, etc. Todos trabalham no projeto juntos para completar o trabalho proposto para a Sprint.
</p>

* **Sprint Planning:** <p align="justify">
É uma reunião na qual estão presentes o Product Owner, o Scrum Master e o Development Team. Nela são definidos os objetivos para a Sprint atual.
</p>

* **Sprint Review:** <p align="justify">
Ao final de cada Sprint é realizada a Sprint Review. Durante essa reunião o Development Team levanta mostra os objetivos que foram alcançados. São calculadas métricas que definem a produtividade da equipe. 
</p>

* **Sprint Retrospective:** <p align="justify">
O Sprint Retrospective ocorre ao final de um Sprint e serve para identificar o que funcionou bem, o que pode ser melhorado e que ações serão tomadas para melhorar.

</p>


### 2.2. Recursos Incorporados
* Scrum Master
* Product Backlog
* Product Owner
* Scrum Master (rotatividade semanal para evitar competitividade na equipe)
* Sprint Backlog
* Sprint
* Sprint Retrospective
* Sprint Result
* Daily Meeting (adaptado)

### 2.3. Justificativa
* A metodologia ágil preza por entregar coisas que agregam valor ao cliente e que aumentam a produtividade do Development Team.
* Adaptabilidade é algo valorizado no Scrum. Imprevistos podem acontecer, e replanejamentos podem acontecer.
* Feedback e Melhoria Contínuos em relação a equipe.
* Eficiência aumenta.
______

## 3. Rational Unified Process (RUP)
### 3.1. Definição
<p align="justify">
O principal objetivo do RUP é atender as necessidades dos usuários garantindo uma produção de software de alta qualidade que cumpra um cronograma e um orçamento previsíveis. Assim, o RUP mostra como o sistema será construído na fase de implementação, gerando o modelo do projeto e, opcionalmente, o modelo de análise que é utilizado para garantir a robustez.
</p>

<h2><p align="justify">
O RUP organiza o desenvolvimento de software em quatro fases:
</p></h2>
<p align="justify">
<strong>Fase de Concepção</strong>: Esta fase do RUP abrange as tarefas de comunicação com o cliente e planejamento. É feito um plano de projeto avaliando os possíveis riscos, as estimativas de custo e prazos, estabelecendo as prioridades, levantamento dos requisitos do sistema e preliminarmente analisá-lo.
</p>
<p align="justify">
<strong>Fase de Elaboração</strong>: Abrange a Modelagem do modelo genérico do processo. O objetivo desta fase é analisar de forma mais detalhada a análise do domínio do problema, revisando os riscos que o projeto pode sofrer e a arquitetura do projeto começa a ter sua forma básica. 
</p>
<p align="justify">
<strong>Fase de Construção</strong>: Desenvolve ou Adquire os componentes de Software. O principal objetivo desta fase é a construção do sistema de software, com foco no desenvolvimento de componentes e outros recursos do sistema. 
</p>
<p align="justify">
<strong>Fase de Transição</strong>: Abrange a entrega do software ao usuário e a fase de testes. O objetivo desta fase é disponibilizar o sistema, tornando-o disponível e compreendido pelo usuário final. 
</p>



### 3.2. Recursos Incorporados
* **Fases do RUP** 
* **Documento de Visão:** <p align="justify">
O documento de visão define o escopo de alto nível e o propósito de um programa, produto ou projeto. Uma instrução clara do problema, solução proposta e os recursos de alto nível do produto ajudam a estabelecer expectativas e a reduzir riscos.
</p> 

* **Documento de Arquitetura:** <p align="justify">
O documento de arquitetura de software fornece uma visão geral de arquitetura abrangente do sistema de software. Ele serve como um meio de comunicação entre o arquiteto de software e outros membros da equipe do projeto com relação a decisões significativas do ponto de vista da arquitetura, tomadas a respeito do projeto.


</p>

### 3.3. Justificativa
* Possibilita o entendimento facilitado por parte da equipe de desenvolvimento e do cliente.

* O design de software com artefatos mais estáveis (UML) é de fácil entedimento do cliente.

______

## Referências
* [Scrum](http://www.desenvolvimentoagil.com.br/scrum/) 
* [RUP](https://www.infoescola.com/engenharia-de-software/rup/)
* [Documento de visão](https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_4.0.6/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html)

* [Documento de Arquitetura](http://www.funpar.ufpr.br:8080/rup/process/artifact/ar_sadoc.htm)