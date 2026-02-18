# Documentação de Arquitetura - Sistema de Agendamento de Consultas

**Desenvolvido por Debug Software**

---

## 📋 Índice

1. [Visão Geral](#visão-geral)
2. [Diagrama de Arquitetura](#diagrama-de-arquitetura)
3. [Diagrama de Fluxo de Dados](#diagrama-de-fluxo-de-dados)
4. [Diagrama de Deployment](#diagrama-de-deployment)
5. [Componentes Principais](#componentes-principais)
6. [Padrões Arquiteturais](#padrões-arquiteturais)
7. [Segurança](#segurança)
8. [Escalabilidade](#escalabilidade)
9. [Resiliência](#resiliência)
10. [Monitoramento](#monitoramento)

---

## 🎯 Visão Geral

O Sistema de Agendamento de Consultas é uma solução completa baseada em **arquitetura de microserviços**, projetada para gerenciar agendamentos médicos, fila de espera, notificações e relatórios de forma escalável e resiliente.

### Características Principais

- **Arquitetura de Microserviços**: 5 serviços independentes e especializados
- **API Gateway**: Ponto único de entrada com roteamento inteligente
- **Autenticação Centralizada**: OAuth2/OIDC com Keycloak
- **Mensageria Assíncrona**: RabbitMQ para comunicação entre serviços
- **Cache Distribuído**: Redis para otimização de performance
- **Observabilidade Completa**: Prometheus + Grafana + Jaeger
- **Cloud Native**: Pronto para deploy em Kubernetes

---

## 📊 Diagrama de Arquitetura

![Diagrama de Arquitetura](./architecture-diagram.png)

### Camadas da Arquitetura

#### 1. **Client Layer** (Camada de Clientes)
- **Web App**: React + Vite + TypeScript
- **Mobile App**: React Native + Expo

#### 2. **API Gateway Layer** (Camada de Gateway)
- **API Gateway**: Spring Cloud Gateway (Porta 8080)
  - Roteamento de requisições
  - Rate limiting
  - Circuit breaker
  - Autenticação JWT

#### 3. **Microservices Layer** (Camada de Microserviços)

| Serviço | Porta | Responsabilidade |
|---------|-------|------------------|
| **Clients Service** | 8081 | Gerenciamento de clientes (CRUD) |
| **Appointments Service** | 8082 | Agendamentos e fila de espera |
| **Notifications Service** | 8083 | Envio de notificações (Email/SMS/Push) |
| **Reports Service** | 8084 | Relatórios e estatísticas |

#### 4. **Data Layer** (Camada de Dados)
- **MongoDB** (Porta 27017): Banco de dados principal
- **Redis** (Porta 6379): Cache e sessões

#### 5. **Message Queue** (Fila de Mensagens)
- **RabbitMQ** (Porta 5672): Comunicação assíncrona entre serviços

#### 6. **Authentication & Authorization** (Autenticação e Autorização)
- **Keycloak** (Porta 8090): Servidor OAuth2/OIDC

#### 7. **Monitoring & Observability** (Monitoramento e Observabilidade)
- **Prometheus** (Porta 9090): Coleta de métricas
- **Grafana** (Porta 3000): Dashboards e visualizações

#### 8. **External Services** (Serviços Externos)
- **Gmail SMTP**: Envio de emails
- **Twilio**: Envio de SMS
- **Firebase Cloud Messaging**: Push notifications
- **Google Calendar**: Sincronização de agendas

---

## 🔄 Diagrama de Fluxo de Dados

![Diagrama de Fluxo de Dados](./data-flow-diagram.png)

### Fluxos Principais

#### Fluxo 1: Autenticação
```
Usuário → Web App → API Gateway → Keycloak
                                     ↓
                    JWT Token ← ← ← ←
```

**Passos**:
1. Usuário envia credenciais
2. API Gateway valida com Keycloak
3. Keycloak retorna JWT Token (Access + Refresh)
4. Token é armazenado no cliente

#### Fluxo 2: Criar Agendamento
```
Usuário → Web App → Gateway → Appointments Service
                                     ↓
                    Clients Service ← (buscar dados do cliente)
                                     ↓
                    MongoDB ← (salvar agendamento)
                                     ↓
                    RabbitMQ → (publicar evento)
                                     ↓
                    Notifications Service → (enviar notificação)
```

**Passos**:
1. Usuário preenche formulário de agendamento
2. Gateway valida JWT e roteia para Appointments Service
3. Appointments Service busca dados do cliente (com cache)
4. Salva agendamento no MongoDB
5. Publica evento "AppointmentCreated" no RabbitMQ
6. Notifications Service consome evento e envia notificação
7. Retorna confirmação ao usuário

#### Fluxo 3: Cancelamento com Fila de Espera
```
Usuário → Cancelar consulta
              ↓
    Appointments Service
              ↓
    1. Atualiza status para CANCELLED
    2. Busca próximo na fila de espera
    3. Publica evento "AppointmentCancelled"
              ↓
    Notifications Service
              ↓
    Envia notificação "Vaga disponível" para próximo paciente
```

**Passos**:
1. Usuário cancela consulta
2. Sistema atualiza status no banco
3. Busca próximo paciente na fila (ordenado por prioridade)
4. Envia notificação automática
5. Retorna sugestão de encaixe ao usuário

#### Fluxo 4: Relatório Mensal
```
Usuário → Solicitar relatório
              ↓
    Reports Service
              ↓
    1. Verifica cache Redis
    2. Se cache miss:
       - Busca dados de Appointments Service
       - Busca dados de Clients Service
       - Busca dados de Notifications Service
       - Calcula métricas
       - Armazena no cache (TTL 1h)
    3. Retorna relatório
```

**Passos**:
1. Usuário acessa tela de relatórios
2. Reports Service verifica cache
3. Se não houver cache, agrega dados de todos os serviços em paralelo
4. Calcula métricas (taxa de cancelamento, tempo médio, etc.)
5. Armazena resultado no cache
6. Retorna relatório formatado

---

## 🚀 Diagrama de Deployment

![Diagrama de Deployment](./deployment-diagram.png)

### Infraestrutura Kubernetes

#### Namespace: `agendamento-prod`

**Componentes**:

1. **Load Balancer** (DigitalOcean/Azure)
   - HTTPS/TLS termination
   - Roteamento para Ingress Controller

2. **Nginx Ingress Controller**
   - Roteamento interno
   - SSL/TLS
   - Rate limiting

3. **Application Pods** (Replicados)
   - Gateway: 2 réplicas
   - Clients Service: 2 réplicas
   - Appointments Service: 2 réplicas
   - Notifications Service: 2 réplicas
   - Reports Service: 1 réplica

4. **StatefulSets** (Dados Persistentes)
   - MongoDB: 3 nós (Primary + Secondary + Arbiter)
   - Redis: 2 nós (Master + Replica)
   - RabbitMQ: 2 nós (Cluster)

5. **Persistent Volumes**
   - MongoDB Data: 50GB SSD
   - Redis Data: 10GB SSD
   - RabbitMQ Data: 20GB SSD

6. **Monitoring Stack**
   - Prometheus: Coleta de métricas
   - Grafana: Dashboards
   - Jaeger: Distributed tracing

---

## 🧩 Componentes Principais

### 1. API Gateway (Spring Cloud Gateway)

**Responsabilidades**:
- Roteamento de requisições
- Autenticação JWT
- Rate limiting (100 req/min por IP)
- Circuit breaker (Resilience4j)
- CORS handling
- Request/Response logging

**Rotas**:
```yaml
/api/clients/**       → Clients Service (8081)
/api/appointments/**  → Appointments Service (8082)
/api/waiting-list/**  → Appointments Service (8082)
/api/notifications/** → Notifications Service (8083)
/api/reports/**       → Reports Service (8084)
```

### 2. Clients Service

**Responsabilidades**:
- CRUD de clientes
- Validação de duplicação (CPF, email, telefone)
- Soft delete
- Busca por nome/telefone/email
- Cache de clientes frequentes

**Endpoints**:
- `POST /api/clients` - Criar cliente
- `GET /api/clients/{id}` - Buscar cliente
- `PUT /api/clients/{id}` - Atualizar cliente
- `DELETE /api/clients/{id}` - Excluir cliente (soft delete)
- `GET /api/clients/search` - Buscar por nome/telefone/email

### 3. Appointments Service

**Responsabilidades**:
- CRUD de agendamentos
- Gerenciamento de fila de espera
- Verificação de conflitos de horários
- Confirmação/Cancelamento/Conclusão de consultas
- Encaixe de pacientes da fila

**Endpoints**:
- `POST /api/appointments` - Criar agendamento
- `GET /api/appointments/{id}` - Buscar agendamento
- `PUT /api/appointments/{id}/confirm` - Confirmar consulta
- `PUT /api/appointments/{id}/cancel` - Cancelar consulta
- `PUT /api/appointments/{id}/complete` - Concluir consulta
- `GET /api/appointments/date/{date}` - Buscar por data
- `POST /api/waiting-list` - Adicionar à fila
- `GET /api/waiting-list/next` - Próximo na fila

### 4. Notifications Service

**Responsabilidades**:
- Envio de notificações Email/SMS/Push
- Templates personalizáveis
- Agendamento de notificações futuras
- Retry automático (máx 3 tentativas)
- Histórico de notificações

**Endpoints**:
- `POST /api/notifications/send` - Enviar notificação
- `POST /api/notifications/schedule` - Agendar notificação
- `GET /api/notifications/history` - Histórico
- `GET /api/notifications/templates` - Listar templates

**Integrações**:
- **Gmail SMTP**: Envio de emails
- **Twilio**: Envio de SMS
- **Firebase**: Push notifications

### 5. Reports Service

**Responsabilidades**:
- Relatórios mensais
- Dashboard em tempo real
- Exportação PDF/Excel
- Cálculo de métricas
- Agregação de dados de múltiplos serviços

**Endpoints**:
- `GET /api/reports/monthly` - Relatório mensal
- `GET /api/reports/dashboard` - Dashboard do dia
- `GET /api/reports/export/pdf` - Exportar PDF
- `GET /api/reports/export/excel` - Exportar Excel

---

## 🏗️ Padrões Arquiteturais

### 1. Microservices Architecture

**Benefícios**:
- Independência de deploy
- Escalabilidade individual
- Isolamento de falhas
- Tecnologias heterogêneas

### 2. API Gateway Pattern

**Benefícios**:
- Ponto único de entrada
- Autenticação centralizada
- Rate limiting
- Roteamento inteligente

### 3. Event-Driven Architecture

**Uso**: RabbitMQ para comunicação assíncrona

**Eventos**:
- `AppointmentCreated`
- `AppointmentCancelled`
- `AppointmentConfirmed`
- `ClientCreated`

### 4. CQRS (Command Query Responsibility Segregation)

**Uso**: Reports Service (read-only) separado dos serviços de escrita

### 5. Circuit Breaker Pattern

**Uso**: Resilience4j no API Gateway

**Configuração**:
- Failure rate threshold: 50%
- Wait duration: 10s
- Sliding window: 10 requisições

### 6. Cache-Aside Pattern

**Uso**: Redis para cache de clientes e relatórios

**TTL**:
- Clientes: 1 hora
- Relatórios: 1 hora
- Sessões: 24 horas

---

## 🔒 Segurança

### 1. Autenticação e Autorização

**Keycloak (OAuth2/OIDC)**:
- JWT Tokens
- Refresh Tokens (7 dias)
- Access Tokens (15 minutos)
- Roles: `ADMIN`, `RECEPTIONIST`, `USER`

### 2. Comunicação Segura

- **HTTPS**: Todos os endpoints externos
- **TLS**: Comunicação interna entre serviços
- **mTLS**: Planejado para futuro

### 3. Proteção de Dados

- **Criptografia em repouso**: MongoDB encryption at rest
- **Criptografia em trânsito**: TLS 1.3
- **Dados sensíveis**: Planejado Hash/Encryption de CPF, telefone

### 4. Rate Limiting

- **API Gateway**: 100 req/min por IP
- **Por endpoint**: Configurável

### 5. CORS

- **Allowed Origins**: Configurável por ambiente
- **Allowed Methods**: GET, POST, PUT, DELETE
- **Allowed Headers**: Authorization, Content-Type

---

## 📈 Escalabilidade

### Escalabilidade Horizontal

**Pods replicados**:
- Gateway: 2-10 réplicas
- Clients Service: 2-5 réplicas
- Appointments Service: 2-5 réplicas
- Notifications Service: 2-5 réplicas
- Reports Service: 1-3 réplicas

**Auto-scaling (HPA)**:
```yaml
minReplicas: 2
maxReplicas: 10
targetCPUUtilizationPercentage: 70
targetMemoryUtilizationPercentage: 80
```

### Escalabilidade de Dados

**MongoDB**:
- Replica Set: 3 nós
- Sharding: Planejado para >10M documentos

**Redis**:
- Master-Replica: 2 nós
- Cluster mode: Planejado para futuro

**RabbitMQ**:
- Cluster: 2-3 nós
- Quorum queues para alta disponibilidade

---

## 🛡️ Resiliência

### 1. Circuit Breaker

**Resilience4j**:
- Protege contra cascading failures
- Fallback automático
- Health checks

### 2. Retry Mechanism

**Notificações**:
- Máximo 3 tentativas
- Backoff exponencial: 1s, 2s, 4s

### 3. Health Checks

**Kubernetes**:
- **Liveness Probe**: `/actuator/health/liveness`
- **Readiness Probe**: `/actuator/health/readiness`
- **Startup Probe**: `/actuator/health`

### 4. Graceful Shutdown

**Spring Boot**:
- Timeout: 30 segundos
- Completa requisições em andamento

### 5. Database Replication

**MongoDB**:
- Primary + Secondary + Arbiter
- Automatic failover

**Redis**:
- Master-Replica
- Sentinel para failover automático

---

## 📊 Monitoramento

### 1. Métricas (Prometheus)

**Métricas coletadas**:
- Request rate (req/s)
- Response time (p50, p95, p99)
- Error rate (%)
- CPU/Memory usage
- Database connections
- Cache hit rate

### 2. Dashboards (Grafana)

**Dashboards pré-configurados**:
- Overview geral do sistema
- Por microserviço
- Por endpoint
- Infraestrutura (Kubernetes)

### 3. Distributed Tracing (Jaeger)

**Uso**: Rastreamento end-to-end de requisições

**Benefícios**:
- Identificar gargalos
- Debugging de latência
- Visualização de dependências

### 4. Logs (ELK Stack - Planejado)

**Stack**:
- Elasticsearch: Armazenamento
- Logstash: Processamento
- Kibana: Visualização

**Logs estruturados**:
```json
{
  "timestamp": "2025-02-17T10:30:00Z",
  "service": "appointments-service",
  "level": "INFO",
  "message": "Appointment created",
  "appointmentId": "123",
  "clientId": "456",
  "traceId": "abc123"
}
```

### 5. Alertas

**Prometheus Alertmanager**:
- CPU > 80% por 5 minutos
- Memory > 90% por 5 minutos
- Error rate > 5% por 1 minuto
- Response time p95 > 1s por 5 minutos

**Notificações**:
- Email
- Slack
- PagerDuty

---

## 📚 Referências

- **Repositórios GitHub**:
  - [agendamento-clients-service](https://github.com/rmaneschy/agendamento-clients-service)
  - [agendamento-appointments-service](https://github.com/rmaneschy/agendamento-appointments-service)
  - [agendamento-notifications-service](https://github.com/rmaneschy/agendamento-notifications-service)
  - [agendamento-gateway](https://github.com/rmaneschy/agendamento-gateway)
  - [agendamento-reports-service](https://github.com/rmaneschy/agendamento-reports-service)
  - [agendamento-infra](https://github.com/rmaneschy/agendamento-infra)
  - [agendamento-web](https://github.com/rmaneschy/agendamento-web)
  - [agendamento-app](https://github.com/rmaneschy/agendamento-app)

- **Issues e Roadmap**: https://github.com/rmaneschy/agendamento-infra/issues
- **Project Kanban**: https://github.com/users/rmaneschy/projects/9

---

**Desenvolvido por Debug Software** 🚀
**Data**: Fevereiro 2025
