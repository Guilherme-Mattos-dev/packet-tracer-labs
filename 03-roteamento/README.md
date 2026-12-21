# Lab 03: Roteamento entre redes

Laboratório feito no Cisco Packet Tracer, em duas partes. Na **Parte A**, um roteador liga duas redes IP diferentes, cada uma com seu switch, e os PCs usam o roteador como gateway. Na **Parte B**, as duas redes viram duas VLANs no mesmo switch, e o roteador usa um único cabo (trunk) com subinterfaces, o chamado *router-on-a-stick*. Nos Labs 01 e 02, PCs em redes ou VLANs diferentes não se comunicavam; aqui eles passam a se comunicar por meio do roteador.

## Objetivo

- Ligar duas redes com um roteador e configurar as interfaces (IP e `no shutdown`).
- Configurar o gateway nos PCs e entender para que ele serve.
- Ler a tabela de roteamento (`show ip route`) e acompanhar o caminho com `ping` e `tracert`.
- Observar no modo Simulation o que o roteador faz com o pacote: o IP se mantém e o MAC muda a cada salto.
- Fazer a comunicação entre VLANs com subinterfaces e encapsulamento 802.1Q (router-on-a-stick).

## Parte A: roteador com duas redes

A Parte A foi feita primeiro e depois transformada na Parte B no mesmo projeto, então ela está documentada só pelos prints e comandos desta seção.

### Topologia

![Topologia inicial](img/01-topologia-inicial.png)

| Item | Detalhe |
| --- | --- |
| Roteador | 1 × Cisco 2911 (R1) |
| Switches | 2 × Cisco 2960-24TT (SW1 e SW2), sem configuração |
| PCs | 4 × PC-PT (PC0 a PC3) |
| Cabos | Copper Straight-Through em todas as ligações |

Na imagem, os links do lado do roteador estão vermelhos porque as interfaces de roteador vêm desligadas de fábrica.

### Tabela de endereçamento

| Dispositivo | Ligado em | Endereço IP | Máscara | Gateway |
| --- | --- | --- | --- | --- |
| PC0 | SW1 Fa0/1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | SW1 Fa0/2 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | SW2 Fa0/1 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | SW2 Fa0/2 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| R1 Gi0/0 | SW1 Gi0/1 | 192.168.10.1 | 255.255.255.0 | |
| R1 Gi0/1 | SW2 Gi0/1 | 192.168.20.1 | 255.255.255.0 | |

O gateway de cada PC é o IP do roteador **na própria rede do PC**.

![ipconfig dos 4 PCs](img/03-ipconfig-4-pcs.png)

### Roteador desligado de fábrica

Antes de configurar, o `show ip interface brief` mostra as portas sem IP (`unassigned`) e `administratively down`.

![Portas do R1 desligadas](img/02-roteador-portas-desligadas.png)

### Configuração do roteador

```
enable
configure terminal
interface gigabitEthernet 0/0
description REDE-10-VENDAS
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
description REDE-20-TI
ip address 192.168.20.1 255.255.255.0
no shutdown
end
write memory
```

- `ip address` dá ao roteador um endereço dentro de cada rede (é o gateway dos PCs).
- `no shutdown` liga a porta.
- `write memory` salva a configuração.

Depois da configuração, as duas portas aparecem como `up/up` com os IPs novos:

![show ip interface brief com as portas up](img/04-roteador-interfaces-up.png)

A tabela de roteamento tem, para cada rede, uma rota **C** (conectada) e uma **L** (o endereço local do roteador). Ele aprendeu essas rotas sozinho, só por as portas terem IP.

![show ip route](img/05-roteador-tabela-rotas.png)

### Testes

#### 1. Pings e tracert a partir do PC0

| Ping | Destino | Resultado | TTL |
| --- | --- | --- | --- |
| `192.168.10.11` | PC1 (mesma rede) | 4/4 | 128 |
| `192.168.10.1` | R1 Gi0/0 (gateway) | 4/4 | 255 |
| `192.168.20.1` | R1 Gi0/1 | 4/4 | 255 |
| `192.168.20.10` | PC2 (outra rede) | 3/4 (o primeiro expira) | 127 |
| `192.168.20.11` | PC3 (outra rede) | 3/4 (o primeiro expira) | 127 |

![Pings do PC0](img/06-pings-pc0.png)

- O **primeiro** ping para cada PC de outra rede expira, e os outros três respondem. O tempo foi gasto no ARP, para descobrir o MAC do gateway.
- O **TTL 127** (em vez de 128) mostra que o pacote passou por um roteador, que desconta 1. O ping ao próprio roteador volta com TTL 255, que é o valor inicial do equipamento.
- O `tracert 192.168.20.10` mostra 2 saltos: o roteador (`192.168.10.1`) e depois o destino.

![Pings e tracert](img/07-pings-e-tracert.png)

#### 2. Sem gateway

Com o gateway do PC0 apagado, o ping para `192.168.20.10` falhou (4 de 4 sem resposta), enquanto o ping para o PC1 (`192.168.10.11`), na mesma rede, continuou funcionando. Dentro da própria rede o PC não precisa de gateway; para qualquer outra rede, precisa.

![Sem gateway](img/08-sem-gateway.png)

#### 3. Simulation: o que o roteador faz com o pacote

Ping de PC0 para PC2, com o filtro em ARP e ICMP:

1. O **ARP** que o PC0 envia pergunta pelo **gateway** (`192.168.10.1`) e não pelo PC2. Ele vai em broadcast, passa pelo SW1, chega ao PC1 e ao R1, e só o R1 responde.
2. O ICMP sai do PC0 com o MAC do **R1** como destino, e o IP do PC2 como destino.
3. O R1 encaminha o ICMP para o SW2 e dali para o PC2. Nesta captura não houve um segundo ARP do lado do PC2, porque o R1 já tinha o MAC dele na tabela, dos pings anteriores.
4. A resposta volta pelo mesmo caminho.

![Event List do ping PC0 para PC2](img/09-simulation-lista-eventos.png)

No SW2, o quadro que sai do roteador para o PC2 tem como origem o MAC `0002.17E7.9402` (a porta Gi0/1 do R1), e não o do PC0:

![Quadro no SW2](img/10-sw2-quadro-saindo-do-roteador.png)

Depois do ping, a tabela ARP do PC0 (`arp -a`) só tem a entrada do **gateway** (`192.168.10.1`, `0002.17e7.9401`), e não a do PC2. O PC0 nunca precisa conhecer o MAC de quem está em outra rede.

![arp -a do PC0](img/11-arp-pc0-so-gateway.png)

> **Pendente (opcional):** print do OSI Model do **R1** na Parte A, com a entrada e a saída. O equivalente da Parte B está abaixo.

## Parte B: router-on-a-stick

Partindo da rede da Parte A, o SW2 foi removido e os quatro PCs passaram a usar o SW1. O R1 usa **apenas a porta Gi0/0**, ligada ao trunk do SW1. Os IPs e gateways dos PCs não mudaram.

| PC | Porta do SW1 | VLAN | IP | Gateway |
| --- | --- | --- | --- | --- |
| PC0 | Fa0/1 | 10 (VENDAS) | 192.168.10.10 | 192.168.10.1 |
| PC1 | Fa0/2 | 10 (VENDAS) | 192.168.10.11 | 192.168.10.1 |
| PC2 | Fa0/3 | 20 (TI) | 192.168.20.10 | 192.168.20.1 |
| PC3 | Fa0/4 | 20 (TI) | 192.168.20.11 | 192.168.20.1 |

### Configuração do switch

```
enable
configure terminal
vlan 10
name VENDAS
vlan 20
name TI
exit
interface range fastEthernet 0/1 - 2
switchport mode access
switchport access vlan 10
exit
interface range fastEthernet 0/3 - 4
switchport mode access
switchport access vlan 20
exit
interface gigabitEthernet 0/1
switchport mode trunk
end
write memory
```

![Comandos no SW1](img/12-sw1-comandos-vlans-trunk.png)

Verificação: Fa0/1-2 na VLAN 10, Fa0/3-4 na VLAN 20, e a Gi0/1 em `trunking` com as VLANs 1, 10 e 20 ativas.

![show vlan brief e show interfaces trunk](img/12-sw1-vlans-trunk.png)

### Configuração do roteador

```
configure terminal
interface gigabitEthernet 0/0
no ip address
no shutdown
exit
interface gigabitEthernet 0/1
no ip address
shutdown
exit
interface gigabitEthernet 0/0.10
description VLAN10-VENDAS
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface gigabitEthernet 0/0.20
description VLAN20-TI
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
end
write memory
```

- Os IPs saíram da porta física e foram para **subinterfaces** (`Gi0/0.10` e `Gi0/0.20`), uma por VLAN. A porta física fica sem IP, mas precisa estar com `no shutdown`.
- `encapsulation dot1Q N` diz que os quadros marcados com a VLAN N pertencem àquela subinterface. Precisa vir antes do `ip address`.
- A Gi0/1 não é mais usada e foi desligada de propósito (aparece `administratively down`).

No `show ip interface brief`, as subinterfaces `.10` e `.20` estão `up/up` com os mesmos IPs de antes, e a tabela de rotas passa a ligar cada rede à sua subinterface.

![Subinterfaces e tabela de rotas](img/13-roteador-subinterfaces.png)

### Testes

Do PC0, o ping para o PC1 (4/4, TTL 128) e para o PC2 e o PC3 (3/4, TTL 127, com o primeiro expirando por causa do ARP) funcionou, e o `tracert 192.168.20.10` passou por `192.168.10.1`.

![Pings e tracert](img/14-pings-router-on-a-stick.png)

Diferente do Lab 02, em que PCs de VLANs diferentes não se falavam, agora se falam porque o tráfego sobe até o roteador, que **roteia** entre as VLANs.

### Simulation

O ICMP do PC0 vai PC0 → SW1 → R1 → SW1 → PC2, e a resposta volta pelo mesmo caminho. O SW1 aparece duas vezes e o R1 recebe e devolve pelo **mesmo cabo**. Neste teste não aparece ARP, porque as tabelas já estavam preenchidas.

![Event List na Parte B](img/15-simulation-router-on-a-stick.png)

No R1, o quadro entra e sai pela mesma porta física (`Gi0/0`), com **Dot1q Header** nos dois lados. Os IPs são os mesmos (`192.168.10.10 → 192.168.20.10`), e os MACs mudam: na entrada `0060.476A.22DD` (PC0) → `0002.17E7.9401` (R1); na saída `0002.17E7.9401` (R1) → `0002.176D.896B` (PC2). Esta tela do OSI Model não mostra o número da VLAN, só o tipo de cabeçalho.

![R1: ida (ICMP tipo 8)](img/16-roteador-ida-icmp-tipo8.png)
![R1: volta (ICMP tipo 0)](img/16-roteador-volta-icmp-tipo0.png)

Na chegada ao PC0, o IP de origem é o do PC2 (`192.168.20.10`), mas o MAC de origem é o **do R1**. O PC0 só enxerga o gateway.

![PC0 recebe a resposta](img/16-pc0-recebe-resposta.png)

No SW1, o quadro que vem do roteador chega **com a etiqueta 802.1Q** pelo trunk (Gi0/1) e sai **sem etiqueta** (Ethernet II) pela porta do PC: Fa0/3 na ida (PC2) e Fa0/1 na volta (PC0).

![SW1, ida](img/17-sw1-ida-dot1q-para-ethernet.png)
![SW1, volta](img/17-sw1-volta-dot1q-para-ethernet.png)

## Desafios extras

> **Pendentes.** Serão adicionados depois, com os prints.

- **Desafio A:** criar a VLAN 30 (CONVIDADOS, `192.168.30.0/24`) com um PC4 na porta Fa0/5, criando a subinterface `Gi0/0.30` no R1, e testar o ping do PC4 com o PC0 e o PC2.
- **Desafio B:** colocar um gateway errado no PC2 (`192.168.20.254`) e explicar por que o ping para o PC3 (mesma rede) funciona e o ping para o PC0 (outra rede) não.

## Problemas encontrados e como resolvi

| Problema | Causa | Solução |
| --- | --- | --- |
| Os links do roteador ficaram vermelhos | Interfaces de roteador vêm desligadas de fábrica (`administratively down`) | Configurei o IP e usei `no shutdown` em cada porta |
| `% Invalid input detected at '^' marker.` ao entrar na interface | Erro de digitação: `gigabitEthermet 0/0` | Redigitei o comando certo (`gigabitEthernet 0/0`) |
| `Translating "no"...domain server (255.255.255.255)` ao abrir o CLI do roteador | A pergunta inicial de configuração não apareceu, então o `no` foi tratado como um comando desconhecido e o roteador tentou resolvê-lo como nome na rede | Deu Enter até voltar ao prompt e segui com `enable`. Não afeta a configuração |
| `% Invalid input detected` em um `exit'` na Parte B | Apóstrofo sobrando ao final do comando | Digitei `exit` de novo |
| O primeiro ping para cada PC de outra rede expira | O PC precisa fazer o ARP do gateway antes de enviar | Nada a corrigir: os três pings seguintes respondem |

## Conclusão

- Um roteador liga redes IP diferentes. Para cada rede ele precisa de uma porta (ou subinterface) com um IP dentro dela.
- O **gateway** de um PC é o IP do roteador na rede do PC. Sem ele, o PC só fala com a própria rede; com ele, entrega ao roteador tudo o que é de outra rede.
- Interfaces de roteador precisam de `no shutdown`. Depois de ter IP, a rede conectada entra sozinha na tabela de rotas (`C` e `L`).
- Ao passar pelo roteador, os **IPs de origem e destino se mantêm** e os **MACs mudam** a cada salto. O TTL cai de 128 para 127.
- O PC só conhece o MAC do gateway, nunca o de quem está em outra rede.
- No router-on-a-stick, um único cabo em trunk leva todas as VLANs até o roteador, com uma subinterface (`encapsulation dot1Q N`) por VLAN. Assim, a comunicação entre VLANs não precisa de uma porta física por VLAN.

## Arquivos

| Arquivo | Descrição |
| --- | --- |
| `lab03b-router-on-a-stick.pkt` | Arquivo do Packet Tracer, com a Parte B (router-on-a-stick). A Parte A está documentada pelos prints e comandos acima, sem arquivo separado |
| `img/` | Prints usados neste relatório |
