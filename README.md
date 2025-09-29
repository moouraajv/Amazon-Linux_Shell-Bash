# 💻⌨️ Shell Bash

<p align="left">
    <img src="./Arquivos/logo.jpg" alt="Logo" width="75%">
</p>


**Autor:**  *João Victor Moura*

**Curso:**  *Cloud Computing AWS*

> Este documento é um guia prático e rápido voltado para iniciantes que estão começando a explorar o Amazon Linux, com foco nas operações básicas do Shell Bash.

---


## 📌 Objetivos

- Crie e trabalhe com um alias para fazer backup de uma pasta completa
- Trabalhe a variável PATH e adicione uma nova pasta a ela
- Criar um diretório

## 💡 Dicas Úteis 

### Usar o comando ```pwd``` para validar se está no diretório correto. 
### Usar o comando ```ls``` para conferir se criou os arquivos corretamente.

## 📝 Passo 1: Criar um alias para uma operação de backup

### 1.1 - Para criar um **alias** chamado backup , digite o seguinte comando e pressione Enter.
``alias backup='tar -cvzf '``
### 1.1.1 - Lembre-se de que **tar** é um comando que você usa para criar ou extrair um arquivo que contém arquivos e pastas.
- ``-f`` **arquiva os arquivos (tar também pode arquivar dispositivos).**
- ``-v`` **é a opção **verbose** para exibir o que é colocado no arquivo.**
- ``-z`` **compacta o arquivo no formato .gzip.**
- ``tar -cf`` **funcionaria perfeitamente, mas não exibiria o que está dentro do arquivo e não o compactaria.**
### 1.2 - Para usar o alias de backup para fazer backup da pasta **CompanyA**, digite o seguinte comando e pressione Enter.
``backup backup_companyA.tar.gz CompanyA``


<p align="left">
    <img src="./Arquivos/Screenshot_1.jpg" alt="1" width="80%">
</p>


## 📝 Passo 2: Explorar e atualizar a variável de ambiente PATH

### 2.1 - Para navegar até a pasta **bin** no diretório inicial **CompanyA** , digite o seguinte comando e pressione Enter.
``cd /home/ec2-user/CompanyA/bin``
### 2.2 - Para executar o **script hello.sh** , digite o seguinte comando e pressione Enter.
``./hello.sh``
### 2.3 - Para navegar até a pasta anterior, digite o seguinte comando e pressione Enter.
``cd ..``
### 2.4  - Para executar o script hello.sh novamente, digite o seguinte comando e pressione Enter.
``./bin/hello.sh``
### 2.5 - Para executar o script hello.sh , digite o seguinte comando e pressione Enter.
``hello.sh``
### 2.6 - Para exibir o valor da variável **PATH** , digite o seguinte comando e pressione Enter.
``echo $PATH``
### 2.7 - Para adicionar a pasta **/home/ec2-user/CompanyA/bin** à variável **PATH**, digite o seguinte comando e pressione Enter.
``PATH=$PATH:/home/ec2-user/CompanyA/bin``
### 2.8 - Para tentar executar o script hello.sh novamente, digite o seguinte comando e pressione Enter.
``hello.sh``


<p align="left">
    <img src="./Arquivos/Screenshot_2.jpg" alt="2" width="80%">
</p>


## 📝 Passo 3: Desafio 

### 3.1 - Escrever um script Bash com base nos seguintes requisitos:
- #### Crie 25 arquivos vazios (0 KB).
- #### Os nomes dos arquivos devem ser < seuNome >< número > , < seuNome >< número+1 > , < seuNome >< número+2 > e assim por diante.
- #### O script deve ser criado de modo que, cada vez que você executá-lo, ele crie o próximo lote de 25 arquivos com números crescentes, começando pelo último ou máximo número que já existe.
- #### Não codificar esses números. É preciso gerá-los usando automação.
### 3.2 - Testar o script. Que exiba uma longa lista do diretório e seu conteúdo para validar se o script criou os arquivos esperados.


<p align="left">
    <img src="./Arquivos/Screenshot_3.jpg" alt="3" width="80%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_4.jpg" alt="4" width="80%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_5.jpg" alt="5" width="80%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_6.jpg" alt="6" width="80%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_7.jpg" alt="7" width="80%">
</p>