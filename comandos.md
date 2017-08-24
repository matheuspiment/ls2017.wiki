## Aula 3 - Comando necessário para realizar as seguintes tarefas:

#### a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.  
<pre>cat -n [file]</pre>   
#### b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.  
<pre>wc -l [diretório]/*.java | sort -n | tac <strong>ou</strong> wc -l [diretório]/*.java | sort -nr</pre> 
#### c. Assumindo que todos os arquivos de teste possuem o sufixo "Test.java", contar quantos desses arquivos estão presentes em um dado diretório.  
<pre>find [diretório]/ -name *Test.java  | wc -l</pre>  
#### d. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres "main".   
<pre>grep -r 'main' */*.java <strong>ou</strong> grep 'main' [diretório]/*.java para um diretório específico.</pre>

## Atividade Supervisionada - Acrescente à wiki comandos as respostas para as seguintes questões:

#### (i) qual a função do comando history? 
<pre>Muitos programas lêem a entrada do usuário uma linha por vez. A biblioteca da História do GNU é capaz de acompanhar essas linhas, associar dados arbitrários a cada linha e utilizar informações de linhas anteriores na composição de novas.</pre>
#### (ii) qual o utilitário empregado para exibir a documentação de determinado comando?
<pre>man [comando]</pre>
#### (iii) qual a função do utilitário ou comando rsync? 
<pre><a href="http://www.rodrigocalado.com.br/rsync-e-uma-poderosa-ferramenta-para-backup-confira-5-simples-modos-de-usa-lo/">Rsync</a> é um programa de computador, utilizado em sistemas Unix, para sincronização de arquivos e diretórios (pastas) entre duas localidades diferentes enquanto minimiza a transferência de dados.  
Seu algoritmo (inventado pelo programador Andrew Tridgell) foi criado para transmissão eficiente de um arquivo através de um link de comunicação quando um outro computador que recebe os dados já tem uma versão diferente do mesmo arquivo.  
Diferente de outras ferramentas disponíveis para cópia de arquivos, o rsync quebra o arquivo de origem em vários pedaços e gera uma pequena assinatura de cada pedaço. Então, envia pela rede estas assinaturas e, fazendo o mesmo do outro lado, descobre quais pedaços faltam no arquivo de destino para torná-lo igual ao de origem.</pre>
#### (iv) qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?
<pre>tail -f /path/to/logfile</pre>

