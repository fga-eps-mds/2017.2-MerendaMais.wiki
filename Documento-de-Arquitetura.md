### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
|---|---|---|---|
|05/09/2017 | 0.1 | Iniciação do Documento | Lucas Penido |
|05/09/2017 | 0.2 | Estruturação do Documento | Lucas Penido |
|05/09/2017 | 0.3 | Visão de casos de uso (seção 4) | Maria Luiza |
|05/09/2017 | 0.4 | Tamanho e desempenho (seção 8) | Lucas Lermen |
|05/09/2017 | 0.5 | Introdução (seção 1) |Kamilla Costa|
|05/09/2017 | 0.5 | Representação da Arquitetura (seção 2) |Kamilla Costa|
|05/09/2017 | 0.6 | Qualidade (seção 9) |Gabriela Chaves|
|05/09/2017 | 0.7 | Metas e Restrições de Arquitetura (seção 3) |Lucas Penido|
|06/09/2017 | 0.8 | Visão Lógica (seção 5) |Miguel Alves|
|18/09/2017 | 0.9 | Representação da Arquitetura (seção 2)(Atualização) |Kamilla Costa|
|24/09/2017 | 1.0 | Visão de casos de uso (seção 4)(Atualização) |Gabriela Moraes|
|27/09/2017 | 1.1 | Atualização do nome da aplicação nas seções Escopo e Visão Geral |Kamilla Costa|

# 1. Introdução

## 1.1. Finalidade
<p align = "justify">Este documento tem como objetivo apresentar a arquitetura escolhida para o desenvolvimento do software. Logo são utilizadas diversas abordagens técnicas da arquitetura em diferentes aspectos do sistema, de forma que fiquem esclarecidas as decisões arquiteturais que foram tomadas pela equipe durante a definição do escopo.

## 1.2. Escopo
<p align = "justify">O documento percorre toda a arquitetura do aplicativo Merenda Mais , desenvolvido em uma multiplataforma para Android e IOS, esclarecendo suas características,objetivos e restrições arquiteturais.

## 1.3. Definições,Acrônimos e Abreviações
<p align = "justify">Algumas definições, acrônimos e abreviações são utilizadas neste projeto, como:
* IOS - Sistema operacional móvel da Apple Inc.

* SO - Sistema Operacional  

* TCU - Tribunal de contas da União

* MPU - Ministério Público da União

* PNAE - Programa Nacional  de Alimentação Escolar

* FNDE - Fundo Nacional de Desenvolvimento da Educação

* CAE - Conselho de Alimentação Escolar

* MDS - disciplina de Métodos de Desenvolvimento de Software

* GPP - disciplina de Gestão de Portfólio e Projetos de Software

* GPL -  General Public License (Licença Pública Geral)

* API - Application Programming Interface

* Back-end - Fase final do processo

* MVC - Model-View-Controller

## 1.4. Referências

Este documento faz referência aos seguintes links e/ou documentos:

[Documento de arquitetura de software.](http://www.funpar.ufpr.br:8080/rup/process/artifact/ar_sadoc.htm)

[Cartilha para conselheiros do Programa Nacional de Alimentação Escolar (PNAE)](https://portal.tcu.gov.br/biblioteca-digital/cartilha-para-conselheiros-do-programa-nacional-de-alimentacao-escolar-pnae-6-edicao.htm)

## 1.5. Visão Geral
<p align = "justify">Este documento descreve os detalhes das características arquiteturais do software Merenda Mais a ser desenvolvido, especificando os problemas relacionados a arquitetura da solução em software.
<p align = "justify">   Estrutura do documento:

-Introdução.

-Representação da Arquitetura.

-Metas e Restrições de Arquitetura.

-Visão de Casos de Uso.

-Visão Lógica.

-Visão de Implementação.

-Visão de Dados.

-Tamanho e Desempenho.

-Qualidade.

# 2. Representação da Arquitetura
<p align = "justify"> A arquitetura do projeto que propomos seguirá o padrão Model, View e Controller.
Utilizando este padrão, a Model e Controller serão trabalhadas em uma API que será o back-end do projeto feito em Python Django e a view em React Native respectivamente.

* Model: É por onde se tem acesso ao banco de dados e arquivos, ou seja é a parte onde se encontra a lógica de negócios.

* View: Responsável pela interface do usuário.

* Controller: Responsável pelo fluxo da aplicação, recebendo requisições que foram solicitadas pelo usuário e assim enviar à Model e  as respostas e são direcionadas a View.

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Grupo3/Imagens/Arq.jpg)


# 3. Metas e Restrições de Arquitetura

* Desenvolver o front-end da aplicação em JavaScript com o Framework React Native [versão 0.48].  
* Desenvolver o back-end da aplicação em Python [versão 3.6] com o Framework Django [versão 2.1].  
* Suporte dos sistemas operacionais: IOS e Android.  
* Disponibilidade de funções e informações 7 dias por semana / 24 horas por dia. O usuário deve conseguir realizar a sua tarefa mesmo que não haja uma conexão com a internet.  
* O sistema deve suportar o acesso de todos os 80 mil conselheiros voluntários do PNAE.  


# 4. Visão de Casos de Uso

### 4.1 Diagrama de Casos de Uso
![Diagrama de Casos de Uso](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Grupo3/Imagens/Diagrama_casos_de_uso.jpg)
### 4.2 Atores

* **Conselheiro** - Ele é o usuário do sistema e dispõe do recurso de pesquisar escola, acessar visita e relatórios feitos, agendar evento (visita ou reunião),  convidar conselheiros para visitas ou reuniões e agente sanitário somente para visitas, realizar login, cadastrar conselheiro, realizar denúncias, consultar informações (cartilha, legislação e informações sobre reuniões) e iniciar a fiscalização.
* **Presidente** - É um tipo de conselheiro que herda todas as funcionalidades de um conselheiro comum e dispõe do recurso de gerenciar o registro.

## 4.2 Descrições de Casos de Uso

| **Caso de uso** | **Descrição** |
| --- | --- |
| **UC01 - Cadastrar conselheiro** | Realiza cadastro do conselheiro. |
| **UC02 - Realizar login** | Efetua o login do conselheiro. |
| **UC03 - Realizar denúncia** | Realiza denúncia de irregularidades. |
| **UC04 - Anexar arquivo** | Anexa um arquivo a denúncia. |
| **UC05 - Consultar informação** | Consultar informações sobre a cartilha, legislação e reuniões. |
| **UC06 - Consultar cartilha** | Fazer busca de informações contidas na cartilha. |
| **UC07 - Consultar legislação** | Fazer busca de informações contidas na legislação relacionadas à merenda e ao PNAE. |
| **UC08 -  Consultar reunião** | Visualizar informações em uma reunião marcada ou realizada. |
| **UC09 - Agendar evento** | Agenda um evento. |
| **UC10 - Agendar visita** | Agenda uma visita à escola desejada.  |
| **UC11 - Agendar reunião** | Agenda reunião com o CAE do conselheiro. |
| **UC12 - Convidar conselheiro** | Convida conselheiros para a reunião ou para a visita. |
| **UC13 - Convidar agente** | Convida um agente da vigilância sanitário para a visita em uma escola.  |
| **UC14 - Pesquisar escola** | Fazer busca de informações de uma escola. |
| **UC15 - Acessar visita** | Visualizar as informações das visitas feitas na escola determinada. |
| **UC16 - Acessar relatório** | Visualizar as informações dos relatórios feitos relacionados à escola determinada.  |
| **UC17 - Atualizar Informações de contato** | Atualizar informações do conselheiro. |
| **UC18 - Gerenciar registro** | Presidente gerencia os cadastros efetuados, podendo aceitar ou recusar. |
| **UC19 - Visualizar informações do Perfil** | Mostra as informações que foram cadastradas pelo usuário. |

# 5. Visão Lógica

## 5.1. Visão Geral
<p align = "justify">A aplicação é desenvolvida segundo a arquitetura MVC. Tal arquitetura prevê a estruturação do projeto em Model, View e Controller:

[[Imagens/mvc.png]]

<p align = "justify">Porém, devido aos requisitos da aplicação algumas pequenas alterações serão feitas na estrutura citada, a fim de suprir a demanda requerida. Para este projeto criaremos um front-end utilizando a biblioteca React Native do JavaScript, e um back-end utilizando a tecnologia Python/Django. Também utilizaremos a Nuvem Cívica como banco de dados para a aplicação, onde serão armazenados os dados gerados e de onde grande parte das informações serão recebidas. 
<p align = "justify">Dessa forma, a Model continua com sua estrutura intacta, definindo como os dados devem ser modelados. A Controller ficará responsável pela comunicação e mediação. Ela receberá as requisições do usuário, provindas do front-end em React Native e transmitirá para a Model, ao passo que enviará para a View todos os dados requisitados que forem necessários. Também está responsável por enviar e receber os dados da Nuvem Cívica. 
<p align = "justify">Dessa forma, a Model e a Controller serão desenvolvidas em Django. Já a View será desenvolvida em React Native, para que possa ser visualizada em dispositivos móveis, mais específico, Android e IOS. 
<p align = "justify">Com esta estrutura, se faz necessário uma API para que os dados sejam passados de forma correta entre Django, React e o banco de dados. Tal API será desenvolvida e trataremos quase todos os dados em forma de JSON.
<p align = "justify">Vale lembrar que a arquitetura MVC, dentro da estrutura de pastas do Django é mapeada para MVT, onde a Model é equivalente a Model, a View é equivalente ao Template e a Controller é equivalente a View, contudo, para evitar confusões, estaremos tratando o MVT do Django com as nomenclaturas mapeadas para o MVC convencional.

[[Imagens/relacao.png]]


## 5.2. Pacotes de Design Significativos do Ponto de Vista da Arquitetura
[[Imagens/pacotes.png]]
	
# 6. Visão de Implementação

## 6.1. Visão Geral

## 6.2. Camadas

# 7. Visão de Dados 

# 8. Tamanho e Desempenho 

<p align = "justify">A aplicação possui tendência a ser razoavelmente grande, por conta da quantidade de funções presentes no aplicativo, bem como da cartilha e da legislação que estarão anexadas no mesmo. O desempenho do aplicativo tende a ser bastante satisfatório. Isso se deve a dois fatores principais. O primeiro é o fato de que o aplicativo será utilizado apenas pelos conselheiros do PNAE, o que não causa um congestionamento no app, devido a não existir uma quantidade muito elevada de usuários. O segundo fator é que o React Native tem desempenho similar às aplicações feitas de forma nativa para os sistemas Android e iOS.

# 9. Qualidade
<p align = "justify">A arquitetura utilizada possibilita a definição de algumas metas de qualidade, como facilidade na adição de novas funcionalidades, na manutenção e reaproveitamento de código, na divisão de tarefas entre os integrantes da equipe devido a possibilidade de desenvolvimento, testes e manutenção em paralelo, por ser uma arquitetura bastante utilizada aumenta a confiabilidade no software e, em caso de problemas, o suporte é maior e de fácil acesso.

	 	 	 	
