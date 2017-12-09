### Histórico de Revisões  

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
|---|---|---|---|
|09/12/2017 | 0.1 | Criação do Documento | Hugo Alves |

[1. Introdução](#1-introdução)  
[2. _Issues_](#2-issues)  
&nbsp;&nbsp;[2.1. Dúvidas](#21-dúvidas)  
&nbsp;&nbsp;[2.2. Novas Funcionalidades](#22-novas-funcionalidades)  
&nbsp;&nbsp;[2.3. Problema encontrado](#23-problema-encontrado)  
&nbsp;&nbsp;[2.4. Sistema de Grupos](#24-sistema-de-grupos)  
[3. _Swagger_](#3-swagger)  
[4. Considerações Finais](#4-considerações-finais)  


## 1. Introdução
<p align = "justify">Nesse projeto, foi utilizada a <a href="https://github.com/AppCivicoPlataforma/AppCivico">Nuvem Cívica</a>, que é uma plataforma para facilitar o acesso a dados abertos do governo para desenvolvedores, criada pelo TCU (Tribunal de Contas da União). Ela é uma API de serviços REST que provê informações abertas, como por exemplo, de escolas e estabelecimentos de saúde públicos e privados do Brasil, sobre a fabricação de remédios no país entre outros. Contudo, nesse projeto, foram usados os dados das escolas públicas.</p>
<p align = "justify">Porém, além de termos consumido os serviços que ela dispõe, também pudemos contribuir para sua evolução e esse documento tem a finalidade de mostrar como foi feito e o que foi aprendido com essa experiência.</p>

## 2. _Issues_
<p align = "justify">Para a comunicação com os desenvolvedores da Nuvem Cívica, foram utilizadas as <a href="https://github.com/AppCivicoPlataforma/AppCivico/issues">issues</a> disponíveis no <a href="https://github.com/AppCivicoPlataforma/AppCivico">repositório</a> da API. Com elas, foi possível tirar dúvidas, requisitar novas funcionalidades e alertar sobre algum problema encontrado, além de possuir a documentação necessária para seu uso.</p>

### 2.1 Dúvidas
<p align = "justify">O primeiro uso das <i>issues</i> na Nuvem Cívica foi justamente para a equipe tirar algumas dúvidas, pois era algo novo para todos. Com isso, foram reunidas algumas perguntas sobre a utilização da API, como no exemplo abaixo:</p>

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-MerendaMais/Imagens/NuvemCivica/pergunta1.png)

<p align = "justify">Elas foram respondidas rapidamente, sendo que nas respostas foram colocados links para uma pesquisa mais a fundo e a explicação em si de determinada pergunta, como é possível ver no exemplo abaixo:</p>

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-MerendaMais/Imagens/NuvemCivica/resposta1.png)

<p align = "justify">Toda a discussão desse exemplo pode ser encontrado <a href="https://github.com/AppCivicoPlataforma/AppCivico/issues/87">aqui</a>.</p>

### 2.2 Novas Funcionalidades
<p align = "justify">No decorrer do desenvolvimento da aplicação, tivemos algumas necessidades que a Nuvem Cívica ainda não provia. Por isso, a outra forma de contribuição foi a adição de novas funcionalidade, sendo que isso também aconteceu através das <i>issues</i>.</p>
<p align = "justify">Até o momento em que esse documento foi escrito (09/10/2017), foram requisitadas três novas funcionalidades, que são: </p>
<ul>
    <li align = "justify"><a href="https://github.com/AppCivicoPlataforma/AppCivico/issues/90"><b>Desativar conselheiros da Aplicação através do perfil</b></a> 
    </li>
    <li align = "justify"><a href="https://github.com/AppCivicoPlataforma/AppCivico/issues/92"><b>Manipulação de postagens através do Master Token da Aplicação </b></a>
    </li>
    <li align = "justify"><a href="https://github.com/AppCivicoPlataforma/AppCivico/issues/86"><b>Cadastro de Pessoa pelo CPF com e-mail opcional</b></a>
    </li>
</ul>
<p align = "justify">É possível notar que essas <i>issues</i> seguem um certo padrão, no qual o título é <i>Funcionalidade Requisitada</i>, seguido por uma descrição da nossa necessidade e muitas vezes o link das <i>issues</i> do projeto que têm relação com essa nova funcionalidade. Esses pedidos foram atendidos rapidamente, sendo que os <i>feedbacks</i>, tanto por parte da equipe da Nuvem Cívica quanto do grupo, sobre a nova funcionalidade, também foram feitas dentro da <i>issue</i>, que foi fechada quando o problema foi resolvido.</p>
<p align = "justify">Uma observação importante é que o <a href="https://github.com/AppCivicoPlataforma/AppCivico/issues/86">Cadastro de Pessoa pelo CPF com e-mail opcional</a> não foi implementado por ferir as regras do modelo de dados da Nuvem Cívica e por uma mudança de requisito após a reunião com a cliente, onde o <i>login</i> não seria mais realizado com o CPF, e sim com o e-mail, que é a forma atualmente aceita pela API. Mesmo assim, ela ficou para uma avaliação futura, caso seja necessária.</p>

### 2.3 Problema encontrado
<p align = "justify">Também foi encontrada uma falha na Nuvem Cívica no decorrer do projeto. Assim como foi feita para as dúvidas e requisição de novas funcionalidades, também foi aberta uma <i>issue</i> relatando o problema, que pode ser encontrada <a href="https://github.com/AppCivicoPlataforma/AppCivico/issues/91">aqui</a>.</p>
<p align = "justify">Por ser um problema de segurança, houve receio em expô-lo publicamente e essa falha ser usada de má fé antes de ser consertada. Entretanto ela foi encontrada e arrumada antes que algo pudesse acontecer, no qual o problema e as alterações feitas podem ser vistas na <a href="https://github.com/AppCivicoPlataforma/AppCivico/issues/91"><i>issue</i></a> correspondente.</p>

### 2.4 Sistema de Grupos
<p align = "justify">O sistema de criação de grupos de usuários que a Nuvem Cívica disponibiliza ainda não havia sido utilizado. Como foi necessário utilizar uma estrutura desse tipo, pudemos ter sido uns dos primeiros a usar e testar essa funcionalidade, gerando um <i>feedback</i> sobre seu funcionamento para os desenvolvedores da API.</p>

## 3. _Swagger_
<p align = "justify">O <i>Swagger</i> é uma ferramenta que tenta auxiliar a criação de APIs REST (que é utilizada pela Nuvem Cívica) em algumas tarefas, como modelagem, documentação, geração de código cliente-servidor, entre outras, sendo que sua documentação pode ser encontrada no próprio <a href ="https://swagger.io/specification/">site do <i>Swagger</i></a>.</p>
<p align = "justify">A Nuvem Cívica disponibiliza um <a href="http://mobile-aceite.tcu.gov.br/appCivicoRS/swagger/index.html?url=/appCivicoRS/v2/api-docs#">link</a> onde é possível testar as requisições que devem ser feitas no aplicativo, assim como o resultado delas e a documentação dos parâmetros necessários para realizá-la. Isso foi bastante utilizado no decorrer do projeto e facilitou bastante o entendimento de como a API funciona e como trabalhar com ela.</p>

## 4. Considerações Finais
<p align = "justify">Como a maioria do grupo nunca tinha contribuído, mesmo que indiretamente, com um software de terceiro, essa foi uma experiência bastante interessante e que deve ser levada para o resto da vida, tanto acadêmica como profissional. O GitHub facilita bastante a comunicação com o desenvolvedor através do uso das <i>issues</i>, além de deixar um histórico para o projeto que pode ser útil para outras pessoas no futuro.</p>
<p align = "justify">Além disso, para esse projeto, a comunicação com os mantenedores aconteceu de forma muito boa. Isso foi possível, muitas vezes, graças ao <a href="https://github.com/SkiaBr23">@SkiaBr23</a>, um dos responsáveis pela Nuvem Cívica, pois ele sempre tentou responder as <i>issues</i> que foram criadas rapidamente, além de também implementar o que era requisitado em um curto espaço de tempo, sendo que isso evitou um gargalo muito grande para o projeto.</p>
<p align = "justify">Abaixo pode-se ver as <i>issues</i> que foram abertas no <a href="https://github.com/AppCivicoPlataforma/AppCivico/issues">repositório</a> durante o desenvolvimento do projeto.</p>

![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-MerendaMais/Imagens/NuvemCivica/issues_nuvem_civica.png)