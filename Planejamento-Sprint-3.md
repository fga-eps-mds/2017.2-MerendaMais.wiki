**Número da Sprint**: 3

**Data de Início**: 25/10/2017

**Data de Término**: 01/10/2017*

**Duração**: Uma semana e Um dia*

**Pontos Planejados**: 39*

**Pontos Adicionados**: 13

**Pontos Totais**: 52

-------

[1. Papéis](#1-papéis)

[2. Planejamento das Histórias](#2-planejamento-das-historias)

[3. Replanejamento Estratégico](#3-replanejamento-estratégico)

[4. Histórias da _Sprint_](#4-histórias-da-sprint)  

  * [4.1. Planejadas](#41-planejadas)

  * [4.2. Dívidas Técnicas](#42-dívidas-técnicas)

-------

## 1. Papéis

**Scrum Master**: Allan Nobre

**Product Owner**: Hugo Alves

## 2. Planejamento das Histórias

<p align = "justify">O planejamento foi feito com a priorização das histórias pelo Product Owner em conjunto com o Scrum Master, já que na rotação anterior, era o Product Owner e já estava habituada ao papel. Inicialmente, foram planejadas 3 grandes Histórias a serem realizadas nessa Sprint, somadas a finalização da <a href="https://github.com/fga-gpp-mds/2017.2-MerendaMais/issues/50">TS08</a>, que foi originada de uma dívida técnica da Sprint anterior. </p>

<p align = "justify">Apesar da <a href="https://github.com/fga-gpp-mds/2017.2-MerendaMais/issues/50">TS08</a> não ter sido completamente concluída na Sprint 2, foi feita o suficiente para permitir que as histórias que utilizam a Nuvem Cívica tivessem uma base de conhecimento inicial para serem iniciadas. A estratégia utilizada foi realizar o merge dessa Technical Story antes do início da Sprint 3, pois estava estável, apresentando somente com algumas pendências, de modo que as outras histórias planejadas pudessem ser iniciadas sem pendências com a estrutura da Nuvem já implementada. </p>

<p align = "justify">Das 3 histórias planejadas, uma foi pontuada com 21 pontos e as demais com 13 pontos cada, sendo dividas entre 3 trios de pareamento, onde todas essas User Stories tinham aspectos de relacionados com a Nuvem Cívica de alguma forma. Essa estratégia de priorização e divisão de tarefas foi importante para disseminar o conhecimento a respeito dessa API Cívica entre os membros da equipe, já que seria amplamente utilizada no projeto e possuía estruturas que deveriam ser estudas a fim de verificar a viabilidade de utilização real para as funcionalidades alvos dessa Sprint na aplicação. </p>

<p align = "justify">Além do intuito de espalhar o conhecimento para a equipe, essa Sprint foi planejada com US's grandes e críticas, pois a equipe estava em período de recesso devido a Semana Universitária, permitindo que o time arriscasse lidar com um risco maior com a tentativa de mitigá-lo e trazer uma estabilidade maior para as entregas do projeto. </p>

## 3. Replanejamento Estratégico

<p align = "justify">No dia 26/10/2017 foi realizada uma reunião com o cliente do projeto e com alguns desenvolvedores representantes da Nuvem Cívica. Esta reunião foi extremamente importante para a tomada de decisões que prosseguiram no decorrer da Sprint. </p>

<p align = "justify">Foram identificadas mudanças de requisitos, tais como: Inserção de e-mail e senha para o cadastro e login de conselheiros - visando a adaptação do projeto a Nuvem Cívica -, Mudanças em campos e informações de cadastro, Dados novos a serem editados pelo conselheiro, Nova funcionalidades terem de ser implementadas na Nuvem Cívica para permitir o gerenciamento de conselheiros pelo presidente do CAE, Mudança no formato de campos do checkList, Limitações no agendamento de visitas - visando restringir o acesso do conselheiro a escolas para evitar visitar fora do domínio dele - e Sugestão dos desenvolvedores da Nuvem Cívica em não utilizar uma API auxiliar para realização de transações com a Nuvem Cívica. </p>

<p align = "justify">Desse modo, foram reescritas algumas tasks das histórias correntes na Sprint, para que o uso da API em Django, até então pouco utilizda pela equipe, fosse abolida das implementações atuais, além da diminuição do escopo de algumas US's que não poderiam ser concluídas devido alterações necessárias na Nuvem Cívica. </p>

<p align = "justify">Durante uma das reuniões diárias, foi identificado um risco de não término da <a href="https://github.com/fga-gpp-mds/2017.2-MerendaMais/issues/21">US04</a> devido ao seu tamanho e complexidade. Assim, após a reunião com os desenvolvedores da Nuvem Cívica somado ao conhecimento adquirido com eles sobre algumas estruturas da Nuvem Cívica - alvos das histórias da Sprint atual - foi possível particionar tal US em duas, na qual deu origem a <a href="https://github.com/fga-gpp-mds/2017.2-MerendaMais/issues/51">US08</a> e a <a href="https://github.com/fga-gpp-mds/2017.2-MerendaMais/issues/21">US04</a> propriamente dita, diminuindo sua pontuação de 21 para 13 pontos. </p>

<p align = "justify">A respeito da duração da Sprint, foi identificado um obstáculo que não permitiu com a equipe fosse reunida no dia 31/10/2017 para realizar o fechamento, como o de costume. Assim, foi decidido postergar o final da Sprint em 1 dia, levando as reunião de finalização ao dia 01/11/2017. </p>

## 4. Histórias da _Sprint_

### 4.1. Planejadas

---

<a href="https://github.com/fga-gpp-mds/2017.2-MerendaMais/issues/39"><b>US02</b></a> - Eu, como conselheiro, desejo visualizar as informações de uma escola para acessar seus relatórios e informações.

---

<a href="https://github.com/fga-gpp-mds/2017.2-MerendaMais/issues/21"><b>US04</b></a> - Eu, como conselheiro, desejo agendar uma visita à para realizar a fiscalização.

---

<a href="https://github.com/fga-gpp-mds/2017.2-MerendaMais/issues/72"><b>US07</b></a> - Eu, como presidente, desejo acessar a lista com todos os conselheiros relacionados ao meu CAE para saber quais deles devem ser gerenciados.

---

### 4.2. Dívidas Técnicas

---

<a href="https://github.com/fga-gpp-mds/2017.2-MerendaMais/issues/50"><b>TS08</b></a> - Eu, como desenvolvedor, desejo transferir o cadastro do usuário para Nuvem Cívica para que o Tribunal de Contas de União tenha um controle dos conselheiros cadastrados.

---