---

---

Descrição Edital: tipos, políticas, rotinas, armazenamento, restauração, continuidade dos serviços e recuperação de desastres.

---

- https://databackup.com.br/blog/tipos-de-backup/
- https://www.hlti.com.br/politica-backup/
- https://databackup.com.br/blog/planejamento-de-backup/
- https://databackup.com.br/blog/rto-rpo-o-que-e/
- 

---

**Definição de backup**
A definição de backup é direta, forma de guardar todos os dados, sejam de configuração e/ou de informação de algum sistema, de forma que uma restauração de dados possa ser feito em algum sistema comprometido.

**Tipos de Backup**
Para os tipos de backup temos 5 tipos: Completo, Incremental, Diferencial, Delta e Sintetico.

Completo como o nome é diz é a uma cópia completa dos dados provenientes no sistema.
Incremental, é feita uma cópia somente do que foi alterado do backup anterior.
Diferencial, é feita uma cópia desde o ultimo backup completo.
Delta, copia apenas os blocos alterados dentro de cada arquivo.
Sintetico, reconstroi um backup completo virtual a partir de incrementais.

A escolha de cada tipo de backup influencia diretamente questões como tempo de duração do procedimento, bem como a Janela de Backup e o RTO/RPO da organização.

Para ficar de acordo com a LGPD, os backups anuais devem ser mantidos durante 3-7 anos.

Regra utilizada, 3-2-1. Mantenha ao menos 3 cópias dos dados, em duas midias diferentes e pelo menos 1 cópia fora da infraestrutura e  local externo.

**RTO/RPO**
São duas siglas que metrificam o quanto tempo e a quantidade de dados que podem ser perdidos dentro de uma operação/organização.

RPO significa Recovery Point Objetive, é uma métrica que define o quanto de dados podem ser perdidos, dessa forma, calculamos em tempo o quanto pode ficar ser esse dado. Por exemplo se fizermos um backup todo final do dia, vamos ter um RPO de 1 dia, visto que caso algo aconteça durante determinado dia, vamos ter os dados a partir do dia anterior.

RTO, Recovery Time Objetive, define quanto tempo o sistema pode ficar inativo, de forma que em horas/minutos podemos especular quanto tempo o sistema pode aceitar ser derrubado e voltar para não ter danos grandes na operação.

**Politicas de Backup**
As politicas de backup são um conjunto de regras estruturadas de como e porque devemos fazer backup dos dados de uma organização. 