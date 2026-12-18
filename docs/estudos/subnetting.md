
- https://a3aengenharia.com.br/conteudo/artigos-tecnicos/subnetting-ipv4-como-funciona-dimensionar-sub-redes/
- https://a3aengenharia.com.br/conteudo/artigos-tecnicos/rede-logica/

---

O Endereçamento de IPs é uma forma de dividir uma mesma rede em menores sub-redes internas, ou mesmo de expandir sub-redes internas em redes gerais. A notação que é utilizada para tal é chamada CIDR, onde o padrão adotado é de escrever o ip seguindo de uma barra com o tamanho de bits que representam a rede. 

<host_ip>/<tamanho_mascara_rede>
192.168.1.1/24 ou 192.168.0.64/26

Vale ressaltar que os endereços de IP possuem 32 bits e são divididos em 4 octetos, ou seja, 4 seções de 8 bits que juntos forma 32 bits.

Para compreender o que está em jogo aqui, precisamos analisar o endereço de IP como um todo. Por exemplo, no caso do IP 192.168.1.1/24, a mascara de rede aqui, indica que os 24 primeiros bits desse endereço indicam a rede, e os outros 8 endereços subsequentes indicam os hosts e dispositivos que podem ficar nessa rede. Assim temos que no endereço acima, 192.168.1.x indica a rede e o valor que estaria em x, tem os ultimos 8 bits restantes, indica o host de cada dispositivo.

Para por exemplo descobrir quantos dispositivos cabem em uma rede, como no caso da anterior precisamos realizar a seguinte conta.

> [!Fomato de rede e descoberta de tamanho]
> 192.168.1.1/24 *Rede de exemplo*
> 32 - 24 = 8 *Aqui subtrair dos 32 bits de ip a quantidade de bits reservados para a máscara da rede*
> 2^8 = 256 *Logo dentro dessa rede /24 podemos ter contidos 256 dispositivos com endereço IP*

Dentro das redes, tirando raras exceções, temos 2 ips que são "reservados" por assim dizer. São eles o IP de loopback que representa a propria rede, sendo usado o primeiro ip disponivel. E o IP de broadcast que geralmente é usado o ultimo ip disponivel. Vamos analisar com o exmplo da rede anterior.

> [!Exemplo de rede]
> 192.168.1.1/24 *IP na rede de exemplo*
> 192.168.1.0 *Representa o endereço de IP da rede*
> 192.168.1.255 *Representa o endereço de broadcast*
> 255.255.255.0 *representa a mascara da rede*

Para descobrir esses endereços precisamos analisar a rede como uma sequencia de bits. Partindo da premissa que a rede é um /24, sabemos que os 24 primeiros IPs, da esquerda para a direita tem valores que representam a rede no sistema binário. Portanto as variações de valores ocorrem nos 8 bits restantes. Essas variações, como já mencionamos definem os 256 possíveis endereços de IP. Com essas variações para descobrirmos o endereço da propria rede, usado por padrão, precisamos ZERAR os valores destes 8 bits. Exemplificando: 

> [!Exemplo]
> 192.168.1.1/24  equivalente á 11000000.10101000.00000001.00000001 /24
> 192.168.1.0/24  equivalente á 11000000.10101000.00000001.00000000 /24
> 192.168.1.255/24  equivalente á 11000000.10101000.00000001.11111111 /24
> 255.255.255.0 equivalente á 11111111.11111111.11111111.00000000 / 24

Acima podemos ver as equivalencias entre os endereços de IP e os seus valores em Bits. Algo que vale ressaltas é que a parta que representa a rede, no caso anterior os 24 bits iniciais, são definidos pelo usuário de forma livre, porém, existem RFCs que determinam quais sãos as "ranges" de ip que pode ser usados dentro de uma rede LAN, em uma rede WAN e assim por diante.  Outro ponto sobre a analise anterior é que, a transformação de decimal para binário é feita em relação a cada octeto. Pegando como exemplo a mascara da rede:

> [!Exemplo]
> 255.255.255.0
> 255 = 11111111
> 255 = 11111111
> 255 = 11111111
> 0 = 00000000

Agora que já compreendemos a divisão em uma rede /24, vamos nos aprofundar mais um pouco pensando nas redes /26. Nessas redes, não temos mais os /24 que se "encaixam" perfeitamente nos octetos, vamos precisar pensar diferente.

Uma rede /26 possuem no maximo 64 endereços de IP disponiveis, visto que 32 - 26 = 6 e 2^6 = 64 . Portanto temos 26 bits para representar a rede e outros 6 para representar os endereços.
Tomando de exemplo a rede:

> [!NOTE]
> Rede: 192.168.10.0/26
> Broadcast: 192.168.10.63
> IP Aleatorio: 192.168.10.76
> Mascara: 255.255.255.296

Analisando de forma binária. Vamos ter que:

> [!Analise binária]
> 192.168.10.0/26  equivalente á 11000000.10101000.00001010.00 | 000000 /26

Porém apesar da divisão acima estar correta, os 2 primeiros bits do 4° Octeto pertence ao prefixo da Rede.  Sendo assim os dois primeiros 0 desse octeto não podem ser alterados.

Como podemos ver uma rede /26 comporta até 64 dispositivos, enquanto uma rede /24 comporta 256. Cada 1 bit a mais usado para definir o prefixo da rede, o tamanho da Rede diminui pela metade, sendo addim:

/24 = 256
/25 = 128
/26 = 64

Portanto, podemos extrair dessa afirmação que existem 4 sub-redes /26 dentro de uma rede /24

Tudo o que estudamos até o momento é que chamamos de FLSM, que define redes de tamanho fixo. Porém podemos também criar redes de tamanho variavé, as VLSM.

Vamos analisar a seguinte rede, 10.10.0.0/24, para esta rede temos quatro necessidades funcionais. Sendo elas:

> [!Problema]
> 1. Usuarios 100 hosts;
> 2. WiFi corporativo 50 hosts;
> 3. CFTV 25 hosts;
> 4. Gestão 10 hosts;

Como podemos diviri cada uma dessas necessidades em subredes, de forma que não tehamos sobreposições. Assim dividimos cada parte da rede inicial /24 em menores partes. 

> [!Divisão em Sub-redes]
> 1. Usuarios 100 hosts = /25 *Pois uma rede /25 comporta até 128 hosts*;
> 2. WiFi 50 hosts = /26 *Pois uma rede /26 comporta até 64 hosts como vimos anteriormente*
> 3. CFTV 25 hosts = /27 *Pois uma rede /27 comporta até 32 hosts*
> 4. Gestão 10 hosts = /28 *Pois comporta até 16 hosts*;

O ideal a partir destas divisões é ir alocando as maiores redes até chegar nas menores, sendo assim teriamos a seguinte estrutura:

/25 do IP 10.10.0.0 até 10.10.0.127
/26 do IP 10.10.0.128 até 10.10.0.191
/27 do IP 10.10.0.192 até 10.10.0.223
/28 do IP 10.10.0.224 até 10.10.0.239

e sobraria os endereços 10.10.0.239 - 255 de reserva.


Blocos reservados pela RFC 1918, 10.0.0./8, 172..16.0.0/12 e 192.168.0.0. Respectivamente são os IPs que se enquadram nas classes A, B e C


**VLAN e SubRede**
Não são matematicamente a mesma coisa, porém as VLANs atuam na camada dois, dividindo as redes enquanto as Subredes estão na camada 3.