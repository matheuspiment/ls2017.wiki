## Aula 3 - Comando necessário para realizar as seguintes tarefas:

#### a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.  
```cat -n [file]```   
#### b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.  
```wc -l [diretório]/*.java | sort -n | tac``` ou  ```wc -l [diretório]/*.java | sort -nr```  
#### c. Assumindo que todos os arquivos de teste possuem o sufixo "Test.java", contar quantos desses arquivos estão presentes em um dado diretório.  
```find [diretório]/ -name *Test.java  | wc -l```    
#### d. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres "main".   
```grep 'main' */*.java``` ou ```grep 'main' [diretório]/*.java``` para um diretório específico.

## Atividade Supervisionada - Acrescente à wiki comandos as respostas para as seguintes questões:

#### (i) qual a função do comando history? 
#### (ii) qual o utilitário empregado para exibir a documentação de determinado comando? 
#### (iii) qual a função do utilitário ou comando rsync? 
#### (iv) qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?


