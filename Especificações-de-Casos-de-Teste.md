### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
|---|---|---|---|
|17/09/2017 | 0.1 | Iniciação do Documento | Maria Luiza |
|17/09/2017 | 0.2 | TC-UC01-Cadastrar conselheiro | Maria Luiza |
|18/09/2017 | 0.3 | TC-UC17-Atualizar informações de contato | Lucas Lermen |
|18/09/2017 | 0.4 | TC-UC18-Gerenciar Registro | Kamilla Costa|
|18/09/2017 | 0.5 | TC-UC02-Realizar Login | Gabriela Moraes|
|18/09/2017 | 0.6 | TC-UC14-Pesquisar Escola | Miguel Alves|
|22/09/2017 | 0.7 | TC-UC19-Mostrar Informações do Usuário | Lucas Lermen |


## Sumário

[TC - UC01 - Cadastrar conselheiro](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%B5es-de-Casos-de-Teste#tc-01----cadastrar-conselheiro-com-sucesso)

[TC - UC02 - Realizar Login](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%B5es-de-Casos-de-Teste#tc---uc02---realizar-login)

[TC - UC17 - Atualizar Informações de Contato](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%B5es-de-Casos-de-Teste#tc---uc17---atualizar-informa%C3%A7%C3%B5es-de-contato)

[TC - UC18 - Gerenciar Registro](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%B5es-de-Casos-de-Teste#tc---uc18---gerenciar-registro)

[TC - UC 14 - Pesquisar Escola](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%B5es-de-Casos-de-Teste#tc---uc-14---pesquisar-escola)

# UC01 - Cadastrar conselheiro

## TC 01 -  Cadastrar conselheiro com sucesso

## TC 01- Descrição
<p align = "justify">Esse caso de teste verificará se o Conselheiro foi cadastrado com sucesso.

## TC 01- Pré - condições
<p align = "justify">O Conselheiro deve ter acesso à Internet e com o aplicativo na aba de cadastro, a fim de realizar o cadastro com sucesso.

## TC 01- Pós - condições
<p align = "justify">O Conselheiro Presidente receberá uma notificação de que um novo cadastro foi feito e este irá validar se o Conselheiro continuará com o cadastro ou não. Mesmo sem a validação do Presidente o  Conselheiro terá acesso às funcionalidades do aplicativo e caso o Presidente não ratifique o cadastro, o cadastro apenas será excluído.

## TC 01 - Dados Necessários
| **Nome do campo** | **Descrição** |
| --- | --- |
| Nome | - |
| CPF | 00000000000 |
| Telefone | (XX)999999999 |
| E-mail | exemplo@dominio |
| Cargo | Opção: Presidente ou Conselheiro Comum |
| Segmento | Opção: Titular ou Suplente |
| Tipo do CAE | Opção: Estadual ou Municipal |
| CAE | Opção do CAE |

## TC 02 Campo 'Nome' inválido

## TC 02- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Nome’ for inválido.

## TC 02- Pré - condições
<p align = "justify">O campo ‘Nome’ foi preenchido de maneira inválida pelo usuário e o botão de cadastrar foi pressionado.


## TC 02- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “O nome deve conter de 3 a 50 caracteres, com apenas letras e espaços.” e o sistema deve retornar ao preenchimento do campo.

## TC 02 - Dados Necessários
Nome.


## TC 03 Campo 'CPF' inválido

## TC 03- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘CPF’ for inválido.

## TC 03- Pré - condições
<p align = "justify">O campo ‘CPF’ foi preenchido de maneira inválida pelo usuário e o botão de cadastrar foi pressionado.

## TC 03- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “CPF inválido. Tente novamente.” e o sistema deve retornar ao preenchimento do campo.

## TC 03 - Dados Necessários
CPF.

## TC 04 Campo 'Telefone' inválido

## TC 04- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Telefone’ for inválido.

## TC 04- Pré - condições
<p align = "justify">O campo ‘Telefone’ foi preenchido de maneira inválida pelo usuário e o botão de cadastrar foi pressionado.

## TC 04- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “O telefone deve conter o DDD, 2 dígitos, e 8 a 9 números.”; “Telefone inválido. Tente novamente.” e o sistema deve retornar ao preenchimento do campo.

## TC 04 - Dados Necessários
<p align = "justify">Telefone.

## TC 05 Campo 'E-mail' inválido

## TC 05- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘E-mail’ for inválido.

## TC 05- Pré - condições
<p align = "justify">O campo ‘E-mail’ foi preenchido de maneira inválida pelo usuário e o botão de cadastrar foi pressionado.

## TC 05- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “O email deve seguir o seguinte padrão: ‘exemplo@dominio’.”; “E-mail inválido. Tente novamente.” e o sistema deve retornar ao preenchimento do campo.

## TC 05 - Dados Necessários
<p align = "justify">E-mail.

## TC 06 Campo 'Cargo' inválido

## TC 06- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Cargo’ for inválido.

## TC 06- Pré - condições
<p align = "justify">O campo ‘Cargo’ foi preenchido de maneira inválida pelo usuário e o botão de cadastrar foi pressionado.

## TC 06- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Escolha uma opção de cargo.” e o sistema deve retornar ao preenchimento do campo.


## TC 06 - Dados Necessários
Cargo.

## TC 07 Campo 'Segmento' inválido

## TC 07- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Segmento’ for inválido.

## TC 07- Pré - condições
<p align = "justify">O campo ‘Segmento’ foi preenchido de maneira inválida pelo usuário e o botão de cadastrar foi pressionado.

## TC 07- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Escolha uma opção de segmento.” e o sistema deve retornar ao preenchimento do campo.


## TC 07 - Dados Necessários
<p align = "justify">Segmento.

## TC 08 Campo 'Tipo do CAE' inválido

## TC 08- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Tipo do CAE’ for inválido.

## TC 08- Pré - condições
<p align = "justify">O campo ‘Tipo do CAE’ foi preenchido de maneira inválida pelo usuário e o botão de cadastrar foi pressionado.

## TC 08- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Escolha uma opção de tipo do CAE.” e o sistema deve retornar ao preenchimento do campo.

## TC 08 - Dados Necessários
<p align = "justify">Tipo do CAE.

## TC 09 Campo 'Estado/Município' inválido

## TC 09- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Estado/Município’ for inválido.

## TC 09- Pré - condições
<p align = "justify">O campo ‘Estado/Município’ foi preenchido de maneira inválida pelo usuário e o botão de cadastrar foi pressionado.

## TC 09- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Escolha uma opção para o seu Estado/Município.” e o sistema deve retornar ao preenchimento do campo.

## TC 09 - Dados Necessários
<p align = "justify">Estado/Município.

## TC 10 Campo 'Nome' nulo

## TC 10- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Nome’ for nulo.

## TC 10- Pré - condições
<p align = "justify">O campo ‘Nome’ não foi preenchido e o botão de cadastrar foi pressionado.

## TC 10- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco.” e o sistema deve retornar ao preenchimento do campo.

## TC 10 - Dados Necessários
<p align = "justify">Nome.

## TC 11 Campo 'CPF' nulo

## TC 11- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘CPF’ for nulo.

## TC 11- Pré - condições
<p align = "justify">O campo ‘CPF’ não foi preenchido e o botão de cadastrar foi pressionado.

## TC 11- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco.” e o sistema deve retornar ao preenchimento do campo.

## TC 11 - Dados Necessários
<p align = "justify">CPF.

## TC 12 Campo 'Telefone' nulo

## TC 12- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Telefone’ for nulo.

## TC 12- Pré - condições
<p align = "justify">O campo ‘Telefone’ não foi preenchido e o botão de cadastrar foi pressionado.

## TC 12- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco.” e o sistema deve retornar ao preenchimento do campo.

## TC 12 - Dados Necessários
<p align = "justify">Telefone.

## TC 13 Campo 'E-mail' nulo

## TC 13- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘E-mail’ for nulo.

## TC 13- Pré - condições
<p align = "justify">O campo ‘E-mail’ não foi preenchido e o botão de cadastrar foi pressionado.

## TC 13- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco.” e o sistema deve retornar ao preenchimento do campo.

## TC 13 - Dados Necessários
E-mail.

## TC 14 Campo 'Cargo' nulo

## TC 14- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Cargo’ for nulo.

## TC 14- Pré - condições
<p align = "justify">O campo ‘Cargo’ não foi preenchido e o botão de cadastrar foi pressionado.

## TC 14- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco.” e o sistema deve retornar ao preenchimento do campo.

## TC 14 - Dados Necessários
<p align = "justify">Cargo.

## TC 15 Campo 'Segmento' nulo

## TC 15- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Segmento’ for nulo.

## TC 15- Pré - condições
<p align = "justify">O campo ‘Segmento’ não foi preenchido e o botão de cadastrar foi pressionado.

## TC 15- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco.” e o sistema deve retornar ao preenchimento do campo.

## TC 15- Dados Necessários
<p align = "justify">Segmento.

## TC 16 Campo 'Tipo do CAE' nulo

## TC 16- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Tipo do CAE’ for nulo.

## TC 16- Pré - condições
<p align = "justify">O campo ‘Tipo do CAE’ não foi preenchido e o botão de cadastrar foi pressionado.

## TC 16- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco.” e o sistema deve retornar ao preenchimento do campo.

## TC 16- Dados Necessários
<p align = "justify">Tipo do CAE.

## TC 17 Campo 'Estado/Município' nulo

## TC 17- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro quando o campo ‘Estado/Município’ for nulo.

## TC 17- Pré - condições
<p align = "justify">O campo ‘Estado/Município’ foi preenchido e o botão de cadastrar foi pressionado.

## TC 17- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco.” e o sistema deve retornar ao preenchimento do campo.

## TC 17 - Dados Necessários
<p align = "justify">Estado/Município.

## TC 18 CPF já consta no Banco de Dados

## TC 18- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro caso seja informado um CPF já cadastrado no banco de dados.

## TC 18- Pré - condições
<p align = "justify">O usuário informou um CPF já cadastrado e botão de cadastrar foi acionado.

## TC 18- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “O CPF informado já foi cadastrado. Informe outro” e o sistema deve retornar ao preenchimento dos campos.

## TC 18 - Dados Necessários
<p align = "justify">CPF.

## TC 19 E-mail já consta no Banco de Dados

## TC 19- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro caso seja informado um e-mail já cadastrado no banco de dados

## TC 19- Pré - condições
<p align = "justify">O usuário informou um e-mail já cadastrado e botão de cadastrar foi acionado.

## TC 19- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “O E-mail informado já foi cadastrado. Informe outro” e o sistema deve retornar ao preenchimento dos campos.

## TC 19 - Dados Necessários
<p align = "justify">E-mail.

## TC 20 Telefone já consta no Banco de Dados

## TC 20- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir o cadastro caso seja informado um telefone já cadastrado no banco de dados.

## TC 20- Pré - condições
<p align = "justify">O usuário informou um telefone já cadastrado e botão de cadastrar foi acionado.

## TC 20- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “O telefone informado já foi cadastrado. Informe outro” e o sistema deve retornar ao preenchimento dos campos.

## TC 20 - Dados Necessários
<p align = "justify">Telefone.

# UC02 - Realizar Login

## TC 01 - Login realizado com sucesso

## TC 01- Descrição
<p align = "justify">Este caso de teste verificará se o usuário está cadastrado no banco de dados e se preencheu os dados corretamente.

## TC 01- Pré - condições
<p align = "justify">O usuário deve estar cadastrado no sistema e deve ter inserido os dados de login corretamente.

## TC 01- Pós - condições
<p align = "justify">O usuário terá acesso a tela principal do aplicativo.

## TC 01 - Dados Necessários
| **Nome do campo** | **Descrição** |
| --- | --- |
| CPF | 123.456.789-11 |
| Senha (Presidente) | Texto com no mínimo “” caracteres e no máximo “” caracteres|

## TC 02 - Falha no Login

## TC 02- Descrição
<p align = "justify">Este caso de teste verificará se o usuário não está cadastrado ou se preencheu os dados de maneira incorreta.

## TC 02- Pré - condições
<p align = "justify">O usuário não está cadastrado ou inseriu os dados de forma incorreta.

## TC 02- Pós - condições
<p align = "justify">O sistema exibirá uma mensagem de erro e requisitará a inserção de dados novamente.

| **Campo** | **Mensagem de Erro** |
| --- | --- |
| CPF | “CPF inválido. Digite novamente!” |
| Senha (Presidente) | "Senha incorreta. Digite novamente!”|
## TC 02 - Dados Necessários
<p align = "justify">CPF e senha (presidente).


# UC17 - Atualizar Informações de Contato

## TC 01 - Atualizar informações com sucesso

## TC 01- Descrição
<p align = "justify">Esse caso de teste verificará se as informações para contato(E-mail e telefone) do usuário(Conselheiro) foram alteradas com sucesso.

## TC 01- Pré - condições
<p align = "justify">O usuário deve ter acesso à Internet, estar logado no aplicativo e preencher os campos de forma válida.

## TC 01- Pós - condições
<p align = "justify">Os dados de contato do usuário devem ser alterados conforme o preenchimento e deve ser exibida a mensagem “Alteração realizada com sucesso”.

## TC 01 - Dados Necessários
E-mail e telefone.

## TC 02 - Campo ‘E-mail’ inválido

## TC 02- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir a alteração de dados quando o campo ‘E-mail’ seja inválido.

## TC 02- Pré - condições
<p align = "justify">O campo ‘E-mail’ foi preenchido de maneira inválida pelo usuário e botão de alterar dados foi pressionado.

## TC 02- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Preencha o E-mail de maneira correta(exemplo@dominio)” e o sistema deve retornar ao preenchimento dos campos.

## TC 02 - Dados Necessários
E-mail.


## TC 03 - Campo ‘Telefone’ inválido

## TC 03- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir a alteração de dados quando o campo ‘Telefone’ seja inválido.

## TC 03- Pré - condições
<p align = "justify">O campo ‘Telefone’ foi preenchido de maneira inválida e o botão de alterar dados foi pressionado.

## TC 03- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Preencha o Telefone de maneira correta(XX xxxxxxxx ou XX xxxxxxxxx ) ” e o sistema deve retornar ao preenchimento dos campos.

## TC 03 - Dados Necessários
Telefone.

## TC04 - Campo ‘E-mail’ nulo

## TC 04- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir a alteração de dados quando o campo ‘E-mail’ seja nulo.

## TC 04- Pré - condições
<p align = "justify">O campo ‘E-mail’ não foi preenchido e o botão de alterar dados foi pressionado.

## TC 04- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco” e o sistema deve retornar ao preenchimento dos campos.

## TC 04 - Dados Necessários
Email.

## TC05 - Campo ‘Telefone’ nulo

## TC 05- Descrição
<p align = "justify">Este caso de teste tem como objetivo impedir a alteração de dados quando o campo ‘Telefone’ seja nulo.

## TC 05- Pré - condições
<p align = "justify">O campo ‘Telefone’ não foi preenchido e o botão de alterar dados foi pressionado.

## TC 05- Pós - condições
<p align = "justify">Deve ser exibida a mensagem “Não são permitidos campos em branco” e o sistema deve retornar ao preenchimento dos campos.

## TC 05 - Dados Necessários
Telefone.

## TC 06 - E-mail já consta no banco de dados

## TC 06 - Descrição
Este caso de teste tem como objetivo impedir a alteração de dados caso seja informado um e-mail já cadastrado no banco de dados.

## TC 06 - Pré - Condições
O usuário informou um e-mail já cadastrado e botão de alterar dados foi acionado.

## TC 06 - Pós - Condições
Deve ser exibida a mensagem “O E-mail informado já foi cadastrado. Informe outro” e o sistema deve retornar ao preenchimento dos campos.

## TC 06 - Dados Necessários
E-mail.


## TC 07 - Telefone já consta no banco de dados

## TC 07 - Descrição
Este caso de teste tem como objetivo impedir a alteração de dados caso seja informado um telefone já cadastrado no banco de dados.

## TC 07 - Pré - Condições
O usuário informou um telefone já cadastrado e botão de alterar dados foi acionado.

## TC 07 - Pós - Condições
Deve ser exibida a mensagem “O Telefone informado já foi cadastrado. Informe outro” e o sistema deve retornar ao preenchimento dos campos.

## TC 07 - Dados Necessários
Telefone.


# UC18 - Gerenciar Registro

## TC 01 - Aceitar cadastro do conselheiro

## TC 01- Descrição
<p align = "justify">Esse caso de teste verificará se foi validado o cadastro dos      conselheiros quando o presidente aceita o registro.

## TC 01- Pré - condições
<p align = "justify">É necessário que o usuário esteja cadastro e logado como presidente, esteja na aba de validação de cadastros do aplicativo, possua acesso a internet e os dados de cadastro do conselheiro estejam condizentes com um dos conselheiros pertencentes ao CAE do respectivo presidente, para que esse possa aceitar esse registro, apertando o botão “Aceitar”.


## TC 01- Pós - condições
<p align = "justify">Após a aceitação do cadastro do conselheiro aparecerá uma mensagem de confirmação para o presidente “Conselheiro validado com sucesso.” e o conselheiro ficará mantido na aplicação.


## TC 01 - Dados Necessários
Os dados que serão analisados pelo presidente são:

-Nome

-CPF

-Telefone

-Email

-Cargo

-Segmento que representa

-Tipo de CAE

-CAE


## TC 02 - Negar cadastro do conselheiro

## TC 02- Descrição
<p align = "justify">Esse caso de teste verificará se foi negado o cadastro dos      conselheiros quando o presidente não aceita o registro.


## TC 02- Pré - condições
<p align = "justify">É necessário que o usuário esteja cadastro e logado como presidente, esteja na aba de validação de cadastros do aplicativo, possua acesso a internet e os dados de cadastro do conselheiro não estejam condizentes com um dos conselheiros pertencentes ao CAE do respectivo presidente, para que esse possa negar esse registro, apertando o botão “Negar”.



## TC 02- Pós - condições
<p align = "justify">Após a negação do cadastro do conselheiro aparecerá uma mensagem  para o presidente “Cadastro negado com sucesso.”, e o registro deve ser retirado da aplicação.

## TC 02 - Dados Necessários
Os dados que serão analisados pelo presidente são:

-Nome

-CPF

-Telefone

-Email

-Cargo

-Segmento que representa

-Tipo de CAE

-CAE


# UC 14 - Pesquisar Escola

## TC 01 - Pesquisar Escola com Sucesso

## TC 01- Descrição
<p align = "justify">Este caso de teste verificará se a busca por uma escola foi executada com sucesso.

## TC 01- Pré - condições
<p align = "justify">O usuário deve ter escolhido a opção “Pesquisar Escola” e inserir a frase para a pesquisa desejada.

## TC 01- Pós - condições
<p align = "justify">O sistema irá retornar uma lista com os resultados das escolas que foram encontradas na busca.

## TC 01 - Dados Necessários
| Nome do Campo | Descrição                                                 |
|---------------|-----------------------------------------------------------|
| Pesquisa      | “ Frase com letras e números, sem caracteres especiais. ” |

## TC 02 -  Pesquisa sem resultado

## TC 02- Descrição
<p align = "justify">Esse caso de teste verificará se a busca não encontrou resultados.

## TC 02- Pré - condições
<p align = "justify">	O usuário deve ter escolhido a opção “Pesquisar Escola” e inserir a frase para a pesquisa desejada.

## TC 02- Pós - condições
<p align = "justify">O sistema não retornará nada na lista de pesquisa feita pelo usuário, pois não encontrou resultado para aquela frase. A escola pode não estar cadastrada, não existir ou ainda o usuário pode ter inserido algo errado na pesquisa.

## TC 02 - Dados Necessários
| Nome do Campo | Descrição                                                 |
|---------------|-----------------------------------------------------------|
| Pesquisa      | “ Frase com letras e números, sem caracteres especiais. ” |


## TC 03 -  Pesquisa em branco

## TC 03- Descrição
<p align = "justify">Esse caso de teste verificará o resultado para uma busca em branco.

## TC 03- Pré - condições
<p align = "justify">	O usuário deve ter escolhido a opção “Pesquisar Escola” e realizar a busca com o campo Pesquisa em branco.

## TC 03- Pós - condições
<p align = "justify">O sistema retornará uma lista com todas as escolas cadastradas relacionadas ao CAE do Conselheiro. Mostrará todas as escolas cadastradas de seu município ou da Federação.

## TC 03 - Dados Necessários
| Nome do Campo | Descrição          |
|---------------|--------------------|
| Pesquisa      | "Campo em branco." |


# UC 19 - Mostrar Informações do Usuário

## TC 01 - Apresentar as informações do usuário

## TC 01 - Descrição
Esse caso de teste verificará se os dados do usuário serão apresentados na tela de acordo com os dados cadastrados.

## TC 01 - Pré - Condições
O usuário deve estar logado;
O usuário deve ter acesso a internet;
O usuário deve entrar na tela de exibir informações de perfil

## TC 01 - Pós - Condições
Os dados do usuário são apresentados

## TC 01 - Dados Necessários
Nenhum

