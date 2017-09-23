| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 23/09/2017 | 1.0 | Criação da Estrutura do Documento | Roger Lenke |
| 23/09/2017 | 2.0 | Conteúdo do documento | Roger Lenke |
-----

### 1. Introdução


Este artefato tem como objetivo descrever como os custos do projeto serão planejados e controlados. Além disso, serão descritas as formas de monitoramento e estimativa dos valores.

### 2. Referências

PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

### 3. Planejar o Gerenciamento de Custos
Para realizar o planejamento do gerenciamento dos custos do projeto, foi utilizado como base o orçamento inicial descrito no [Termo de Abertura do Projeto](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Termo-de-Abertura-do-Projeto), onde a estimativa fora detalhada. No [Termo de Abertura](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Termo-de-Abertura-do-Projeto), o valor unitário de cada membro do projeto foi descrito. O custo dos equipamentos pode ser encontrado no documento de [Aquisições](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Aquisi%C3%A7%C3%B5es). 

Os custos que serão apresentados neste documento tem como base cada artefato e atividade descrito na [Estrutura Analítica do Projeto](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Estrutura-Anal%C3%ADtica-do-Projeto), assim como no [Cronograma](https://drive.google.com/drive/folders/0B8UtQEW9IdVZTTNyWkpuVEZIMDg).

Cada atividade/entregável tem um percentual de esforço, que é calculado baseado no estado da mesma no final da iteração. A tabela abaixo descreve o significado dos marcos de percentual utilizados no projeto.

| Percentual| Descrição |
|:----:|:------:|
| 0% | A atividade não foi iniciada (nenhum esforço foi disposto) | 
| 25% | A atividade/artefato foi iniciada. | 
| 25% | A atividade/artefato está 50% concluída. | 
| 75% | A atividade/artefato precisa de refinamento. |
| 100% | A atividade/artefato está concluída. |

-----

### 4. Estimar Custos
A estimativa dos custos deste projeto foi realizada com a utilização da técnica da estimativa de três pontos. O benefício desta técnica é uma melhora na precisão da estimativa.

#### 4.1 Estimativa de 3 Pontos
A estimativa de 3 pontos é uma técnica que permite aperfeiçoar as estimativas considerando as incertezas e riscos. Conforme o próprio nome sugere, nesta estimativa, três valores são produzidos inicialmente para cada atividade, baseados no conhecimento e experiência da equipe de projeto:

* O - Estimativa Otimista
* M - Estimativa Mais Provável (Realista)
* P - Estimativa Pessimista

As estimativas serão baseadas no tempo (horas) que as atividades serão feitas. Logo a estimativa otimista será o tempo da atividade baseada no melhor cenário para a atividade, a estimativa pessimista será do pior cenário e a estimativa mais provável será do cenário realista.

O cálculo será baseado na distribuição beta da PERT (Técnica de Revisão e Avaliação de Programa), que se dá através da fórmula a seguir:

<p align = "center">tE = (tO + 4tM + tP)/6

### 5. Controlar Custos
Para o controle de custos será utilizada o GVA (Gerenciamento de Valor Agregado). O GVA necessita de três elementos para ser realizado:

<table>
  <tr>
    <th>Sigla</th>
    <th>Definição</th>
    <th>Descrição</th>
  </tr>
  <tr>
    <td>VP</td>
    <td>Valor Planejado</td>
    <td>Qual o valor planejado para ser gasto até “hoje”?</td>
  </tr>
  <tr>
    <td>CR</td>
    <td>Custo Real</td>
    <td>Quanto de fato já gastei até “hoje”?</td>
  </tr>
  <tr>
    <td>VA</td>
    <td>Valor Agregado</td>
    <td>Qual o custo orçado para as tarefas que já foram realizada?</td>
  </tr>
</table>

#### 5.1 Variação de Custos

A quantidade de déficit ou excedente orçamentário em um determinado momento, expressa como a diferença entre o valor agregado e o custo real.

Fórmula: VC = VA – CR

**Interpretação**

<table>
  <tr>
    <th>Resultado</th>
    <th>Interpretação do Resultado</th>
  </tr>
  <tr>
    <td>VC &gt; 0</td>
    <td>Custo mais baixo que o planejado</td>
  </tr>
  <tr>
    <td>VC &lt; 0</td>
    <td>Custo mais alto que o planejado</td>
  </tr>
  <tr>
    <td>VC = 0</td>
    <td>Custo conforme planejado</td>
  </tr>
</table>

#### 5.2 Variação de Prazos

A quantidade de tempo em que o projeto está adiantado ou atrasado em relação à data de entrega planejada, em um determinado momento, expressa como a diferença entre o valor agregado e o valor planejado.

Fórmula: VP = VA – VP

<table>
  <tr>
    <th>Resultado</th>
    <th>Interpretação do Resultado</th>
  </tr>
  <tr>
    <td>VP &gt; 0</td>
    <td>Adiantado</td>
  </tr>
  <tr>
    <td>VP &lt; 0</td>
    <td>Atrasado</td>
  </tr>
  <tr>
    <td>VP = 0</td>
    <td>No prazo</td>
  </tr>
</table>

#### 5.3 Índice de Desempenho de Custos
Uma medida da eficiência de custos dos recursos orçados expressa como a relação valor agregado/custo real 

Fórmula: IDC = VA/CR

**Interpretação**

<table>
  <tr>
    <th>Resultado</th>
    <th>Interpretação do Resultado</th>
  </tr>
  <tr>
    <td>IDC &gt; 1</td>
    <td>Custo mais baixo que o planejado</td>
  </tr>
  <tr>
    <td>IDC &lt; 1</td>
    <td>Custo mais alto que o planejado</td>
  </tr>
  <tr>
    <td>IDC = 1</td>
    <td>Custo conforme planejado</td>
  </tr>
</table>

#### 5.4 Índice de Desempenho de Prazos
Uma medida de eficiência do cronograma expressa como a relação do valor agregado/valor planejado.

Fórmula: IDP= VA/VP

**Interpretação**

<table>
  <tr>
    <th>Resultado</th>
    <th>Interpretação do Resultado</th>
  </tr>
  <tr>
    <td>IDP &gt; 1</td>
    <td>Adiantado</td>
  </tr>
  <tr>
    <td>IDP &lt; 1</td>
    <td>Atrasado</td>
  </tr>
  <tr>
    <td>IDP = 1</td>
    <td>No prazo</td>
  </tr>
</table>

### 6. Análise Tempo X Orçamento
Com a obtenção dos índices de Desempenho de Custos e de Desempenho de Prazos é possível fazer a relação deles e, consequentemente, avaliar o projeto perante isso, como pode ser observado no quadro abaixo:


<table>
  <tr>
    <th></th>
    <th>Atraso no cronograma</th>
    <th>Dentro do prazo</th>
    <th>Adiantado no cronograma</th>
  </tr>
  <tr>
    <td>Abaixo do orçamento</td>
    <td>São necessário mais dados</td>
    <td>Bom</td>
    <td>Bom</td>
  </tr>
  <tr>
    <td>Dentro do orçamento</td>
    <td>Ruim</td>
    <td>Bom</td>
    <td>Bom</td>
  </tr>
  <tr>
    <td>Acima do orçamento</td>
    <td>Ruim</td>
    <td>Bom</td>
    <td>São necessários mais dados</td>
  </tr>
</table>

Os campos _Atraso no Cronograma_ e _Abaixo do Orçamento_, assim como _Adiantado no Cronograma_ e _Acima do orçamento_ são taxados como “São necessários mais dados” porque não é possível analisar as atividades nestas condições.

Uma atividade acima do orçamento, porém, dentro do prazo, é considerada de bom desempenho por conta das peculiaridades do projeto, que é realizado num ambiente educacional.
## ## 