### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 28/08/2017 | 0.1.0 | Estrutura inicial do documento | Hugo Alves |
| 29/08/2017 | 0.2 | Introdução | Allan Nobre |
| 29/08/2017 | 0.3 | Plano de gerenciamento de mudanças | Allan Nobre |
| 29/08/2017 | 0.4 | Linha de base de custos | Allan Nobre |
| 29/08/2017 | 0.5 | Planos | Allan Nobre |
| 29/08/2017 | 0.6 | Manutenção da integridade das linhas de base | Igor Gabriel |
| 29/08/2017 | 0.7 | Ciclo de vida do projeto | Roger Lenke |
| 29/08/2017 | 0.8 | Linha de base do escopo | Hugo Alves |
| 29/08/2017 | 0.9 | Linha de base do cronograma | Hugo Alves |
| 29/08/2017 | 1.0 | Plano de Gerenciamento de Configurações | Hugo Alves |
| 31/08/2017 | 1.1 | Refatoração do Documento | Allan Nobre |
| 08/09/2017 | 1.2 | Refatorando Plano de Gerenciamento de Mudanças | Allan Nobre |

-----

[1. Introdução](#1-introdução)

[2. Ciclo de vida do projeto](#2-ciclo-de-vida-do-projeto)  

[3. Plano de gerenciamento de mudanças](#3-plano-de-gerenciamento-de-mudanças)  

[4. Manutenção da integridade das linhas de base de medição do desempenho](#4-manutenção-da-integridade-das-linhas-de-base-de-medição-do-desempenho)  

[5. Linhas de base](#5-linhas-de-base)  

* [5.1. Linha de base do Escopo](#51-linha-de-base-do-escopo)

* [5.2. Linha de base do Cronograma](#52-linha-de-base-do-cronograma)

* [5.3. Linha de base dos Custos](#53-linha-de-base-dos-custos)

[6. Planos de Gerenciamento](#6-planos-de-gerenciamento)

[7. Referências Bibliográficas](#7-referências-bibliográficas)

[8. Desenvolvimento do Documento](#8-desenvolvimento-do-documento)

-----  

### 1. Introdução
<p align = "justify">Este documento tem como objetivo apresentar o Plano de Gerenciamento do Projeto, definindo o ciclo de vida a ser utilizado e como ele será aplicado. Ele também define as linhas de base e como ocorrerá a integração do projeto. Por fim, apresenta os <i>links</i> para os planos de gerenciamento do projeto.</p>

### 2. Ciclo de vida do projeto  
<p align = "justify">Um ciclo de vida é definido pelo conjunto de fases que existem no decorrer de um projeto, desde o início até a sua finalização e possível entrega. O objetivo de definir um ciclo de vida é criar uma estrutura para o gerenciamento do projeto, independente de qual área de negócios este deseje atingir.</p>

Segundo o PMBok, qualquer projeto pode ser estruturado no seguinte ciclo de vida genérico:

* Início do projeto,
* Organização e preparação,
* Execução do trabalho do projeto, e
* Encerramento do projeto.  

<p align = "justify">Além desta visão de alto nível, este projeto fará uso de dois ciclos de vida diferentes em seu desenvolvimento: um ciclo de vida iterativo e incremental, que será seguido até o marco Release 1, e um ciclo de vida adaptativo, que será seguido até o marco Release 2.</p>

<p align = "justify">Um ciclo de vida iterativo e incremental é aquele onde as fases do projeto acabam por repetir as atividades deste. Dessa forma, cada ciclo desenvolve os entregáveis do projeto e os incrementa. Normalmente, durante uma iteração, executa atividades de todos os grupos de processo, e no fim de uma fase uma entrega será concluída. As iterações que seguirem podem incrementar a entrega anterior, e também podem criar novas entregas. Nesse tipo de ciclo de vida, o escopo do projeto é detalhado aos poucos, em cada iteração, a medida que o conhecimento da equipe se expande.</p>

<p align = "justify">Um ciclo de vida adaptativo tem como objetivo reagir muitas mudanças, propondo uma interação contínua com os interessados no projeto. Os ciclos de vida adaptativos também são iterativos e incrementais, porém as iterações são mais rápidas, possuindo tempo fixo.</p>

<p align = "justify">Neste ciclo de vida, o trabalho que será realizado no projeto é dividido em requisitos. Alguns destes requisitos serão escolhidos para serem desenvolvidos em cada iteração, levando em consideração quais destes possuem uma maior prioridade para os interessados no projeto. No fim de cada iteração, os requisitos desenvolvidos são analisados pelo cliente para que exista um feedback rápido sobre o que foi realizado.</p>

<p align = "justify">Estes dois ciclos de vida serão utilizados no desenvolvimento deste projeto em conjunto com as metodologias de desenvolvimento <i>Rational Unified Process</i> (RUP) e o <i>Scrum</i>.</p>

<p align = "justify">O RUP segue uma estrutura iterativa e incremental, que realiza várias disciplinas em cada iteração. Além disso, o RUP é dividido em fases, onde cada fase possui artefatos que indicam sua finalização. 
Já o <i>Scrum</i> é uma metodologia ágil (adaptativa), que tem como objetivo proporcionar a maior entrega de valor aos interessados no projeto em iterações fixas. Nesta metodologia, há um grande envolvimento do cliente, que tem o papel de escolher quais serão as funcionalidades entregues naquela iteração.</p>

<p align = "justify">A tabela abaixo descreve como serão mapeadas as fases do RUP e o uso do <i>Scrum</i> em relação ao ciclo de vida genérico descrito pelo RUP.</p>

| Fase do ciclo de vida genérico | Metodologia |
|:----:|:------:|
| Início do projeto | RUP (Iniciação) |
| Organização e preparação | RUP (Elaboração) |
| Execução do trabalho do projeto | RUP (Início da fase de Construção); <br> & <br> <i>Scrum</i>; |
| Encerramento do projeto | <i>Scrum</i>; |

### 3. Plano de gerenciamento de mudanças
<p align = "justify">O desenvolvimento do projeto acontecerá em duas etapas: a primeira baseada no RUP e a segunda baseada no <i>Scrum</i>. As mudanças serão tratadas nas duas etapas, contudo de formas diferentes.</p>

Segundo o <i>PMBOK</i>, existem, pelo menos, três tipos de mudanças:

* **Ação corretiva:** Ação com o intuito de corrigir erros da equipe, visando realinhar o projeto;
* **Ação preventiva:** Ação tomada para reduzir a probabilidade de que um risco ocorra;
* **Reparo de defeito:** Busca consertar algum defeito no projeto ou no produto final.

Na primeira etapa, as mudanças seguirão o seguinte processo:


<p align = "justify">Após uma mudança ser identificada, esta será avaliada pela equipe de gerência do projeto (GPP), de modo a verificar os impactos causados e quais artefatos e etapas serão afetados. Caso esta mudança seja viável, ela será aplicada ao projeto, de modo que todas as alterações necessárias - documentos, artefatos, código - sejam efetuadas, evitando a existência de versões desatualizadas no projeto. Contudo, se a mudança for inviável, esta passará por uma tentativa de negociação para que se torne aplicável, porém, caso isso não seja acordado possível, ela será rejeitada.</p>

<p align = "justify">Já na segunda etapa as mudanças podem ser identificadas e tratadas em qualquer momento do desenvolvimento do projeto, onde serão negociadas com o cliente através do <i>Product Owner</i>, que faz parte da equipe ágil (GPP e MDS), buscando o melhor acordo de implementação possível para a alteração desejada.</p>

### 4. Manutenção da integridade das linhas de base de medição do desempenho

<p align = "justify">As medidas são estabelecidas a fim de garantir que as linhas de base do projeto estejam consistentes e alinhadas ao objetivo, sendo bem administradas durante a execução do projeto. Consequentemente, o escopo deve ser sempre validado com o cliente, de modo que qualquer mudança necessitará de sua aprovação, para garantir assim que o projeto esteja de acordo com as expectativas. O custo será administrado através de medições em planilhas contendo o custo de cada atividade realizada e o cálculo do valor agregado daquela atividade. O tempo será medido através de planilhas de horas em que cada integrante da equipe, tanto da equipe de gerenciamento quanto de desenvolvimento, é responsável por registrar o tempo de início e tempo de término ao se realizar uma atividade relacionada ao projeto.

### 5. Linhas de base
<p align = "justify">Linha de base / Baseline é a versão aprovada de um produto de trabalho que só pode ser alterada através de procedimentos formais de controle de mudança e é usada como uma base de comparação.</p>

<p align = "justify">As linhas de base do projeto estão descritas nos seus respectivos Planos de Gerenciamento criados externos a este documento.</p>

 * #### 5.1. Linha de base do Escopo
<p align = "justify">A linha de base do escopo é a versão aprovada de uma especificação de escopo do projeto, de uma <a href="https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Estrutura-Anal%C3%ADtica-do-Projeto">estrutura analítica do projeto (EAP)</a> e seu dicionário da EAP associado, que só pode ser mudada através de procedimentos de controle formais, e é usada como uma base de comparação.</p>

 * #### 5.2. Linha de base do Cronograma
<p align = "justify">Linha de base do cronograma é a versão aprovada de um modelo de cronograma que pode ser mudado somente mediante procedimentos de controle formais, e é usada como uma base para comparação com os resultados reais. É aceita e aprovada pelas partes interessadas apropriadas como a linha de base do cronograma com datas de início e datas de término da linha de base.</p>
 
<p align = "justify">Durante o monitoramento e controle, as datas aprovadas da linha de base são comparadas com as datas reais de início e fim para determinar a ocorrência de variações.</p>

 * #### 5.3. Linha de base dos Custos
<p align = "justify">A linha de base dos custos é a versão aprovada do orçamento do projeto referenciado no tempo, excluindo quaisquer reservas de gerenciamento, que só pode ser mudada através de procedimentos formais de controle de mudanças e usada como base para comparação com os resultados reais. É desenvolvida como um somatório dos orçamentos aprovados para as várias atividades do cronograma.</p>

<p align = "justify">Ela está resumida no <a href="https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Termo-de-Abertura-do-Projeto">Termo de Abertura do Projeto</a>, onde o orçamento é definido através de uma estimativa baseada em horas de trabalho por semana, além de aquisições de equipamentos.</p>

### 6. Planos de Gerenciamento
Os planos dentro deste documento foram feitos separadamente nos artefatos abaixo:

 * [Plano de Gerenciamento de Aquisições](https://github.com/fga-gpp-mds/2017.2-MerendaMais/wiki/Plano-de-Gerenciamento-de-Aquisi%C3%A7%C3%B5es)
 * [Plano de Gerenciamento de Comunicação](https://github.com/fga-gpp-mds/2017.2-MerendaMais/wiki/Plano-de-Gerenciamento-de-Comunica%C3%A7%C3%A3o)
 * [Plano de Gerenciamento de Configuração de _Software_](https://github.com/fga-gpp-mds/2017.2-MerendaMais/wiki/Plano-de-Gerenciamento-e-Configura%C3%A7%C3%A3o-de-Software)
 * [Plano de Gerenciamento de Cronograma](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Plano-de-Gerenciamento-de-Cronograma)
 * [Plano de Gerenciamento de Custo](https://github.com/fga-gpp-mds/2017.2-MerendaMais/wiki/Plano-de-Gerenciamento-de-Custos)
 * [Plano de Gerenciamento de Escopo](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Plano-de-Gerenciamento-de-Escopo)
 * [Plano de Gerenciamento do Projeto](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Plano-de-Gerenciamento-do-Projeto)
 * [Plano de Gerenciamento de Qualidade](https://github.com/fga-gpp-mds/2017.2-MerendaMais/wiki/Plano-de-Gerenciamento-de-Qualidade)
 * [Plano de Gerenciamento de Recursos Humanos](https://github.com/fga-gpp-mds/2017.2-MerendaMais/wiki/Plano-de-Gerenciamento-de-Recursos-Humanos)
 * [Plano de Gerenciamento de Risco](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Plano-de-Gerenciamento-de-Risco)
 * [Plano de Gerenciamento de Partes Interessadas](https://github.com/fga-gpp-mds/2017.2-MerendaMais/wiki/Plano-de-Gerenciamento-das-Partes-Interessadas)
### 7. Referências Bibliográficas

>PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

### 8. Desenvolvimento do Documento

[Link para o documento no drive](https://docs.google.com/document/d/1989Rf2PMhJplnE2a2gW8ElEdDzIQq7sYtzp9YPjeN84/edit?usp=sharing)