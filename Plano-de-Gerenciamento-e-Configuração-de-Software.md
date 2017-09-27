**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 12/08/2017 | 0.1 | Introdução. | Igor Gabriel |
| 12/08/2017 | 0.2 | Políticas. | Igor Gabriel |
| 10/09/2017 | 0.3 | Item de Configuração. | Allan Nobre |
| 10/09/2017 | 0.4 | Uso das Issues. | Roger Lenke |
| 10/09/2017 | 0.5 | Deployment. | Allan Nobre, Roger Lenke |

-----

[1. Introdução](#1-introdução)

[2. Item de Configuração](#2-item-de-configura%C3%A7%C3%A3o)

[3. Ferramentas](#3-ferramentas)  

&nbsp;&nbsp;[3.1. Circle CI - Integração Contínua](#31-circle-ci---integra%C3%A7%C3%A3o-cont%C3%ADnua)  

&nbsp;&nbsp;[3.2. Git / GitHub - Versionamento](#32-git--github---versionamento)

[4. Políticas](#4-políticas)  

&nbsp;&nbsp;[4.1. Repositório do projeto](#4.1-repositório-do-projeto)  

&nbsp;&nbsp;[4.2. Política de branches](#42-pol%C3%ADtica-de-branches)

&nbsp;&nbsp;[4.3. Política de Commits](#43-pol%C3%ADtica-de-commits)

&nbsp;&nbsp;[4.4. Política de aprovação do código](#44-pol%C3%ADtica-de-aprova%C3%A7%C3%A3o-do-c%C3%B3digo)

&nbsp;&nbsp;[4.5. Uso das Issues](#45-uso-das-issues)

[5. Deployment](#5-deployment)

[6. Referências](#6-referências)

---

## 1. Introdução

<p align = "justify">Neste documento, será descrito o planejamento dos principais itens relevantes em relação a Gerência de Configuração do Projeto, com o objetivo de apresentar as ferramentas utilizadas na configuração do projeto além dos padrões de organização e nomenclatura a serem utilizados.

## 2. Item de Configuração

<p align = "justify">Um item de configuração é um artefato produzido no projeto que necessite de gerenciamento (itSMF, 2002). Portanto, para determinar quais ferramentas serão utilizadas e métodos de versionamento, determina-se quais serão os artefatos que se tornarão itens de configuração. Para o contexto deste projeto, serão considerados dois principais itens de configuração a serem mantidos:

- **Documentos:** Arquivos em texto contendo planejamentos, relatórios de reunião, descrição do produto e projeto e outros semelhantes.
- **Código:** É um dos artefatos resultantes da execução do projeto, sendo composto por um conjunto de arquivos texto, que conterá o código de uma ou mais linguagens de programação, HTML ou CSS.

## 3. Ferramentas

| **Ferramenta** | **Versão** | **Descrição** |
| --- | --- | --- |
| Circle CI | 2.0 | Serviço de Integração Contínua conectado ao repositório. |
| Git / GitHub | -- | Sistema de versionamento em nuvem. |
| ZenHub | -- | Ferramenta para controle e distribuição de issues/histórias/épicos. |
| Python | 3.5.2 | Linguagem de programação utilizada como base para o back-end do projeto. |
| Django | 1.10.6 | Framework para o desenvolvimento de aplicações web. |
| Flake 8 | 3.4.1 | Ferramenta de análise estática de código do back-end do projeto. |
| Atom | 1.19 | Editor de Texto. |
| React Native | 0.48 | Ferramenta utilizada para desenvolver aplicativos mobile híbridos utilizando apenas Javascript. |
| Node Js | 6.11.3 | Plataforma para desenvolvimento de aplicações baseadas em rede utilizando JavaScript. |
| Expo | -- | Ferramenta para deploy. |

### 3.1. _Circle CI_ - Integração Contínua

<p align = "justify">O <i>Circle CI</i> é uma ferramenta de integração contínua. A integração contínua tem o papel de integrar pedaços pequenos de código com frequência, em oposição a integrar um grandes mudanças no fim do desenvolvimento.

<p align = "justify">O objetivo do <i>Circle CI</i> é testar e <i>buildar</i> as mudanças feitas no código de maneira automática, provendo <i>feedback</i> instantâneo de maneira a informar os desenvolvedores se as mudanças foram feitas com sucesso.

### 3.2. Git / GitHub - Versionamento

<p align = "justify">O git é uma ferramenta de controle de versão distribuído, possuindo forte suporte para desenvolvimento não-linear. O <i>Github</i> é uma ferramenta que hospeda as versões do <i>software</i>, utilizando o git, na <i>web</i> os repositórios <i>Git</i>, e também pode ser utilizada como ferramenta de gerenciamento de projetos.

## 4. Políticas
### 4.1. Repositório do projeto

<p align = "justify">Existirão dois repositórios do projeto: o repositório [NOME DO REPOSITÓRIO], que será usado para o desenvolvimento do <i>backend</i> do projeto, e o repositório [NOME DO REPOSITÓRIO], que será utilizado para o <i>front end</i> do projeto. Ambos os repositórios seguirão as mesmas políticas.

### 4.2. Política de branches

<p align = "justify">Cada repositório possuirá duas <i>branches</i> principais, a <i>branch master</i> e a <i>branch</i> de desenvolvimento <i>(devel)</i>. Para o desenvolvimento de cada caso de uso ou <i>user story</i> será necessário criar uma <i>branch</i> auxiliar com seu respectivo nome. O desenvolvedor não será autorizado a dar <i>commits</i> nas <i>branches master e devel.</i>

<p align = "justify">Cada caso de uso ou <i>user story</i> finalizado deverá ser integrado primeiramente na <i>branch devel</i>, em que seu ponto principal é organizar todos os conflitos de <i>merge</i>, e ao final, a funcionalidade deve ser integrada à <i>branch master</i> através do <i>pull request</i>, onde a qualidade do código será analisada.

Para nomeação de <i>branch</i> deve ser seguida a seguinte nomenclatura:

- Em inglês, com todas as letras iniciais maiúsculas.
- UC &lt;Numeração&gt; - &lt;Nome do Caso de Uso&gt;, para o RUP, ou US &lt;Numeração&gt; - &lt;Nome da História de usuário&gt;, para o ágil.
- Exemplo: &quot;UC01-Keep User&quot;, &quot;US01-Keep User&quot;.

<p align = "justify">Os casos de uso e as histórias de usuário serão mapeados para <i>Issues</i> na ferramenta <i>Github</i>. As <i>Issues</i> terão um sistema de <i>tags</i>, que será explicado no tópico 4.5.

### 4.3. Política de Commits

<p align = "justify">Os <i>commits</i> devem ser atômicos, representando uma característica da funcionalidade ou parte dela. A mensagem deve descrever o que foi produzido sucintamente, de forma resumida e em inglês. Além disso, os <i>commits</i> devem indicar o ID da <i>issue</i> correspondente ao caso de uso ou história de usuário que está sendo desenvolvida, no seguinte formato:

#&lt;ID da issue&gt; - &lt;Texto com a primeira letra sentença maiúscula, verbo em _ing_, terminando com ponto final. &gt;.

**Exemplo** : &quot;#9 - Creating makefile.&quot;

### 4.4. Política de aprovação do código

<p align = "justify">O código será aprovado se for funcional e se seguir todas as especificações da folha de estilo. Todas as funcionalidades desenvolvidas nas <i>branches</i> que estejam finalizadas devem ser integradas à <i>branch devel</i>. Quando a funcionalidade integrada à <i>devel</i> estiver estável e testada, deverá ser realizado um <i>pull request</i> para  <i>branch master</i>. O <i>label</i> do <i>pull request</i> deve ser igual ao nome do caso de uso desenvolvido (na metodologia tradicional) ou igual à história de usuário desenvolvida (na metodologia ágil).

<p align = "justify">A equipe de gerência ficará responsável por revisar cada um dos <i>pull requests</i> e integrar na <i>branch master</i> (na metodologia tradicional), enquanto na metodologia ágil essa tarefa será de responsabilidade do <i>Scrum master da Sprint</i>. Caso as especificações definidas não tenham sido atendidas o <i>pull request</i> deverá ser recusado.

### 4.5. Uso das _Issues_

<p align = "justify">As <i>issues</i> serão utilizadas no projeto de maneira a mapear os casos de uso e histórias de usuário desenvolvidas. Desta forma, será possível mapear cada <i>commit</i> para a respectiva <i>issue</i>, mantendo o rastreamento do código para com os requisitos do projeto.

<p align = "justify">Cada <i>issue</i> terá uma <i>label</i>, que tem como objetivo indicar a natureza da história ou do caso de uso. As <i>labels</i> possíveis serão as seguintes:

- **Casos de uso:** Utilizado para as issues que representam casos de uso.

- **História de usuário:** Utilizado para as issues que representam histórias de usuário.

- **Refactoring:** Utilizado para issues que representam refatoração do código.

- **Critical:** Utilizado para issues que representam o desenvolvimento ou uma correção crítica.

## 5. _Deployment_

 <p align = "justify">Para o <i>deploy</i>, será utilizado o <i>Expo</i> em conjunto com o <i>Circle CI</i>. Projetos que utilizam <i>Expo</i> podem ser construídos sem o uso de código nativo, e sem a utilização de IDE&#39;s como o <i>Android Studio</i> e o <i>XDE Code</i>.

## 6. Referências

itSMF. International: IT Service Management, an introduction. London: Van Haren Publishing, 2002. RSC. Rational Software Corporation. Templates em HTML. 2001. Acessado em: 24 de Março de 2017. Disponível em: [http://www.funpar.ufpr.br:8080/rup/webtmpl/index.htm](http://www.funpar.ufpr.br:8080/rup/webtmpl/index.htm).