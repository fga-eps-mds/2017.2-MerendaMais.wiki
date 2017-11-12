### 1. Pré Requisitos

<p align = "justify">Para utilizar a ferramenta, é necessário que você possua instalado o <i>Java SDK</i> e o <i>Java JRE</i>. Você pode encontrar as versões para seu respectivo sistema operacional clicando <a href=http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>aqui, para o SDK</a> e <a href=http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html>aqui, para o JRE</a>.</p>

### 2. Instalação (Windows)

1. <p align = "justify">Faça o download a ferramenta <i>SonarQube</i> <a href=http://www.sonarsource.org/downloads/>aqui</a>.</p>

2. <p align = "justify">Extraia o conteúdo da pasta para o diretório <b>C:\</b>, e renomeie a pasta para sonarqube.</p>

3. <p align = "justify">Abra um prompt de comando e, utilizando o comando cd, navegue até a pasta <b>C:\sonarqube\bin\windows-x86-64\</b></p>

```
  cd  C:\sonarqube\bin\windows-x86-64\
```

4. <p align = "justify">Execute o arquivo <b><i>StarSonar.bat</i></b>.</p>

```
  StartSonar.bat
```

5. <p align = "justify">Acesse a URL <b>localhost:9000</b> no navegador de sua preferência. Caso a página não seja encontrada, aguarde alguns minutos até que o sevidor do <i>Sonar</i> seja iniciado, e então, tente novamente.</p>

6. <p align = "justify">Caso a página seja carregada corretamente, o <i><b>SonarQube</b></i> foi instalado com sucesso.</p>


7. <p align = "justify">Faça o login na ferramenta com o nome de usuário <b>admin</b>, e a senha <b>admin</b>.</p>

8. <p align = "justify">Na tela de projetos, selecione a opção <b>Generate Token</b>, preenchendo o campo com um nome de token de sua escolha. Guarde este token, já que ele será utilizado para utilizar a ferramenta posteriormente.</p>

9. <p align = "justify">Nas opções abaixo, selecione a linguagem do projeto (JS), e seu sistema operacional. No campo <b>Project Unique Key</b>, escolha um nome de sua escolha. Esse será o nome utilizado para visualizar e analisar o projeto.</p>

10. <p align = "justify">Faça do Download da ferramenta <b>SonarScanner</b>, clicando <a href=https://sonarsource.bintray.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-3.0.3.778-windows.zip>aqui</a>.</p>

11. <p align = "justify">Extraia o conteúdo da pasta para o diretório <b>C:\</b>, e renomeie a pasta para sonar-scanner.</p>

12. <p align = "justify">No menu iniciar, utilize o ícone de engrenagem para acessar as configurações. Navegue por Sistema -> Sobre, e na parte inferior da janela, selecione a opção Informações do sistema.</p>

13. <p align = "justify">No menu lateral esquerdo, selecione Configurações Avançadas do Sistema</p>

14. <p align = "justify">Na janela aberta, navegue até a aba Avançado e clique no botão Variáveis de Ambiente.</p>

15. <p align = "justify">Na seção Variáveis do Sistema, procure pela variável Path e clique em Editar.</p>

16. <p align = "justify">Na janela de Edição da Variável de Ambiente, utilize o botão procurar e navegue até a pasta C:\sonar-scanner\bin.</p>

17. <p align = "justify">Abra um prompt de comando, e utilize o comando sonar-scanner -h. Caso o resultado exibido seja similar ao descrito abaixo, a ferramenta foi instalada com sucesso.</p>

```
usage: sonar-scanner [options]
 
Options:
 -D,--define <arg>     Define property
 -h,--help             Display help information
 -v,--version          Display version information
 -X,--debug            Produce execution debug output
```

### 3. Uso

1. <p align = "justify">Com o prompt de comando, navegue até a pasta do projeto o qual será analisado.</p>

2. <p align = "justify">Já na pasta do projeto, utilize o comando abaixo, substituindo <b>xxx</b> pela chave única do projeto definida na configuração do <i>SonarQube</i>.</p>

```
sonar-scanner -D sonar.projectKey=xxx -D sonar.sources=src
```

3. <p align = "justify">A análise poderá ser visualizada na página localhost:9000. Caso a janela de geração de token apareça novamente, utilize a opção no canto superior direto "Skip this tutorial".</p>