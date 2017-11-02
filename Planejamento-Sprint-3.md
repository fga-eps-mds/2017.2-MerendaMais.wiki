**Número da Sprint**: 3

**Data de Início**: 25/10/2017

**Data de Término**: 01/10/2017*

**Duração**: Uma semana e Um dia*

**Pontos Planejados**: 39*

**Pontos Adicionados**: 13

-------

[1. Papéis](#1-papéis)

[2. Planejamento das Histórias](#2-planejamento-das-historias)

[3. Replanejamento Estratégico](#3-replanejamento-estratégico)

[4. Histórias da _Sprint_](#4-histórias-da-sprint)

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


## 4. Histórias da _Sprint_

**TS07** - Eu, como desenvolvedor, desejo validar os campos de entrada do aplicativo para impedir erros de entrada.

**_Tasks_**:
- Não permitir a entrada de campos que estejam em formatos incorretos.
- Informar ao usuário que o campo está incorreto e indicar o formato correto.

**Pontos**: 8
**Responsáveis**: Lucas Lermen e Kamilla Costa.

---

**TS08** - Eu, como desenvolvedor, desejo transferir o cadastro do usuário para Nuvem Cívica para que o Tribunal de Contas de União tenha um controle dos conselheiros cadastrados.

**_Tasks_**:

- Estudar como o usuário é tratado na Nuvem Cívica;
- Cadastrar usuários na Nuvem Cívica pelo login do aplicativo;
- Verificar se há a necessidade de passar o usuário pela API;
- Verificar como ficam os atributos extras na Nuvem Cívica (CAE, CAE_Type, Presidente/Conselheiro, etc), observando a estrutura de perfil;
- Modificar a estrutura do React para utilizar a Nuvem ao invés da API (Registro, Login, Editar Dados);

**Pontos**: 13
**Responsáveis**: Allan Nobre e Lucas Penido.

---

**US05** - Eu, como conselheiro, desejo preencher a checklist de estoque de alimentos para que os relatórios da fiscalização possam ser gerados posteriormente.

**_Tasks_**:

- Criar tela da checklist;
- Criar cada pergunta da checklist e suas possívels opções (sim e não);
- Escolher melhor forma de armazenar a resposta na store;
- Indicar quantas telas/perguntas faltam para finalizar aquela checklist.
- Criar campo opcional de informações extras para a checklist.

**Pontos**: 8
**Responsáveis**: Maria Luiza e Hugo Alves.

---

**TS09** - Eu, como desenvolvedor, desejo testar as actions não assíncronas do código para garantir que elas estão livres de erros.

**_Tasks_**:

- Arquivo de actions totalmente testado.

**Pontos**: 3
**Responsáveis**: Roger Lenke e Miguel Alves.

---

**TS10** - Eu, como desenvolvedor, desejo testar o reducer do conselheiro para garantir que ele está livre de erros.

**_Tasks_**:

- Reducer totalmente testado.

**Pontos**: 3
**Responsáveis**: Miguel Alves.

---

**TS11** - Eu, como desenvolvedor, desejo testar a tela de cadastro para garantir que ela está livre de erros.

**_Tasks_**:

- Tela de Cadastro totalmente testado.

**Pontos**: 5
**Responsáveis**: Gabriela Moraes e Igor Gabriel.

---