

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
- https://a3aengenharia.com.br/conteudo/guias-tecnicos/guia-completo-sobre-arquitetura-de-redes/
- https://a3aengenharia.com.br/conteudo/artigos-tecnicos/ospf-como-funciona-areas-lsas-custos-criterios-projeto/
- https://a3aengenharia.com.br/conteudo/artigos-tecnicos/bgp-o-que-e-asn-peering-criterios-projeto/
- https://esr.rnp.br/administracao-e-projeto-de-redes/protocolo-ospf-2/
- https://a3aengenharia.com.br/conteudo/artigos-tecnicos/trafego-de-rede-fluxos-carga-broadcast-multicast-capacidade/
- https://a3aengenharia.com.br/conteudo/artigos-tecnicos/gerenciamento-de-redes-fcaps-snmp-configuracao-desempenho-seguranca/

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

![[osi_protocolos.png]]


**Modelo TCP/IP**
Essa arquitetura também divide a internet de forma conceitual em camadas, porém diferentemente da OSI, aqui temos somente 4 camadas, são elas: Enlace, Rede, Transporte e Aplicação.

![[camdas.png]]

**HTTP**
Protocolo tido como o padrão da internet, visto como modelo ideal para troca de mensagens dentro de uma arquitetura de cliente-servidor. Criado por Tim Bernes-Lee durante seu tempo trabalhando no CERN.

O HTTP possui 3 versões, sendo que cada uma delas apresenta melhorias nas primeiras implementações do protocolo, porém todas ainda seguem a formula de cliente e servidor.

O protocolo é usado e escrito para ser lido em texto puro, ou seja, sem criptografia sobre os dados. Para que o seja feito uma camada de segurança é necessário adicionar o SSL/TLS sobre o HTTP, transformando o protocolo no mais comumente usada na internet, HTTPS.

**FTP**
Protocolo de tranferencia de arquivos, usando para transferir arquivos, Suas portas base são a 21 para autenticação e 20 para a efetiva troca de arquivos.

Tal qual o HTTP, tem suas versões seguras, sendo ela o FTPS e o SFTP. Ambos tem diferenças bem grandes, o FTPS é um FTP com camada de segurançã, sobre TCP/IP, enquanto o SFTP roda sobre SSH.

Apesar do nome SFTP, este protocol é algo totalmente distinto do FTP, visto que ele foi construido inteiramente sobre o SSH, tanto que nem utiliza as mesmas portas que o protocol FTP usa, que em sua maioria são as portas 21 e 20. O FTPS por sua vez de fato é o protocol FTP com a camada TLS sobre ele.

**SSH**
Forma segura de acessar servidores remotos e trocar informações entre servidores. Tal qual no HTTP ele é construido sobre TCP/IP e além dessa similaridade, temos também uma similaridade com o HTTPS, usando um handshake por meio de chaves assimetricas. E após isso a definição de uma chave simétrica para criptografar a sessão.

**DNS**
É o protocolo que define os moldes de como traduzir dominios, como por exemplo: lskr.com.br em um endereço de IP para que seja enviado as informações para o mesmo. Existe também o DNS Reverso que o nome é auto-explicativo, e transforma um IP em DNS.  Os servidores de DNS são divididos em 4 categorias: Servidor Resolvedor recursivo, Servidor Raiz, Servidor TLD e Servidor Autoritativo

O processo de recuperar um IP por meio do dns, é feito da seguinte forma: 
1.Usuario digita o nome do site em algum cliente;
2.O cliente envia a solicitação de ao servidor de DNS recursivo;
3.A solicitação é recebida por um Servidor de DNS recursivo;
4.Caso o servidor tenha o ip correspondente ele responde;
5.Caso não tenha ele envia, para outros servidores de DNS, nesta ordem: Servidor Raiz, Servidor TLD e por fim Servidor autoritativo.

**DHCP**
Este protocolo é que distribui endereços IP de forma dinamica dentro de uma Rede/Sub-rede. De forma que permita que os dispositivos conectados, conversem tanto na internet como entre si.

Os passo de conexão do servidor DHCP acontecem com o acronimo DORA: Discovery, Offer, Request e Acknowledge. 

De forma bem simplificada, quando um novo cliente entra na rede, ele envia uma mensagem de descoberta para todos os dispositivos presentes na rede. O servidor DHCP ao receber essa mensagem, responde com uma oferta de endereço de IP. O Cliente recebe a oferta e envia uma requisição de confirmação que aceita a oferta e por fim o Servidor DHCP responde com uma resposta  de confirmação.

Outra funcionalidade muito importante do DHCP é o lease de IP que libera em determinados tempos o endereço de IP que algum dispositivo está usando. Pois caso o dispositivo tenha saido da rede não fica reservado permanentemente.

**POP3 e IMAP**
Ambos são serviços utilizados para leitura de emails. O  POP3 é mais simples e foi feito em uma epoca onde as pessoas acessavam seus emails por meio de um unico cliente. O IMAP vem na era moderna, onde os emaisl são acessados de forma "concorrente" em varios dispositivos e devido a isso precisam ser sincronizados, o que acarreta obviamente ao POP3 uma menor latencia.

O POP3 atua de forma que quando voce abre seu servidor de emails, ele baixa todos os emails e apaga do servidor, de forma que é util somente quando usado por um dispositivo, apesar de que alguns serviços permitam que você armazene as informações de emails.

IMAP ao contrario  somente lê as mensagens do servidor.

Portas relevantes de email: 
IMAP -> 143
IMAP TLS -> 993
POP3  ->110
POP3 TLS -> 995 

**Subnetting**
[[subnetting|Subnetting]]

**Roteamento**
Rotreamento é a capacidade/forma que a um rede tem e consegue encaminhar os pactoes e realizar a comunicação entre os dispositivos de uma rede. O roteamento pode acontecer de forma estática, porém em cenário grandes ou com muitas mudanças, se torna inviavel. Assim sendo, algoritmos e protocolos projetados para dinamicamente realizar e/ou conhecer caminhos para roteamento e encaminhamento de pacotes, se tornam necessários, como exemplo, temos: OSPF e BGP.

**OSPF**
Protocolo baseado no algoritmo de dijkstra, onde o menor caminho é usado para calcular a distancia entre os pontos de interesse. A função deste protocolo é escolher o melhor caminho na rede para se trafegar os dados.

Uma diferença interessante é que, os protocolos de roteamento que priorizam a quantidade de roteadores até o destino, são chamados de protocolos baseados em vetor de distancia, tem como exemplos: RIP, RIPv2 e EIGRP. Porém no caso do OSPF, o que é levado em consideração é a velocidade de entrega, ou seja, o tamanho de banda que existe entre os roteadores e um destino, assim sendo, chamados de Link State. Para tal o protocolo olha para todos os roteadores da sua rede, e escolhe o com tempo mais curto.

**BGP**
Protocol utilizado para gerenciar roteamento entre sistemas autonomos, porém entre sistemas autonomos, ou seja, fora de redes internas onde os AS, atuam.

**Trafego, capadidade e desempenho**
Trafego de rede é composto por mais de somente interação entre sistemas. Existem várias camadas e noções que compõem uma análise  de trafego. Como por exemplo, relação entre Vlans, Pacotes, protocolos e fluxos.

Pacotes são a unidade básica que define um tráfego, fluxos são uma sequencia de pacotes unidirecional e sessão é um aglomerado de fluxos, representando assim, uma interação lógica entre sistemas.

Nomenclatura que vale a pena ficar ligado, tráfego norte-sul são o modo de falar de comunicações que são externas a rede ou saem da rede interna, como por exemplo uma rede local conversando com algum serviço da internet. Tráfego leste-oeste acontece dentro dos limites da rede, por exemplo, abrir o painel de visualização de câmeras de segurança.

**Unicast, Multicast e Broadcast**
Unicast representa a comunicação predonimante na internet, onde um emissor se comunica com um destinatário especifico.

Broadcast enviam quadros para todos os dispositivos de camada 2.

Multicast permite que um unico emissor envie dados para varios receptores, sem que para isso, seja feita uma cópia de varias conexões unicast.

**Monitoramento de Rede**
SNMP, FCAPs

**Topologias de Rede: Barramento**
Topologia que conecta os dispositivos de rede de forma linear, onde todos os dispositivos tinha uma "interligação". Um dos principais problemas desse tipo de rede era que todos recebiam os pacotes, porém somente o destinatario correto processa.

**Topologias de Rede: Anel**
Topologia onde cada no da rede se conecta a os dois nos subsequentes. Atualmente o termo topologia de anel remete a redundancia e não a topologia classica.

**Topologia de Rede: Estrela**
Topologia em formato de estrela. Ignorável, eu espero.

**Topologia de rede: Malha**
Podem ser completas ou parciais, sendo que as parciais são as mais comuns em ambientes reais. As completas conectam cada nó da rede a todos os outros, criando uma redundância alta. As parciais conectam somente as que comprovadamente tem ganho técnico na rede.

**Cabo Coaxial**
Conector central é quem passa as informações, em volta temos duas camadas de protetores contra interferências eletromagneticas.

![[cabo_coaxial.png]]

**Cabo de par trançado**
Cabos que trançam pares de fios para melhorar questões de impermeabilidade contra as interferências eletromagnéticas. Como ser especificados com sua proteção + TP.
U - Sem proteção
F - Com proteção de folha metalizada
S - Blindagem com malha metalica.
Por exemplo temos, U/UTP e SF/FTP.

**Cabeamento estruturado**
