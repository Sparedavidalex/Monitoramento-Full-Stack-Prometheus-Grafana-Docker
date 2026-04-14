# 🚀 Identificar gargalos de CPU/Memória antes que causem indisponibilidade.

## 🎯 Objetivo

Este projeto consiste na implementação de uma stack completa de observabilidade para monitoramento de infraestrutura e containers, utilizando o modelo de coleta por pull do Prometheus e visualização avançada em Grafana.

| Detalhe | Valor |
| :--- | :--- |
| **Documento** | Documento Tecnico |
| **Tecnologias** | Tecnologias identificadas automaticamente |
| **Escopo** | Procedimento tecnico relacionado a identificar gargalos de cpu/memória antes que causem indisponibilidade.. |
| **Pre-requisitos** | Acessos administrativos, rede configurada e dependencias do ambiente validadas. |

---

## 📌 Monitoramento Full-Stack: Prometheus, Grafana & Docker

## 📌 1. O Cenário / Problema

**O gerenciamento de ambientes baseados em microserviços e containers Docker exige visibilidade em tempo real para evitar o "apagão" operacional. O desafio era centralizar métricas de diferentes camadas (Hardware e Containers) em um único dashboard, permitindo:**

Visualizar o consumo individual de recursos por container.

Resolver a falta de persistência e histórico de performance do ambiente.

## 📌 2. A Solução

A solução adotada foi a orquestração de uma stack de monitoramento via Docker Compose, garantindo portabilidade e rapidez no deploy.

**Tecnologias e Justificativas:**

Prometheus: Escolhido por ser o padrão de mercado para métricas de séries temporais e sua facilidade de integração via targets.

Grafana: Utilizado para a camada de visualização e criação de dashboards dinâmicos.

cAdvisor (Google): Essencial para extrair métricas de performance diretamente do daemon do Docker.

Node Exporter: Utilizado para coletar métricas do sistema operacional (bare metal/host).

PromQL: Linguagem de consulta utilizada para filtrar e agregar os dados coletados.

## 🧱 3. Topologia / Arquitetura

A arquitetura funciona em um modelo de Pull System, onde o servidor Prometheus busca as métricas nos endpoints expostos pelos exportadores.

Node Exporter (Porta 9100): Coleta dados do Host (CPU, RAM, Disco).

cAdvisor (Porta 8080): Coleta dados dos Containers ativos.

Prometheus (Porta 9090): Agregador que armazena os dados.

Grafana (Porta 3001): Consome o Prometheus como Data Source para renderizar os gráficos.

## 📌 4. Passo a Passo (Runbook)

### 🔹 4.1. Estrutura de Diretórios

Plaintext
monitoramento/
├── docker-compose.yml
└── prometheus/
└── prometheus.yml
### 🔹 4.2. Configuração do Prometheus (prometheus.yml)

**O arquivo de configuração define o intervalo de coleta e os alvos (targets):**

YAML
**global:**
scrape_interval: 15s

**scrape_configs:**
* job_name: 'node'
**static_configs:**
* targets: ['node-exporter:9100']

* job_name: 'cadvisor'
**static_configs:**
* targets: ['cadvisor:8080']
### 🔹 4.3. Orquestração com Docker Compose

**Comando para subida do ambiente:**

```bash
Bash
docker compose up -d
```

### 🔹 4.4. Consultas PromQL Utilizadas

**Para a criação dos painéis no Grafana, foram utilizadas as seguintes queries:**

**Uso de CPU por Container:**
rate(container_cpu_usage_seconds_total[5m])

**Uso de Memória por Container:**
container_memory_usage_bytes

**Carga de CPU do Host (Idle):**
rate(node_cpu_seconds_total{mode="idle"}[5m])

### 🔹 4.5. Troubleshooting (Resolução de Erros)

**Durante o deploy, os seguintes desafios foram superados:**

Conectividade AWS: As portas 3001 e 9090 estavam bloqueadas.

Solução: Ajuste no Security Group da instância EC2 para permitir tráfego de entrada.

CAdvisor Inacessível: O Prometheus não conseguia resolver o nome do container.

Solução: Inclusão de todos os serviços na mesma Docker Network no arquivo compose.

Sintaxe YAML: Erro de indentação no docker-compose.yml.

Solução: Validação com docker compose config antes do deploy.
