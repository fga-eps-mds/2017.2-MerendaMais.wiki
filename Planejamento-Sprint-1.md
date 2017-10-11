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

[2. Pareamento](#2-pareamento)

[3. Planejamento das Histórias](#3-planejamento-das-historias)

[4. Histórias da _Sprint_](#4-histórias-da-sprint)

-------

## 1. Papéis

**Scrum Master**: Igor Gabriel

**Product Owner**: Allan Nobre

## 2. Pareamento



## 3. Planejamento das Histórias

<p align = "justify"> O planejamento das histórias foi feito de acordo com os riscos relatados pela professora Carla e pelos monitores da disciplina durante a <i>Release</i> 1. Isso resultou em histórias relacionadas à refatoração do código de acordo com uma nova ferramenta, o <i>ESLINT</i>, assim como na criação de uma <i>Spike</i> para que a equipe possa ter uma introdução à realização de testes.</p>

## 4. Histórias da _Sprint_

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

**TS01** - Eu, como desenvolvedor, desejo refatorar a Tela de Cadastro, para aplicar a folha de estilo ao código.

**_Tasks_**:
-  Instalar a dependência no package.json (npm install);

-  Instalar o Plug-in no Atom: Linter-Eslint;

-  Código sem erros com a folha de estilo;

-  Criar o container referente a própria Tela;

-  Refatorar o Reducer (arquivo counselorReducer).

**Pontos**: 5  
**Responsáveis**: Miguel Alves

---

**TS02** - Eu, como desenvolvedor, desejo refatorar a Tela de Login, para aplicar a folha de estilo ao código.

**_Tasks_**:
- Instalar a dependência no package.json (npm install);

-  Instalar o Plug-in no Atom: Linter-Eslint;

- Código sem erros com a folha de estilo;

- Criar o container referente a própria Tela;

**Pontos**: 5  
**Responsáveis**: Gabriela Moraes e Kamilla Costa.

