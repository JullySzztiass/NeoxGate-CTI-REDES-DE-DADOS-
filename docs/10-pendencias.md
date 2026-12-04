# Pendências

Base: registros de 10/11/2026. A situação de cada requisito está em [01-requisitos.md](01-requisitos.md).

| Frente | Pendência | Observação |
|--------|-----------|------------|
| Firewall | Aplicar interface do túnel e políticas no meio e confirmar o túnel matriz–meio | [Diagnóstico](08-vpn-diagnostico.md) |
| Firewall | Criar políticas de servidores/IoT da matriz para a interface `VPN-MTZ-MEIO` | Sem elas nenhum tráfego passa pelo túnel |
| Firewall | Link e IP da `lan2` da filial; montar o túnel `VPN-FIL-MEIO` | Depende da CTI: [opções](07-vpn.md#wan-da-filial) |
| Firewall | Aprovar a faixa 172.31.0.12/30 (meio ↔ matriz) | Proposta do grupo |
| Firewall | Configurar os túneis com a nuvem (AWS) | Faixas 169.254.x.x já definidas |
| Firewall | Verificar a configuração de DNS do FortiGate da matriz e a rota padrão | [Conectividade](06-firewalls.md#conectividade-com-a-internet) |
| Firewall | Confirmar o modelo do firewall da filial | |
| Firewall | Pedir à CTI reserva de DHCP para a `lan2` da matriz e a `port1` do meio | Evita que o túnel caia se o IP mudar |
| Firewall | Navegação da filial pelo firewall da matriz | Exigência do briefing |
| Firewall | Liberar até 10.0.3.10 as portas do AD para as VLANs 5 e 8 | DNS, Kerberos, LDAP, SMB, RPC e tempo |
| Firewall | Incluir o IoT2 (10.0.10.20) nas políticas 12 e 13 | Hoje só o IoT1 (10.0.10.10) está liberado |
| Switch | Definir a função das portas Gi1/0/1 a Gi1/0/5 do switch da filial | |
| Switch | Definir a VLAN dos PCs da filial e a separação da rede IoT | |
| Switch / Firewall | Configurar o link entre o switch e o firewall da filial | |
| Switch | Decidir sobre acesso remoto por SSH no switch da filial | |
| Switch | Conferir e salvar a configuração do switch da filial | |
| Switch / Firewall | Definir como só equipamentos autorizados acessam a rede (matriz e filial) | Exigência do briefing, ainda sem registro |
| Servidores | Banco de dados na nuvem (AWS) e aplicação usando esse banco | VPC 10.1.1.0/24; hoje o banco é local |
| Servidores | Testar a aplicação a partir das VLANs 5 e 8 e registrar os testes das políticas entre VLANs | Hoje só consta o bloqueio (403) a partir da VLAN 3 |
| Servidores | Estrutura do AD: OUs, grupos e usuários de TI e colaboradores | Destrava a restrição do login do Linux e do RDP à TI |
| Servidores | Acesso remoto ao Windows com SSO e dupla autenticação | Diferencial do briefing |
| Servidores | Monitorar o SRV-WIN no Zabbix | Agente do Windows e template `Windows by Zabbix agent` |
| Servidores | DNS único: integrar o AD e o DNS do Kali | Hoje são duas zonas separadas; a política 11 só libera DNS para o 10.0.3.20 |
| Servidores | Serviço systemd para o emulador IoT subir sozinho | Hoje roda à mão |
| Servidores | Implantar e monitorar o IoT2 (10.0.10.20) no Zabbix | Hoje só o IoT1 é monitorado |
| Servidores | Teste de reinicialização de todas as VMs e do switch | Confirma a persistência das rotas e dos serviços |
| Rede / Servidores | Monitorar switch e firewall por SNMP | Itens no Zabbix |
| Rede / Servidores | Remover as placas temporárias de internet (SRV-LINUX, SRV-WIN e IoT) | Quando o firewall entregar a saída de internet; depois conferir com `ip -br a` que cada máquina usa só a rede do projeto |
| Rede / Servidores | Filial completa, com o IoT3 (10.1.10.10) e alarme, e host `IOT-FILIAL` no Zabbix | O alarme precisa soar nos dois escritórios |
| Rede / Servidores | Definir o servidor e as faixas de DHCP das VLANs 5 e 8 e dos PCs da filial | Endereçamento oficial é por DHCP, sem registro de quem o entrega |
| VPN | Definir o protocolo de roteamento do anel (OSPF indicado no projeto; hoje as rotas são estáticas) e o tempo de convergência | |
| VPN | Anel de VPN entre matriz, filial e nuvem | Depende dos túneis matriz–meio e filial–meio e das VPNs com a nuvem |
| Todas | Fazer backup das configurações dos firewalls antes de mudanças grandes e anexar ao relatório | Configuration > Backup no FortiGate |
| Todas | Adicionar o `emulador.sh` e o script dos dashboards do Zabbix em `scripts/`, sem senhas nem tokens | A pasta ainda não tem scripts |
| Todas | Adicionar a configuração dos switches em `configs/`, sem o hash do `enable secret` | Hoje só constam os firewalls |
| Todas | Itens do [checklist de segurança](09-seguranca.md#checklist-antes-da-entrega) | Antes da entrega |
