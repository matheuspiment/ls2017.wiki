# SoftVis3D

## [City view of Elasticsearch](http://softvis3d.com/sonar/project/extension/softvis3d/overview_page?id=org.elasticsearch:elasticsearch&metricFootprint=complexity&metricHeight=ncloc&metricColor=none&layout=district&scale=logarithmic&cameraX=0&cameraY=4009&cameraZ=4025)

![city](https://user-images.githubusercontent.com/14007153/32519374-ae783a8a-c3f3-11e7-9ff6-8282738d0b5b.png)

É possível obter o número de linhas de código de cada módulo/arquivo bem como a sua complexidade. A "visão por cidade" permite a observação dessas informações como um todo, por meio de prédios e de bases, além de ser possível selecionar qual informação a cor irá exibir, como complexidade, cobertura, issues, etc. Pastas ou pacotes são exibidos como distritos, arquivos como edifícios.

## [Evostreet layout of elasticsearch](http://softvis3d.com/sonar/project/extension/softvis3d/overview_page?id=org.elasticsearch:elasticsearch&metricFootprint=complexity&metricHeight=ncloc&metricColor=none&layout=evostreet&scale=logarithmic&cameraX=0&cameraY=8866&cameraZ=7993)

![street](https://user-images.githubusercontent.com/14007153/32519378-b14117a0-c3f3-11e7-81b1-dc3bb89b5c98.png)

Esse visão é semelhante á anterior, com a diferença de que os pacotes/módulos são organizados em ruas. É indicado para visualização de sistemas em evolução, isso porque a organização em "ruas" permite uma visualização  da distribuição dos módulos e arquivos.

## Avaliação

A obtenção de informação por meio de imagem é naturalmente mais fácil, logo a visualização 3D de um projeto de software, possibilita um melhor entendimento do mesmo, até para profissionais que não são da área. 

Assim como é citado na página da ferramenta:

* Código de vista da cidade
  * Metáfora familiar que fornece um ambiente natural para a exploração;
  * A plataforma como aparência ajuda a navegar pela estrutura sem perder o foco geral.
* Visão de Evostreets
  * Evostreet é um layout estável para visualizar sistemas de software em evolução usando a metáfora da cidade;
  * Será estendido com dados históricos nos próximos lançamentos.