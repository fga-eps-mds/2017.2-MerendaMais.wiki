## EVM

Para a utilização da EVM(Earned Value Management) na metodologia ágil foi necessário a realização de algumas adaptações, se comparado a EVM utilizado na metodogia tradicional. Uma dessas adaptações é a utilização de pontos de história para o calculo de esforço, diferente de horas trabalhadas utilizadas na metodologia da <i>Release I</i>.

Ao início da <i>Release II</i>, os planejamentos e a priorização das histórias, que seriam desenvolvidas na <i>Sprint</i>, era, feitos <i>Just-In-Time</i>. 

Posteriormente, entre as <i>Sprint</i> quatro e cinco foi construido um <i>Roadmap</i> para informar a cliente das histórias planejadas até o final da <i>Release</i>, ou seja, uma visão geral do projeto. A partir da concepção do <i>Roadmap</i>, a equipe ainda continuou a utilizar o planejamento <i>Just-In-Time</i>, mas consultando o <i>Roadmap</i> fazendo alterações caso necessário.

O custo estava baseado em pontos planejados além dos  pontos adicionados a sprint. Pelo fato do planejamento e priorização do histórias serem <i>Just-In-Time</i>, os pontos planejados da Release e a porcentagem concluída por sprint é obitida ao final da Release.

## Valor Planejado (PV) e Custo Real (AC)

A EVM foi toda baseada no valor da <i>Sprint</i>, ou seja, independentemente de quantos pontos fossem planejados para aquela <i>Sprint</i> específica, o custo dela não mudaria. Ou seja, o custo real não seria abaixo e nem acima do que foi planejado, ele seria igual, mesmo que a equipe não entregasse ou entregasse além do que foi planejado.

## Valor Agregado (EV)

Diferente do valor planejado e do custo real, o valor agregado se difere em cada <i>Sprint</i> dependendo do desempenho da equipe na mesma. O valor agregado é um indicador da produtividade da equipe refletida no custo, onde é possível perceber se a equipe está fazendo as entregas conforme o planejado. Para o cálculo do valor agregado, é necessário saber a Porcentagem Concluída na <i>Sprint</i> e o Valor Planejado (PV).

| PPC = PC / PP | 
| -------- | 
| **EV = PPC * PV** |

Onde, PPC = Porcentagem Concluída na <i>Sprint</i>, PC = Pontos Concluídos e PP = Pontos Planejados

## Variação do Custo (CV) e Variação do Prazo (SV)

As variações de custo e de prazo tiveram valores iguais em todas as _sprints_ por consequência de serem calculadas de acordo com o custo real e valor planejado, respectivamente.

| CV = EV - AC | 
| -------- | 
| **SV = EV - PV** |

## Índice de Desempenho de Custo (CPI) e Índice de Desempenho de Prazo (SPI)

Assim como as variações, os índices refletiram a mesma característica, onde seus valores são iguais nas _sprints_. A fórmula para o cálculo destes índices encontra-se abaixo:

| CPI = EV / AC | 
| -------- | 
| **SPI = EV / PV** |

## Dados ao final da Release

[[Imagens/Evm/ValorAgregadoFinal.png]]

<p align="justify">A EVM completa pode ser acessada na seguinte <a href="https://docs.google.com/spreadsheets/d/1N20iY-jkHXJYYs-wO9GUA9ots0cHtNE5raOGMOqapQQ/edit#gid=0">planilha</a> no drive.</p>

### Gráficos

[[Imagens/Evm/Evm_8.png]]
[[Imagens/Evm/Variacao_8.png]]
[[Imagens/Evm/Indice_8.png]]