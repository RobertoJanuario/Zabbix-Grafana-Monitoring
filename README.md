# Zabbix & Grafana — Laboratório de Monitoramento de Infraestrutura

Laboratório prático de monitoramento centralizado, com Zabbix coletando métricas de um servidor Ubuntu, uma máquina Windows e um roteador, e Grafana apresentando os dados em um dashboard operacional.

## Objetivo

Praticar conceitos de monitoramento e observabilidade em um ambiente que simula uma operação real: acompanhar disponibilidade, utilização de recursos computacionais e desempenho de rede de diferentes ativos, centralizando tudo em um único painel de visualização.

## Arquitetura

- **Coleta e armazenamento:** Zabbix Server
- **Visualização:** Grafana, integrado ao Zabbix
- **Ativos monitorados:**
  - Servidor Linux (Ubuntu)
  - Máquina Windows
  - Roteador (via ICMP)

### Fluxo de monitoramento

1. O Zabbix coleta métricas dos ativos monitorados.
2. Os dados são armazenados pelo Zabbix Server.
3. O Grafana consulta as informações por meio da integração com o Zabbix.
4. Os indicadores são apresentados em um dashboard centralizado.

### Indicadores monitorados

| Ativo | Métricas |
|---|---|
| Ubuntu Server | Disponibilidade, utilização de CPU e memória |
| Windows Host | Disponibilidade, utilização de CPU e memória |
| Roteador | Disponibilidade ICMP, latência e perda de pacotes |

### Dashboard "Operation Center"

O dashboard do Grafana é organizado em quatro seções:

- **Host Availability:** disponibilidade dos ativos monitorados
- **Resource Utilization:** utilização de CPU e memória dos servidores
- **Network Health:** latência e perda de pacotes do roteador
- **Historical Metrics:** histórico de utilização de CPU e memória

## Tecnologias utilizadas

- Zabbix (coleta e armazenamento de métricas)
- Grafana (dashboards e visualização)
- Ubuntu Linux (monitoramento de servidor Linux)
- Windows (monitoramento de host)
- ICMP (disponibilidade, latência e perda de pacotes)

## Estrutura do repositório

```
Zabbix-Grafana-Monitoring/
├── README.md
├── diagrams/
│   └── architecture.png            # diagrama da arquitetura
├── dashboard/
│   ├── operation-center.png
│   ├── resource-utilization.png
│   └── network-health.png
└── monitoring/
    ├── ubuntu-host.png
    ├── windows-host.png
    └── router-icmp.png
```

## Evidências

### Dashboard no Grafana
Dashboard Operation Center com visão geral de disponibilidade, utilização de recursos e saúde da rede.

![Operation Center](dashboard/operation-center.png)
![Resource Utilization](dashboard/resource-utilization.png)
![Network Health](dashboard/network-health.png)

### Monitoramento no Zabbix
Hosts cadastrados e métricas coletadas no Zabbix: servidor Ubuntu, máquina Windows e roteador via ICMP.

![Ubuntu Host](monitoring/ubuntu-host.png)
![Windows Host](monitoring/windows-host.png)
![Router ICMP](monitoring/router-icmp.png)

## Como reproduzir

1. Instalar e configurar o Zabbix Server
2. Instalar o Zabbix Agent no servidor Ubuntu e na máquina Windows
3. Cadastrar os hosts no Zabbix com os templates adequados (Linux, Windows)
4. Cadastrar o roteador com monitoramento ICMP (ping, latência e perda de pacotes)
5. Instalar o Grafana e o plugin do Zabbix
6. Configurar o Zabbix como data source no Grafana
7. Construir o dashboard Operation Center e validar a coleta das métricas

## Licença

Projeto de estudo pessoal, sem fins comerciais.

## Autor

**Roberto Januario**
Enterprise Network Analyst | Em transição para Cloud Computing
Certificações: AWS Cloud Practitioner · AWS Solutions Architect Associate · AZ-900

[LinkedIn](https://www.linkedin.com/in/roberto-januario-a450331b5/) · [GitHub](https://github.com/RobertoJanuario)
