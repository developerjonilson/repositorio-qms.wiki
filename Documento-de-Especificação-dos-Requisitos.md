# QMS - Query management System

Autores: Ermisson Bruno, Ademir.

Última atualização: 24/05/2017.

Versão: 2.0

**Histórico de alteração do documento**

Data|Versão|Descrição|Autor|
--------------|------------------------|-------------------------------|---------------------------------------|
04/ 04/17 | 1.0 | Inicialização | Ermisson Bruno, Ademir 
10/05/17 | 1.1 | Requisitos funcionais | Ermisson Bruno, Ademir 
17/05/17 | 1.2 | Requisitos não funcionais| Ermisson Bruno, Ademir 
20/05/17 | 2.0 | Finalização | Ermisson Bruno, Ademir 

SUMÁRIO
----------------

* 1.[Introdução](#1-introdução)  
* 2.[Descrição do Produto](#2-descrição-do-produto)
* 3.[Requisitos Funcionais](#3-requisitos-funcionais)
* 4.[Requisitos não funcionais](#4-requisitos-não-funcionais )
* 5.[Glossário](#5-glossário)
* 6.[Aprovações](#6-aprovações)
    


# 1. Introdução

O documento de requisitos é a especificação oficial de todos os requisitos do sistema para todos os envolvidos no projeto, tais como clientes, usuários finais como também desenvolvedores de software. 

Tal documento pode e deve ser visto como um contrato entre o gerente de projeto e o cliente pois assim determina e valida a conformidade dos requisitos segundo a que foi determinado pelo cliente e também para a definição do escopo do projeto. 

Com tudo podemos definir que o documento de requisitos determina formalmente os serviços e funcionalidades que o sistema deve prover, restrições, informações sobre domínio da aplicação.

# 2. Descrição do Produto 

O objetivo principal é o desenvolvimento de um plataforma web para o gerenciamento e controle de consultas para a população, automatizar o processo de solicitação e compartilhamento de informações internamente entre os funcionários associados. Podendo ser acessado de qualquer dispositivo que possua acesso à internet.

 O sistema incluirá cadastro do paciente, agendamento de procedimentos e consulta do estado atual do procedimento promovido pela organização (em aberto, finalizada e etc.), além de promover aos pacientes serviços básicos associados a reimpressões e status de boletos e etc. 

Em relação aos stakeholders que utilizarão o sistema diretamente, o sistema promoverá a possibilidade de gerar relatórios associados aos processos ambulatórios e realizar diversas consultas relacionadas aos pacientes e suas solicitações. Além disso será possível ao mesmo, realizar procedimentos configuracionais como alteração de senhas.

# 3. Requisitos Funcionais
 
Identificador| Descrição| Prioridade| Requisitos Relacionados
-------------|-----------|-----------|-----------------------------------------------------------------------------
REQF 01 - Tela de Login | O sistema precisa permitir que seja exibido um formulário,exigindo usuário e senha para o operador. | Essencial  | REQNF 01, REQNF 02, REQNF 03, REQNF 06| 
Validar dados de login|o usuário e senha deve ser analisado e lhe dado o acesso ao sistema se suas credenciais estiverem corretas.|||
Retorno de validação para o operador| Deve ser retornado um feedback ao o usuário, informando o status da solicitação de login!|||
REQF02 - Menu Principal para o operador|Exibir Menu principal do sistema, mostrando todas as funcionalidades listadas abaixo|Importante||
Verificar se o paciente já está cadastrado no sistema| Possibilitar ao operador verificar se um determinado paciente já está devidamente cadastrado no sistema, isso por meio de dados do paciente como o cartão do sus, e assim retornar ao operador um feedback se o paciente estiver cadastrado no sistema, caso contrário, o mesmo deve fornecer uma seção para o cadastro desse novo paciente|||
Formulário de cadastro| Deverá conter os dados especificados abaixo para cadastrar o paciente:|||
Nome| Campo possibilitando a inserção do nome completo do paciente.|||
Sexo| Deverá um campo com selecionável com duas opções Masculino e Feminino.|||
Data de nascimento | Campo para a inserção da data de nascimento do respectivo paciente.|||
Responsável pelo paciente| caso o paciente não tenha 18 anos, deverá existir um campo obrigatório para cadastrar um responsável.|||
Número do CNS| Inserir o número do cartão do SUS do paciente.|||
REQF 03-Menu principal para usuário administrador do sistema| deverá Mostrar as operações restritas apenas para usuário administradores do sistema.| Essencial |REQNF 07, REQNF 08|
Cadastro de operadores| Realizar cadastro de operadores do sistema onde serão exibidos os campos abaixo:|||
Cadastrar novo operador| Cadastrar um novo operador do sistema com os seguintes dados listados abaixo|||
Nome| campo para a inserção do nome do operador|||
E-mail | Campo para a inserção do e-mail do operador.|||
CPF| Campo para a inserção do CPF do operador.|||
Tipo de usuário| deverá conter um campo optativo com duas alternativas de escolha, que poderá ser: Usuário administrador ou Usuário comum.|||
Remover operador| Será exibida uma tela com os campos: Nome, CPF e E-mail do operador, e a busca será feita através do CPF, o operador sendo localizado será removido após clicar no botão excluir.|||
Cadastrar horário| registrar o dia e horário de atendimento dos médicos.|||
Exibir Horário dos médicos| mostrar o horário de agendamento dos médicos.|||
Cadastrar médicos| Apresentar um formulário para o cadastro de médicos com os campos listados abaixo:|||
Nome| campo para a inserção do nome do médico||||
CRM| campo para a inserção do CRM (número de registro do médico).|||
REQF 04- Exibir relatório dos dados do paciente| Caso o paciente seja localizado o sistema necessitará mostrar um relatório com seus dados e os dados de suas solicitações, ainda uma seção que o direcionará o operador a uma tela de marcação de consultas, e também necessitará fornecer a opção de reimprimir ou cancelar consultas previamente agendadas| Desejável |REQF02|
Gerar PDF| na página de relatórios haverá u botão que , ao ser clicado será gerado um arquivo PDF, que poderá ser impresso ou enviado via e-mail para o paciente.|REQF - 05, REQF - 06||
Formulário de marcação de consultas| Deverá conter um espaço reservado para a marcação de consultas, com campos contendo os dados do paciente que deseja realizar a marcação de consulta, e campos para preenchimento pelo operador que são relacionados abaixo:|||
REQF 05- Data| A data a qual na consulta será realizada. Deverá também existir uma seleção para possibilitar a geração de relatórios de consultas marcadas| Importante||
Local| Deverá conter as informações do local onde a consulta será realizada.|||
O nome do médico| O nome do médico que realizará a consulta, e ao colocar o nome o seu CRM será automaticamente registrado no formulário.|||
Discriminação da área de especificação das consultas| Área p1. ara uma breve descrição do teor da consulta, para melhor esclarecimento do atendente para com o paciente.|||
REQF 06- Relatório de consultas|Nesta página, atendente haverá das uma Desejável consultas por dia e por médico. Deverá também existir uma seção para realizar uma pesquisa de consultas por data, para mostrar o relatório do dia especificado, e ainda classificado e separando por médicos, que prestação serviço no respectivo dia.| Desejável||

## 4. Requisitos não funcionais 

Identificador | Descrição| Prioridade| requisitos relacionados|
--------------|--------------------------|---------------------------|------------------------------------------
REQNF01 - Não Armazenar senhas| O sistema não poderá permitir cache de senha, salvamento de senha ou qualquer outro recurso do tipo.| Essencial|
REQNF02 - Política de alteração de senhas| deverá haver uma política de segurança que assegure que, a cada mês, a senha de casa um dos usuários citados expire e precise ser renovada| Desejável||
REQNF03 - Recuperação de senha| O usuário poderá recuperar sua senha para um E-mail cadastrado.|Importante||
REQNF04 - Máscara de fomulário| Preenchimento automático de formatação de campos do fomulário| Desejável||
REQNF05 - Hospedagem do sistema| Definir onde o sistema irá ficar hospedado.| Essencial||
REQNF06 - Diretivas de senha| os requisitos mínimos para formatação da senha de usuário deve ser: No mínimo 8 dígitos e composta por caracteres alfanuméricos| Importante||
REQNF07 - Manipulação de dados| Realizar CRUD em um banco de dados| Essencial||
REQNF08 - Log do usuário logado| Armazenar no banco de dados os registros das atividades realizadas pelo usuário. | desejável||

## 5. Glossário

REQF - Abreviação de “Requisito Funcional”.

LOGIN - É um termo em inglês usado no âmbito da informática, que significa ter acesso a uma conta de e-mail, computador, celular ou outro serviço fornecido por um sistema informático.

FEEDBACK - É uma palavra inglesa que significa realimentar ou dar resposta a uma determinado pedido ou acontecimento.

SUS - Sistema Único de Saúde.

CNS - Cartão Nacional do SUS.

CRM - Cabe ao Conselho Regional de Medicina.

CRUD - é o acrônimo da expressão do idioma Inglês, Create (Criação), Retrieve (Consulta), Update (Atualização) e Delete (Destruição). Este acrônimo é comumente utilizado definir as quatro operações básicas usadas em Banco de Dados Relacionais. 

## 6. Aprovações

--------------------------------------------                        ------------------------------------
         Analista de Requisitos                                            Analista de Requisitos

----------------------------------------------------------------------------------------------------------------
                                           
                                             Gestor do Projeto

---------------------------------------------------------------------------------------------------------------- 

                                           Cliente ou Responsável
