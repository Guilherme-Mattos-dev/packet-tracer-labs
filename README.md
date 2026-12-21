# Packet Tracer Labs

Laboratórios de redes feitos no Cisco Packet Tracer. Cada pasta é um projeto, com o arquivo `.pkt`, os prints e um relatório (`README.md`) explicando o que foi montado, configurado e testado.

## Laboratórios

| # | Projeto | Assunto | Status |
| --- | --- | --- | --- |
| 01 | [Rede local básica](01-rede-basica/) | Endereçamento IP, ping, ARP e modo Simulation | Concluído |
| 02 | [VLANs e trunk](02-vlans/) | Separar a rede em grupos lógicos | Concluído |
| 03 | [Roteamento entre redes](03-roteamento/) | RAoteador, gateway e router-on-a-stick | Concluído (desafios extras pendentes) |
| 04 | DHCP e DNS | IPs automáticos e acesso por nome | Planejado |
| 05 | Rotas estáticas e OSPF | Roteamento entre vários roteadores | Planejado |
| 06 | ACLs e segurança | Controle de tráfego e proteção de portas | Planejado |
| 07 | NAT e projeto final | Saída para a "internet" e rede integrada | Planejado |

## Como abrir um laboratório

1. Instale o Cisco Packet Tracer (gratuito pela Cisco Networking Academy).
2. Baixe o arquivo `.pkt` da pasta do laboratório.
3. Abra o arquivo no Packet Tracer e leia o `README.md` da mesma pasta para seguir o roteiro.

## Estrutura

```
packet-tracer-labs/
├── README.md
├── 01-rede-basica/
│   ├── README.md
│   ├── lab01-rede-basica.pkt
│   └── img/
├── 02-vlans/
│   ├── README.md
│   ├── lab02-vlans.pkt
│   └── img/
├── 03-roteamento/
│   ├── README.md
│   ├── lab03b-router-on-a-stick.pkt
│   └── img/
└── ...
```
