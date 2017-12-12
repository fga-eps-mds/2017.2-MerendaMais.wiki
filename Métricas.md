### 1. Indicadores

<p align = "justify">Na fase de definição apresentada no primeiro relatório, houveram algumas deficiências relacionadas à definição dos indicadores para a coleta de métricas de código. Isso aconteceu porque a linguagem de programação utilizada no projeto é extremamente nova, e não dispõe de muitas ferramentas para a medição. Apesar disso, algumas ferramentas sofreram atualizações recentes, de maneira que a ferramenta para a coleta das métricas de qualidade de código utilizada foi o Sonar, juntamente com o plugin SonarJS.</p>
<p align = "justify">Apesar de ter uma ferramenta definida, a equipe ainda encontrou dificuldades para encontrar os indicadores das métricas. Segundo Kostanjevec e Pušnik (2017), a maior parte das ferramentas e indicadores que são citadas no contexto geral de qualidade de software são, na realidade, retiradas do paradigma orientado a objetos, e não são completamente aplicáveis para um projeto feito em Javascript. </p>
<p align = "justify">Mesmo assim, a equipe decidiu utilizar o trabalho da empresa Aivosto, que define valores de complexidade ciclomática por método para Javascript, assim como o seu risco associado.</p>


|Complexidade Ciclomática | Tipo de método | Risco |
|:--:|:--:|:--:|
|1-4|Procedimento simples|Baixo|
|5-10|Procedimento bem estruturado e estável|Baixo|
|11-20|Procedimento um pouco mais complexo|Moderado|
|21-50|Procedimento complexo, alarmante|Alto|
|50>|Método instável, extremamente sujeito a erros|Muito Alto|

### 2. Resultados

#### 2.1 Sprint 0

##### 2.1.1 LOC por método

<p align = "justify">Nesta Sprint, a quantidade de linhas de código (sem comentários e espaços, somente código escrito) foi de 1054, e a quantidade de funções no código foi de 71. Assim, a LOC por método é de aproximadamente 15 linhas (14.84).

##### 2.1.2 Complexidade Ciclomática
<p align = "justify">Ao coletar a Complexidade Ciclomática da Sprint 0, obteve-se o total 83, o qual está distribuída em 14 arquivos, sendo que tem-se desde arquivos com 0, até arquivo com 17.

[[Imagens/cc_0.png]]

##### 2.1.3 CLOC
<p align = "justify">Na Sprint 0 o total de linhas analisadas foi de 1206  sendo que deste total 6 linhas eram de comentário. Com isso podemos obter uma média de 201 linhas a cada linha de comentário presente no código.

##### 2.1.4 Nível de Conhecimento

<p align = "justify">As disciplinas de Gestão de Projetos e Portfólios (GPP) e Métodos de Desenvolvimento de Software (MDS), são divididas em dois marcos: Release 1 e Release 2. Na primeira fase, é seguida  a metodologia tradicional (Rational Unified Process - RUP), já na segunda fase, a metodologia ágil. A análise dos dados foram feitas somente na Release 2.
Ao final da  Release 1 os membros da equipe classificaram o nível de conhecimento que possuíam em relação às tecnologias utilizadas no projeto, conforme o quadro abaixo:

[[Imagens/knowledge_0.png]]

É possível observar que alguns membros, no início da sprint, estavam com um nível de conhecimento ruim em algumas tecnologias como React, Redux, Nuvem Cívica (que é uma espécie de API do TCU) e Django, além disso é possível observar que na tecnologia Testes em React  nenhum dos membros possuem conhecimento sobre ela.
Ao final da Sprint 0, por conta do pareamento fica evidente que houve uma transmissão de conhecimento entre os membros, aumentando o conhecimento dos membros em certas tecnologias como, React e Redux, de acordo com o quadro abaixo:

[[Imagens/knowledge_rup.png]]

##### 2.1.5 Variabilidade de pontos de história

Para essa Sprint foi identificado:



| História        | S01 | TS01 | TS02* | TS03 | TS04 | TS05 |
| --------------- | :--:| :--: | :---: | :--: | :--: | :--: | 
| Pontuação       |  13 |   5  |   5   |   5  |   5  |   5  |
| Total Planejado |                   38            	    |
| Total Concluído |                   33                    |

*: História não concluída

##### 2.1.6 Burndown

<p align = "justify">No planejamento da equipe na sprint 0, foi planejado 38 pontos, e foram concluídos 33 pontos ao longo da sprint, a equipe se mostra produtiva na entrega dos pontos somente na data de encerramento da sprint.

[[Imagens/burndown_0.png]]

##### 2.1.7 Cobertura de Testes automatizados

<p align = "justify">Na sprint 0, a porcentagem de linhas de código cobertas por testes foi de 42%, distribuídas em 14 arquivos, os quais 7 continham cobertura abaixo de 50%.
    
[[Imagens/coverage_0.png]]

##### 2.1.8 Tempo de ciclo para concluir uma Tarefa

Os dados dessa Sprint foram:

| Tarefa        | Tempo em Execução (Dias) |
| --------------- | :--: | 
| S01 | 6 |
| TS01 | 4 |
| TS02 | 6 |
| TS03 | 5 |
| TS04 | 7 |
| TS05 | 7 |

<p align = "justify">Observa-se que algumas atividades levam muitos dias, devido ao fato de que nesse cálculo de tempo em execução é levado em conta o tempo em que a atividade fica em espera para ser avaliada e aceita ou recusada no Pull Request aberto ao ser pré-concluída.</p>

##### 2.1.9 Funcionalidade Testadas e Entregues
<p align = "justify">A sprint 0 do projeto não tinha entrega de funcionalidades, portanto, a porcentagem de funcionalidades entregues e testadas é 0%.</p>

##### 2.1.10 Conclusão da Sprint

<p align = "justify">A complexidade ciclomática na sprint 0 está moderada em três arquivos, o que indica que as histórias de refatoração realizadas pela equipe não foram efetivas neste ponto.
<p align = "justify">A equipe deve dar atenção maior nas refatorações futuras para estes arquivos, já que eles já iniciam a fase ágil num estado de atenção quanto a esta métrica. 
<p align = "justify">Com base no quadro de conhecimento é constatado que a equipe não sabe como realizar testes automatizados, já que apenas um membro possui um conhecimento dessa tecnologia, e ela ainda é rasa.
<p align = "justify">A equipe de MDS não tem conhecimento sobre a tecnologia Django. Todo o conhecimento da tecnologia está concentrado nos integrantes de GPP. Em contrapartida, todos o conhecimento do Redux, vital para a arquitetura do projeto, está concentrado nos integrantes de MDS, assim como o conhecimento sobre React, o que indica uma integração ruim na equipe e a não-efetividade de pareamentos.
<p align = "justify">A equipe deve aumentar a efetividade dos pareamentos, para que o conhecimento entre os membros  seja nivelado.
<p align = "justify">Outra atitude necessária é realizar um estudo mais focado em testes. Como os testes são vitais para a manutenibilidade do código, foi recomendada a realização de uma nova spike de testes, para que a equipe possa, de fato, aprender como essa tecnologia funciona.
<p align = "justify">O Burndown indica que a equipe é incapaz de entregar histórias durante a equipe, o que torna difícil a análise do progresso durante a sprint. A equipe de medição tomou este fato como reflexo do baixo entendimento da linguagem, indicado pelo quadro de conhecimento, que muitos membros tem em relação a linguagem, a arquitetura e aos testes. Para melhorar este ponto, a sugestão é utilizar os pareamentos para que o conhecimento da linguagem aumente, de maneira a acelerar a conclusão das histórias.
<p align = "justify">Da mesma maneira que foi evidenciado pelo quadro de conhecimento, a cobertura de testes mostra que a equipe de projeto não sabe testar. A sugestão relacionada a esta métrica é a mesma relacionada ao quadro de conhecimento no âmbito de testes.
<p align = "justify">A métrica mostra que não existem funcionalidades entregues e testadas na sprint 0. Por conta da transição entre as metodologias, e também por conta da maneira como funciona a disciplina de GPP/MDS, era esperado que a métrica assumisse este valor. Por conta disso, não foram realizadas sugestões.
<p align = "justify">Observando os valores para métricas de comentários é importante destacar que os comentários concentram-se em apenas 3 arquivos, logo há necessidade de maior número de comentários bem como melhor distribuí-los.

#### 2.2 Sprint 1

##### 2.2.1 LOC por método

<p align = "justify">Nesta Sprint, a quantidade de linhas de código (sem comentários e espaços, somente código escrito) foi de 1527, e a quantidade de funções no código foi de 112. Assim, a LOC por método é de aproximadamente 14 linhas (13.63).
    
##### 2.2.2 Complexidade Ciclomática

<p align = "justify">Na Sprint 1, a Complexidade Ciclomática, foi no total 127, sendo distribuído em 22 arquivos, tendo arquivos com complexidades de 0 a 22.
    
[[Imagens/cc_1.png]]

##### 2.2.3 CLOC

<p align = "justify">Na Sprint 1 o total de linhas analisadas foi de 1527 sendo que deste total 5 linhas eram de comentário. Com isso podemos obter uma média de 305 linhas a cada linha de comentário presente no código.

##### 2.2.4 Nível de Conhecimento

<p align = "justify">Na Sprint 1, houve um aumento de conhecimento sobre testes entre alguns dos membros, assim como a Nuvem Cívica. Além disso, praticamente todos os membros da equipe ficaram com uma classificação - Maneiro! -  em git. Porém boa parte da equipe, principalmente de MDS, continua ruim em relação a Django. Assim como na tecnologia de Nuvem Cívica, pois praticamente metade da equipe continua com o conhecimento bem ruim.

[[Imagens/knowledge_1.png]]

Quadro de conhecimento ao final da Sprint 1

##### 2.2.5 Variabilidade de pontos de história

Para essa Sprint foi identificado:


| História        | US01 | US03 | S02 | TS06 | TS02|
| --------------- | :--:| :--: | :---: | :--: | :--: | 
| Pontuação       |  13 |   8  |   13   |   2  |   5 |
| Total Planejado |                   41            	    |
| Total Concluído |                   41                    |


##### 2.2.6 Burndown

<p align = "justify">Com o planejamento de 36 pontos para a sprint a equipe conseguiu entregar todos eles, pela segunda sprint seguida a equipe de desenvolvimento entrega dos pontos planejados só aconteceu ao final da sprint.

[[Imagens/burndown_1.png]]


##### 2.2.7 Cobertura de Testes automatizados

<p align = "justify">Na sprint 1, a porcentagem de linhas de código cobertas por testes aumentou para 44.6%, distribuída em 21 arquivos. No entanto, 10 tiveram cobertura abaixo de 50%.

[[Imagens/coverage_1.png]]

##### 2.2.8 Tempo de ciclo para concluir uma Tarefa

Os dados dessa Sprint foram:

| Tarefa        | Tempo em Execução (Dias) |
| --------------- | :--: | 
| S02 | 5 |
| US01 | 7 |
| US03 | 8 |
| TS06 | 9 |
| *TS02 | 9 |
\* Dívida técnica

<p align = "justify">Observa-se que algumas atividades levam muitos dias, devido ao fato de que nesse cálculo de tempo em execução é levado em conta o tempo em que a atividade fica em espera para ser avaliada e aceita ou recusada no Pull Request aberto ao ser pré-concluída.</p>


##### 2.2.9 Funcionalidade Testadas e Entregues
	
<p align = "justify">Na Sprint 1 do projeto, existiram duas entregas de funcionalidade. Nenhuma delas foi testada. Portanto, a porcentagem de funcionalidades entregues e testadas é 0%.
    
|Histórias Planejadas|Status|Testada|
|:--:|:--:|:--:|
|US01|Entregue|X|
|US03|Entregue|X|

##### 2.2.10 Conclusão da Sprint

<p align = "justify">Em relação a sprint anterior houve um aumento da complexidade nos arquivos que estavam moderados, o que indica que a equipe de desenvolvimento não foi capaz de realizar a refatoração com sucesso, de maneira que um dos arquivos passa a ser considerado de alto risco no código. A sugestão dada foi a de que a equipe dê mais atenção a este arquivo, já que foi comunicado que ele ainda passaria por diversas modificações nas sprints seguintes, e representaria um grande risco a um dos objetivos de medição que é a manutenibilidade do código.
<p align = "justify">O quadro de conhecimento evidencia uma melhora relacionada a nuvem cívica, o que indica que a equipe se esforçou para que essa tecnologia fosse melhor compreendida. Também existiu uma melhora significativa no conhecimento relacionado a testes. Porém, ainda existem membros que tem dificuldade com a realização dos testes, que, como dito anteriormente, são vitais para que o objetivo de medição relacionado a manutenibilidade e qualidade. Além disso, o mesmo problema da sprint anterior permanece no âmbito da concentração de conhecimento nos membros de GPP, com relação ao Django, e nos membros de MDS, com relação ao React. Por isso, deve-se utilizar os pareamentos de maneira mais efetiva, mesclando os membros de GPP e MDS para que todos sejam integrados e para que o conhecimento seja nivelado.
<p align = "justify">Na sprint anterior, acreditava-se que o burndown ruim fosse reflexo da falta de conhecimento da equipe em relação a tecnologia. No entanto, isso não se mostrou verdade, já que a melhora no conhecimento não causou uma melhora no burndown. Como o burndown é uma medida de progresso, a equipe de medição identificou que a causa da medida ruim era a pontuação das histórias, que estavam grandes demais para serem realizadas de uma vez. Portanto, a equipe deve quebrar histórias grandes em histórias menores para que seja possível realizar a entrega de pontos ao longo de toda a sprint .
<p align = "justify">A cobertura de testes aumentou, o que, aliado ao quadro de conhecimento, evidencia que a equipe trabalhou para que a tecnologia utilizada nos testes fosse compreendida. No entanto, é possível que existem muitos arquivos pouco testados, o que é refletido na alta complexidade ciclomática dos mesmos.
<p align = "justify">Para que essa métrica em específico possa ser melhorada é necessário  pareamentos de pessoas que tinham conhecimento sobre testes, com pessoas que não tinham conhecimento de testes, para que toda a equipe tenha esse conhecimento e esteja nivelada. Outro aspecto tratado foi a testagem do código antigo, já que, agora, a equipe possui-a algum conhecimento para realizar essa atividade.
<p align = "justify">A porcentagem de funcionalidades entregues e testadas nessa sprint é de 0%, porém, diferente da sprint anterior, houve uma entrega de funcionalidade nesta sprint. Isso é extremamente nocivo para o projeto, uma vez que os testes são necessários para manter a qualidade do código. Por conta disso, para a equipe de projeto deve priorizar os teste na próxima sprint.
<p align = "justify">Nessa sprint os valores para métricas de comentários tiveram queda e continuam sendo encontrados apenas em poucos arquivos, logo é importante reiterar a necessidade de comentar.

#### 2.3 Sprint 2
##### 2.3.1 LOC por método

<p align = "justify">Nesta Sprint, a quantidade de linhas de código (sem comentários e espaços, somente código escrito) foi de 2244, e a quantidade de funções no código foi de 155. Assim, a LOC por método é de aproximadamente 14 linhas (14.47).

##### 2.3.2 Complexidade Ciclomática
<p align = "justify">A Complexidade Ciclomática coletada da Sprint 2, totalizou 220, sendo este 30 arquivos, o qual é possível encontrar a complexidade de 0 a 65 nos arquivos.

[[Imagens/cc_2.png]]

##### 2.3.3 CLOC
<p align = "justify">Na Sprint 2 o total de linhas analisadas foi de 2669 sendo que deste total 91 linhas eram de comentário. Com isso podemos obter uma média de 29 linhas a cada linha de comentário presente no código.

##### 2.3.4 Nível de Conhecimento
<p align = "justify">Nessa Sprint 2, a equipe começou a ter mais segurança em realizar teste, já que praticamente todos os membros conseguiram aumentar seu conhecimento sobre os testes. A tecnologia de Django não houve aumento, continuando ruim entre os membros de MMDS, conforme a imagem abaixo:

[[Imagens/knowledge_2.png]]

<p align = "justify">Quadro de conhecimento ao final da Sprint 2

##### 2.3.5 Variabilidade de pontos de história
Para essa Sprint foi identificado:


| História        | TS07 | TS08* | US05 | TS09 | TS10 | TS11|
| --------------- | :--:| :--: | :---: | :--: | :--: | :--: | 
| Pontuação       |  8 |   13  |   8   |   3  |   3 |  5  |
| Total Planejado |                   40            	    |
| Total Concluído |                   27                    |
*: História não concluída


##### 2.3.6 Burndown
<p align = "justify">Com o planejamento  de 40 pontos, a equipe entregou 27 pontos, pela primeira vez a equipe de desenvolvimento conseguiu entregar pontos durante a duração da sprint não apenas  no último dia da sprint, porém a entrega de pontos foi inferior a das sprints anteriores, o que indica que a equipe teve problemas com algumas histórias priorizadas para a sprint. 

[[Imagens/burndown_2.png]]

##### 2.3.7 Cobertura de Testes automatizados

<p align = "justify">Na sprint 2, a cobertura de testes passou para 46%, dividida em 29 arquivos, nos quais cinco tiveram cobertura abaixo de 50%.

[[Imagens/coverage_2.png]]

##### 2.3.8 Tempo de ciclo para concluir uma Tarefa

Os dados dessa Sprint foram:

| Tarefa        | Tempo em Execução (Dias) |
| --------------- | :--: | 
| US05 | 8 |
| TS07 | 9 |
| TS08 | 6 |
| TS09 | 5 |
| TS10 | 7 |
| TS11 | 5 |

<p align = "justify">Observa-se que algumas atividades levam muitos dias, devido ao fato de que nesse cálculo de tempo em execução é levado em conta o tempo em que a atividade fica em espera para ser avaliada e aceita ou recusada no Pull Request aberto ao ser pré-concluída.</p>

##### 2.3.9 Funcionalidade Testadas e Entregues

<p align = "justify">Na sprint 2, houve a entrega de apenas uma funcionalidade, que não foi testada. Portanto, a porcentagem de funcionalidades entregues e testadas é 0%.
    
|Histórias Planejadas|Status|Testada|
|:--:|:--:|:--:|
|US05|Entregue|X|

##### 2.3.10 Conclusão da Sprint

<p align = "justify">Apesar dos alertas, a equipe de projeto pareceu não dar muita atenção para a refatoração dos arquivos críticos com o objetivo de diminuir a complexidade ciclomática dos mesmos. Por conta disso, a maior parte dos arquivos teve sua complexidade aumentada.
<p align = "justify">Infelizmente, não existem muitas opções a serem feitas pela equipe de medição, já que a ação para corresponder a métrica é de responsabilidade da equipe de projeto. Por conta disso, a ação tomada pela equipe de medição foi sugerir as mesmas atividades na sprint anterior, de maneira a incentivar que fosse feita uma história para que essa refatoração fosse realizada.
<p align = "justify">Houve uma grande melhoria no conhecimento dos testes da equipe, o que evidencia que a equipe deu uma prioridade muito grande a esta tecnologia. No entanto, ainda existe um membro que não está nivelado com o resto da equipe, de maneira que a sugestão dada foi a de que a equipe de projeto utilizasse o pareamento para integrar este membro.
<p align = "justify">Assim como nas sprints anteriores, a falta de conhecimento da equipe de MDS em relação ao Django é evidente. O quadro deixa claro que a equipe de projeto não se preocupou em fazer a integração destes membros, de maneira que o pareamento foi inefetivo. Da mesma forma, o conhecimento relacionado a Nuvem Cívica, que é essencial para o funcionamento do projeto de acordo com os requisitos do cliente, está desnivelado.
<p align = "justify">É necessário que a equipe realize pareamentos e busque estudar as estruturas da nuvem cívica de maneira que todos os membros adquiram mais conhecimento em relação a estas duas tecnologias, em especial, a Nuvem Cívica. A equipe de medição resolveu não realizar nenhuma sugestão relacionada a falta de conhecimento dos membros em relação ao Django, já que a equipe de projeto apresentou indícios de que esta tecnologia não seria mais utilizada.
<p align = "justify">O Burndown da Sprint 2 melhorou razoavelmente em comparação às sprints anteriores. Isso influenciou a análise da equipe de medição, já que nesta sprint as histórias foram divididas de maneira mais granular. Apesar disso, existiu uma história que não pode ser concluída, o que prejudica outras métricas, como a taxa de funcionalidades testadas e entregues. 
<p align = "justify">Como a história que não foi concluída era a maior história da sprint, num total de 13 pontos, a sugestão foi idêntica dada na sprint anterior, que era granularizar ainda mais as histórias de maneira a forçar entregas durante a sprint e melhorar a visualização do progresso.
<p align = "justify">A cobertura de testes novamente aumentou, o que está relacionado ao aumento de conhecimento relacionado a testes que fica evidente ao analisar o quadro de conhecimento. Porém, a cobertura de testes também deixa clara a falta de interesse da equipe de projeto em realizar uma melhoria nos arquivos críticos do projeto, já que o arquivo com maior complexidade é o arquivo menos testado.
<p align = "justify">A sugestão dada a equipe de projeto é a de que os testes sejam feitos especialmente neste arquivo, com o objetivo de que ele tenha sua manutenibilidade e qualidade aumentadas.
<p align = "justify">Existe apenas uma funcionalidade planejada para esta sprint, porém ela não foi testada. Isso indica que a equipe de projeto está realizando testes nas funcionalidades entregues anteriormente, o que é interessante do ponto de vista de manter a manutenibilidade do que já foi feito, porém causa um grande risco na implementação das funcionalidades novas. É importante que as funcionalidades entregues em cada sprint sejam testadas em prol das funcionalidades antigas, já que não testar o que foi entregue causa retrabalho, o que diminui a produtividade.
    
<p align = "justify">Nessa sprint os valores para métricas de comentários obtiveram um aumento tanto na quantidade de linhas quanto em arquivos que possuem comentário. Porém notou-se uma disparidade entre a quantidade de comentários em um dos arquivos. Logo deve-se prestar atenção em também comentar corretamente os outros arquivos</p>

##### 2.4 Sprint 3

##### 2.4.1 LOC por método
<p align = "justify">Nesta Sprint, a quantidade de linhas de código (sem comentários e espaços, somente código escrito) foi de 3128, e a quantidade de funções no código foi de 234. Assim, a LOC por método é de aproximadamente 13 linhas (13.36).

##### 2.4.2 Complexidade Ciclomática
<p align = "justify">Na Sprint 3, coletou-se o total de 315 na Complexidade Ciclomática, sendo este subdividido em 41 métodos, os quais variam de 0 a 76 sua complexidade.

[[Imagens/cc_3.png]]

##### 2.4.3 CLOC
<p align = "justify">Na Sprint 3 o total de linhas analisadas foi de 3724 sendo que deste total 120 linhas eram de comentário. Com isso podemos obter uma média de 31 linhas a cada linha de comentário presente no código.

##### 2.4.4 Nível de Conhecimento
<p align = "justify">Nessa Sprint, ocorreu um bom aumento de conhecimento em relação a Nuvem Cívica, dos membros que estavam ruim anteriormente. Além do aumento satisfatório de alguns membros em relação  React e Redux. Por decisão da equipe a tecnologia de django foi retirada por não estar sendo utlizada.

[[Imagens/knowledge_3.png]]

Quadro de conhecimento ao final da Sprint 3

##### 2.4.5 Variabilidade de pontos de história
Para essa Sprint foi identificado:


| História        | US02 | US04 | US07 | TS08 |
| --------------- | :--: | :--: | :--: | :--: | 
| Pontuação       |  13  |   13 |   13  |  13 |
| Total Planejado |                   52      |
| Total Concluído |                   52      |


##### 2.4.6 Burndown
<p align = "justify">Com o planejamento de  39 pontos para sprint, a equipe de desenvolvimento realizou a entrega de todos os pontos planejados, mas a deficiência existente quanto a produtividade continua evidente, ao qual a equipe realiza a queima dos pontos apenas no último dia de sprint.

[[Imagens/burndown_3.png]]

##### 2.4.7 Cobertura de Testes automatizados
<p align = "justify">Na sprint 3, a cobertura de testes aumentou para 50.1%, dividida em 40 arquivos. Destes arquivos, nove tiveram cobertura abaixo de 50%.

[[Imagens/coverage_3.png]]

##### 2.4.8 Tempo de ciclo para concluir uma Tarefa

Os dados dessa Sprint foram:

| Tarefa        | Tempo em Execução (Dias) |
| --------------- | :--: | 
| US02 | 6 |
| US04 | 6 |
| US07 | 7 |
| *TS08 | 6 |
\* Dívida técnica

<p align = "justify">Observa-se que algumas atividades levam muitos dias, devido ao fato de que nesse cálculo de tempo em execução é levado em conta o tempo em que a atividade fica em espera para ser avaliada e aceita ou recusada no Pull Request aberto ao ser pré-concluída.</p>

##### 2.4.9 Funcionalidade Testadas e Entregues
<p align = "justify">Na sprint 3, houveram três funcionalidades entregues. Todas foram testadas, portanto, o número de funcionalidades testadas e entregues é de 100%.

|Histórias Planejadas|Status|Testada|
|:--:|:--:|:--:|
|US02|Entregue|✓|
|US04|Entregue|✓|
|US07|Entregue|✓|


##### 2.4.10 Conclusão da Sprint

<p align = "justify">Assim como nas sprints anteriores, a métrica de complexidade ciclomática piorou em diversos arquivos, o que evidencia novamente a falta de interesse da equipe de desenvolvimento em corrigir complexidade ciclomática dos arquivos críticos e manter a manutenção do código, de maneira que o arquivo counselorActions continua tendo piora em sua complexidade.
<p align = "justify">O quadro de conhecimento apresentou novamente uma melhora em relação a sprint anterior, de maneira que o Redux, que é utilizado como base arquitetural do projeto, atingiu um nível aceitável de conhecimento em todos os integrantes da equipe. Outro fator importante é que a maioria das tecnologias é conhecida. 
<p align = "justify">Um aspecto importante de ser lembrado é o fato de que o Django foi retirado do quadro de conhecimento, já que a equipe de projeto não utilizar mais esta tecnologia.
<p align = "justify">Já que o quadro de conhecimento já estava numa situação aceitável do ponto de vista de nivelamento e distribuição de conhecimento, a sugestão foi que a equipe foca-se seus esforços no estudo e na distribuição de conhecimento relacionado a Nuvem Cívica, já que, das tecnologias utilizadas, é a mais desigual neste quesito.
<p align = "justify">Apesar da sugestão dada na sprint anterior, a equipe de desenvolvimento voltou a ter um burndown grotesco, de maneira que todas as histórias só foram entregues ao fim da sprint. Novamente, o fato das histórias da sprint serem muito grandes fez com que a análise da equipe de medição focasse neste aspecto, sugerindo novamente que as histórias fossem divididas em pedaços menores e uma quantidade menor de pontos.
<p align = "justify">Assim como nas sprints anteriores, a cobertura de testes aumentou significativamente. Ao contrário das sprints anteriores, a métrica de funcionalidades testadas e entregues é de 100%, o que mostra que a equipe se preocupou em testar, além do código antigo, o código que foi entregue. Apesar disso, a cobertura de testes nos arquivos críticos do projeto continua terrível, o que novamente, aliado a métrica de complexidade ciclomática, denota a total falta de interesse da equipe em realizar essa refatoração. Neste ponto, assim como aconteceu com a complexidade ciclomática, não há muitas intervenções que a equipe de medição possa realizar. A sugestão é que a equipe de projeto continue realizando os testes de nas funcionalidades que irão ser entregues, porém que dê atenção aos arquivos de alta complexidade do projeto, já que a manutenibilidade destes é uma tarefa muito difícil.
<p align = "justify">Pela primeira vez dentre todas as sprints, todas as funcionalidades testadas foram entregues, o que denota a preocupação da equipe em testar o código que está sendo inserido no sistema.
<p align = "justify">Mesmo com a inclusão de mais linhas de comentário, sua aplicação ainda continua sendo em menos da metade dos arquivos, voltando a mostrar a necessidade de melhor distribuição.</p>

#### 2.5 Sprint 4

##### 2.5.1 LOC por método
<p align = "justify">Nesta Sprint, a quantidade de linhas de código (sem comentários e espaços, somente código escrito) foi de 5169, e a quantidade de funções no código foi de 382. Assim, a LOC por método é de aproximadamente 13 linhas (13.53).

##### 2.5.2 Complexidade Ciclomática
<p align = "justify">Na Sprint 4, houve 519 de Complexidade Ciclomática, em 63 arquivos que variam de 0 a 75.

##### 2.5.3 CLOC
<p align = "justify">Na Sprint 4 o total de linhas analisadas foi de 6049 sendo que deste total 135 linhas eram de comentário. Com isso podemos obter uma média de 44 linhas a cada linha de comentário presente no código.

[[Imagens/cc_4.png]]
    
##### 2.5.4 Nível de Conhecimento
<p align = "justify">Nessa Sprint, não houve muita mudança no quadro em relação a Sprint passada, apenas dois membros aumentaram o nível de conhecimento em React e Nuvem Cívica.

[[Imagens/knowledge_4.png]]

Quadro de conhecimento ao final da Sprint 4

##### 2.5.5 Variabilidade de pontos de história
Para essa Sprint foi identificado:


| História        | TS12 | TS13 | US06 | US08| US09 | US10 | US11|
| --------------- | :--:| :--: | :---: | :--: | :--: | :--: |:--: | 
| Pontuação       |  5 |   5  |   13   |   8  |  5 |   2 |  3  |
| Total Planejado |                   41            	    |
| Total Concluído |                   41                    |


##### 2.5.6 Burndown
<p align = "justify">Com o planejamento de 41 pontos a equipe de desenvolvimento realiza a entrega de todos os pontos planejados, consegue melhorar o retrospecto de queima de pontos somente no último dia de sprint, demonstrando uma melhor produtividade, porém ainda a maior entrega dos pontos são entregue no último dia de sprint.

[[Imagens/burndown_4.png]]

##### 2.5.7 Cobertura de Testes automatizados
<p align = "justify">Na sprint 4, a cobertura de testes aumentou para 54.8%, dividida em 59 arquivos. Destes arquivos, 14 tiveram cobertura abaixo de 50%.

[[Imagens/coverage_4.png]]

##### 2.5.8 Tempo de ciclo para concluir uma Tarefa

Os dados dessa Sprint foram:

| Tarefa        | Tempo em Execução (Dias) |
| --------------- | :--: | 
| US06 | 6 |
| US08 | 7 |
| US09 | 5 |
| US10 | 2 |
| US11 | 2 |
| TS12 | 5 |
| TS13 | 5 |

<p align = "justify">Observa-se que algumas atividades levam muitos dias, devido ao fato de que nesse cálculo de tempo em execução é levado em conta o tempo em que a atividade fica em espera para ser avaliada e aceita ou recusada no Pull Request aberto ao ser pré-concluída.</p>

##### 2.5.9 Funcionalidade Testadas e Entregues

<p align = "justify">Na sprint 4, houveram cinco funcionalidades realizadas. Destas, apenas quatro foram testadas. Logo, a porcentagem de funcionalidades testadas e entregues é de 80%.

|Histórias Planejadas|Status|Testada|
|:--:|:--:|:--:|
|US06|Entregue|✓|
|US08|Entregue|✓|
|US09|Entregue|✓|
|US10|Entregue|✓|
|US11|Entregue|X|

##### 2.5.10 Conclusão da Sprint


<p align = "justify">A complexidade geral do projeto aumentou novamente, o que apenas reforça os aspectos tratados em relação a equipe de projeto em sprints anteriores. O arquivo de mais criticidade teve a sua complexidade reduzida em um ponto, o que não significa nada.
<p align = "justify"><p align = "justify">As sugestões continuam sendo as mesmas da sprint anterior, que é a de realizar testes nestes arquivos e aplicar refatorações para que a manutenibilidade do mesmo seja melhorada.
<p align = "justify">O quadro de conhecimento não teve grandes modificações, o que evidencia uma estagnação no aprendizado da equipe. Como não existiram grandes modificações, porém a equipe ainda necessita mais conhecimento quanto a nuvem cívica , que é a de aumentar o conhecimento relacionado a nuvem cívica.
<p align = "justify">O burndown voltou a melhorar nesta sprint, o que, assim como em todas as sprints anteriores, tendenciou a análise da equipe de medição a acreditar que o tamanho das histórias era a razão para a métrica ruim e as poucas entregas durante a sprint, o que dificulta a avaliação do progresso da equipe. Portanto,como vem apresentando resultados é interessante manter as histórias pequenas para que as entregas sejam realizadas durante toda a sprint.
<p align = "justify">A cobertura de testes continuou a aumentar, porém apresentou o mesmo problema das sprints anteriores, onde os arquivos de maior complexidade não são testados e tampouco refatorados, aumentando ainda mais o risco relacionado a complexidade e a dificuldade da manutenção nos mesmos. A sugestão segue idêntica a da sprint anterior.
<p align = "justify">Na sprint 4, cinco funcionalidades foram entregues e apenas quatro testadas. Como o quadro de conhecimento não foi modificado, isso significa que os membros da equipe de desenvolvimento não deram a devida importância a realização dos testes desta funcionalidade. É necessário que a partir desse momento somente sejam aceitas histórias devidamente testadas, pois se não sempre haverá teste a realizar nunca alcançando a devida qualidade do projeto.
<p align = "justify">Para essa sprint encontram-se os mesmo fatores das anteriores, pois a quantidade de comentários ainda está regular para a quantidade de linhas produzidas.</p>


##### 2.6 Sprint 5

##### 2.6.1 LOC por método
<p align = "justify">Nesta Sprint, a quantidade de linhas de código (sem comentários e espaços, somente código escrito) foi de 5681, e a quantidade de funções no código foi de 415. Assim, a LOC por método é de aproximadamente 14 linhas (13.68).

##### 2.6.2 Complexidade Ciclomática
<p align = "justify">Ao coletar a Complexidade Ciclomática na Sprint 5, obteve-se 574, distribuído em 67 arquivos, os quais a complexidade varia de 0 a 75.

[[Imagens/cc_5.png]]

##### 2.6.3 CLOC
<p align = "justify">Na Sprint 5 o total de linhas analisadas foi de 6636 sendo que deste total 143 linhas eram de comentário. Com isso podemos obter uma média de 46 linhas a cada linha de comentário presente no código.

##### 2.6.4 Nível de Conhecimento
<p align = "justify">Nessa Sprint, alguns membros conseguiram aumentar o nível de conhecimento em testes, Rect, Redux e Nuvem Cívica. Porém dois membros não atingiram um nível de conhecimento mediano em Nuvem Cívica, assim como, um membro em relação a testes.

[[Imagens/knowledge_5.png]]

Quadro de conhecimento ao final da Sprint 5

##### 2.6.5 Variabilidade de pontos de história
Para essa Sprint foi identificado:


| História        | TS17 | TS18 | TS20* | US13 | US22 | US23 |
| --------------- | :--:| :--: | :---: | :--: | :--: | :--: | 
| Pontuação       |  3 |   3  |   3   |   3  |   8  |   13  |
| Total Planejado |                   33            	    |
| Total Concluído |                   30                    |

*: História não concluída


##### 2.6.6 Burndown
<p align = "justify">Com o planejamento de 33 pontos, a equipe realiza uma entrega de 30 pontos ao final da sprint. A equipe volta a finalizar as histórias somente ao final da sprint.

[[Imagens/burndown_5.png]]

##### 2.6.7 Cobertura de Testes automatizados

<p align = "justify">A cobertura de código aumentou, indo para 58.4%. Desta cobertura, 13 arquivos estão abaixo de 50%.

[[Imagens/coverage_5.png]]

##### 2.6.8 Tempo de ciclo para concluir uma Tarefa

Os dados dessa Sprint foram:

| Tarefa        | Tempo em Execução (Dias) |
| --------------- | :--: | 
| US13 | 5 |
| US22 | 3 |
| US23 | 6 |
| TS17 | 3 |
| TS18 | 7 |
| TS20 | 4 |

<p align = "justify">Observa-se que algumas atividades levam muitos dias, devido ao fato de que nesse cálculo de tempo em execução é levado em conta o tempo em que a atividade fica em espera para ser avaliada e aceita ou recusada no Pull Request aberto ao ser pré-concluída.</p>

##### 2.6.9 Funcionalidade Testadas e Entregues
<p align = "justify">Na sprint 5, três funcionalidades foram entregues, e todas foram testadas. Logo, na sprint, a porcentagem de funcionalidades testadas e entregues é de 100%.

|Histórias Planejadas|Status|Testada|
|:--:|:--:|:--:|
|US13|Entregue|✓|
|US22|Entregue|✓|
|US23|Entregue|✓|

##### 2.6.10 Conclusão da Sprint
<p align = "justify">A complexidade ciclomática apresentou o problema idêntico às sprints anteriores.  A partir desse ponto a equipe de medição entende que a equipe de projeto está ciente da grande deficiência existente, e transfere toda responsabilidade a equipe de projeto. 
<p align = "justify">Na sprint 5 existem melhorias no quadro de conhecimento quanto aos testes e também quanto a nuvem cívica, o que é reforçado pela métrica de funcionalidades testadas e entregues, que foi de 100%. A sugestão da equipe de medição foi continuar progredindo nas tecnologias menos niveladas, que é, assim como na sprint anterior, a Nuvem Cívica.
<p align = "justify">Nesta sprint o burndown volta a ficar horrendo, o que torna difícil a análise do progresso da equipe em relação às atividades da sprint. Ao contrário das sprints anteriores, a sprint 5 conteve histórias granulares que mesmo assim não foram entregues antes do fim da sprint. Por conta disso, a análise da equipe de medição se focou na equipe em si, que não realizou o desenvolvimento do código até a metade da sprint, o que fez com que o tempo para a realização das histórias fosse muito curto.
<p align = "justify">A sugestão da equipe de desenvolvimento foi, então, para que a equipe de projeto realizasse os inícios das atividades da sprint o quanto antes, de maneira que as histórias possam ser concluídas gradualmente.
<p align = "justify">A cobertura de testes na sprint 5 aumento assim como nas demais sprints, porém os mesmos problemas destacados em todas as sprints anteriores continuaram. As sugestões foram idênticas a das sprints passadas.
<p align = "justify">Na sprint 5, todas as funcionalidades entregues foram testadas, de maneira que o domínio da equipe sobre os testes ficou evidente. </p>
<p align = "justify">O número de comentários aumentou, porém ainda é baixa quantidade permanecendo assim os problemas anteriores de má distribuição, deixando o código com uma quantidade regular de comentários.</p>

##### 2.7 Sprint 6

##### 2.7.1 LOC por método
<p align = "justify">Nesta Sprint, a quantidade de linhas de código (sem comentários e espaços, somente código escrito) foi de 7526, e a quantidade de funções no código foi de 560. Assim, a LOC por método é de aproximadamente 13 linhas (13.43).

##### 2.7.2 Complexidade Ciclomática
<p align = "justify">Ao coletar a Complexidade Ciclomática na Sprint 6, obteve-se 767, distribuído em 81 arquivos, com a complexidade variando de 0 a 78 entre os arquivos.

[[Imagens/cc_6.png]]

##### 2.7.3 CLOC
<p align = "justify">Na Sprint 6, foram analisadas um total de 8709 linhas de código, sendo que deste total 154 linhas eram de comentário. Deste modo, é possível obter uma média de aproximadamente 57 linhas a cada linha de comentário presente no código.

##### 2.7.4 Nível de Conhecimento
<p align = "justify">Nessa sprint, alguns membros conseguiram aumentar o nível de conhecimento em React e Nuvem Cívica, e pela primeira vez um membro conseguiu o melhor nível de conhecimento em relação a uma tecnologia, no caso teste.

[[Imagens/Sprint6/quadro_sprint_6.PNG]]

Quadro de conhecimento ao final da Sprint 6

##### 2.7.5 Variabilidade de pontos de história
Para essa Sprint foi identificado:


| História        | TS19 | TS20* | TS22 | US14 | US19* | US28 |
| --------------- | :--:| :--: | :---: | :--: | :--: | :--: | 
| Pontuação       |  8 |   3  |   2   |   8  |   13  |   13  |
| Total Planejado |                   47            	    |
| Total Concluído |                   31                    |

*: Histórias não concluídas


##### 2.7.6 Burndown
<p align = "justify">Com o planejamento de 47 pontos, a equipe realiza uma entrega de 31 pontos ao final da sprint. A equipe finaliza as histórias novamente ao final da sprint, porém não finalizando duas histórias.

[[Imagens/Sprint6/burndown_6.PNG]]

##### 2.7.7 Cobertura de Testes automatizados

<p align = "justify">A cobertura de código abaixou em relação a sprint passada, caindo para 55.7%. Desta cobertura, 18 arquivos estão abaixo de 50%.

[[Imagens/coverage_6.png]]

##### 2.7.8 Tempo de ciclo para concluir uma Tarefa

Os dados dessa Sprint foram:

| Tarefa        | Tempo em Execução (Dias) |
| --------------- | :--: | 
| US14 | 4 |
| *US19 | 3 |
| US28 | 5 |
| *TS19 | 3 |
| TS20 | 3 |
| TS22 | 7 |

<p align = "justify">Observa-se que algumas atividades levam muitos dias, devido ao fato de que nesse cálculo de tempo em execução é levado em conta o tempo em que a atividade fica em espera para ser avaliada e aceita ou recusada no Pull Request aberto ao ser pré-concluída.</p>

##### 2.7.9 Funcionalidade Testadas e Entregues
<p align = "justify">Na sprint 6, duas funcionalidades foram entregues, e apenas uma foi testada. Logo, na sprint, a porcentagem de funcionalidades testadas e entregues é de 50%.

|Histórias Planejadas|Status|Testada|
|:--:|:--:|:--:|
|US14|Entregue|✓|
|US28|Entregue|X|

##### 2.7.10 Conclusão da Sprint
<p align = "justify">A complexidade geral do projeto aumentou novamente, o que só evidencia os aspectos tratados em relação a equipe de projeto em sprints anteriores. O arquivo de mais criticidade continuou da mesma forma, porém outro arquivo se igualou em criticidade.</p>
<p align = "justify">Na sprint 6 houve melhorias no quadro de conhecimento quanto a nuvem cívica e ao react, além disso, o nível conhecimento, em relação aos testes, de um dos membros chegou ao nível máximo. Apesar do conhecimento dos membros já estarem em um nível mediano, a sugestão da equipe de medição foi continuar progredindo nas tecnologias, que são os testes, a Nuvem Cívica e o redux.</p>
<p align = "justify">Nesta sprint o burndown continuou ruim, assim como na sprint passada, o que torna difícil a análise do progresso da equipe em relação às atividades da sprint. Apesar da equipe ter granularizado as histórias na sprint passada, nessa sprint 6 não ocorreu mesmo, talvez pelo fato da entrega do projeto estar próxima, mas mesmo assim não foram entregues antes do fim da sprint. Por conta disso, a análise da equipe de medição se focou na equipe em si, que não realizou o desenvolvimento do código até a metade da sprint, o que fez com que o tempo para a realização das histórias fosse muito curto.</p>
<p align = "justify">A sugestão da equipe de medição foi, então, para que a equipe de projeto realizasse os inícios das atividades da sprint o quanto antes, de maneira que as histórias possam ser concluídas gradualmente.</p>
<p align = "justify">A cobertura de testes na sprint 6 diminuiu. Assim como nas sprints anteriores, os mesmos problemas destacados continuaram. As sugestões foram idênticas a das sprints passadas.</p>
<p align = "justify">Na sprint 6, das duas funcionalidades entregues, só uma foi testada, de maneira que mesmo o domínio da equipe sobre os testes tenha se elevado não se refletiu na entrega das funcionalidades. </p>
<p align = "justify">O número de comentários aumentou, porém ainda é baixa quantidade permanecendo assim os problemas anteriores de má distribuição, deixando o código com uma quantidade regular de comentários.</p>

##### 2.8 Sprint 7

##### 2.8.1 LOC por método
<p align = "justify">Nesta Sprint, a quantidade de linhas de código (sem comentários e espaços, somente código escrito) foi de 9432, e a quantidade de funções no código foi de 725. Assim, a LOC por método é de aproximadamente 13 linhas (13.01).

##### 2.8.2 Complexidade Ciclomática
<p align = "justify">Ao coletar a Complexidade Ciclomática na Sprint 7, obteve-se 965, distribuído em 105 arquivos, com a complexidade variando de 0 a 78, entre os arquivos.

[[Imagens/cc_7.png]]

##### 2.8.3 CLOC
<p align = "justify">Na Sprint 7, foram analisadas um total de 10885 linhas de código, sendo que deste total 177 linhas eram de comentário. Deste modo, é possível obter uma média de aproximadamente 61 linhas a cada linha de comentário presente no código.

##### 2.8.4 Nível de Conhecimento
<p align = "justify">Nessa sprint, não houve mudanças no nível de conhecimento dos membros em relação as tecnologias utilizadas.

[[Imagens/Sprint7/quadro_sprint_7.PNG]]

Quadro de conhecimento ao final da Sprint 7

##### 2.8.5 Variabilidade de pontos de história
Para essa Sprint foi identificado:


| História     | US12* | US15 | US18 | US19 | US26* |
| --------------- | :--:| :--: | :---: | :--: | :--:| 
| Pontuação       |  13 |   5  |   5   |   13  |   8 |
| Total Planejado |                   44            	    |
| Total Concluído |                   23                    |

*: Histórias não concluídas


##### 2.8.6 Burndown
<p align = "justify">Com o planejamento de 44 pontos, a equipe realiza uma entrega de apenas 23 pontos ao final da sprint. As histórias que foram entregues, a equipe só conseguiu finalizá-las somente ao final da sprint.

[[Imagens/Sprint7/burndown_7.PNG]]

##### 2.8.7 Cobertura de Testes automatizados

<p align = "justify">A cobertura de código novamente deu uma diminuída se comparada com a sprint anterior, descendo para 53.8%. Desta cobertura, 27 arquivos estão abaixo de 50%.

[[Imagens/coverage_7.png]]

##### 2.8.8 Tempo de ciclo para concluir uma Tarefa

Os dados dessa Sprint foram:

| Tarefa        | Tempo em Execução (Dias) |
| --------------- | :--: | 
| *US12 | 2 |
| US15 | 4 |
| US18 | 5 |
| US19 | 7 |
| *US26 | 2 |

<p align = "justify">Observa-se que algumas atividades levam muitos dias, devido ao fato de que nesse cálculo de tempo em execução é levado em conta o tempo em que a atividade fica em espera para ser avaliada e aceita ou recusada no Pull Request aberto ao ser pré-concluída. Porém as histórias que ficaram como divídas houve pouco tempo de execução</p>

##### 2.8.9 Funcionalidade Testadas e Entregues
<p align = "justify">Na sprint 7, três funcionalidades foram entregues, e duas foram testadas. Logo, na sprint, a porcentagem de funcionalidades testadas e entregues é de 66%.

|Histórias Planejadas|Status|Testada|
|:--:|:--:|:--:|
|US18|Entregue|✓|
|US19|Entregue|✓|
|US15|Entregue|X|

##### 2.7.10 Conclusão da Sprint
<p align = "justify">A complexidade geral do projeto aumentou novamente. Os arquivos com mais criticidade continuaram da mesma forma, porém alguns arquivos diminuíram a complexidade, mas ainda continuam com risco alto.</p>
<p align = "justify">Nessa sprint 7 não houve melhorias no quadro de conhecimento.
<p align = "justify">Nesta sprint o burndown foi o pior de todos, pois das duas funcionalidades que não foram entregues possuíam quase metade das pontuação planejada para a sprint. Novamente, as funcionalidade que foram entregues só foram concluídas ao fim da sprint. Por conta disso, a análise da equipe de medição, observou que as histórias que não foram concluídas, houveram poucos dias de desenvolvimento dedicados à elas, talvez por estar no fim do semestre letivo, já as histórias que foram concluídas é possível notar que houve tempo mediano no desenvolvimento.
<p align = "justify">A cobertura de testes na sprint 7, assim como na anterior, diminuiu. Deste modo, os mesmos problemas destacados continuaram. As sugestões foram idênticas a das sprints passadas.
<p align = "justify">Na sprint 7, das três funcionalidades entregues duas foram testadas, de maneira que a equipe possui domínio sobre teste porém devido ao pouco tempo dedicado ao desenvolvimento prejudicou nesse quesito. </p>
<p align = "justify">O número de comentários aumentou, porém a quantidade ainda é baixa permanecendo assim os problemas anteriores de má distribuição, deixando o código com uma quantidade regular de comentários.</p>


### 3. Ferramentas

<p align = "justify">Como descrito na introdução, a ferramenta utilizada para realizar as coletas das métricas de código foi o SonarQube. O SonarQube é um software criado e disponibilizado em uma versão gratuita pela empresa Sonar, especializada na medição da qualidade de código.</p>
<p align = "justify">O SonarQube possui diversas extensões que possibilitam que métricas diversas sejam colhidas em diferentes linguagens. Além das já citadas no documento, também é possível colher porcentagem de defeitos no código, bugs, e até mesmo aspectos relacionados ao estilo. Para a aplicação na linguagem Javascript, o SonarQube faz uso do SonarJS, que possui um conjunto de regras padrão para avaliar no código.</p>
<p align = "justify">O uso da ferramenta é bastante complexo se comparado às ferramentas usuais de integração contínua que avaliam a qualidade do código, como o CodeClimate. É necessário realizar uma instalação e adicionar os executáveis do software em variáveis do sistema. Além disso, o comando para a execução dos testes é demasiadamente longo. </p>
<p align = "justify">Outro serviço utilizado pela equipe para facilitar a avaliação das métricas foi o SonarCloud, que permite o compartilhamento da análise do projeto entre diversos membros. Isso fez com que não fosse necessária a instalação do software por parte de toda a equipe. Mesmo assim, foi realizado um tutorial para que todos pudessem ter a oportunidade de conhecer como ela funciona.</p>
<p align = "justify">Idealmente, todo o Merenda Mais poderia ser alocado ao SonarCloud apenas como um único projeto. No entanto, a equipe não encontrou maneiras de verificar as métricas por sprint quando o projeto era medido mais de uma vez, o que ocasionou na decisão de separar cada sprint em um projeto.</p>
<p align = "justify">Em um aspecto geral, a experiência em utilizar o SonarCloud foi bastante positiva, já que foi uma das poucas ferramentas que conseguiu ler a sintaxe utilizada no projeto e avaliar a qualidade de código escrito em javascript. Além disso, é uma ferramenta extremamente robusta e completa. No entanto, a versão grátis do software não é capaz de gerar relatórios automatizados sobre cada métrica.</p>


### 4. Referências

DAVID KOSTANJEVEC, MAJA PUŠNIK, et al. A Preliminary Empirical Exploration of Quality Measurement for JavaScript Solutions. SQAMIA 2017: 6th Workshop of Software Quality, Analysis, Monitoring, Improvement, and Applications. 13 de Setembro de 2017.