QMS
===================

Índice Analítico
----------------

* 1.[Introdução e Finalidade](#1-introdução-e-finalidade)
    * 1.1 [Definições, Acrônimos e Abreviações](#11-definições-acrônimos-e-abreviações)
    * 1.2 [Referências](#12-referências)
* 2.[Gerenciamento de Configuração de Software](#2-gerenciamento-de-configuração-de-software)
    * 2.1 [Organização, Responsabilidades e Interfaces](#21-organização-responsabilidades-e-interfaces)
    * 2.2 [Ferramentas, Ambiente e Infra-estrutura](#22-ferramentas-ambiente-e-infra-estrutura)
* 3.[O Programa de Gerenciamento de Configuração](#3-o-programa-de-gerenciamento-de-configuração)
    * 3.1 [Identificação da Configuração](#31-identificação-da-configuração)
        * 3.1.1 [Métodos de Identificação](#311-métodos-de-identificação)
        * 3.1.2 [Baselines do Projeto](#312-baselines-do-projeto)
        * 3.1.3 [Estrutura do Repositório de Versões](#313-estrutura-do-repositório-de-versões)
    * 3.2 [Controle de Configuração e Mudança](#32-controle-de-configuração-e-mudança)
        * 3.2.1 [Processamento e Aprovação de Solicitações de Mudança](#321-processamento-e-aprovação-de-solicitações-de-mudança)
        * 3.2.2 [Comitê de Controle de Mudança (CCB)](#322-comitê-de-controle-de-mudança-ccb)
    * 3.3 [Estimativa do Status de Configuração](#33-estimativa-do-status-de-configuração)
        * 3.3.1 [Processo de Armazenamento de Mídia e Liberação do Projeto](#331-processo-de-armazenamento-de-mídia-e-liberação-do-projeto)
        * 3.3.2 [Relatórios e Auditorias](#332-relatórios-e-auditorias)
* 4.[Marcos](#4-marcos)
* 5.[Treinamento e Recursos](#5-treinamento-e-recursos)


# 1. Introdução e Finalidade
--------------------------
O Plano de Gerência de Configuração do **QMS** apresenta todas as tarefas do Gerenciamento de Configuração e mudanças no projeto, para o controle das mudanças no decorrer das entregas das releases. Este documento Abrange toda a infra-estrutura utilizada nesse projeto.

### 1.1 Definições, Acrônimos e Abreviações

### 1.2 Referências

###### i. SANTOS, Gustavo Moraes dos et al. Template de Plano de Gerenciamento de Configuração. Disponível em: <http://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE-Plano-de-Gerenciamento-de-Configuração>. Acesso em: 19 Ago. 2017.

# 2. Gerenciamento de Configuração de Software
--------------------------------------------
### 2.1 Organização, Responsabilidades e Interfaces

Gerente de Configuração (GC):
* [Carlos Henrique Matias Barbosa](mailto:henrique.fac28@gmail.com) [**@carlos-henrique28**](https://github.com/carlos-henrique28)

A gerência de configuração garante a consistência e a ligação de todas as atividades refentes ao projeto, prevenindo a inconsistência no desenvolvimento, assim o gerente de configuração é responsável pelo controle de todas as mudanças e disponibilizar corretamente a todos os envolvidos as versões e os itens de configuração do projeto (artefatos de software) para que sejam amenizadas falhas durante a evolução do desenvolvimento (auditoria das configurações).

#### Artefatos da Gerência de Configuração x Atividades da Gerência de Configuração

As atividades da Gerência de Configuração estão definidas no MPS.BR nível F e são divididas em GCOs, que serão abrangidos e controlados nos artefatos gerados. Como o Scrum não contempla soluções nesta área explicitamente, adaptações foram feitas para que a gerência de configuração fosse implementada no processo.

|                      Artefatos                       
|------------------------------------------------------
| Plano de Configuração                                
| Repositório organizado para os Itens de Configuração                                             
| Banco de dados de Requisições de Mudança (Issues)    
| Termo de abertura do projeto
| Documento de requisitos QMS
| Plano do projeto QMS
| Documento de arquitetura de software QMS

### 2.2 Ferramentas, Ambiente e Infra-estrutura

##### Ferramentas

|Tipo                                 |Ferramenta                                         |Versão     |
|-------------------------------------|---------------------------------------------------|-----------|
|Sistema Operacional                  |[Elementary OS](https://elementary.io/pt_BR/)      |0.4.1      |
|Controle de Versão                   |[GIT](http://git-scm.com)                          |2.4.2      |
|Ambiente de Desenvolvimento (IDE)    |[Atom](https://atom.io/)                           |v1.19.2    |
|Gerenciamento de Projetos            |[GitHub](https://github.com/)                      |           |
|Editor de Texto                      |[GitHub Wiki](http://github.com)                   |           |
|Editor de Diagramas                  |[Bizagi Modeler](https://www.bizagi.com/pt/produtos/bpm-suite/modeler)                        |           |
|Controle de mudanças                 |[GitHub Issues](http://github.com)                 |           |
|Comunicação                          |[Skype](https://www.skype.com/pt-br/)              | 4.3       ||

##### Requisitos mínimos de Hardware do Ambiente de Desenvolvimento

* Microprocessador celeron 1.4GHz
* Memória RAM 4GB
* Espaço livre em disco 30GB
* Conexão com a Internet.

##### Requisitos mínimos de Hardware do Ambiente de Execução (*smartphone*)

* Conexão com a Internet.

# 3. O Programa de Gerenciamento de Configuração
----------------------------------------------
### 3.1 Identificação da Configuração

#### 3.1.1 Métodos de Identificação

Os artefatos criados ao decorrer do projeto, com exceção de código fonte, terão a seguinte nomenclatura como forma de padronização:

`QMS_<TEXTO_LIVRE> - <TIPO_ART>.<EXT>`

|Identificador | Descrição
|--------------|------------|
|`**<TEXTO_LIVRE>**` (Não obrigatório) | Texto livre que identifique unicamente o arquivo. Ex.: Reunião 01.
|`**<TIPO_ART>**`   |Tipo do artefato. Ex: Diagrama de Caso de Uso, etc.
|`**<EXT>**`        |A extensão do arquivo. Ex.: doc, html, php, etc.  

#### 3.1.2 Baselines do Projeto

Para que seja iniciado o desenvolvimento de uma baseline, é necessário que o gerente de configuração faça uma [Auditoria de Configuração](relatórios-e-auditorias) primeiro e autorize a criação dessa *baseline*, haja vista que o mesmo estará envolvido em todas as etapas do projeto, para garantir o versionamento e gerenciamento de mudanças dessas baselines .

##### Tag

Como forma de padronização definida pela equipe, quando criadas, as baselines conterão todo o repositório Git, incluindo código fonte, diagramas, etc. e serão numeradas com o seguinte formato, a partir do número 0 (zero):

`<major>.<minor>.<patch>.<feedback>`

E serão construídas com as seguintes orientações:

* Indicador de início da primeira release, avança o `<major>`.
* Adição de novas funcionalidades sem quebrar compatibilidade com versões anteriores, avança o `<minor>`.
* Correção de bugs e outras alterações, avança `<patch>`.
* Quantidade de reprovações do cliente para cada release `<feedback>`

##### Notas de release

Ao criar uma nova baseline no [GitHub](http://github.com), há opção de colocar notas de release e anexar um diretório fonte. No caso do **QMS**, um diretório ***diretorio-qms*** construído a partir do código fonte do dado baseline pode ser o anexo, e as notas de release deverão ser feitas juntamente com a equipe de **Manutenção de Software** em texto na linguagem *Markdown* no seguinte esqueleto:

```
### Histórico de mudanças

- *[Novo: (...)]*
- *[Correção: (...)]*
- *[Melhoria: (...)]*
- *[Menor: (...)]*
```

A ordem das categorias de mudanças devem ser obedecidas conforme texto acima. Caso o **QMS** venha a ser hospedado na Internet, as mesmas notas de release poderão ser usadas ao publicar novas atualizações do sistema futuramente.

#### 3.1.3 Estrutura do Repositório de Versões

O [GitHub](http://github.com) é uma plataforma de hospedagem de projetos de software que oferece, além de armazenamento de repositórios ***GIT*** e/ou ***SVN***, uma área do repositório específica para documentação online (Portal Wiki) e outra para controlar tarefas e mudanças no projeto (issues). Por questões de versatilidade oferecidas pelo repositório, e por proporcionar as ferramentas que melhor auxiliam no controle do ciclo de vida *RUP* do **QMS** , todos os artefatos de software e o gerenciamento do projeto será feito no GitHub e/ou em ferramentas integradas ao GitHub.

##### Repositório principal

O [repositório do **QMS**](https://github.com/jonilsondeveloper/repositorio-qms), podendo ser controlado pelo sistema de controle de versão [**GIT**](http://git-scm.com) ou **SVN**, deve ter os seguintes artefatos nos respectivos diretórios relacionados abaixo (em ordem alfabética):

|Diretório|Conteúdo                                                        |
|---------|----------------------------------------------------------------|
| **.** | • README do repositório
|***Artefatos*** | • Diretório possuindo todos os documentos referentes a todo o projeto desde o início </br>
|***Planejamento*** | *Diretório explicativo relacionado as atividades planejadas para desenvolvimento da release.*

##### Repositório de documentação (Wiki)

O [Wiki do **DroidMetronome**](https://github.com/gabrielaimeeg/DroidMetronome/wiki), controlado apenas por [**GIT**](http://git-scm.com) e pelo GitHub de forma online, **não tem** divisão por diretórios, pelo fato de que este repositório tem apenas arquivos de texto na linguagem de marcação *Markdown* (.md) convertidos automaticamente para páginas HTML pelo GitHub para exibição online no navegador de Internet. Como o GitHub cria uma abstração de que é um *website* a documentação do repositório, não é exibido o formato de hierarquia de arquivos e pastas como no repositório principal.

Para estruturação do Wiki, a página principal ([Home](https://github.com/jonilsondeveloper/repositorio-qms/wiki)) e a [barra lateral do Wiki](https://github.com/jonilsondeveloper/repositorio-qms/wiki/_Sidebar) terão a divisão feita por "**Portais**", mas para áreas de conhecimento da Engenharia de Software aplicadas no projeto:

|Iniciação do Projeto|Documentação relacionada ao gerenciamento do projeto|
|-------------------|----------------------------------------------------|
|Termo de Abertura do Projeto| • Documento de iniciação do projeto |

|Gerência de Projeto|Documentação relacionada ao gerenciamento do projeto|
|-------------------|----------------------------------------------------|
|Planejamento| • Plano de Projeto |
|Procedimentos| • Relatórios de Monitoramento |

|Engenharia de Requisitos e Arquitetura|Documentação relacionada aos requisitos coletados para iniciação do projeto|
|-------------------|----------------------------------------------------|
|Planejamento| • Documentos referentes aos requisitos e arquitetura |

|Gerência de Configuração|Documentação relacionada ao gerenciamento de itens de configuração do projeto|
|-------------------|----------------------------------------------------|
|Planejamento| • Plano de Gerência de Configuração e Mudanças |
|Procedimentos| • Relatórios de Auditorias de Configuração e Verificação dos itens de Mudança |

|Garantia de Qualidade|Documentação relacionada ao controle de qualidade|
|-------------------|----------------------------------------------------|
|Planejamento| • Plano de Garantia da Qualidade |
|Procedimentos| • Relatórios de Verificação e Validação|

### 3.2 Controle de Configuração e Mudança

#### 3.2.1 Processamento e Aprovação de Solicitações de Mudança

O repositório é mantido e controlado em conjunto com os *Mantenedores* do software. A plataforma de ***Issues*** do GitHub será utilizada para o controle das mudanças no software ao decorrer das releases.

Quando alguém cria uma nova *issue* (reporta um *bug*, solicita uma nova funcionalidade), é feita uma análise de viabilidade e riscos. Se a mudança solicitada não é viável, é informada ao autor da solicitação a inviabilidade e é fechada a *issue*; caso contrário, os *Mantenedores* planejam e executam a mudança e o Gerente de Configuração e o de Verificação e Validação monitoram o procedimento. Caso a mudança feita tenha sido um sucesso (revisada), o gerente de configuração prepara mais uma *release* (*baseline*) do software.



