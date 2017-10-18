Planejamento Sprint 1
==

**Número da Sprint**: 1

**Data de Início**: 11/10/2017

**Data de Término**: 17/10/2017

**Duração**: Uma semana

**Pontos Planejados**: 36

**Pontos Adicionais**: 5

**Pontos Totais**: 41

-------

[1. Papéis](#1-papéis)

[2. Planejamento das Histórias](#2-planejamento-das-historias)

[3. Histórias da _Sprint_](#3-histórias-da-sprint)

-------

## 1. Papéis

**Scrum Master**: Igor Gabriel

**Product Owner**: Allan Nobre

## 2. Planejamento das Histórias

<p align = "justify"> O planejamento foi feito com a priorização das histórias pelo <i>Product Owner</i>. Como foi observado que a <i>spike</i> para o estudo de testes, da <i>sprint</i> passada, não seria suficiente para criar uma base de conhecimento nos membros da equipe, decidiu-se priorizar mais uma <i>spike</i> de teste nessa <i>sprint</i> para tentar alavancar o conhecimento da equipe. Porém, observando os pontos negativos e sugestões de melhorias da retrospectiva da <i>sprint</i> passada, a equipe decidiu alocar mais recursos para essa <i>spike</i> de teste, o que culminou em um pareamento triplo. Além disso, a <i>Techinical Storie (TS)</i> que ficou como dívida para essa <i>sprint</i> também foi adicionada.</p>

<p align = "justify"> Os pareamentos para essa <i>sprint</i> foram decididos de acordo com o quadro de conhecimento, onde as duplas e o trio, foram definidos de acordo com o conhecimento das tecnologias, ou seja, quem estava com o conhecimento mais elevado em determinada tecnologia, que tinha relação com a história de usuário, em questão, era alocado com um pessoa que tinha um conhecimento mais baixo, afim de disseminar o conhecimento entre os membros da equipe.</p>

## 3. Histórias da _Sprint_

**US01** - Eu, como conselheiro, desejo pesquisar por escolas para saber quais posso escolher com o objetivo de sediar eventos.

**_Tasks_**:
- Criar a tela principal do aplicativo.
- Criar side bar.
- Criar tela para pesquisa de escola, com os campos idênticos ao do Protótipo de Alta Fidelidade.
- Realizar a comunicação com a API do django.
- Realizar a comunicação da API com a Nuvem.
- Não é possível realizar pesquisas com os dois campos em branco.
- Mostrar escolas filtrando por nome escrito.
- Mostrar escolas filtrando por município.
- Mostrar filtrando pelos dois.
- O Campo de município deve vir preenchido automaticamente com o do conselheiro, contudo ele pode alterar.

**Pontos**: 13  
**Responsáveis**: Roger, Penido.

---

**US03** - Eu, como conselheiro, desejo editar meus dados de perfil para manter minhas informações atualizadas.

**_Tasks_**:

- Fazer comunicação com a API do django, utilizando PUT.
- Ser capaz de editar o telefone, o email, o nome, ou todos.
- Receber os dados atualizados do conselheiro.

**Pontos**: 8  
**Responsáveis**: Maria Luiza, Allan Nobre

---

**S02** - Estudar quais são os tipos de teste realizados em React Native/Javascript e definir quais são viáveis de serem realizados no projeto.

**_Tasks_**:

- Conjunto de tipos de teste que podem ser realizados.
- Demonstrar como realizar os testes do tipo definido.
- Conversar com o Fábio, pra descobrir informações sobre os testes que ele está realizando.
- Descobrir como ver a cobertura dos testes do React Native (travis.yml do projeto do Fábio).

**Pontos**: 13  
**Responsáveis**: Miguel Alves, Lucas Lermen, Gabriela Moraes.

---

**TS06** - Eu, como desenvolvedor, desejo transformar o header do aplicativo em um component para que ele possa ser utilizado em outras telas.

- Refatorar o código do header em um arquivo separado e transformá-lo em um component.
- Definir props para mudanças dinâmicas em cada tela (organizar as props).
- Substituir o código pelo componente criado.


**Pontos**: 2  
**Responsáveis**: Kamilla, Hugo Alves.

---

**TS02** - Eu, como desenvolvedor, desejo refatorar a Tela de Login, para aplicar a folha de estilo ao código.

**_Tasks_**:
- Instalar a dependência no package.json (npm install);

-  Instalar o Plug-in no Atom: Linter-Eslint;

- Código sem erros com a folha de estilo;

- Criar o container referente a própria Tela;

**Pontos**: 5  
**Responsáveis**: Gabriela Moraes e Kamilla Costa.

