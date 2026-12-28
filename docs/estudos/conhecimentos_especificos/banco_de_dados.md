Descrição Edital: conceitos, modelos relacionais, consultas SQL, integridade, armazenamento e recuperação de informações

---
- https://pt.wikipedia.org/wiki/Modelo_relacional
- https://www.devmedia.com.br/conceitos-fundamentais-de-banco-de-dados/1649
- https://pt.wikipedia.org/wiki/Integridade_de_dados
- https://www.ibm.com/br-pt/think/topics/data-retrieval
- https://learnsql.com.br/blog/o-que-sao-ddl-dml-dql-e-dcl-em-sql/
- https://lucid.co/pt/diagrama/entidade-relacionamento/tutorial
- https://pt.wikipedia.org/wiki/Modelo_entidade_relacionamento
- https://www.hashtagtreinamentos.com/o-que-sao-formas-normais-em-bancos-de-dados-sql
	
---

**Conceito de Banco de Dados**
Banco de dados é qualquer forma e/ou local para se armazenar dados de determinado sentido.
Para que seja possível acessar e organizar estes dados, precisamos pensar em um SGBD, Sistema Gerenciador de Banco de Dados, este sistemas servem para abstrair do usuário as questões técnicas de uma banco de dados, no sentido de saber como inserir, excluir ou mesmo como buscar esses dados internamente.

Quando estamos falando sobre um projeto do zero de banco de dados, estamos falando de criar uma forma abstrata do tipo de Banco de Dados e SGBD para que se possa visualizar como se comporta e o que compõem o banco de dados. Uma das técnicas mais utilizadas para tal, é o ER, Entidade Relacionamento, que pode ser visualizada de forma gráfica pelo DER, Diagrama de Entidade e Relacionamento, sendo que essas "parte" engloba o que chamamos de modelo conceitual do banco de dados.

**Modelo Relacional**
Bandos de dados do moledo relacional, são aqueles que se baseiam, grosso modo, em tabelas e são construidos a partir de relações entre as mesmas. Foi o primeiro modelo descrito, no ano de 1970, sendo baseado inteiramente na logia de predicados e na teoria dos conjuntos.

O modelo relacional se sustenta sobre dois conceitos, o de Entidade e o de Relação. Entidade é pode ser visto, apesar de não correto, como tabela. Nas entidades ficam todas as informações de determinado registro, ou tipo ou de alguma forma abstrata de referir-se a algo. A relação por sua vez, define como cada registro de entidade interage com outros registros de outras entidades.

**Normalização**
A normalização de dados em um banco de dados relacional é dado por meio das chamadas, regras formais. As regras formais são usadas para remover inconsistencias e redundancias em um banco de dados relacional.

A 1FN, remove atributos multivalorados e compostos ,a 2FN remove dependencias parciais. A 3FN remove dependencias transitivas.

Na 1FN eu crio uma tabela nova para campos que antes estavam multivalorados e crio novas colunas para campos compostos. Removo essas duas dependências.

Na 2FN, primeiro a tabela precisa estar na regra formal 1, e após isso devem se verificar se existem chaves primarias compostas. Caso existam chaves primarias compostas, deve-se adicionar criar uma nova tabela para cada coluna que dependenda de somente 1 chave.

Na 3FN, primeiro precisa estar na segunda regra formal, e após isso remover todas as dependencias transitivas que possam existir na tabela.

**Entidade e Relacionamentos**
Entidades são os "substrantivos" dentro um modelo relacional, podemos referir a elas como ops itens que viram tabelas em nosso modelo físico. As entidades podem ser fortes quando se resolvem sozinhas, ou podem ser fracas, quando necessitam de outras entidades para terem sentido.  Relacionamentos são as relações entre entidades.

**DDL, DML, DQL e DCL**
Essas siglas se referem as sublinguas de um sistema SQL. Cada sigla representa um conjunto das sintaxes e possibilidades que uma linguagem SQL pode fazer.

DQL, é Data Query Language, essa sublingua corresponde as buscas e consultas realizadas em um ambiente SQL. Corresponde ao SELECT em um banco de dados.

DML, Data Manipulation Language, responsavél pelo quase-crud, ou seja, criação, remoção e alteração de dados no banco de dados, os comandos respectivos são: INSERT, UPDATE e DELETE.

DDL, Data Definition Language, é a sublingua que faz as alterações estruturais em etidades/tabelas no banco de dados, ou seja, linguagem de definição de dados, os comandos são ALTER TABLE, CREATE TABLE e DROP TABLE.

DCL, Data Control Language, sublingua que controla questões de acesso e permissionamento dentro de um banco de dados, os comandos são: DENY, REVOKE e GRANT.