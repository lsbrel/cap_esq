
- https://concursos.estrategia.com/portal/o-que-e-olap/

---
**Conceito**
Nome significa, On-Line Analitical Processing.
Ferramenta aplicada a analise de dados, em especifico para grandes quantidades de dados que em teoria estariam armazenadas em um Data Warehouse. O OLAP trabalha com "cubos" de forma que podemos analisar varias dimensões/variaveis ao mesmo tempo.


**OLAP x OLTP**
O OLTP é focado em transações e  operações cotidianas e rotineiras, sendo assim, em comparação com o OLAP o anterior é mais veloz e também, como baseado em transações, possui as capacidades de inserir, alterar e excluir dados de um banco de dados. Ao contrário o OLAP não pode realizar tais operações e tem como premisa analises complexas de dados, trazendo valor a organização por essas analises.

**Operações**
Slice recortar uma fatia do cubo

Dice pegar dois ou mais valores das dimensões de forma a montar um sub-cubo dentro do cubo maior das dimensões.

Pivot roda o cubo para mostrar de forma diferente as dimensões e variaveis.

Drill Down Aumenta o detalhamento e diminui a granularidade

Drill Up Diminui o detalhamento e aumenta a granularidade

Drill Trhoug mudança de dimensões.