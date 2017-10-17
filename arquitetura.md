# STAN

O STAN realiza **análise de estrutura**, em código Java/byte. Análise de estrutura 
consiste em medir métricas a permitir a inspeção dos artefatos, de diferentes níveis, permitindo uma maior/melhor visão 
da **qualidade do software**.   

A principais funcionalidades do STAN estão relacionadas a análise de dependências, envolvendo a composição do artefato analisado, e a medição das métricas definidas, gerando relatórios e gráficos para representação das mesmas. Tudo isso de forma interativa e que não limita esse tipo de análise apenas ao desenvolvedores ou experts no assunto. 

Projeto analisado: [kyriosdata/id](https://github.com/kyriosdata/id)  
As imagens unitizadas nesta wiki estão na pasta `stan`, que pode ser acessada [aqui](https://github.com/matheuspiment/ls2017/tree/master/stan)

## Análise de Dependências

**Estrutura** principal do projeto analisado  

![estrutura](https://github.com/matheuspiment/ls2017/blob/master/stan/estrutura.png "Estrutura")  

Alguns detalhes de estrutura, como as **dependências** e o seu **tipo**, podem ser visualizados na imagem abaixo  

![estrutura-detalhes](https://github.com/matheuspiment/ls2017/blob/master/stan/estrutura-detalhes.PNG
 "Detalhes da estrutura")  

As **propriedades** do artefato também podem ser observadas  

![propriedades-artefato](https://github.com/matheuspiment/ls2017/blob/master/stan/propriedades-classe.PNG
 "Propriedades de um classe")  

## Métricas

As **métricas** do projeto/artefato podem ser visualizadas no painel direito da imagem

![metricas](https://github.com/matheuspiment/ls2017/blob/master/stan/metricas.PNG
 "Métricas")  

Essas métricas são "interpretadas" e **classificadas**, em relações a padrões ou definições estabelecidas, e quando **violações** ocorrem elas são exibidas. Na imagem abaixo, nos painéis inferior e do lado direito, podemos observas alguns erros e avisos, como o ELOC (linhas de código estimadas), cujo valor limite-aceitável é até 400, gerando um erro, e o Fat (uma métrica de complexidade), cujo valor aceitável é de até 60, gerando um aviso.

![metricas-avisos](https://github.com/matheuspiment/ls2017/blob/master/stan/estrutura-avisos-erros.PNG
 "Métricas com erros e avisos")  

Para um determinado artefato, podemos querer ter uma sensação de como as métricas contribuem para suas violações e a gravidade da violação do artefato pelas violações. O **Gráfico de poluição** do STAN mostra-nos exatamente isso

![metricas-grafico](https://github.com/matheuspiment/ls2017/blob/master/stan/metricas-grafico.PNG
 "Gráfico de poluição") 

## Relatório

O STAN também gera **relatórios** personalizáveis, contendo as métricas e as violações ocorridas, que pode ajudar a rastrear a qualidade e a descobrir malas tendências cedo. O relatório abaixo pode ser obtido na pasta `stan` deste repositório.

![relatorio](https://github.com/matheuspiment/ls2017/blob/master/stan/relatorio.png "Relatório do STAN") 

