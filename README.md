# 📚 Documentação da Plataforma de Agendamento de Consultas

**Desenvolvido por Debug Software**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Documentation](https://img.shields.io/badge/docs-latest-blue.svg)](https://github.com/rmaneschy/agendamento-docs)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-green.svg)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18-blue.svg)](https://reactjs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7.0-green.svg)](https://www.mongodb.com/)

---

## 🎯 Visão Geral

Este repositório contém a **documentação completa** da Plataforma de Agendamento de Consultas, uma solução empresarial baseada em arquitetura de microserviços para gerenciamento de agendamentos médicos, fila de espera, notificações e relatórios.

### 🌟 Características Principais

- ✅ **Arquitetura de Microserviços** - 5 serviços independentes e escaláveis
- ✅ **API Gateway** - Ponto único de entrada com roteamento inteligente
- ✅ **Autenticação OAuth2/OIDC** - Keycloak para segurança centralizada
- ✅ **Mensageria Assíncrona** - RabbitMQ para comunicação entre serviços
- ✅ **Cache Distribuído** - Redis para otimização de performance
- ✅ **Observabilidade Completa** - Prometheus + Grafana + Jaeger
- ✅ **Cloud Native** - Pronto para Kubernetes (DigitalOcean/Azure)
- ✅ **Aplicações Web e Mobile** - React + React Native

---

## 📋 Índice

### 🏗️ [Arquitetura](./architecture/)
- [Documentação Completa de Arquitetura](./architecture/architecture-documentation.md)
- [Padrões Arquiteturais](./architecture/architecture-documentation.md#padrões-arquiteturais)
- [Segurança](./architecture/architecture-documentation.md#segurança)
- [Escalabilidade](./architecture/architecture-documentation.md#escalabilidade)
- [Resiliência](./architecture/architecture-documentation.md#resiliência)

### 📊 [Diagramas](./diagrams/)
- [Diagrama de Arquitetura Geral](./diagrams/architecture-diagram.png)
- [Diagrama de Fluxo de Dados](./diagrams/data-flow-diagram.png)
- [Diagrama de Deployment Kubernetes](./diagrams/deployment-diagram.png)
- [Código Fonte Mermaid](./diagrams/)

### 📖 [Guias](./guides/)
- [Guia de Instalação Local](./guides/installation-guide.md)
- [Guia de Deploy em Produção](./guides/deployment-guide.md)
- [Guia de Desenvolvimento](./guides/development-guide.md)
- [Guia de Contribuição](./guides/contributing-guide.md)

### 🔍 [Análise Técnica](./analysis/)
- [Análise Completa da Solução](./analysis/solution-analysis.md)
- [Roadmap e Kanban](./analysis/kanban-organization-guide.md)
- [Issues e Melhorias](https://github.com/rmaneschy/agendamento-infra/issues)

### 🔌 [API Reference](./api/)
- [Clients Service API](./api/clients-service-api.md)
- [Appointments Service API](./api/appointments-service-api.md)
- [Notifications Service API](./api/notifications-service-api.md)
- [Reports Service API](./api/reports-service-api.md)

---

## 🗂️ Repositórios da Plataforma

### Backend (Microserviços)

| Repositório | Descrição | Tecnologia | Status |
|-------------|-----------|------------|--------|
| [agendamento-gateway](https://github.com/rmaneschy/agendamento-gateway) | API Gateway com roteamento e autenticação | Spring Cloud Gateway | ✅ |
| [agendamento-clients-service](https://github.com/rmaneschy/agendamento-clients-service) | Gerenciamento de clientes | Spring Boot + MongoDB | ✅ |
| [agendamento-appointments-service](https://github.com/rmaneschy/agendamento-appointments-service) | Agendamentos e fila de espera | Spring Boot + MongoDB | ✅ |
| [agendamento-notifications-service](https://github.com/rmaneschy/agendamento-notifications-service) | Notificações (Email/SMS/Push) | Spring Boot + RabbitMQ | ✅ |
| [agendamento-reports-service](https://github.com/rmaneschy/agendamento-reports-service) | Relatórios e estatísticas | Spring Boot + MongoDB | ✅ |

### Frontend

| Repositório | Descrição | Tecnologia | Status |
|-------------|-----------|------------|--------|
| [agendamento-web](https://github.com/rmaneschy/agendamento-web) | Aplicação web responsiva | React + Vite + TypeScript | ✅ |
| [agendamento-app](https://github.com/rmaneschy/agendamento-app) | Aplicativo mobile nativo | React Native + Expo | ✅ |

### Infraestrutura

| Repositório | Descrição | Tecnologia | Status |
|-------------|-----------|------------|--------|
| [agendamento-infra](https://github.com/rmaneschy/agendamento-infra) | Docker Compose + Kubernetes + CI/CD | Docker + K8s + GitHub Actions | ✅ |
| [agendamento-docs](https://github.com/rmaneschy/agendamento-docs) | Documentação completa da plataforma | Markdown + Mermaid | ✅ |

---

## 🚀 Quick Start

### Pré-requisitos

- **Docker** 24.0+
- **Docker Compose** 2.20+
- **Java** 17+ (para desenvolvimento backend)
- **Node.js** 22+ (para desenvolvimento frontend)
- **Maven** 3.9+ (para build backend)

### Instalação Local (5 minutos)

```bash
# 1. Clone o repositório de infraestrutura
git clone https://github.com/rmaneschy/agendamento-infra.git
cd agendamento-infra

# 2. Inicie todos os serviços
./scripts/start.sh

# 3. Aguarde ~60 segundos para inicialização completa

# 4. Acesse os serviços
```

**URLs de acesso**:
- **API Gateway**: http://localhost:8080
- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **Keycloak**: http://localhost:8090 (admin/admin123)
- **Grafana**: http://localhost:3000 (admin/admin)
- **Prometheus**: http://localhost:9090

### Credenciais de Teste

**Admin**:
- Username: `admin`
- Password: `admin123`
- Roles: `ADMIN`

**Recepcionista**:
- Username: `receptionist`
- Password: `recep123`
- Roles: `RECEPTIONIST`

---

## 📐 Arquitetura

### Visão Geral

![Arquitetura Geral](./diagrams/architecture-diagram.png)

### Componentes Principais

#### 1. **API Gateway** (Porta 8080)
- Roteamento centralizado
- Autenticação JWT via Keycloak
- Rate limiting (100 req/min)
- Circuit breaker com Resilience4j

#### 2. **Microserviços**

| Serviço | Porta | Responsabilidade |
|---------|-------|------------------|
| Clients Service | 8081 | CRUD de clientes |
| Appointments Service | 8082 | Agendamentos e fila de espera |
| Notifications Service | 8083 | Notificações Email/SMS/Push |
| Reports Service | 8084 | Relatórios e estatísticas |

#### 3. **Infraestrutura**

| Componente | Porta | Função |
|------------|-------|--------|
| MongoDB | 27017 | Banco de dados principal |
| Redis | 6379 | Cache e sessões |
| RabbitMQ | 5672 | Mensageria assíncrona |
| Keycloak | 8090 | Autenticação OAuth2/OIDC |
| Prometheus | 9090 | Coleta de métricas |
| Grafana | 3000 | Dashboards e visualizações |

---

## 🔄 Fluxos Principais

### 1. Criar Agendamento

```mermaid
sequenceDiagram
    participant U as Usuário
    participant G as Gateway
    participant A as Appointments
    participant C as Clients
    participant N as Notifications
    
    U->>G: POST /api/appointments
    G->>A: Validar e criar
    A->>C: Buscar dados do cliente
    C-->>A: Dados do cliente
    A->>A: Salvar no MongoDB
    A->>N: Publicar evento (RabbitMQ)
    N->>N: Enviar notificação
    A-->>U: Confirmação
```

### 2. Cancelamento com Fila de Espera

```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as Appointments
    participant W as Waiting List
    participant N as Notifications
    
    U->>A: Cancelar consulta
    A->>A: Atualizar status
    A->>W: Buscar próximo na fila
    W-->>A: Próximo paciente
    A->>N: Notificar vaga disponível
    N->>N: Enviar notificação
    A-->>U: Sugestão de encaixe
```

---

## 📊 Monitoramento e Observabilidade

### Métricas Coletadas

- **Request rate**: Requisições por segundo
- **Response time**: p50, p95, p99
- **Error rate**: Taxa de erros (%)
- **CPU/Memory**: Uso de recursos
- **Database**: Conexões e latência
- **Cache**: Hit rate do Redis

### Dashboards Grafana

1. **Overview Geral** - Visão consolidada de todos os serviços
2. **Por Microserviço** - Métricas específicas de cada serviço
3. **Infraestrutura** - Kubernetes, MongoDB, Redis, RabbitMQ
4. **Business Metrics** - Agendamentos, cancelamentos, notificações

### Distributed Tracing

**Jaeger** (planejado) para rastreamento end-to-end de requisições.

---

## 🔒 Segurança

### Autenticação e Autorização

- **OAuth2/OIDC** via Keycloak
- **JWT Tokens** com refresh automático
- **Roles**: `ADMIN`, `RECEPTIONIST`, `USER`
- **RBAC**: Controle de acesso baseado em roles

### Proteção de Dados

- **HTTPS/TLS** em produção
- **Rate Limiting** no API Gateway
- **CORS** configurado
- **Input Validation** com Bean Validation
- **SQL Injection Protection** via Spring Data

### Próximas Melhorias

- Criptografia de dados sensíveis (CPF, telefone)
- mTLS entre microserviços
- Secrets management com Vault
- Auditoria de acessos

---

## 📈 Roadmap

### ✅ Fase 1-6 Completas (Fevereiro 2025)

- ✅ Clients Service
- ✅ Appointments + Waiting List Service
- ✅ Notifications Service
- ✅ API Gateway
- ✅ Reports Service
- ✅ Infraestrutura completa + Deploy

### 🚧 Próximas Fases (23 Issues Criadas)

**Sprint 1-2** (Segurança e Observabilidade):
- Implementar Jaeger para distributed tracing
- Adicionar ELK Stack para logs centralizados
- Implementar Vault para secrets management
- Adicionar auditoria de acessos

**Sprint 3-4** (Resiliência e Performance):
- Implementar Saga Pattern para transações distribuídas
- Adicionar cache de segundo nível
- Otimizar queries MongoDB com índices
- Implementar rate limiting por usuário

**Sprint 5-6** (Features e UX):
- Sincronização com Google Calendar
- Confirmação de consulta via link
- Templates personalizáveis de notificações
- Dashboard em tempo real com WebSockets

Veja o [roadmap completo](./analysis/kanban-organization-guide.md) e as [issues no GitHub](https://github.com/rmaneschy/agendamento-infra/issues).

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor, leia o [Guia de Contribuição](./guides/contributing-guide.md) antes de submeter um Pull Request.

### Como Contribuir

1. Fork o repositório
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

## 📝 Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## 👥 Autores

**Debug Software**
- GitHub: [@rmaneschy](https://github.com/rmaneschy)

---

## 📞 Suporte

- **Issues**: [GitHub Issues](https://github.com/rmaneschy/agendamento-infra/issues)
- **Discussions**: [GitHub Discussions](https://github.com/rmaneschy/agendamento-infra/discussions)
- **Email**: suporte@debugsoftware.com.br

---

## 🙏 Agradecimentos

- Spring Boot Team
- React Team
- MongoDB Team
- Keycloak Team
- Comunidade Open Source

---

**Desenvolvido com ❤️ por Debug Software**

**Data**: Fevereiro 2025
