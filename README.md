# 🖥️ Sistema de Monitoramento de Servidores e VoIP

Projeto de implementação de um **sistema de monitoramento centralizado** utilizando **Zabbix + Grafana** em containers Docker.  
O objetivo é monitorar **servidores, recursos de infraestrutura e serviços VoIP**, garantindo visibilidade em tempo real, alertas proativos e suporte às operações.

---

## 📊 Funcionalidades

- Monitoramento de **CPU, memória, disco, rede e uptime** dos servidores.
- Métricas avançadas de **telefonia VoIP**: ramais SIP registrados, sessões SSH, processos ativos e chamadas em andamento.
- Dashboards interativos no **Grafana** para análise em tempo real.
- Configuração de **alertas automáticos** para incidentes críticos.
- Ambiente totalmente containerizado com **Docker Compose**.

---

## 🚀 Tecnologias Utilizadas

- [Docker](https://www.docker.com/)  
- [Docker Compose](https://docs.docker.com/compose/)  
- [Zabbix](https://www.zabbix.com/)  
- [Grafana](https://grafana.com/)  
- [MySQL](https://www.mysql.com/)  

---

## 📂 Estrutura do Projeto

```bash
.
├── config_templates/          # Templates de configuração do Zabbix
├── Dockerfiles/               # Dockerfiles customizados
├── env_vars/                  # Variáveis de ambiente
├── sources/                   # Arquivos auxiliares
├── zbx_env/                   # Configurações do ambiente Zabbix
├── compose_zabbix_components  # Compose para os serviços do Zabbix
├── grafana-compose.yml        # Compose para subir o Grafana
├── compose_databases.yml      # Banco de dados MySQL
└── kubernetes/                # Manifests para deploy em K8s (em evolução)
```

---

## ⚙️ Como Executar

### 1. Clonar o repositório
```bash
git clone https://github.com/seu-usuario/monitoring-voip.git
cd monitoring-voip
```

### 2. Configurar variáveis de ambiente
Edite o arquivo `.env` com os parâmetros de conexão e credenciais.

### 3. Subir os containers
```bash
docker-compose -f compose_zabbix_components up -d
docker-compose -f grafana-compose.yml up -d
```

### 4. Acessar as interfaces
- **Zabbix**: [http://localhost:8080](http://localhost:8080)  
- **Grafana**: [http://localhost:3000](http://localhost:3000)  

---

## 📸 Dashboard

Exemplo do **dashboard consolidado** criado no Grafana:  

![Dashboard VoIP](./docs/dashboard.png)

---

## 📌 Próximos Passos

- [ ] Adicionar monitoramento de chamadas RTP e perdas de pacotes.  
- [ ] Implementar compressão e arquivamento automático de logs.  
- [ ] Migrar orquestração para **Kubernetes**.  

---

## 👤 Autor

**Rodrigo de Araujo Souza**  
📧 [rodrigoaraujo.works@gmail.com]  
🔗 [LinkedIn](https://www.linkedin.com/in/araujorodrigo-/)
