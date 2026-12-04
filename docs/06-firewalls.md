# Firewalls

Endereços das interfaces e IPs de gerência em [02-arquitetura.md](02-arquitetura.md). Túneis e VPN em [07-vpn.md](07-vpn.md).

## Regras de acesso entre redes

Definidas pelo briefing e refletidas nas políticas abaixo.

| Origem | Pode acessar |
|--------|--------------|
| VLAN 5 (colaboradores) | As aplicações dos servidores |
| VLAN 8 (TI) | Os servidores por portas pré-definidas e os equipamentos dos colaboradores |
| VLAN 10 (IoT) | Apenas o necessário para o monitoramento (rede apartada) |
| PCs da matriz e da filial | Não se acessam |

## Firewall da matriz

| Item | Valor |
|------|-------|
| Modelo | Fortinet FortiGate 40F |
| Sistema operacional | FortiOS 7.4.12 (build 2902) |
| Identificação no projeto | `FGT-VDOM-MTZ-SENAI` |
| VDOM | `NEOXGATE` (a confirmar) |

### Políticas de firewall

| ID | Nome | Origem → destino | Serviços |
|----|------|------------------|----------|
| 1 e 2 | Regras do VDOM Link (não editar) | any ↔ Root-T21 | ALL |
| 3 | Saida Internet Matriz | `lan1` → `lan2` | ALL |
| 4 | COLAB-para-SRVapps | VLAN 5 → VLAN 3 | HTTP, HTTPS, PING |
| 5 | TI-para-SRV-portas | VLAN 8 → VLAN 3 | SSH, RDP, HTTP, HTTPS, PING |
| 6 | TI-para-COLAB | VLAN 8 → VLAN 5 | ALL |
| 7 | TI-para-IOT | VLAN 8 → VLAN 10 | ALL |
| 8 | COLAB-para-Internet | VLAN 5 → `lan2` | HTTP, HTTPS, DNS, PING |
| 9 | TI-para-Internet | VLAN 8 → `lan2` | ALL |
| 10 | SRV-para-Internet | VLAN 3 → `lan2` | DNS, HTTP, HTTPS, PING |
| 11 | COLAB-TI-DNS-para-SRV | VLANs 5 e 8 → 10.0.3.20 | DNS |
| 12 | SRV-para-IOT | 10.0.3.20 e 10.0.3.10 → 10.0.10.10 | PING, HTTP, HTTPS |
| 13 | IOT-para-SRV-monitor | 10.0.10.10 → 10.0.3.20 | PING, MQTT-IOT, SYSLOG-UDP-514, SYSLOG-TCP-514 |

**Política 13.** Libera o monitoramento do IoT e continua restrita a esse par de hosts, com `logtraffic all`. O serviço `SYSLOG` padrão cobre só UDP 514, e o `RSH` (TCP 514 com porta de origem 512–1023) não serve para syslog TCP; por isso foram criados `SYSLOG-UDP-514` e `SYSLOG-TCP-514` ([configs/fortigate-matriz.txt](../configs/fortigate-matriz.txt)).

Verificação: `diagnose debug flow` filtrado por origem 10.0.10.10, destino 10.0.3.20 e porta 514 deve mostrar `Allowed by Policy-13`. Se o firewall libera e o servidor não recebe, confira no SRV-LINUX se o rsyslog escuta em 514 (`ss -lntu | grep 514`) e se o firewall do próprio servidor libera a porta.

Ainda faltam: o IoT2 (10.0.10.20) nas políticas 12 e 13, que hoje citam só o IoT1; as políticas da interface `VPN-MTZ-MEIO`; e as portas do AD ([pendências](10-pendencias.md)).

### Conectividade com a internet

O teste de internet pelo CLI (`ping` para 8.8.8.8 e para `google.com`) precisa ser refeito: o último registro, de 21/10/2026, é anterior à mudança da WAN e indicou falha apenas na resolução de nome.

## Firewall do meio

| Item | Valor |
|------|-------|
| Modelo | FortiGate-VM (sem VDOM) |
| Criptografia disponível | Apenas DES e NULL ([diferenças em relação à produção](07-vpn.md#diferenças-entre-laboratório-e-produção)) |

O meio decide quem passa para onde. Políticas provisórias entre servidores e IoT (`MTZ-para-FIL-IoT` e `FIL-IoT-para-MTZ`) usam a `port1` como saída até o túnel da filial existir; depois a interface passa a ser `VPN-MEIO-FIL` ([configs/fortigate-meio.txt](../configs/fortigate-meio.txt)).

## Firewall da filial

| Item | Valor |
|------|-------|
| Modelo | FortiGate (a confirmar) |
| Identificação no projeto | `FGT-VDOM-FILIAL-SENAI` |
| VDOM | `NEOXGATE` |

Funções previstas: controle de acesso à internet e à nuvem, navegação encaminhada pela matriz (atravessa o meio e sai pela `lan2` da matriz com NAT, em etapa posterior), bloqueio entre PCs da filial e da matriz e terminação das VPNs.
