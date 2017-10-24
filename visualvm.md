# VisualVM

O software analisado foi uma calculadora simples, disponível [aqui](https://www.javatpoint.com/calculator-in-java).

Dentre as características do VisualVM estão:

## Exibir Processos Java e Configuração e Ambiente do Sistema

VisualVM detecta e lista automaticamente aplicativos Java locais e remoto.  
Para cada processo, VisualVM mostra as informações básicas de tempo de execução: PID, classe principal, etc. 

![overview](https://github.com/matheuspiment/ls2017/blob/master/visualvm/overview.PNG "Overview")  

## Monitorar o Desempenho e a Memória do Processo

O VisualVM monitora o uso da CPU do aplicativo, a atividade do GC, o heap e a memória do metaspace/geração permanente, o número de classes carregadas e os threads em execução.

![monitor](https://github.com/matheuspiment/ls2017/blob/master/visualvm/monitor.PNG "Monitor")  

## Visualize Threads de Processo

Todos os threads executados em um processo Java são exibidos em uma linha de tempo, juntamente com tempos agregados de execução, sono, espera, parque e monitor.

![threads](https://github.com/matheuspiment/ls2017/blob/master/visualvm/threads.PNG "Threads")  

## Desempenho de Perfil e Uso de Memória

O VisualVM fornece recursos básicos de perfil para analisar o desempenho das aplicações e o gerenciamento de memória. 

![profile_cpu](https://github.com/matheuspiment/ls2017/blob/master/visualvm/profile_cpu.PNG "Profile de CPU")  
![profile_memory](https://github.com/matheuspiment/ls2017/blob/master/visualvm/profile_memory.PNG "Profile de Memória")  

## Tire e Exiba Thread Dumps  

VisualVM "tira" e exibe despejos de thread para uma visão imediata do que está acontecendo no processo de destino.

![threaddump](https://github.com/matheuspiment/ls2017/blob/master/visualvm/threaddump.PNG "Thread Dump")  

## Pegue e Procure Heap Dumps

O VisualVM cria e visualiza snapshots de memória .hprof criados sob demanda ou em OutOfMemoryError para ajudar a descobrir o vazamento de memória ineficiente e a depuração de vazamentos de memória.

![heapdump](https://github.com/matheuspiment/ls2017/blob/master/visualvm/heapdump.PNG "Heap Dump")  

## Analise aplicações Offline

O VisualVM é capaz de salvar a configuração da aplicação e o ambiente de tempo de execução junto com todos os threads dumps, heap dumps e profiler snaphots em um único snapshot da aplicação, que pode ser processado posteriormente offline.

![snapshot](https://github.com/matheuspiment/ls2017/blob/master/visualvm/snapshot.PNG "Snapshot")  
