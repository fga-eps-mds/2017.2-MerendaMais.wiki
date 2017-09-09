### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 27/08/2017 | 1.0 | Estrutura inicial do documento e Introdução. | Igor Gabriel |
| 27/08/2017 | 2.0 | Detalhamento das atividades e Ferramenta. | Igor Gabriel, Hugo Alves |
| 27/08/2017 | 3.0 | Nível de precisão. | Igor Gabriel |
| 27/08/2017 | 4.0 | Seção 2.3 | Roger Lenke |
| 01/09/2017 | 5.0 | Reescrita do tópico Modelo para desenvolvimento do Cronograma do Projeto. | Roger Lenke |

-----

[1. Introdução](#1-introdução)

[2. Modelo para desenvolvimento do Cronograma do Projeto](#2-modelo-para-desenvolvimento-do-cronograma-do-projeto)

* [2.1. Definir Atividades](#21-definir-atividades)

* [2.2. Sequenciar Atividades](#22-sequenciar-atividades)

* [2.3. Estimar recursos das atividades](#23-estimar-recursos-das-atividades)

* [2.4. Estimar as durações das atividades](#24-estimar-as-durações-das-atividades)

* [2.5. Desenvolver o Cronograma](#25-desenvolver-o-cronograma)

* [2.6. Controlar o Cronograma](#26-controlar-o-cronograma)

[3. Ferramenta](#3-ferramenta)  

[4. Nível de precisão necessário e unidades de medidas que serão utilizadas](#4-nível-de-precisão-necessário-e-unidades-de-medidas-que-serão-utilizadas)  

[5. Cronograma do Projeto](#5-cronograma-do-projeto)  

[6. Referências Bibliográficas](#6-referências-bibliográficas)  

[7. Desenvolvimento do Documento](#7-desenvolvimento-do-documento)  

-----  

### 1. Introdução
<p align = "justify">Este documento, segundo o <i>PMBOK</i>, tem o objetivo de informar políticas e estabelecer procedimentos e documentação de gerenciamento, planejamento, desenvolvimento, execução, monitoramento e controle do cronograma do projeto.</p>

### 2. Modelo para desenvolvimento do Cronograma do Projeto

#### 2.1. Definir Atividades
<p align = "justify">A equipe de gerência deve definir as atividades a serem realizadas. Para realizar essa definição, a equipe resolveu mesclar o uso das técnicas de decomposição e planejamento em ondas sucessivas.

A decomposição, segundo o <i>PMBOK</i>, consiste em dividir o escopo do projeto e as suas entregas em partes menores para que o gerenciamento seja mais eficaz. Assim, os pacotes de trabalho definidos na EAP são divididos em atividades menores, sendo estas necessárias para que o pacote seja finalizado. Neste projeto, os pacotes de trabalho da EAP foram decompostos em atividades, porém a representação das atividades no cronograma foi feita com base no planejamento em ondas sucessivas.

O planejamento em ondas sucessivas consiste em planejar o trabalho a curto prazo em um maior nível de detalhe, enquanto o trabalho no futuro é planejado em alto nível. Neste projeto, as iterações mais próximas foram planejadas com um maior detalhamento, enquanto as iterações futuras foram planejadas em um maior alto nível, levando em consideração apenas as atividades relacionadas ao caminho crítico.</p>


#### 2.2. Sequenciar Atividades
<p align = "justify">Consiste em colocar as atividades listadas anteriormente priorizando-as em ordem de execução. Neste projeto, para que as atividades fossem sequenciadas, será utilizado o método do diagrama de precedência. Esta técnica define quatro tipos diferentes de dependências de maneira que as atividades sejam sequenciadas de maneira lógica:</p>

* **Término para início**, onde uma atividade sucessora não pode começar até que uma atividade predecessora tenha terminado.
* **Término para término**, onde uma atividade sucessora não pode terminar até que a atividade predecessora tenha terminado.
* **Início para início**, onde uma atividade sucessora não pode começar até que a atividade predecessora tenha começado.
* **Início para término**, onde uma atividade sucessora não pode ser terminada até que uma atividade predecessora tenha sido iniciada.

#### 2.3. Estimar recursos das atividades
<p align = "justify">A equipe de gerenciamento deve estimar os recursos necessários para a execução de cada atividade dependendo da complexidade desta, por exemplo, uma atividade de complexidade maior pode necessitar mais membros para desenvolvê-la. 

Neste projeto, os recursos foram estimados com a utilização de dados publicados para auxílio a estimativas, que são referentes aos trabalhos anteriores realizados nas disciplinas de Gestão de Portfólios e Projetos de Software.</p>

#### 2.4. Estimar as durações das atividades
<p align = "justify">O processo para estimar as durações das atividades tem como objetivo estimar o número de horas de trabalho para que as atividades definidas no cronograma sejam finalizadas com os recursos estimados.</p>

<p align = "justify">Para este projeto, a equipe de gestão combinará o uso das técnicas de estimativa análoga, técnica de estimativa em três pontos (<i>PERT</i>) e o <i>brainstorming</i>.</p>

<p align = "justify">A estimativa análoga é a técnica que utiliza dados históricos de uma atividade ou projeto semelhantes para realizar o cálculo da duração. Essa técnica busca projetos que tenham características semelhantes, como duração, custo e recursos disponíveis, sendo utilizada principalmente quando há uma quantidade limitada de informações sobre o projeto.</p>

<p align = "justify">A técnica de estimativa em três pontos utiliza três estimativas para definir um intervalo aproximado de duração de uma atividade:</p>

* **Mais provável(tM)**:  é a estimativa da duração da atividade com base nos recursos prováveis disponíveis, expectativas realistas de disponibilidade, dependências de interrupções, e outros fatores.
* **Otimista (tO)**: é a estimativa da duração da atividade com base no melhor cenário para sua realização.
* **Pessimista (pO)**: é a estimativa da duração da atividade com base no pior cenário para sua realização.

Neste projeto, será utilizado o cálculo <i>PERT</i> tradicional, denominado Distribuição Beta:

<p align = "center">tE = (tO + 4tM + tP)/6</p>

<p align = "justify">A técnica de <i>brainstorming</i> consiste em envolver o grupo de indivíduos próximos a execução do trabalho no processo de estimativa das durações das atividades, com o objetivo de aumentar a precisão das estimativas e incentivar os participantes de maneira que estes se sintam compelidos à alcançar os resultados esperados.</p>

#### 2.5. Desenvolver o cronograma
<p align = "justify">O objetivo desta atividade no processo de gerenciamento do cronograma é criar o modelo do cronograma do projeto.</p>

#### 2.6. Controlar o cronograma
<p align = "justify">Consiste em comparar se os recursos e durações das atividades definidas no cronograma estão de acordo com a realidade e caso haja diferenças muitos grandes a equipe de gerência deve ser acionada para executar o processo de manutenção. Neste projeto, o controle e a manutenção do cronograma foram realizadas com o versionamento do artefato, de maneira que o replanejamento seria feito com base nos riscos do projeto.</p>


### 3. Ferramenta
<p align = "justify">A ferramenta escolhida para desenvolvimento do cronograma foi o <i>Gantter</i>, por proporcionar edição online e simultânea entre todos os membros do grupo e também pelo motivo da maioria dos membros possuir experiência prévia com a ferramenta.</p>

### 4. Nível de precisão necessário e unidades de medidas que serão utilizadas
<p align = "justify">As unidades de medidas para analisar as atividades a serem realizadas será por meio de suas durações em horas ou dias. A medida de dias define a duração necessária para o desenvolvimento de uma atividade, para isso será estipulado uma data de início e uma data limite para término da atividade, calculando a diferença entre as datas.</p>

<p align = "justify">Para o cálculo de tempo mais detalhado das atividades, a medição será em horas, para que assim o cálculo dos custos e seus índices relacionados sejam mais precisos.</p>

### 5. Cronograma do Projeto
<p align = "justify">O cronograma do projeto foi construído na ferramenta <i>Gantter</i>. Para uma visão completa do cronograma, bem como todas as suas versões, acesse o link: <a href="https://drive.google.com/drive/folders/0B8UtQEW9IdVZTTNyWkpuVEZIMDg?usp=sharing">Cronograma do Projeto</a>.</p>

### 6. Referências Bibliográficas

>PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

### 7. Desenvolvimento do Documento
[Link para o documento no drive](https://docs.google.com/document/d/1mIugT4mdzKiTklPrmlN13gsi4RmVQ1UMGHFKG3iY6jo/edit?usp=sharing)