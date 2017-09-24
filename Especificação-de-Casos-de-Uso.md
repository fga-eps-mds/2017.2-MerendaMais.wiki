### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
|---|---|---|---|
|12/09/2017 | 0.1 | Iniciação do Documento | Gabriela Moraes, Lucas Lermen |
|12/09/2017 | 0.2 | UC01- Cadastrar Conselheiro  | Maria Luiza |
|12/09/2017 | 0.3 | UC17- Atualizar informações de contato  | Lucas Lermen |
|12/09/2017 | 0.4 | UC18- Gerenciar Registro | Kamilla Costa |
|12/09/2017 | 0.5 | UC02- Realizar Login| Gabriela Moraes |
|13/09/2017 | 0.6 | UC14- Pesquisar Escola| Miguel Alves |
|14/09/2017 | 0.7 | UC17- Atualizar informações de contato(Atualização)  | Lucas Lermen |
|17/09/2017 | 0.8 | UC18- Gerenciar Registro(Atualização) | Kamilla Costa |
|18/09/2017 | 0.9 | UC02- Realizar Login(Atualização) | Gabriela Moraes |
|24/09/2017 | 1.0 | UC19- Visualizar Informações do Perfil | Gabriela Moraes |

## Sumário
[UC01 - Cadastrar conselheiro](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc01---cadastrar-conselheiro)

[UC02 - Fazer login](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc02---fazer-login)

[UC17 - Atualizar informações de contatp](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc17---atualizar-informa%C3%A7%C3%B5es-de-contato)

[UC18 - Gerenciar registro](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc18---gerenciar-registro)

[UC14 - Pesquisar escola](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso#uc14---pesquisar-escola)

[UC19 - Visualizar Informações do Perfil](https://github.com/fga-gpp-mds/2017.2-Grupo3/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso/_edit#uc19---visualizar-informa%C3%A7%C3%B5es-do-perfil)

# UC01 - Cadastrar conselheiro

## 1 - Descrição 
Esta funcionalidade define a operação de cadastrar o conselheiro no sistema.

## 2 - Atores
Conselheiro e Presidente.

## 3 - Condições

### 3.1 Pré - condições
O usuário deve ter acesso à internet.

### 3.2 Pós - condições
Cadastro com sucesso de um novo conselheiro.

## 4 - Fluxo de eventos

### 4.1 Fluxo principal
Este fluxo se inicia quando o conselheiro deseja se cadastrar no sistema.

1- O conselheiro seleciona a opção “Cadastro” .

2- O sistema direciona para o relatório de dados.

3- No relatório de cadastro o conselheiro deve preencher os campos:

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

4- O conselheiro preenche os dados e aperta “Concluir”.

5-  O sistema valida os campos preenchidos. **[FE01][FE02][FE03][FE04][FE05][FE06][FE07][FE08][FE09]**.

6- O cadastro é finalizado.

### 4.2 Fluxo de exceção

**[FE01] Validação do nome**

<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo de nome de maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 3.

**[FE02] Validação do CPF**

<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo de CPF de maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 3.

**[FE03] Validação do Telefone**

<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo de Telefone e maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 3.

**[FE04] Validação do E-mail**

<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo de Email de maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 3.

**[FE05] Validação do Cargo**

<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo de cargo de maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 3.

**[FE06] Validação do Segmento**

<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo de segmento de maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 3.

**[FE07] Validação do tipo do Conselho de Alimentação Escolar**

<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo do tipo do Conselho de Alimentação Escolar de maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 3.

**[FE08] Validação do Conselho de Alimentação Escolar (CAE)**

<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo de Conselho de Alimentação Escolar (CAE) de maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 3.

**[FE09] Validação da existência do usuário no sistema**

<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher todos os campos de dados de um conselheiro que já está cadastrado, o sistema exibirá uma mensagem comunicando a existência do usuário.

## 5 - Regras de negócio

| **Nome do campo** | **Formato** | **Obrigatoriedade** | **Descrição** |
| --- | --- | --- | --- |
| Nome | Nome deve ter de 3 a 50 caracteres, sem número e caracteres especiais.  | Sim | - |
| CPF | Número com 11 algarismos, sem símbolos e letras. | Sim | 00000000000 |
| Telefone | Dois números para o DDD e 8 ou 9 números. | Sim | (XX)999999999 |
| E-mail | E-mail deve ter de 5 a 50 caracteres, podendo ser letras, números e caracteres especiais. | Sim | exemplo@dominio |
| Cargo | Escolher a opção entre Presidente e Conselheiro Comum. | Sim | Opção: Presidente ou Conselheiro Comum |
| Segmento | Escolher a opção entre Titular e Suplente. | Sim | Opção: Titular ou Suplente |
| Tipo do CAE | Escolher a opção entre Estadual e Municipal. | Sim | Opção: Estadual ou Municipal |
| CAE | CAE deve ter de 5 a 50 caracteres, sem números e caracteres especiais. | Sim | Opção do CAE |

# UC02 - Fazer login

## 1 - Descrição 
<p align = "justify">Esta funcionalidade é responsável por logar o usuário para que ele possa acessar as funcionalidades restritas. Para isso, é necessário que o usuário insira o CPF e, no caso do presidente, uma senha, ambos cadastrados previamente.

## 2 - Atores
<p align = "justify">Conselheiro e presidente.

## 3 - Condições

### 3.1 Pré - condições
1. O usuário deve ter acesso à internet
2. O usuário deve possuir cadastro na aplicação.

### 3.2 Pós - condições
1. O usuário será direcionado para a tela principal do aplicativo.

## 4 - Fluxo de eventos

### 4.1 Fluxo principal
Este fluxo se inicia quando o usuário deseja fazer o login na aplicação:

1.O usuário seleciona a opção “Login”;

2.O sistema redireciona o usuário para tela de login;

3.O usuário seleciona a opção “Conselheiro”;

4.É solicitado o preenchimento do campo CPF;

5.O usuário clica no botão “Entrar”;

6.O sistema valida os dados; [FE01]

7.O sistema redireciona para a tela principal da aplicação;

8.O caso de uso se encerra.

### 4.2 Fluxo Alternativo
Este fluxo se inicia quando o usuário seleciona a opção “Presidente”:

1.É solicitado o preenchimento dos campos CPF e senha;

2.O usuário clica no botão “Entrar”;

3.O sistema valida os dados; [FE01][FE02] 

4.O sistema redireciona para a tela principal da aplicação;

5.O caso de uso se encerra.

### 4.3 Fluxo de exceção
**[FE01] Validação do CPF**
<p align = "justify">No passo 6 do fluxo principal ou no passo 3 do fluxo alternativo, quando o usuário preencher o campo do CPF de maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 4 do fluxo principal ou o passo 1 do fluxo alternativo.

**[FE02] Validação da senha**
<p align = "justify">No passo 3 do fluxo alternativo, quando o usuário preencher o campo da senha de maneira inválida ou não preencher, o sistema exibirá uma mensagem de erro e retomará o passo 1 do fluxo alternativo.


## 5 - Regras de negócio
| **Nome do campo** | **Formato** | **Obrigatoriedade** |
| --- | --- | --- | 
| CPF | Número com 11 dígitos  | Sim |
| Senha(Presidente) | Texto com no mínimo “” caracteres e no máximo “” caracteres | Sim |


# UC17 - Atualizar informações de contato

## 1 - Descrição 

<p align ="justify">Esta funcionalidade define a operação de atualizar informações utilizadas para contatar um conselheiro, e-mail e telefone. 

## 2 - Atores

Conselheiro e presidente.
## 3 - Condições

### 3.1 Pré - condições

1. O usuário deve ter acesso à internet;
2. O usuário deve possuir cadastro na aplicação;
3. O usuário deve estar logado na aplicação.
### 3.2 Pós - condições

1. Os dados do usuário são alterados.

## 4 - Fluxo de eventos

### 4.1 Fluxo principal

1. O conselheiro seleciona a opção “Editar informações” ;
2. O sistema direciona para o relatório de dados;
3. No relatório de cadastro o conselheiro deve preencher, dentre os campos de telefone e email, os dos dados a serem alterados; 
4. O conselheiro preenche os dados e aperta “Concluir”;
5. O sistema valida os campos preenchidos; **[FE01][FE02]**
6. A seguinte mensagem é apresentada: “Alteração realizada com sucesso”
7. A atualização de dados é finalizada.

### 4.2 Fluxo de exceção

**[FE01] Validação do email**
<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo de email de maneira inválida, o sistema exibirá a mensagem “Preencha o E-mail de maneira correta(exemplo@dominio) ” e retomará o passo 3. Se o usuário não preencher o campo e-mail, aparecerá a mensagem: “Não são permitidos campos em branco” e retorna ao passo 3. Se o e-mail  já existir no banco de dados o sistema apresenta a mensagem “O E-mail informado já foi cadastrado. Informe outro” e retorna ao passo 3.

**[FE02] Validação do telefone**
<p align = "justify">No passo 5 do fluxo principal, quando o conselheiro preencher o campo de telefone de maneira inválida ou não preencher, o sistema exibirá a mensagem “Preencha o Telefone de maneira correta(XX xxxxxxxx ou XX xxxxxxxxx )” e retomará o passo 3. Se o usuário não preencher o campo telefone, aparecerá a mensagem: “Não são permitidos campos em branco” e retorna ao passo 3. Se o e-mail  já existir no banco de dados o sistema apresenta a mensagem “O Telefone informado já foi cadastrado. Informe outro” e retorna ao passo 3.


## 5 - Regras de negócio

| **Nome do campo** | **Formato** | **Obrigatoriedade** |
| --- | --- | --- |
| E-mail | exemplo@dominio | Sim |
| Telefone | (DDD) xxxxxxxxx ou (DDD) xxxxxxxx | Sim |

# UC18 - Gerenciar registro

## 1 - Descrição 
<p align ="justify">O gerenciar registro está relacionado a permissão que apenas o presidente poderá dar a cada novo registro de um conselheiro.

## 2 - Atores
Presidente
## 3 - Condições

### 3.1 Pré - condições
1.Acesso a internet.

2.Ter um cadastro como presidente.

3.Estar logado como presidente.

4.Validar cadastro de novos conselheiros cadastrados.

### 3.2 Pós - condições
<p align ="justify">O gerenciamento de registro será concluído assim que todos os novos cadastros forem validados.

## 4 - Fluxo de eventos

### 4.1 Fluxo principal
1.O sistema lista todos os novos cadastros dos conselheiros.

2.O presidente valida cada um dos novos conselheiros cadastrados.

3.Validação concluída.

# UC14 - Pesquisar escola

## 1 - Descrição 
<p align ="justify">Esta funcionalidade é responsável por pesquisar uma escola no sistema. Tal pesquisa é feita através do nome da escola.

## 2 - Atores
<p align ="justify">Conselheiro e Presidente.

## 3 - Condições

### 3.1 Pré - condições
1. O usuário deve ter realizado Login. 
2. A escola deve estar cadastrada no sistema.

### 3.2 Pós - condições
1. Uma lista com o resultado da pesquisa é exibida ao usuário.

## 4 - Fluxo de eventos

### 4.1 Fluxo principal
<p align ="justify">Esse fluxo se inicia quando o usuário seleciona a pesquisa no menu principal.
1. O usuário seleciona a opção “Pesquisar”.


2. O sistema revela ao Usuário a barra de pesquisa.
3. O Usuário deve preencher o campo com os dados desejados.
4. O Usuário clica no botão “Pesquisar”.
5. O sistema busca em seus registros a informação desejada.
6. O sistema retorna ao Usuário o resultado da busca.

### 4.2 Fluxo alternativo
<p align ="justify">Esse fluxo acontece quando a funcionalidade é acessada dentro da execução de outra funcionalidade, no caso “Agendar Visita”.


1. O Usuário seleciona  “Agendar Visita”.
2. No passo x do UC10 o sistema revela ao Usuário a barra de pesquisa.
3. O Usuário deve preencher o campo com os dados desejados. 
4. O Usuário clica no botão “Pesquisar”.
5. O sistema busca em seus registros a informação desejada.
6. O sistema retorna ao Usuário o resultado da busca.
7. O sistema retorna ao caso de uso anterior.

### 4.2 Fluxo de exceção

## 5 - Regras de negócio
| Nome do Campo | Formato                                              | Obrigatoriedade |
|---------------|------------------------------------------------------|-----------------|
| Pesquisa      | Frase com letras e números, sem caracteres especiais | Sim             |

# UC19 - Visualizar Informações do Perfil

## 1 - Descrição 
<p align = "justify">Esta funcionalidade é responsável por mostrar as informações que o usuário cadastrou no sistema.


## 2 - Atores
<p align = "justify">Conselheiro e presidente.

## 3 - Condições

### 3.1 Pré - condições
1.O usuário deve ter acesso à internet.

2.O usuário deve possuir cadastro na aplicação.

3.O usuário deve estar logado.


### 3.2 Pós - condições
1.Serão exibidas as informações cadastradas do usuário.

## 4 - Fluxo de eventos

### 4.1 Fluxo principal
Este fluxo se inicia quando o usuário deseja ver suas informações cadastradas.

1.O usuário seleciona a opção “Ver Perfil” .

2.O sistema direciona para o relatório de dados.

3.No relatório de perfil, o usuário pode ver as informações dos seguintes campos: Nome, CPF, Telefone, E-mail, Cargo, Segmento, Tipo do CAE e CAE.

4.O caso de uso se encerra.






