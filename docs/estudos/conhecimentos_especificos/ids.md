
- https://www.ibm.com/br-pt/think/topics/intrusion-detection-system

----

**Sistema de Detecção de Intrusão**
São sistemas que ficam monitorando as redes para detectar falhas de segurança. Estes sistemas podem ser tanto via software quanto via hardware plugado na rede. Os sistemas IDS, tem duas formas de atuar básicamente, analise por meio de assinatura e analise por meio de anomalias.

As analises por meio de assinaturas, fica analisando cada pacote que tráfega na rede e vendo se algum destes pacotes carrega por assim dizer um malware, esse malware em questão é o que chamamos de assinatura, visto que este modelo tem um banco de dados centralizado com diversas assinaturas de malware catalogados. Esse método tem um "ponto cego", que são as falhas de dia zero, onde em teoria ainda não se conhece uma assinatura para ser sinalizada. Dessa forma é de extrema importância manter o banco de assinaturas atualizado com as novas falhas catalogadas.

O outro método, por meio de anomalias, usa modelos de deepl learning e IA para encontrar um "estado padrão" da rede, e a partir deste estado qualquer movimentação na rede que fuja deste padrão pode ser anunciado como uma anomalia ou possível falha de segurança. Vale ressaltar que este método ele é mais propenso a falsos positivos, visto que mesmo um usuário autorizado acessando uma porta diferente pela primeira vez pode ser inferido como falha. Esse método também tem maior facilidade em encontrar falhas de dia zero.

NIDS vêm de network IDS. HIDS Host IDS. PIDS Protocol IDS.