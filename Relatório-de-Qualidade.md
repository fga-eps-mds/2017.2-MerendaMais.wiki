### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 26/09/2017 | 0.1 | Abertura do Documento | Allan, Hugo, Igor, Roger |
| 26/09/2017 | 0.2 | Benchmarking | Roger |
| 26/09/2017 | 0.3 | Objetivos de Medição | Allan |
| 26/09/2017 | 0.4 | Métricas | Hugo |
| 26/09/2017 | 0.5 | Questões | Igor |
| 26/09/2017 | 0.6 | Abstraction Sheet | Allan, Hugo, Igor, Roger |

-----

[1. Benchmarking](#1-benchmarking)

[2. GQM - Goals, Questions, Metrics](#2-gqm-goals-questions-metrics)
* [2.1. Obejetivos de Medição](#21-objetivos-de-medição)
* [2.2. Questões](#22-questões)
    * [2.2.1. Questões de manutenabilidade do sistema](#221-questões-de-manutenabilidade-do-sistema)
    * [2.2.2. Questões de Documentação do sistema](#222-questões-de-documentação-do-sistema)
    * [2.2.3. Questão de Produtividade da equipe](#223-questão-de-produtividade-da-equipe)
    * [2.2.4. Questão de Verificação de estimativas](#224-questão-de-verificação-de-estimativas)
* [2.3. Abstraction Sheet](#23-abstraction-sheet)
* [2.4. Métricas](#24-métricas)

-----

### 1. Benchmarking

| Projeto Analisado | Técnicas e Melhorias identificadas |
|:--:|:--:|
| Wikilegis | Documentação Objetiva |
| Plataforma de Jogos | Plano de Riscos do Projeto extremamente detalhado |
| Cadernos | Métricas para React Native |
| Escola X| Divisão entre Planos de Gerenciamento e Relatórios de Monitoramento e Controle |

### 2. GQM - Goals, Questions, Metrics

<p align = "justify"> A fundamentação teórica relacionada ao GQM, assim como o plano de análise para a definição dos objetivos de medição e as questões podem ser encontrados integralmente no repositório <a href=https://github.com/FGA-MED/Ominitrix>Ominitrix</a>.</p>
    
### 2.1 Objetivos de Medição

| Analisar | o código |
|--|--|
| Com o propósito de | garantir|
| Com respeito a | Manutenibilidade e qualidade |
| Sob o ponto de vista | dos membros do time de desenvolvimento   |
| No contexto da | software desenvolvido na disciplina de GPP/MDS |

| Analisar | os membros da equipe de desenvolvimento |
|----|--|
| Com o propósito de   | verificar|
| Com respeito a       | contribuição e aprendizado |
| Sob o ponto de vista | dos membros do time de desenvolvimento |
| No contexto da       | das disciplina de GPP/MDS |

| Analisar  | os dados planejados |
|----------------------|------------------------------------------------|
| Com o propósito de   | melhorar |
| Com respeito a       | precisão das estimativas feitas  |
| Sob o ponto de vista | dos membros da equipe de desenvolvimento  |
| No contexto da       | das disciplina de GPP/MDS |

| Analisar  | as entregas feitas |
|----------------------|------------------------------------------------|
| Com o propósito de   | validar |
| Com respeito a       | conformidade com as necessidades do cliente |
| Sob o ponto de vista | do cliente |
| No contexto da       | das disciplinas de GPP/MDS |

### 2.2 Questões

#### 2.2.1 Questões de manutenabilidade do sistema

* Quão manutenível é o código?

* Qual a complexidade do sistema implementado?

#### 2.2.2 Questões de Documentação do sistema

* Qual nível de documentação do código?

#### 2.2.3 Questão de Produtividade da equipe

* Qual a quantidade de commits realizados pelos integrantes da equipe?
* Quanto os integrantes dominam as tecnologias utilizadas no projeto?
* Qual a quantidade de horas trabalhadas pelos integrantes da equipe?

#### 2.2.4 Questão de Verificação de estimativas

* Quão corretas estão as estimativas levantadas?

### 2.3 _Abstraction Sheet_

- Garantir a Qualidade do código - Acompanhar a manutenibilidade do código produzido

<table>
	<tbody>
		<tr>
			<td>
                <p><b>Fatores da qualidade</b></p>
			</td>
			<td>
                <p><b>Fatores de Variação</b></p>
			</td>
		</tr>
		<tr>
			<td>
				<ul>
					<li>Qual a quantidade de linhas de código comentadas (CLOC - Commented Lines Of Code)?</li>
					<li>Qual a média de Complexidade Ciclomática?</li>
					<li>Qual a quantidade Linhas de Código (LOC)?</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>Linhas de Códgigo Comentadas (CLOC).</li>
					<li>Complexidade Ciclomática.</li>
					<li>Linhas de Código (LOC).</li>
				</ul>
			</td>
		</tr>
		<tr>
			<td>
                <p><b>Hipóteses de <em>Baselines</em></b></p>
			</td>
			<td>
                <p><b>Impacto na hipótese de<em> Baselines</em></b></p>
			</td>
		</tr>
		<tr>
			<td>
				<ul>
					<li>Alta Complexidade de Halstead no código fonte.</li>
					<li>Complexidade Ciclomática muito alta;</li>
					<li>Grande número de linhas de código, para um único método.</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>Métodos muito grande, aumentam a complexidade.</li>
					<li>Alta complexidade, dificulta a realização de testes, podendo gerar falhas.</li>
					<li>Difícil manutenibilidade, torna mais dificultoso encontrar falhas.</li>
				</ul>
			</td>
		</tr>
	</tbody>
</table>

- Acompanhamento de Produtividade da equipe de desenvolvimento - Observar a Proatividade da equipe

<table>
	<tbody>
		<tr>
			<td>
                <p><b>Fatores da qualidade</b></p>
			</td>
			<td>
                <p><b>Fatores de Variação</b></p>
			</td>
		</tr>
		<tr>
			<td>
				<ul>
					<li>Qual a média de atividades executadas pela equipe?</li>
					<li>Qual a quantidade de horas de trabalho?</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>Atividades realizadas.</li>
					<li>Horas trabalhadas.</li>
				</ul>
			</td>
		</tr>
		<tr>
			<td>
                <p><b>Hipóteses de <em>Baselines</em></b></p>
			</td>
			<td>
                <p><b>Impacto na hipótese de <em>Baselines</em></b></p>
			</td>
		</tr>
		<tr>
			<td>
				<ul>
					<li>Baixa média de atividades executadas.</li>
					<li>Poucas horas de trabalho.</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>Quanto mais horas de trabalho, maior quantidade de atividades realizadas.</li>
					<li>Quanto mais atividades executadas, maior produtividade da equipe.</li>
				</ul>
			</td>
		</tr>
	</tbody>
</table>

- Acompanhamento de planejamento - Observar o andamento segundo o planejamento

<table>
	<tbody>
		<tr>
			<td>
                <p><b>Fatores da qualidade</b></p>
			</td>
			<td>
                <p><b>Fatores de Variação</b></p>
			</td>
		</tr>
		<tr>
			<td>
				<ul>
					<li>O quanto o projeto está dentro do planejado?</li>
					<li>As atividades planejadas estão coesas com tempo estipulado?</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>Atividades do planejadas.</li>
					<li>Evolução do projeto.</li>
				</ul>
			</td>
		</tr>
		<tr>
			<td>
                <p><b>Hipóteses de <em>Baselines</em></b></p>
			</td>
			<td>
                <p><b>Impacto na hipótese de <em>Baselines</em></b></p>
			</td>
		</tr>
		<tr>
			<td>
				<ul>
					<li>Projeto está atrasado.</li>
					<li>As atividades planejadas, requerem mais tempo do que está previsto no planejamento.</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>Atividades mau planejadas, atrasam o progresso do projeto.</li>
					<li>Projeto atrasado, demanda mais tempo para a entrega.</li>
				</ul>
			</td>
		</tr>
	</tbody>
</table>


### 2.4 Métricas

| Métrica | LOC por método  | 
| :---: | :---: |  
| **Objetivo da medição** | Melhorar a manutenibilidade do código |
| **Fórmula** | LOC = SLOC - Comentários - String MultiLinha |
| **Escala da medição** | Absoluta |
| **Meta** | Estar entre 20 e 30, evitando chegar ou ultrapassar os 50 |

| Métrica | Complexidade ciclomática  | 
| :---: | :---: |  
| **Objetivo da medição** | Melhorar a manutenibilidade do código |
| **Escala da medição** | Absoluta |
| **Meta** | Manter abaixo de 20 |

| Métrica | CLOC (Commented Lines Of Code)  | 
| :---: | :---: |  
| **Objetivo da medição** | Melhorar a documentação do código  |
| **Escala da medição** | Absoluta |
| **Meta** | Ter um comentário entre 10 e 49 linhas de código |


