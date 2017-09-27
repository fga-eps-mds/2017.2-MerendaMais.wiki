### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
|---|---|---|---|
|17/09/2017 | 0.1 | Iniciação do Documento | Lucas Penido |
|17/09/2017 | 0.2 | Restrições de Design (6) e Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line (7) | Lucas Penido |
|17/09/2017 | 0.3 | Funcionalidade(2) e Usabilidade(3) | Maria Luiza |
|17/09/2017 | 0.4 | Observações legais, de Direitos Autorais(10) | Lucas Lermen |
|18/09/2017 | 0.5 | Introdução(1) e Confiabilidade(4) | Kamilla Costa |
|18/09/2017 | 0.6 | Suportabilidade(5) e Requisitos de Licenciamento(9) | Gabriela Moraes |
|18/09/2017 | 0.7 | Interfaces (8)| Miguel Alves |
|27/09/2017 | 0.8 | Confiabilidade(4) - Atualização | Kamilla Costa |

# 1. Introdução
### 1.1 Finalidade
<p align = "justify">O objetivo deste artefato é identificar requisitos que não são tratados diretamente nas especificações de caso de uso, como requisitos não funcionais,requisitos legais e reguladores,atributos de qualidade entre outros do projeto Merenda Mais.

### 1.2 Escopo
<p align = "justify">As especificações descritas neste artefato estão associadas ao projeto Merenda Mais, desenvolvida por alunos do campus Gama (FGA) da UnB das disciplinas de MDS e GPP. O projeto consiste em uma aplicação mobile multiplataforma (Android e IOS) que tem como objetivo facilitar o trabalho voluntário de conselheiros do PAE.

### 1.3 Definições, Acrônimos e Abreviações
IOS - Sistema operacional móvel da Apple Inc.

SO - Sistema Operacional

TCU - Tribunal de contas da União

MPU - Ministério Público da União

PNAE - Programa Nacional  de Alimentação Escolar

FNDE - Fundo Nacional de Desenvolvimento da Educação

CAE - Conselho de Alimentação Escolar

MDS - disciplina de Métodos de Desenvolvimento de Software

GPP - disciplina de Gestão de Portfólio e Projetos de Software

GPL -  General Public License (Licença Pública Geral)

API - Application Programming Interface

FGA - Campus Gama da Universidade de Brasília

UnB- Universidade de Brasília.

### 1.4 Referências
Este documento faz referência aos seguintes links e/ou documentos:

[Documento de Visão.](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Documento-de-Visao)

[Documento de Arquitetura.](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Documento-de-Arquitetura)

[Template Especificação Suplementar.](http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_sspec.htm)

### 1.5 Visão Geral
O documento está organizado da seguinte maneira: 

-Funcionalidade

-Usabilidade

-Confiabilidade

-Desempenho

-Suportabilidade

-Restrições de Design

-Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line

-Interface

-Requisitos de Licenciamento

-Observações Legais, de Direitos Autorais


# 2. Funcionalidade

### 2.1 Cadastrar Conselheiro
<p align = "justify">Tem como finalidade cadastrar Conselheiros que desejam utilizar o sistema.

### 2.2 Realizar Login
<p align = "justify">Tem como função realizar o login de Conselheiros que já foram cadastrados no sistema.

### 2.3 Realizar Denúncia
<p align = "justify">Tem como finalidade realizar denúncias de irregularidades.

### 2.4 Anexar Arquivo
<p align = "justify">Tem como função anexar um arquivo à denúncia.

### 2.5 Consultar informação
<p align = "justify">Tem como função fazer busca de informações sobre a cartilha, legislação e reuniões.

### 2.6 Consultar Cartilha
<p align = "justify">Tem como função fazer busca  de informação contida na cartilha.

### 2.7 Consultar Legislação
<p align = "justify">Tem como função fazer busca de informações contidas na legislação relacionadas à merenda escolar e ao PNAE.

### 2.8 Consultar Reunião
<p align = "justify">Tem como finalidade visualizar informações em uma reunião marcada ou realizada.

### 2.9 Agendar Evento
<p align = "justify">Tem como finalidade agendar um evento, podendo escolher entre agendar uma visita e agendar uma reunião.

### 2.10 Agendar Visita
<p align = "justify">Tem como função agendar uma visita à escola desejada.

### 2.11 Agendar Reunião
<p align = "justify">Tem como função agendar reunião com o CAE do conselheiro.

### 2.12 Convidar Conselheiro
<p align = "justify">Tem como função convidar conselheiros para a reunião ou para a visita.

### 2.13 Convidar Agente
<p align = "justify">Tem como função convidar um agente da vigilância sanitário para a visita em uma escola. 

### 2.14 Pesquisar Escola
<p align = "justify">Tem como função fazer busca de informações de uma escola.

### 2.15 Acessar Visita
<p align = "justify">Tem como função visualizar as informações das visitas feitas na escola determinada.

### 2.16 Acessar Relatório
<p align = "justify">Tem como função visualizar as informações dos relatórios feitos relacionados à escola determinada. 

### 2.17 Atualizar Informações de Contato
<p align = "justify">Tem como função atualizar informações do conselheiro.

### 2.18 Gerenciar Registro
<p align = "justify">Essa função é somente para Presidentes do CAE  que tem como finalidade   gerenciar os cadastros efetuados, podendo aceitar ou recusar os mesmos.


# 3. Usabilidade

* A interação do aplicativo com o usuário é intuitiva, a fim de que não necessite de treinamento prévio para o seu uso. Funcionalidade(2) e Usabilidade(3)
* É autoexplicativo e de fácil entendimento.
* Mensagens de erro e de não preenchimento de dados aparecerão, caso o usuário tenha inserido de forma errônea.
* A linguagem utilizada no aplicativo é de fácil compreensão.


# 4. Confiabilidade
### 4.1 Garantia de Disponibilidade
<p align = "justify">Algumas funcionalidades da aplicação estarão disponíveis para que o usuário possa fazer uso sem necessidade de conexão com a internet como por exemplo iniciar fiscalização,agendar visita,listar agendamentos,consultar cartilha ou legislação,convidar conselheiro entre outras funções básicas da rotina de serviço, porém em outras funções onde há necessidade de conexão com API e a nuvem cívica, será necessário que o usuário tenha conexão com a internet. 

### 4.2 Garantia de Armazenamento de Dados 
<p align = "justify">A aplicação deve manter todos os dados informados pelos conselheiros para que não se perca nenhuma informação que foi obtida em uma das visitas e seja necessário realizar outra visita novamente.

### 4.3  Garantia de Segurança de Dados Informados
<p align = "justify">O sistema não possui uma forma de bloquear informações para alguns usuários uma vez que todas as informações armazenadas são disponibilizadas para qualquer usuário que tiver seu cadastro na aplicação, o critério de segurança utilizado na aplicação é o fato de que o cadastro do usuário só se manterá na aplicação caso o presidente aprove o mesmo, limitando assim que apenas os conselheiros que tiverem o cadastro validado pelo presidente tenham acesso a todas as informações armazenadas.

# 5. Suportabilidade
### 5.1 - Suportabilidade para Android
<p align = "justify">A aplicação deverá ser suportada em dispositivos com Android a partir da versão [A DESIGNAR].
 
### 5.2 - Suportabilidade para IOS
<p align = "justify">A aplicação deverá ser suportada em dispositivos com IOS a partir da versão [A DESIGNAR].

### 5.3 - Suportabilidade para uso Offline
<p align = "justify">Algumas funcionalidades da aplicação poderão operar em modo offline, sendo elas Realizar Fiscalização e Consultar Informações de Legislação e da Cartilha, evitando transtornos e impedimentos para os usuários caso a conexão com a internet esteja comprometida.


# 6. Restrições de Design  

Para o projeto foram definidas algumas restrições. Assim são elas:
As linguagens de software são, JavaScript e Python. A biblioteca que iremos utilizar é o React Native para desenvolver o Front-end e o framework para o Back-end será o Django. A ferramenta de desenvolvimento escolhida foi o Atom em conjunto com a ferramenta de versionamento, GitHub. O processo de software a ser utilizado é o RUP na primeira etapa e uma metodologia ágil na segunda. 	

# 7. Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line  

Ao longo da aplicação haverá um botão, que, ao ser pressionado, dará dicas ao usuário de ações que ele pode realizar na tela atual. Assim como também um espaço para que o usuário possa enviar dúvidas.


# 8. Interfaces
### 8.1 Interfaces de Usuário
* Tela de Login	
* Tela de Registro
* Tela Atualizar Informações
* Tela de Configurações
* Menu Principal
* Tela de Relatório
* Tela de Cartilha
* Tela de Denúncia
* Tela de Fiscalização
* Tela de Visitas
* Tela Agendar Visita
* Tela de Relatório Final
* Tela Agendar Reunião
* Tela de Editar Informações
* Tela de Pesquisar Escola
* Tela de Notificações
* Tela de Reuniões
* Tela de Gerenciar Registro
 

### 8.2 Interfaces de Hardware
* Smartphones 


### 8.3 Interfaces de Software
* Sistemas Android e IOS

# 9. Requisitos de Licenciamento
<p align = "justify">Este é um software livre que utiliza a licença GPL que garante a liberdade de distribuir cópias do software e receber o código fonte do programa para modificá-lo ou usá-lo em algum outro software.

Para maiores detalhes ou dúvidas, acesse https://www.gnu.org/licenses/gpl.html 


# 10. Observações Legais, de Direitos Autorais

<p align = "justify">Todos os direitos são livres para  distribuição, reprodução e análise. O código está sob licença GNU General Public License (GNU/GPL)
