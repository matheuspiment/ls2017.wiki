## Comando necessário para realizar as seguintes tarefas:

#### a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.  
```cat -n [file]```   
#### b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.  
```wc -l [diretório]/*.java | sort -n | tac``` ou  ```wc -l [diretório]/*.java | sort -nr```  
#### c. Assumindo que todos os arquivos de teste possuem o sufixo **Test.java**, contar quantos desses arquivos estão presentes em um dado diretório.  
```find [diretório]/ -name *Test.txt  | wc -l```    
#### d. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres **main**.   
```grep 'main' */*txt``` ou ```grep 'main' [diretório]/*.txt``` para um diretório específico.

