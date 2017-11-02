**Número da Sprint**: 2

**Data de Início**: 18/10/2017

**Data de Término**: 24/10/2017

**Duração**: Uma semana

**Pontos Planejados**: 40


-------

[1. Papéis](#1-papéis)

[2. Planejamento das Histórias](#2-planejamento-das-historias)

[3. Histórias da _Sprint_](#3-histórias-da-sprint)

-------

## 1. Papéis

**Scrum Master**: Roger Lenke

**Product Owner**: Allan Nobre


## 2. Planejamento das Histórias

<p align = "justify">O planejamento foi feito com a priorização das histórias pelo product owner. Com o sucesso da spike de testes, a equipe resolveu transformar os testes que não foram realizados nas sprints anteriores em histórias técnicas a serem realizadas nessa sprint. Como boa parte das histórias está relacionada a realização de testes, os membros da equipe sugeriram que a equipe planejasse mais pontos do que o velocity da sprint anterior indicava. </p>
    
<p align = "justify">Também foram planejadas mudanças essenciais para fazer a comunicação com a Nuvem Cívica, como a transferência do usuário, anteriormente cadastrado na API Django, para a Nuvem . Isto serve como preparação para o desenvolvimento de funcionalidades subsequentes, como a realização de um agendamento. </p>



## 3. Histórias da _Sprint_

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