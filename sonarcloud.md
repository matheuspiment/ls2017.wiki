# Aula - 31/10

1. Esse projeto cujo link foi fornecido possui quantas linhas de código?  
65,729 linhas de código.

2. Quantos “bugs” conhecidos?  
No dashboard do projeto observamos que atualmente o mesmo possui 0 bugs, porém o [bug tracker](https://jira.sonarsource.com/browse/SONARJAVA/?selectedTab=com.atlassian.jira.jira-projects-plugin:issues-panel) do projeto possui 23 issues, do tipo bug, abertas.

![bug](https://user-images.githubusercontent.com/14007153/32250343-35e6c31e-be73-11e7-9209-d6d568caf869.PNG)

3. Há “code smells”?  
Sim, 184, que vão desde bloco de código duplicado até uso depreciado de métodos/funções. 

4. Quantos testes fazem parte do projeto?  
2,322 testes unitários.

5. Há muito código duplicado? Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.  
O projeto tem um percentual de 1.4% de duplicação, um bom percentual.  
A clase [AVLTree](https://next.sonarqube.com/sonarqube/component_measures?id=org.sonarsource.java%3Ajava&metric=duplicated_blocks&selected=org.sonarsource.java%3Ajava-frontend%3Asrc%2Fmain%2Fjava%2Forg%2Fsonar%2Fjava%2Fcollections%2FAVLTree.java) possiu vários métodos repetidos, um deles é o de assinatura "protected Object key()". Isso ocorre porque o projeto trabalha com instancia "vazia" de objeto, dessa forma determinados métodos são sobrescritos de forma que retornam exceções, para não gerar "erros" devido a atributos inexistentes/nulos, etc.  
Não existe pessoa sem nome, logo, em uma abstração percebemos que o construtor de uma pessoa necessitaria de ter o nome como parâmetro, bem como o tratamento para verificação se o mesmo não é vazio, geralmente realizado no método set, que é chamado dentro do construtor. Essa seria uma alternativa, que não foi adotada, provavelmente devido as características do projeto. Parte dessa duplicidade é resultado de um "falso positivo", onde classes distintas possuem atributos e métodos com o mesmo nome, o que pode ser observado nas classes [SynchronizedStatementTreeImpl](https://next.sonarqube.com/sonarqube/api/sources/raw?key=org.sonarsource.java%3Ajava-frontend%3Asrc%2Fmain%2Fjava%2Forg%2Fsonar%2Fjava%2Fmodel%2Fstatement%2FSynchronizedStatementTreeImpl.java) e [ParenthesizedTreeImpl](https://next.sonarqube.com/sonarqube/api/sources/raw?key=org.sonarsource.java%3Ajava-frontend%3Asrc%2Fmain%2Fjava%2Forg%2Fsonar%2Fjava%2Fmodel%2Fexpression%2FParenthesizedTreeImpl.java).    

6. Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?  
A classe [BaseTreeVisitor](https://next.sonarqube.com/sonarqube/component_measures?id=org.sonarsource.java%3Ajava&metric=coverage&selected=org.sonarsource.java%3Ajava-frontend%3Asrc%2Fmain%2Fjava%2Forg%2Fsonar%2Fplugins%2Fjava%2Fapi%2Ftree%2FBaseTreeVisitor.java) com 99.5% de cobertura.