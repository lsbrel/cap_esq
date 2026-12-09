
Descrição Edital: arquiteturas, topologias, protocolos, TCP/IP, endereçamento IP, DNS, DHCP, redes locais e sem fio, roteadores, switches, cabeamento estruturado, configuração, administração, monitoramento e diagnóstico de falhas

----
- https://a3aengenharia.com.br/conteudo/guias-tecnicos/guia-completo-sobre-arquitetura-de-redes/
- https://www.cloudflare.com/pt-br/learning/network-layer/what-is-a-lan/
- https://www.cisco.com/site/br/pt/learn/topics/small-business/what-is-a-router.html
- https://www.cloudflare.com/pt-br/learning/network-layer/what-is-a-network-switch/
- https://infob.com.br/diferencas-entre-um-switch-e-um-roteador/
- https://www.opservices.com.br/vlan/
- https://simuladosbrasil.com.br/artigos/ccna-vlan-porta-access-e-trunk-diferencas-com-exemplos
- https://www.edca.com.br/blog/modelo-osi
- https://a3aengenharia.com.br/conteudo/artigos-tecnicos/protocolos-de-rede/
- https://www.edca.com.br/blog/modelo-osi
- https://tecnoblog.net/responde/o-que-e-tcp-ip/
- https://a3aengenharia.com.br/conteudo/guias-tecnicos/guia-completo-sobre-cabeamento-estruturado/

---
**Arquitetura de redes**
Arquitetura de redes é o modelo técnico que serve como modelo de organização de todos os ativos de TI, como: Servidores, Enlaces, Politicas de Roteamento, Cabos e Equipamentos e etc.

Em ambientes corporativos, industriais e críticos, a arquitetura de redes não pode ser vista somente como algo trivial, mas sim como parte importante e basilar da operação, sendo assim, ela precisa conversar diretamente com a topologia, cabeamento estruturado, backbone e fibra.

**O que são Redes?**
Redes são sistemas compostos por multiplos dispositivos tecnologicos interconectados. Podendo tanto ser de escala pequena, como em uma casa ou escritorio, bem como em escala global, como no caso da Internet.

Quando nos referimos a a arquitetura de redes, é a forma como estes dispositivos estarão distribuidos entre si, para que a intercomunicação deles ocorra. Isso permite que tanto a comunicação seja feita de forma "rápida" bem como escalável para que a rede possa crescer em número de dispositivos. As redes de computadores podem ser "separadas" por abrangencia e topologia.

**Computação Centralizada**
Como o nome indica é um forma de realizar computações, onde um servidor central, ou ponto acesso central, dependendo da motivação concentre todo o processamento e toda a execução de um determinado trabalho computacional.

**Serviço de Terminal**
São formas de "computação em nuvem-local",  onde os terminais de ponta como computadores, acessa de forma remota os serviços de um computador central ou melhor, mandam os comandos por meio de dispositivos de Entrada e Saída para que sejam processados no servidor que fornece esse serviço, em muitos casos até mesmo as interfaces são enviadas para os terminais pelo servidor, de modo que a "velocidade" da execução depende também da latência da rede. Uma das vantagens desse modo de computação é tirar a complexidade e a necessidade de cópias completas de alguns softwares.

**Computação Distribuída**
Esse modelo de computação divide a rede em nós, de forma que possam atuar independentemente, em alguns momentos coordenados, dependendo dos modelos, e em alguns momentos de forma totalmente autonoma onde cada nós tem sua forma de fazer algo e em conjunto conseguem realizar as operações.

Muito utilizado na arquitetura de microserviços, torrents e computação em núvem, a escalabilidade consegue ser um dos pontos chaves, se diferenciando dos modelos "centralizados", devido ao fato de que aqui, se escala horizontalmente enquanto os modelos anteriores tendem a escalar verticalmente, apresentando mais dificuldade de escalar horizontalmente.

**LAN**
Lans são redes que de "baixo alcance", podemos usar este termo impreciso, porém se partirmos para algo mais preciso, as lans são redes pequenas que visam conectar dispositivos, compudatores e servidores de um mesmo local, como um escritorio. As lans por sua vez geralmente tem somente 1 [[#^c86bbd|Roteador]].  Não necessariamente um roteador, mas quando se usam mais de um roteador, já podemos visualizar redes maiores, redes que por sua vez tem nomes mais precisos como as [[#^03d2a8|MAN]] e as [[#^a3bffb|WAN]].

Outro ponto que vale ressaltas é que as LAN, são previas a internet, de modo que elas não necessariamente precisam estar conectadas a internet, a definição vem de sua intercomunicação, ou seja, da troca de dados entre dispositivos na LAN;

**MAN** ^03d2a8
Mans são redes maiores que Lans e menores que Wans. Como podemos ver as definições e distinções entre componentes de redes é algo bem confuso, de modo que não tempos uma definição clara de onde começa e onde termina cada nomemclatura.

**WAN** ^a3bffb
A definição de WAN segue uma ideia simples, se a rede tem uma distancia geografica consideravel, pode ser considerada uma WAN. As redes WAN em grande parte dos casos se conectam via internet, sendo raro os casos, apesar de possíveis onde a conexao pode ser feita sem a internet.

**Roteador x Switches** ^c86bbd
Os roteadores são responsáveis por receber dados de forma "centralizada" e repassar para os seus respectivos destinos por meio de suas "tabelas de roteamento".

Também conhecidos como comutadores de pacotes, enviam dados na rede para somente um destino.

Switches de Camada 2 e Camada 3. Basicamente são switches que trabalham nestas respectivas camadas do modelo OSI. Onde a camada dois é o protocolo Ethernet quem comanda, sendo assim as comunicação acontecem via Cabos Ethernet especificamente e os Switches de camada 3, atuam sobre o protocolo IP. Alguns switches podem fazer as duas coisas.

A diferença entre Roteadores e Switches, reside em que os rotoeadores enviam informações de Rede para a rede, sejam redes LAN, WAN e/ou sistemas autonomos que compõem a internet. Ao contrario os switches, somente tem como objetivo a intercomunicação entre dispositivos plugados ao mesmo, de forma que seu uso se restringe muitas vezes a grandes corporações ou escritorios com mais de um dispositivo na rede e que precisam se comunicar entre si.

"O switch define o tráfego dentro da rede e o roteador define como a rede conversa com o resto do mundo"

**VLANS**
Vlans são divisões de rede feitas, dentro de uma mesma rede, onde ao invés de se dividir por meio de uma restrição física, como no caso das LANS, é usado uma abordagem de divisão lóigca, ou seja, computadores mesmo que próximos, podem estar dentro da mesma VLAN, o inverso também é valido.

Vlans operam na camada 2, ou seja, é um conceito diferente de Sub Rede IP.

Vlan estática, onde cada porta do Switch a uma Vlan.

Vlan por MAC, onde de forma centralizada, cada MAC é alocado em uma VLAN, assim permitindo uma movimentação maior dos dispositivos, sem ter vinculo com a porta.

Protocol IEEE 802.1Q é o protocol que define como se comportam o tráfego de dados em multiplas VLANs com Portas Trunk.

O conceito de Tagged definido no protocolo IEEE802.1Q define que a tag de 4 bytes que define a porta ( vlanID ) só é trafegado nas portasl trunk. Enquanto o conceito de Untagged, ou seja, sem os bytes de ID, é usado nas portas de Acess

**VLAN Trunk**
São portas que aceitam mais de uma vlan transitar por meio de suas conexões/potas, sendo usadas para interligação entre switches de modo geral;

**VLAN Access**
Portas que são utilizadas para conectar, geralmente dispositivos finais dentro da rede, como no caso de, computadores, câmeras e impressoras.

**Protocolos**
São definições de formas e padrões de como a comunicação entre sistemas deve ser feita, com quais nomes, tipos, organização e quantidade de bits deve ser feita. Cada protocolo pertence a uma camada dentro do modelo de  camadas OSI. Alguns exemplos de protocolos, são: TCP, UDP, HTTP, Ethernet e IP.

**Modelo OSI**
O modelo OSI é um padrão estabelecido na ciência da computação sobre uma forma de dividir em camadas, os conjuntos de protocol utilizados.
O modelo OSI se divide em 7 camadas, elas são:  Física, Enlace de Dados, Rede, Transporte, Sessão, Apresentação e Aplicação.

![[Pasted image 20261209142342.png]]


**Modelo TCP/IP**
Essa arquitetura também divide a internet de forma conceitual em camadas, porém diferentemente da OSI, aqui temos somente 4 camadas, são elas: Enlace, Rede, Transporte e Aplicação.

![[Pasted image 20261209142732.png]]