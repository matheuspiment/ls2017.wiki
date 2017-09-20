# Aula 8 -  20/09/2017

## 9. Arquitetura sem servidor: 

Um [artigo](https://martinfowler.com/articles/serverless.html) do Martin Fowler descreve bem a arquitetura sem servidor, além de ter uma opinião/análise sobre a mesma. Serverless, também conhecida como BasS (Backend como serviço), trata-se de aplicações que dependem de serviços de terceiros, em sua maioria na nuvem. Outra forma de pensar a arquitetura sem servidor é por meio do FasS (Funções como serviço), onde parte da lógica da aplicação é executada em contêineres gerenciados por terceiros. O autor também destaca a diferença entre serverless e PaaS, como Heroku, por exemplo. No PaaS ainda existe a necessidade de se pensar em escalabilidade, quantos Dynos estão executando a aplicação? Em FaaS isso ocorre de forma transparente. Existem ferramentas e Frameworks que ajudam na implementação da arquitetura sem servidor, como o [Serverless Framework](https://github.com/serverless/serverless)  e o [OpenWhisk da IBM](https://developer.ibm.com/open/openwhisk/). Um grande benefício destacado pelo autor é a economia de escala, onde voce acaba pacando menos pelos "serviços", como banco de dados, porque o fornecedor está executando milhares de banco de dados semelhantes. Dentre as desvantagens citadas estão (I) o "bloqueio", devido a não integração entre diferentes fornecedores, (II) problemas de múltiplos inquilinos, onde devido a uma falha um cliente venha a ter acesso à informações de outro, isso porque várias instancias do software para vários clientes são executadas na mesma máquina.

## 16. Análise social de código: 

A [Thoughtworks](https://www.thoughtworks.com/pt/radar/techniques/social-code-analysis) descreve a análise social de código como uma tarefa/atividade que enriquece a compreensão acerca da qualidade do código, cobrindo o comportamento de um desenvolvedor com a análise estrutural do código. Ferramentas como CodeScene podem ser utilizadas para automação da análise dos dados do sistema de controle de versão. 

## 31. Unity além dos jogos:

A [Thoughtworks](https://www.thoughtworks.com/pt/radar/platforms/unity-beyond-gaming) e a própria [Unity](https://www.youtube.com/watch?v=D0djcOIiUUU) abordam a utilização da plataforma para o desenvolvimento a aplicações VR e AR, abordando a engenharia, arquitetura e construção. 