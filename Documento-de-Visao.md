### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
|---|---|---|---|
|24/08/2017 | 0.1 | Iniciação do Documento | Maria Luiza, Lucas Penido |
|24/08/2017 | 0.2 | Estruturação do Documento | Maria Luiza, Lucas Penido |
|24/08/2017 | 0.3 | Introdução (seção 1) e Restrições (seção 6) | Maria Luiza |
|24/08/2017 | 0.4 | Visão geral do produto (seção 4) | Lucas Lermen |
|24/08/2017 | 0.5 | Recursos do produto (seção 5) e Outros requisitos do produto (seção 9) | Lucas Penido |
|24/08/2017 | 0.6| Posicionamento (seção 2) | Miguel Henrique |
|24/08/2017 | 0.7| Faixas de Qualidade (seção 7) | Gabriela Chaves |
|24/08/2017 | 0.8| Descrição da parte interessada ao usuário (seção 3) e Precedência e prioridade (seção 8) | Kamilla Costa Souza |
|18/09/2017 | 0.9| Precedência e Prioridade (seção 8)(Atualização) | Kamilla Costa |
|27/09/2017 | 1.0| Atualização do nome da aplicação no tópico Posicionamento (seção 2) | Kamilla Costa |


## Sumário
[1. Introdução](#1introdução)  
&nbsp;&nbsp;[1.1. Propósito](#11-propósito)  
&nbsp;&nbsp;[1.2. Escopo](#12-escopo)  
&nbsp;&nbsp;[1.3. Definições, acrônimos e abreviações](#13-definições-acrônimos-e-abreviações)  
&nbsp;&nbsp;[1.4. Referências](#14-referências)  
&nbsp;&nbsp;[1.5. Visão Geral](#15-visão-geral)  
[2. Posicionamento](#2-posicionamento)  
&nbsp;&nbsp;[2.1. Oportunidade de Negócios](#21-oportunidade-de-negócios)  
&nbsp;&nbsp;[2.2. Instrução do problema](#22-instrução-do-problema)  
&nbsp;&nbsp;[2.3. Instrução de Posição do Produto](#23-instrução-de-posição-do-produto)  
[3. Descrições da parte interessada e do usuário](#3-descrições-da-parte-interessada-e-do-usuário)  
&nbsp;&nbsp;[3.1. Resumo da Parte Interessada](#31-resumo-da-parte-interessada)  
&nbsp;&nbsp;[3.2. Resumo do Usuário](#32-resumo-do-usuário)  
&nbsp;&nbsp;[3.3. Ambiente de usuário](#33-ambiente-de-usuário)  
&nbsp;&nbsp;[3.4. Perfis das Partes Interessadas](#34-perfis-das-partes-interessadas)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.4.1. Equipe de Gestão de Projeto](#341-equipe-de-gestão-de-projeto)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.4.2. Equipe de Desenvolvimento](#342-equipe-de-desenvolvimento)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.4.3. Tribunal de Contas da União](#343-tribunal-de-contas-da-união)  
&nbsp;&nbsp;[3.5. Perfis dos usuários](#35-perfis-dos-usuários)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.5.1. Conselheiros](#351-conselheiros)  
&nbsp;&nbsp;[3.6. Principais Necessidades da Parte Interessada ou do Usuário](#36-principais-necessidades-da-parte-interessada-ou-do-usuário)  
&nbsp;&nbsp;[3.7. Alternativas e Concorrência](#37-alternativas-e-concorrência)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.7.1. Métodos tradicionais do serviço voluntário dos conselheiros](#371-métodos-tradicionais-do-serviço-voluntário-dos-conselheiros)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.7.2. PNAE](#372-pnae)  
[4. Visão geral do produto](#4-visão-geral-do-produto)  
&nbsp;&nbsp;[4.1. Perspectiva do Produto](#41-perspectiva-do-produto)  
&nbsp;&nbsp;[4.2. Resumo das Capacidades](#42-resumo-das-capacidades)  
&nbsp;&nbsp;[4.3. Suposições e Dependências](#43-suposições-e-dependências)  
&nbsp;&nbsp;[4.4. Licenciamento e Instalação](#44-licenciamento-e-instalação)  
[5. Recursos do produto](#5-recursos-do-produto)  
&nbsp;&nbsp;[5.1. Manter Usuário](#51-manter-usuário)  
&nbsp;&nbsp;[5.2. Agendar Visitas/Reuniões](#52-agendar-visitasreuniões)  
&nbsp;&nbsp;[5.3. Manter Lista de Verificação](#53-manter-lista-de-verificação)   
&nbsp;&nbsp;[5.4. Contatar as Autoridades](#54-contatar-as-autoridades)   
&nbsp;&nbsp;[5.5. Consultar Visitas/Reuniões](#55-consultar-visitasreuniões)  
&nbsp;&nbsp;[5.6. Consultar Cartilha e Legislação](#56-consultar-cartilha-e-legislação)  
&nbsp;&nbsp;[5.7. Manter Dados](#57-manter-dados)  
&nbsp;&nbsp;[5.8. Sincronização indireta com o site](#58-sincronização-indireta-com-o-site)  
[6. Restrições](#6-restrições)  
[7. Faixas de qualidade](#7-faixas-de-qualidade)  
[8. Procedência e Prioridade](#8-procedência-e-prioridade)  
[9. Outros requisitos do produto](#9-outros-requisitos-do-produto)  
&nbsp;&nbsp;[9.1. Requisitos do sistema](#91-requisitos-do-sistema)  
&nbsp;&nbsp;[9.2. Requisitos de desempenho](#92-requisitos-de-desempenho)  
[10. Desenvolvimento do documento](#10-desenvolvimento-do-documento)  

# 1.Introdução

## 1.1 Propósito
<p align = "justify">Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento do software. Serão explicitados os aspectos principais desse processo, mostrando seus pontos vitais e as técnicas de execução, a fim de obter uma melhor compreensão do projeto como um todo e ajudar a diminuir os riscos.

## 1.2 Escopo
<p align = "justify">Este projeto tem como finalidade auxiliar os Conselheiros de Alimentação Escolar a analisar, avaliar e fiscalizar as escolas municipais, estaduais e federais, no que se refere à merenda escolar. O projeto busca ainda permitir o agendamento de visitas e reuniões com o Conselho de Alimentação Escolar, visando sempre uma melhor compreensão das informações geradas pelo Programa Nacional de Alimentação Escolar. 
O Tribunal de Contas da União busca um software como alternativa ao atual sistema de relatórios, visitas e fiscalização, os quais são feitos manualmente. O software deve ser intuitivo e deve garantir que os dados sejam confiáveis.

## 1.3 Definições, acrônimos e abreviações
Algumas definições, acrônimos e abreviações são utilizadas neste projeto, como:
* TCU - Tribunal de contas da União
* MPU - Ministério Público da União
* PNAE - Programa Nacional  de Alimentação Escolar
* FNDE - Fundo Nacional de Desenvolvimento da Educação
* CAE - Conselho de Alimentação Escolar
* MDS- disciplina de Métodos de Desenvolvimento de Software
* GPP - disciplina de Gestão de Portfólio e Projetos de Software
* IOS - Sistema operacional móvel da Apple Inc.
* SO - Sistema Operacional

## 1.4 Referências
[IBM Knowledge Center - Documento de visão](https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_3.0.1/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html)

 [Projeto Escola X - Documento de visão](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Documento-de-Vis%C3%A3o)


[Cartilha para os Conselheiros do Programa Nacional de Alimentação Escolar](https://portal.tcu.gov.br/biblioteca-digital/cartilha-para-conselheiros-do-programa-nacional-de-alimentacao-escolar-pnae-6-edicao.htm)

## 1.5 Visão geral
<p align = "justify">Este documento visa descrever os detalhes sobre as características do software a ser implementado e suas técnicas para a execução do mesmo.
O documento é dividido da seguinte maneira: inicialmente, foi explorado uma visão geral de todo o documento, exposição do problema que este projeto busca resolver e a descrição da parte interessada. Logo após, foram expostos os recursos necessários, restrições e a descrição do desempenho do produto. Por fim, foram denominados os requisitos necessários para a realização do projeto. 

 
# 2. Posicionamento

## 2.1 Oportunidade de Negócios
<p align = "justify">No atual cenário político brasileiro, é evidente a necessidade de fiscalização efetiva sobre o uso dos recursos públicos. Assim o mesmo ocorre em relação ao PNAE, programa que tem como objetivo prover alimentação nas escolas e educação alimentar para todos os estudantes da rede pública. 
<p align = "justify">Nesse programa, os municípios e as escolas estaduais recebem recursos do governo federal, com a função de realizar os procedimentos necessários para adquirir alimentos de qualidade que serão utilizados na alimentação escolar dos alunos. Tal prática é fiscalizada pelo CAE (Conselho de Alimentação Escolar), órgão colegiado com caráter fiscalizador e deliberativo. É formado por cidadãos voluntários, os chamados conselheiros.
O CAE possui algumas responsabilidades, entre elas : 

* Monitorar e fiscalizar a aplicação dos recursos públicos e o cumprimento do que está estabelecido em seus documentos;
* Analisar a prestação de contas e elaborar o Parecer Conclusivo;
* Comunicar ao FNDE, ao TCU e a outros órgãos de controle as irregularidades observadas;
<p align = "justify">O desenvolvimento de uma aplicação que capacite e auxilie o conselheiro do programa a ser efetivo no exercício de sua função é do interesse do governo e possui um amplo cenário para se desenvolver e tomar porte. Além de possibilitar que o conselheiro receba informações importantes e direcionamento quanto ao seu proceder, também permite que relatórios e audições sejam gerados e armazenados para futura análise e uso do Governo. Assim a aplicação apoia a atividade dos conselheiros e proporciona uma fiscalização mais segura e eficaz, visto que, atualmente, tal exercício é feito de forma manual por meio de visitas e anotações dos registros obtidos em papel.


## 2.2 Instrução do problema
| O problema seria        | a dificuldade dos conselheiros em conseguir fiscalizar efetivamente a utilização dos recursos destinados à alimentação escolar e sua organização |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| que afeta               | estudantes do ensino público brasileiro                                                                                                          |
| cujo impacto é          | uma alimentação desequilibrada e uma educação prejudicada                                                                                        |
| e uma boa solução seria | um aplicativo que permita aos conselheiros organizar suas atividades diárias e simplificar a fiscalização das escolas                            |

## 2.3 Instrução de posição do produto
| Para          | Conselheiros do PNAE                                                                                                                     |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------|
| que           | precisam de auxílio no trabalho de fiscalização da eficiência e regularidade na utilização dos recursos destinados à alimentação escolar |
| o             | Merenda Mais é um aplicativo mobile                                                                                                            |
| que           | auxilia na organização, informação e atuação do conselheiro                                                                              |
| diferente de  | visitas onde as verificações, relatórios e conclusões são feitas a mão em papel                                                          |
| nosso produto | oferece uma forma dinâmica e padronizada para o trabalho do conselheiro, facilitando a fiscalização e armazenando os dados encontrados   |

# 3. Descrições da parte interessada e do usuário  

## 3.1 Resumo da parte interessada
| Nome                        | Descrição                                                                                                      | Responsabilidade                                                                                |
|-----------------------------|----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Equipe de Desenvolvimento   | Estudantes da Universidade de Brasília da disciplina de Métodos de Desenvolvimento de Software.                | Desenvolver e implementar o software descrito neste documento.                                  |
| Equipe de Gestão de Projeto | Estudantes da Universidade de Brasília da disciplina de métodos de Gestão de Portfólios e Projetos de Software | Desenvolvimento da aplicação,identificando possíveis problemas e apontando caminhos e soluções. |
| Clientes                    | TCU                                                                                                            | Disponibilização da cartilha e especificações do trabalho voluntário dos conselheiros.          |
## 3.2 Resumo do usuário
| **Nome** | **Descrição** | 
 |---|---|
|Conselheiros do PNAE.|cidadãos comuns que prestam serviços voluntários ao governo a fim de controlar recursos que são destinados a alimentação em escolas públicas.|
## 3.3 Ambiente de usuário
<p align = "justify"> A aplicação mobile será utilizada através de dispositivos móveis que possuem o sistema operacional Android ou IOS.  

## 3.4 Perfis das partes interessadas

### 3.4.1 Equipe de Gestão de Projeto
| Representantes        | Allan Jefrey Pereira Nobre,    Hugo Alves dos Santos Barbosa,    Igor  Gabriel Marciano Evangelista,     Roger da Silva Lenke                                                                                                                                                      |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição             | Gerentes de Projeto                                                                                                                                                                                                                                                  |
| Tipo                  | Estudantes da Universidade de,Brasília da disciplina de Gestão de Portfólios e Projetos de Software.                                                                                                                                                                 |
| Responsabilidades     | Estabelecer metas e prazos, assim comoorganizar a equipe conduzindo-a aos objetivos propostos.                                                                                                                                                                       |
| Critérios de Sucesso  | Manter a equipe comprometida com o projeto, contribuir com o crescimento profissional da equipe de desenvolvimento, estabelecer um processo de desenvolvimento de software bem definido e entregar o produto dentro do prazo, custo e nível de qualidade planejados. |
| Envolvimento          | Alto.                                                                                                                                                                                                                                                                |
| Comentários/Problemas | O desafio em gerenciar um projeto com clientes reais a fim de se obter sucesso na aplicação.                                                                                                                                                                         |

### 3.4.2 Equipe de Desenvolvimento
| Representantes        | Gabriela Chaves de Moraes, Kamilla Costa Souza, Lucas Arthur Lermen, Lucas Penido Antunes, Maria Luiza Ferreira Assumpção Almeida, Miguel Henrique de Oliveira Alves                                                                                                                                  |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição             | Desenvolvedores                                                                                                                                                                                                                                                                                  |
| Tipo                  | Estudantes da Universidade de Brasília da Disciplina de Métodos de Desenvolvimento de Software.                                                                                                                                                                                                  |
| Responsabilidades     | Desenvolvimento, Implementação e Testagem da Aplicação.                                                                                                                                                                                                                                          |
| Critérios de Sucesso  | Entrega do software com as funções requisitadas implementadas dentro do prazo estipulado.                                                                                                                                                                                                        |
| Envolvimento          | Alto.                                                                                                                                                                                                                                                                                            |
| Comentários/Problemas | O desafio em lidar com as peculiaridades de uma aplicação feita em uma multiplataforma (Android e IOS) em um projeto de porte maior do que qualquer outro feito pelos integrantes da equipe de desenvolvimento, além do fator programar em equipe que será uma novidade para os desenvolvedores. 

### 3.4.3 Tribunal de Contas da União
| Representantes        | Ismar Barbosa Cruz, Marcela de Oliveira Timóteo                                                                                                                                                                                                                                                                                                                                                         |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição             | Secretários de Controle Externo da Educação, Cultura e Desporto que trabalham em órgão auxiliar do congresso nacional com o objetivo de minimizar problemas no sistema de controle de recursos públicos destinados a alimentar crianças e adolescentes em escolas e universidades públicas, atuando de maneira preventiva para que fraudes e 0,a ineficiência do serviço prestado não venha acontecer. |
| Tipo                  | Secretários de Controle Externo da Educação, Cultura e Desporto.                                                                                                                                                                                                                                                                                                                                       |
| Responsabilidades     | Designar os principais requisitos e quais informações relevantes para o conselheiro que deve conter no aplicativo.                                                                                                                                                                                                                                                                                     |
| Critérios de Sucesso  | O aplicativo deve facilitar o trabalho voluntário do conselheiro de forma que não se tenha dificuldades no uso do aplicativo e que isso não interfira na segurança da aplicação.                                                                                                                                                                                                                       |
| Envolvimento          | Alto.                                                                                                                                                                                                                                                                                                                                                                                                  |
| Comentários/Problemas | Solicitação de funcionalidades do aplicativo que ainda não fazem parte do conhecimento técnico dos desenvolvedores.                                                                                                                                                                                                                                                                                    |
## 3.5 Perfis dos usuários

### 3.5.1 Conselheiros
| Representantes        | Conselheiros do Programa Nacional de Alimentação Escolar.                                                                                                    |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Descrição             | Trabalhador voluntário que recolhe dados e faz o controle dos recursos públicos destinados à alimentação escolar.                                            |
| Tipo                  | Usuário Avançado.                                                                                                                                            |
| Responsabilidades     | Ter conhecimento de todas as funcionalidades do aplicativo para que seu trabalho possa ser feito da forma mais prática e rápida possível.                    |
| Critérios de Sucesso  | Explorar todas as funcionalidades da aplicação e ter um aparelho em boas condições de uso que segue todos os requisitos para que a aplicação funcione bem.   |
| Envolvimento          | Baixo.                                                                                                                                                       |
| Comentários/Problemas | Problemas de adaptação que o conselheiro pode vir a ter em relação ao aplicativo, uma vez que não é exigido nenhuma experiência técnica para o uso do mesmo. |

## 3.6 Principais necessidades da parte interessada ou do Usuário
| Necessidade                                                                                      | Prioridade | Preocupações                                                                   | Solução Proposta                                                                                                        | Solução Atual                                                                         |
|--------------------------------------------------------------------------------------------------|------------|--------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Realização de fiscalização eficiente.                                                            | Alta       | Conselheiro perder tempo durante a fiscalização elaborando relatórios.         | Desenvolver uma aplicação com funcionalidade de gerar relatórios, automatizando e agilizando o serviço dos conselheiros | Preparar os conselheiros que serão os usuários propriamente dito para essa aplicação. |
| Necessidade do TCU de realizar medições a nível nacional em cima das operações dos conselheiros. | Média.     | O usuário não ter segurança em armazenar todos os dados coletados na aplicação | Construir a estrutura de dados da aplicação de maneira que ela se adeque a nuvem cívica                                 | Realização de um censo nacional.                                                      |

## 3.7 Alternativas e Concorrência

### 3.7.1 Métodos tradicionais do serviço voluntário dos conselheiros
<p align = "justify"> Por fatores como inexperiência com o uso de novas tecnologias ou até mesmo adequação a uma rotina de serviço tradicional utilizando apenas papel e caneta, alguns conselheiros podem se opor e ter preferência por não fazer uso, descartando o uso do aplicativo.

### 3.7.2 PNAE
<p align = "justify">O programa nacional de alimentação escolar possui um aplicativo mobile que visa facilitar e abranger todas as necessidades e carências em relação a falta de informatização dos dados coletados pelos conselheiros, uma vez que terão a sua disposição todas as funcionalidades necessárias para que seu serviço voluntário seja realizado de forma segura, prática e rápida.

# 4. Visão geral do produto

## 4.1 Perspectiva do Produto

<p align = "justify"> O sistema irá oferecer uma forma alternativa tanto para o agendamento de visitas às escolas, como para o envio de relatórios acerca das merendas distribuídas nas escolas. Isto será possibilitado pela inscrição do conselheiro no aplicativo. O controle destas inscrições vai ficar a cargo do Presidente do CAE de cada região. Além disso, caso sinta necessidade, o conselheiro poderá fazer uma denuncia sobre alguma escola à algum órgão competente. Dessa forma, os conselheiros terão maior facilidade e agilidade no seu trabalho.

## 4.2 Resumo das capacidades

| **Benefício para o Cliente** | **Recursos de Suporte** |
 |---|---|
| Melhor administração dos relatórios sobre merendas escolares | Realização dos relatórios feitos e enviados diretamente pela aplicação |
| Maior velocidade para resolver problemas em escolas com problema na merenda | Realização de denúncias aos órgão competentes |

| **Benefício para o usuário** | **Recursos de Suporte** |
 |---|---|
| Maior agilidade na realização do agendamento das fiscalizações | Realização dos checklists digitais |
| Maior segurança para realização de tomadas de decisão | Versão online da cartilha do PNAE e da legislação presentes na aplicação |

## 4.3 Suposições e Dependências

* <p align = "justify">Os conselheiros possuem um celular com hardware suficiente para a execução da aplicação.
* <p align = "justify">O aplicativo será divulgado para todos os CAE do Brasil.
* <p align = "justify">O TCU irá fornecer as informações necessárias sobre os CAE de todos os municípios do Brasil.
* <p align = "justify">Não é de responsabilidade da aplicação verificar falsidade ideológica no cadastro dos conselheiros.

## 4.4 Licenciamento e Instalação

<p align = "justify">A licença de software  a ser à priori utilizada é a GP, licença que é designada para aumentar a troca e compartilhamentos de trabalhos de software. Essa licença garante que se tenha liberdade de distribuir cópias do software e receber o código fonte do programa para modificá-lo ou usá-lo em algum outro software. Ela também prevê que o código, ao ser atualizado, deve ser marcado como tal para que essas novas versões do software não sejam atribuídas de maneira errada aos desenvolvedores de versões anteriores. Além disso, o uso de patentes para impor restrições às liberdades de qualquer outro usuário com relação ao programa, modificado ou não, viola a licença.
<p align = "justify">Haverá um custo para tornar o aplicativo disponível nas lojas dos fornecedores de sistema operacional para celulares, ou seja, tem-se os preços das contas de desenvolvedor da PlayStore e da AppStore, que custam U$25,00 e U$99,00 respectivamente.


# 5. Recursos do produto

## 5.1 Manter Usuário
<p align = "justify">O sistema irá manter os cadastros dos conselheiros e presidentes do CAE. Os presidentes têm o poder de manter ou não o cadastro de um conselheiro caso ele não seja do conselho.  

## 5.2 Agendar Visitas/Reuniões
<p align = "justify">O sistema tornará possível o agendamento de visitas e/ou reuniões às escolas com a finalidade de fiscalizar a realização do PNAE. As visitas e/ou reuniões serão marcadas a partir de um conselheiro, este podendo convocar outros conselheiros, presidentes, vigilantes sanitários e afins, e também agendar um local e horário.  

## 5.3 Manter Lista de Verificação
<p align = "justify">A cada visita o aplicativo fornecerá uma Lista de Verificação par
a que seja feito a fiscalização das condições higiênico-sanitárias da escola. Ao final será gerado um relatório padrão.

## 5.4 Contatar as Autoridades
<p align = "justify">A aplicação tornará possível que o conselheiro envie um email destinado às autoridades (FNDE, CGU, Ouvidoria do TCU, MPU) . Este email tem como intuito denunciar escolas que não estão cumprindo com a obrigação requerida pelo PNAE.  

## 5.5 Consultar Visitas/Reuniões
<p align = "justify">Os conselheiros serão capazes de examinar informações referentes às visitas realizadas, como, quem compareceu e os relatórios gerados para determinadas escolas.  

## 5.6 Consultar Cartilha e Legislação
<p align = "justify">Os conselheiros terão acesso à uma versão compacta digital da Cartilha para Conselheiros do PNAE e à Legislação, onde poderão fazer pesquisas específicas.  

## 5.7 Manter Dados
<p align = "justify">O sistema fará uso da base de dados da Nuvem Cívica para a atualização de dados das escolas. Assim como o sistema a utilizará para manter dados dos Conselheiros e outros dados gerados pelo aplicativo.  

## 5.8 Sincronização indireta com o site
<p align = "justify">Todos os dados gerados pelo aplicativo deverão ser acessados também pelo site, e vice-versa.  

# 6. Restrições
<p align = "justify">Algumas restrições são evidenciadas no desenvolvimento do projeto, como o tempo de desenvolvimento curto para o escopo do projeto e a necessidade de internet, já que algumas funcionalidades ficam restritas quando o usuário está offline. Quanto à interface do aplicativo, deve ser de fácil acesso e uso, para que diferentes faixas etárias consigam utilizar. A aplicação exige manutenção normal, que deve ser feita em horários de pouco uso do aplicativo.

# 7. Faixas de qualidade
<p align = "justify">A aplicação será de fácil manipulação e terá uma interface intuitiva com objetivo de facilitar e simplificar o trabalho dos conselheiros. Funcionará em todos os dispositivos que suportam os sistemas operacionais IOS ou Android. O sistema terá algumas funções que poderão operar em modo offline, caso o usuário não esteja conectado a internet, buscará evitar a perda de dados em caso de falta de bateria ou acesso a internet limitado e procurará ser o mais estável e confiável possível.

# 8. Procedência e Prioridade
<p align = "justify">As funcionalidades mais importantes presentes na aplicação são as de Agendamento de visitas, geração dos relatórios decorrentes das visitas realizadas, possibilidade de se realizar uma denuncia de forma prática e rápida e a disponibilização de pesquisas de informações de escolas e da cartilha que é o material de apoio do conselheiro.


# 9. Outros requisitos do produto

## 9.1 Requisitos do sistema
<p align = "justify">Para que seja possível a utilização do aplicativo, o usuário terá que dispor de um dispositivo que tenha como SO o IOS ou o Android. A versão mínima para IOS é a [A DETERMINAR] e do Android é a [A DETERMINAR]. A memória que deve estar disponível para cada SO respectivamente é [A DETERMINAR] e [A DETERMINAR].  

## 9.2 Requisitos de desempenho
<p align = "justify">O sistema tem que suportar a conexão de todos os conselheiros ao mesmo tempo.  

# 10. Desenvolvimento do documento
[Link para o documento no drive](https://docs.google.com/document/d/18qkUJBlXzqqEq-KntK04ZY9GvRmW7cGy473jFbYEwuE/edit?usp=sharing)