# Scripts

Pasta reservada aos scripts do projeto, para o grupo reproduzir o ambiente. **Ainda não foram adicionados.**

| Script | Onde roda | Função |
|--------|-----------|--------|
| `emulador.sh` | VM do IoT1 (`iot-matriz`), em `/opt/iot/emulador.sh` | Emula o dispositivo IoT e envia leituras por MQTT a cada 5 segundos |
| Criação dos dashboards | SRV-LINUX | Cria os dashboards do Zabbix pela API; pode ser executado de novo |

Antes de adicionar um script, remova senhas, tokens e chaves. O `emulador.sh` já pede a senha do MQTT na execução, sem gravá-la. Contexto em [../docs/04-monitoramento-iot.md](../docs/04-monitoramento-iot.md).
