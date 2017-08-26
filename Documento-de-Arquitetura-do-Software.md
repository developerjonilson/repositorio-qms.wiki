# QMS
# Documento de Arquitetura de Software
# Versão 2.0

## Histórico de revisão

Data | Versão | Descrição | Autor
--------------------------------|---------------------------------|-----------------------------|----------------|
16/05/17 | 1.0 | Versão Inicial | Jonilson Sousa, Pedro Álisson
20/05/17 | 1.1 | Introdução e representação, metas e restrições da arquitetura | Pedro Álisson, Carlos Henrique
21/05/17 | 1.2 | Visão de Casos de Uso |  Pedro Álisson, Carlos Henrique, Jonilson Sousa
27/05/17 | 1.3 | Visão Lógica, de processos, de implementação |  Pedro Álisson, Carlos Henrique, Jonilson Sousa
17/06/17 | 2.0 | Visão de dados, tamanho e desempenho de qualidade |  Pedro Álisson, Carlos Henrique, Jonilson Sousa

Índice Analítico
----------------

* 1.[Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)
    * 1.4 [Referências](#14-referências)
    * 1.5 [Visão Geral](#15-visão-geral)
* 2.[Representação da Arquitetura](#2-representação-da-arquitetura)
    
* 3.[Metas e Restrições da Arquitetura](#3-metas-e-restrições-da-arquitetura)
    
* 4.[Visão de Casos de Uso](#4-visão-de-casos-de-uso)
  * 4.1[Realizações de Casos de Uso](#41-realizações-de-casos-de-uso)

* 5.[Visão Lógica](#5-visão-lógica)
* 6.[Visão de Processos](#6-visão-de-processos)
* 7.[Visão de Desenvolvimento](#7-visão-de-desenvolvimento)
* 8.[Visão Física](#8-visão-física)
* 9.[Tamanho e Desempenho](#9-tamanho-e-desempenho)
* 10.[Qualidade](#10-qualidade)

# 1. Introdução

## 1.1 Finalidade

Este documento apresenta uma visão geral abrangente da arquitetura do sistema
e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do
sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista
da arquitetura que foram tomadas em relação ao sistema.

## 1.2 Escopo 

Este documento de Arquitetura de Software se aplica ao sistema QMS
demonstrando as camadas do projeto, incluindo a comunicação e interação entre os
componentes utilizados.

## 1.3 Definições, Acrônimos e Abreviações

Consulte o Glossário do documento QMS – Documento de Requisitos;

## 1.4 Referências

[1] QMS – Termo de Abertura;
[2] QMS – Documento de Requisitos;
[3] QMS – Plano do Projeto;

## 1.5 Visão Geral

Esse projeto é baseado no padrão MVC, para entender melhor será necessário
explicar o significado de cada das letras que compõem a sigla, o M representa o Modelo,
V visão, C controle. Cada “letra” tem uma importância, o modelo se caracteriza por realizar
o armazenamento de dados da aplicação e conter as regras do negócio, já a visão é a
responsável pela parte visual sendo a parte do sistema que é visualizado pelo usuário, por
fim o controlador é utilizado para controlar as ações do usuário, podendo passa-las para o
modelo se necessário ou mandar uma informação para a visão que apresentará o resultado
para o usuário.

# 2. Representação da Arquitetura

Neste documento, a arquitetura é organizada e apresentada através de modelos
visuais: caso de uso (onde será especificado uma visão geral do sistema e o encaixe de
cada funcionalidade dentro do plano), a visão lógica do sistema, a visão de processos, a
visão de desenvolvimento e a visão física do mesmo. Todos esses modelos, reproduzidos
em UML (Unified Modeling Language).

# 3. Metas e Restrições da Arquitetura

As metas desse sistema é suprir todas as necessidade a cerca, do armazenamento e gerenciamento de informações sigilosas a respeito de todos os envolvidos, como os pacientes, médicos e funcionários que utilizaram o mesmo e ainda gerar diversos tipos de relatórios para poderem ser usados para estimativas, planos e organização do setor por meio destes relatórios, também será desenvolvido com o objetivo de ser escalável, sendo assim podendo suportar uma maior ou menor demanda de algo que o mesmo gerencie, como envolvidos citados acima.

As restrições ficam a cargo da arquitetura onde o mesmo será utilizado e os recursos tecnológico, e humanos, disponibilizados pelo cliente.

# 4. Visão de Casos de Uso

Está visão tem como grande objetivo demonstrar através de diagramas o que o sistema faz em relação ao ponto de vista do usuário, descrevendo as principais funcionalidade e a ligação entre as mesmas. Onde o usuário é identificado através do ator, contendo suas ligações referente a cada funcionalidade, podendo conter restrições de acesso para os integrantes do sistema. Sendo criados e tendo referência no documento de requisitos.

## 4.1 Realizações de Casos de Uso

O seguintes diagramas demonstrarão como será distribuído os casos de uso no sistema, onde cada ator terá os suas respectivas funcionalidades de acordo com as suas necessidades, onde o administrador não pode acessar as funcionalidade de um usuário (operador) no sistema, pois o administrador tem acesso a recursos e funcionalidade de extrema importância, como também o operador, mas um deve gerenciar o sistema e os usuários, médicos e outro deve realizar as tarefas rotineiras como o cadastro de paciente.

Figura 1 - Caso de uso completo do sistema:


![1](https://user-images.githubusercontent.com/30842155/29491309-3c46e65e-852e-11e7-8f73-c41b36d869ad.png)

Figura 2 - Caso de uso em potencial do Administrador:

![2](https://user-images.githubusercontent.com/30842155/29491285-8ac4ab46-852d-11e7-924d-43eda675b6c2.png)

Figura 3 - Caso de uso em potencial do Atendente:

![3](https://user-images.githubusercontent.com/30842155/29491286-8ae66024-852d-11e7-9e8f-8cd1369326fd.png)

**Descrições Significativas dos casos de uso:**

 1. **Visão geral**

Sendo demonstrada a visão completa do sistema contendo as respectivas ligações, onde para realizar as operações será necessário fazer o login.

 2. **Manter Funcionário**

Foi utilizada a palavra manter no caso de uso onde engloba o CRUD que tem como significado inserir, selecionar, atualizar e deletar. O administrador está interligado com essas ações voltadas ao funcionário sendo assim podendo realizar essas funções.

 3. **Manter Médico**

Foi utilizada a palavra manter no caso de uso onde engloba o CRUD que tem como significado inserir, selecionar, atualizar e deletar ações voltadas ao médico. O administrador está interligado com essas ações voltadas ao médico sendo assim podendo realizar essas funções.

 4. **Manter Cliente**

Foi utilizada a palavra manter no caso de uso onde engloba o CRUD que tem como significado inserir, selecionar, atualizar e deletar ações voltadas ao cliente. O atendente está interligado com essas ações voltadas ao cliente sendo assim podendo realizar essas funções.

 5. **Manter Consulta**

Foi utilizada a palavra manter no caso de uso onde engloba o CRUD que tem como significado inserir, selecionar, atualizar e deletar ações voltadas a consultas de um cliente. O atendente está interligado com essas ações voltadas a consulta de cliente sendo assim podendo realizar essas funções.

# 5. Visão Lógica

Visões são uma forma simplificada para mostrar os modelos, identificando as partes com mais importância.

Fornecer uma estrutura que permita a compreensão do sistema, a visão lógica de arquitetura e utilizada para entender o fluxo de trabalho, análise e designer. O sistema só possibilita ter uma visão lógica, que mostra através de ilustrações as interligações entre casos de uso, onde abrangem comportamento sobre a arquitetura.

![4](https://user-images.githubusercontent.com/30842155/29491287-8b04d8a6-852d-11e7-9c23-a6d54c2565da.png)

# 6. Visão de Processos

* Diagrama de processo de cadastro de operador:

![5](https://user-images.githubusercontent.com/30842155/29491288-8b1711f6-852d-11e7-969e-66c7ac33beb5.png)

* Diagrama de processo de cadastro de médico:

![6](https://user-images.githubusercontent.com/30842155/29491289-8b1b5e1e-852d-11e7-8443-fb64bc791a44.png)

* Diagrama de processo de cadastro de paciente:

![7](https://user-images.githubusercontent.com/30842155/29491290-8b1fbab8-852d-11e7-95fa-a6eabe73ac70.png)

* Diagrama de processo de marcação de consulta: 

![8](https://user-images.githubusercontent.com/30842155/29491292-8b22d75c-852d-11e7-8e60-f1329bc4e068.png)

# 7. Visão de Desenvolvimento

* Diagrama de Componentes:

![9](https://user-images.githubusercontent.com/30842155/29491291-8b228216-852d-11e7-82d6-93a0a91e9117.png)

* Diagrama de Pacotes:

![10](https://user-images.githubusercontent.com/30842155/29491293-8b23653c-852d-11e7-9f60-58c9c5431d23.png)

# 8. Visão Física

Descrever com clareza a distribuição do sistema e seus respectivos elementos de
hardware.

![11](https://user-images.githubusercontent.com/30842155/29491294-8b32c32e-852d-11e7-8e9b-ec45ec411413.png)

# 9. Tamanho e Desempenho

O sistema QMS ficará limitado a respeito da quantidade de pacientes, médicos, operadores, administradores e consultas, no que diz respeito à capacidade de armazenamento do servidor de aplicação que o mesmo será instalado. Tendo em vista o intuito de desenvolvimento desse sistema, o mesmo deverá suportar uma carga excedente de utilizadores, simultâneos ou não, tendo por base a quantidade de funcionários que trabalham atualmente no setor, mas também o QMS será um sistema extensivo ao ponto de vista da quantidade de utilizadores. Quanto ao desempenho, deve ser levado em consideração a infraestrutura e os equipamentos utilizados para o utilização do sistema, tendo em vista que esses fatores serão determinantes para o desempenho do mesmo.

# 10. Qualidade

Saber a arquitetura do sistema e de extrema importância, identificando como cada camada se comporta e a sua interligação que juntas contribuem para um objetivo específico.

Se o sistema conter muitas camadas a segurança ficará maior perdendo desempenho pois para chegar em uma ação específica se torna necessário passar por todas as outras camadas do sistema.

Cada camada está sendo utilizada para contribuir com a proteção e privacidade dos dados.


  




