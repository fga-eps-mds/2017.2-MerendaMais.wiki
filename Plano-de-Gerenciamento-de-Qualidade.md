### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 27/09/2017 | 0.2 | Ferramentas e Técnicas | Roger Lenke |
| 27/09/2017 | 0.3 | Métricas de Qualidade | Roger Lenke |
| 27/09/2017 | 0.4 | Introdução | Allan Nobre |
| 27/09/2017 | 0.5 | Monitoramento e Controle | Allan Nobre |

-----

[1. Introdução](#1-introdução)

[2. Ferramentas e Técnicas](#2-ferramentas-e-técnicas)
* [2.1. Benchmarking](#21-benchmarking)
* [2.2. GQM](#22-gqm)

[3. Monitoramento e Controle](#3-monitoramento-e-controle)

[4. Referências Bibliográficas](#4-referências-bibliográficas)

-----

# 1. Introdução
<p align = "justify">O gerenciamento da qualidade do projeto trabalha para garantir que os requisitos do projeto, incluindo os requisitos do produto, sejam cumpridos e validados (<a href="#">PMBOK</a>. pág 227), e para tal fim, utiliza-se processos de medição que melhor se adequem ao projeto ao qual pretende-se aplicá-los.</p>

<p align = "justify"> Medição é o processo pelo qual são atribuídos números ou símbolos para descrever atributos de entidades do mundo real. No contexto de engenharia de software, a medição tem como objetivo avaliar o andamento de um projeto e verificar o seu progresso em relação a prazos, custos requisitos, e qualidade (<a href="#">FENTON; BIEMAN</a>. 2014).</p>

<p align = "justify"> O processo de medição também pode ser utilizado para que o projeto possa ser controlado e melhorado. Com as medições, cada aspecto do projeto se torna mais visível, de maneira que quando os artefatos gerados são comparados com linhas de base bem definidas é possível notar quais são os pontos do projeto que precisam de atenção e melhoria (<a href="#">FENTON; BIEMAN</a>. 2014).</p>

# 2. Ferramentas e Técnicas

## 2.1. Benchmarking 

<p align = "justify"> O benchmarking é uma técnica que envolve a comparação de práticas utilizadas em projetos reais com as de projetos comparáveis para identificar as melhores práticas, gerar idéias para melhorias e fornecer uma base para medir o desempenho. </p>

<p align = "justify"> Neste projeto, os projetos escolhidos para serem alvo desta técnica serão:</p>

* [Wikilegis](https://github.com/fga-gpp-mds/2016.2-WikiLegis), [Plataforma de Jogos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki) e [Escola X](https://github.com/fga-gpp-mds/2017.1-Escola-X/wiki/Plano-de-Gerenciamento-de-Qualidade), para benchmarking relacionado ao processo;
* [Cadernos API](https://github.com/fga-gpp-mds/2017.1-Cadernos-API/wiki), para benchmarking relacionado ao código.

## 2.2. GQM

<p align = "justify"> O GQM (Goal Question Metric), é um modelo para a realização de medições que baseia-se na seleção de métricas orientadas a objetivos de Medição do projeto e da organização. A ideia dessa abordagem é, que para cada meta estabelecida, identificam-se questões possíveis de serem respondidas com análise de medidas coletadas, dessa forma a medição passa a ser peça fundamental para alcançar as metas da organização.</p>

<p align = "justify"> O GQM faz uso da abordagem top down (de cima para baixo), que possui uma estrutura de três níveis:</p>

* **Nível conceitual**, onde são definido os objetivos da medição;
* **Nível operacional**, que levanta as questões para alcançar os objetivos; 
* **Nível de medida**, onde são definidas as métricas que irão resolver as questões geradas no nível anterior. 

<p align = "justify"> O planejamento integral do GQM pode ser encontrado no repositório <a href=https://github.com/FGA-MED/Ominitrix>Omnitrix</a>.
    
## 2.3. Revisão por pares

<p align = "justify">Revisão por pares é um método estático de verificação. Nesse método, um artefato qualquer é analisado por qualquer integrante da equipe, desde que este não seja o autor. O objetivo é encontrar defeitos no artefato. No projeto, a revisão por pares foi utilizada para que a documentação do software fosse analisada e sua qualidade garantida.</p>

# 3. Monitoramento e Controle

<p align = "justify"> Controlar a qualidade é o processo de monitoramento e registro dos resultados da execução das atividades de qualidade para avaliar o desempenho e recomendar as mudanças necessárias. Os principais benefícios deste processo incluem:</p>

1. Identificar as causas da baixa qualidade do processo ou do produto e recomendar e/ou tomar medidas para eliminá-las;

2. Validar a conformidade das entregas e do trabalho do projeto com os requisitos necessários à aceitação final especificados pelas principais partes interessadas.

<p align = "justify">O Monitoramento acontecerá a medida que as métricas forem coletadas, analisando-as para que decisões estratégicas sejam tomadas de acordo com a necessidade, caracterizando, por sua vez, o controle da qualidade.</p>

<p align = "justify">As ações de Monitoramento e Controle podem ser melhor visualizadas a partir do processo que segue:</p>
    
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-Grupo3/Imagens/Controle_de_Qualidade.png)

<p align = "justify">Primeiramente deve-se identificar qual artefato de software pretetende-se controlar a qualidade.</p>

<p align = "justify">No caso de ser um documento, é necessáio identificar um revisor, que possua conhecimento prévio a respeito do documento a ser revisado, após isso, deve-se aplicar a revisão por pares no artefato, de modo a identifcar defeitos que devem ser corrigidos de acordo com o que o contexto do projeto demanda. Correções satisfatórias validam o documento, e correções insatisfatórias podem demandar novos ciclos de revisão.</p>

<p align = "justify">No caso de ser o código, deve aplicar as Fases 3 e 4 do <i>GQM</i>, - Coletar e Interpretar Dados - de modo que seja possível analisar se as métricas estão satisfatórias ou não. Métrica satisfatórias validam o código, e insatisfatórias o levam a necessidade de aplicar refatoração, até que o próximo cliclo de coleta e interpretação dos dados aconteça, verificando novamente a qualidade do código através do <i>GQM</i>.</p>

# 4. Referências Bibliográficas

> PMI. *Um guia do conhecimento em gerenciamento de projetos.* Guia PMBOK® 5a. ed. - EUA: Project Management Institute, 2013

> FENTON, Norman; BIEMAN, James. Software Metrics: A Rigorous and Practical Approach. Terceira Edição. CRC Press. 1 de outubro de 2014. 617 páginas.
