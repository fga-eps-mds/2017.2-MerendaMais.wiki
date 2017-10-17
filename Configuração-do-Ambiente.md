## Sumário

[1. Introdução](#1-papéis)

[2. React Native - Ambiente](#2-papéis)

[3. Python Django - Ambiente](#3-planejamento-das-historias)

-------

## 1. Introdução
<p align = "justify"> Para que seja realizado o desenvolvimento do projeto com sucesso, deve-se configurar o ambiente que possibilite o desenvolvimento deste, de modo que, para este fim, pode-se seguir os passos descritos abaixo, sendo necessária a configuração de um ambiente para desenvolvimento em <i>React Native</i>, que é o <i>front-end</i> do projeto e a configuração de um ambiente para desenvolvimento utilizando o <i>Python Django</i>, que é o <i>back-end</i>.</p>

**OBS:** Configurações realizadas para o linux 64 bits, efetividade garantida para as distribuições Mint e Ubuntu. 

## 2. React Native - Ambiente


## 3. Python Django - Ambiente
<p align = "justify"> Para realizar a configuração do ambiente necessário para desenvolver o back-end da aplicação pode-se seguir os seguintes passos em seu terminal:</p>

**Passo 1**  
Cheque se o Python3 já está instalado em sua máquina.

``$ python3 --version``

**Passo 2**  
Se o Pythton3 não estiver instalado, instale-o:  

``$ sudo apt-get install python3``  

<p align = "justify">Feito isso, agora é necessário instalar o ambiente virtual (**virtualenv**).</p>

**Passo 3**  
Cheque se o virtualenv já está instalado em sua máquina:

``$ virtualenv --version``

**Passo 4**  
Se o virtualenv não estiver instalado, instale-o:

``$ sudo apt-get install python-virtualenv``

<p align = "justify">Quando o virtualenv estiver devidamente instalado, exerça os passos seguintes.</p>

**Passo 5**  
Cria um pasta(any name):

``$ mkdir projeto``

Acesse a pasta criada:

``$ cd projeto``

Agora crie o ambiente virtual(any name), nesse caso usaremos o nome "virtual":

``python3 -m venv virtual``

**Passo 6**  
Note que um diretório chamado "virtual" foi criado. Para entrar no ambiente virtual criado rode:

``$ source virtual/bin/activate``

Após esse passo seu terminal apresentará o nome do ambiente virtual no início da linha de comando, parecido com isso:

``(virtual) ~/blabla/projeto $``

**Passo 7 - Final**  
Agora, dentro do ambiente virtual, com ele ativado, instale o Django:

``(virtual) ~$ pip install django``

**OBS.:** Se o pip não estiver instalado na sua máquina, instale-o:

``apt-get install python-pip``

**OBS.:** E para possuir a versão mais atual do pip, rode, ou:

``pip install -U pip``

ou

``pip install --upgrade pip``
 
Pronto! Seu ambiente para desenvolvimento em Django está configurado.    

**Informação Extra**  
**OBS.:** Para sair do ambiente virtual utilize:

``(virtual) ~$ deactivate``  

Após isso seu terminal irá aparecer sem o nome do ambiente em parênteses antes da linha de comando:

``~$``
