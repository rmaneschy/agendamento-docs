# 🚀 Guia de Instalação Local

**Plataforma de Agendamento de Consultas**

Este guia detalha como configurar e executar toda a plataforma de agendamento localmente para desenvolvimento e testes.

---

## 📋 Pré-requisitos

### Software Necessário

| Software | Versão Mínima | Recomendada | Download |
|----------|---------------|-------------|----------|
| **Docker** | 24.0 | 25.0+ | [docker.com](https://www.docker.com/get-started) |
| **Docker Compose** | 2.20 | 2.24+ | Incluído no Docker Desktop |
| **Git** | 2.30 | 2.43+ | [git-scm.com](https://git-scm.com/) |
| **Java JDK** | 17 | 21 | [adoptium.net](https://adoptium.net/) |
| **Maven** | 3.8 | 3.9+ | [maven.apache.org](https://maven.apache.org/) |
| **Node.js** | 20 | 22+ | [nodejs.org](https://nodejs.org/) |
| **pnpm** | 8.0 | 9.0+ | `npm install -g pnpm` |

### Recursos de Hardware

**Mínimo**:
- CPU: 4 cores
- RAM: 8 GB
- Disco: 20 GB livres

**Recomendado**:
- CPU: 8+ cores
- RAM: 16 GB
- Disco: 50 GB livres (SSD)

---

## 🐳 Opção 1: Docker Compose (Recomendado)

Esta é a forma mais rápida de executar toda a plataforma localmente.

### Passo 1: Clonar Repositórios

```bash
# Clonar infraestrutura e backend
git clone https://github.com/rmaneschy/agendamento-backend.git
git clone https://github.com/rmaneschy/agendamento-web.git

cd agendamento-backend
```

> **Nota**: O repositório `agendamento-backend` contém o `docker-compose.yml` principal com todos os serviços.

### Passo 2: Configurar Variáveis de Ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env` se necessário:

```bash
# MongoDB
MONGO_INITDB_ROOT_USERNAME=admin
MONGO_INITDB_ROOT_PASSWORD=admin123
MONGO_INITDB_DATABASE=agendamento

# Redis
REDIS_PASSWORD=redis123

# RabbitMQ
RABBITMQ_DEFAULT_USER=admin
RABBITMQ_DEFAULT_PASS=admin123

# Keycloak
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=admin123

# Email (Gmail SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=seu-email@gmail.com
SMTP_PASSWORD=sua-senha-app

# Twilio (SMS)
TWILIO_ACCOUNT_SID=seu-account-sid
TWILIO_AUTH_TOKEN=seu-auth-token
TWILIO_PHONE_NUMBER=+5511999999999

# Firebase (Push Notifications)
FIREBASE_PROJECT_ID=seu-project-id
FIREBASE_PRIVATE_KEY=sua-private-key
```

### Passo 3: Iniciar Todos os Serviços

```bash
./scripts/start.sh
```

Este script irá:
1. Validar pré-requisitos
2. Criar networks Docker
3. Iniciar infraestrutura (MongoDB, Redis, RabbitMQ, Keycloak)
4. Aguardar inicialização completa
5. Iniciar microserviços (Gateway, Clients, Appointments, Notifications, Reports)
6. Iniciar aplicação web (React + Vite + Nginx)
6. Iniciar monitoring (Prometheus, Grafana)

**Tempo estimado**: 2-3 minutos

### Passo 4: Verificar Status

```bash
./scripts/status.sh
```

Saída esperada:
```
✅ MongoDB        - Running (27017)
✅ Redis          - Running (6379)
✅ RabbitMQ       - Running (5672, 15672)
✅ Keycloak       - Running (8080)
✅ Clients        - Running (8081)
✅ Web App        - Running (3000)
```

### Passo 5: Acessar Serviços

| Serviço | URL | Credenciais |
|---------|-----|-------------|
| **🌐 Aplicação Web** | http://localhost:3000 | - |
| **🔑 Keycloak Admin** | http://localhost:8080 | admin / admin123 |
| **📡 Clients Service** | http://localhost:8081 | - |
| **📋 Swagger UI (Clients)** | http://localhost:8081/swagger-ui.html | - |
| **🐰 RabbitMQ Management** | http://localhost:15672 | admin / admin123 |
| **🗄️ MongoDB** | mongodb://localhost:27017 | admin / admin123 |
| **⚡ Redis** | redis://localhost:6379 | senha: redis123 |

### Passo 6: Testar API

```bash
# Health check
curl http://localhost:8080/actuator/health

# Obter token JWT
curl -X POST http://localhost:8090/realms/agendamento/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=agendamento-client" \
  -d "client_secret=secret" \
  -d "username=admin" \
  -d "password=admin123" \
  -d "grant_type=password"

# Listar clientes (substitua TOKEN pelo access_token obtido)
curl http://localhost:8080/api/clients \
  -H "Authorization: Bearer TOKEN"
```

### Passo 7: Parar Serviços

```bash
./scripts/stop.sh
```

---

## 💻 Opção 2: Desenvolvimento Local (IDE)

Para desenvolvimento ativo de um microserviço específico.

### Passo 1: Iniciar Infraestrutura Base

```bash
cd agendamento-infra
docker-compose up -d mongodb redis rabbitmq keycloak
```

### Passo 2: Clonar Microserviço

Exemplo com Clients Service:

```bash
git clone https://github.com/rmaneschy/agendamento-clients-service.git
cd agendamento-clients-service
```

### Passo 3: Configurar application-dev.yml

Crie `src/main/resources/application-dev.yml`:

```yaml
server:
  port: 8081

spring:
  data:
    mongodb:
      uri: mongodb://admin:admin123@localhost:27017/agendamento?authSource=admin
  
  redis:
    host: localhost
    port: 6379
    password: redis123
  
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8090/realms/agendamento

logging:
  level:
    com.agendamento: DEBUG
```

### Passo 4: Compilar e Executar

```bash
# Compilar
mvn clean install -DskipTests

# Executar
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Ou via IDE (IntelliJ IDEA / Eclipse):
1. Importar como projeto Maven
2. Configurar profile `dev`
3. Run/Debug `ClientsServiceApplication`

### Passo 5: Hot Reload (Opcional)

Adicione ao `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

---

## 🌐 Opção 3: Frontend (Web + Mobile)

### Web App (React)

```bash
# Clonar
git clone https://github.com/rmaneschy/agendamento-web.git
cd agendamento-web

# Instalar dependências
pnpm install

# Configurar .env
cp .env.example .env
```

Edite `.env`:
```bash
VITE_API_URL=http://localhost:8080
VITE_KEYCLOAK_URL=http://localhost:8090
VITE_KEYCLOAK_REALM=agendamento
VITE_KEYCLOAK_CLIENT_ID=agendamento-client
```

```bash
# Executar em modo desenvolvimento
pnpm dev

# Acessar: http://localhost:5173
```

### Mobile App (React Native + Expo)

```bash
# Clonar
git clone https://github.com/rmaneschy/agendamento-app.git
cd agendamento-app

# Instalar dependências
pnpm install

# Configurar .env
cp .env.example .env
```

Edite `.env`:
```bash
EXPO_PUBLIC_API_URL=http://localhost:8080
EXPO_PUBLIC_KEYCLOAK_URL=http://localhost:8090
```

```bash
# Executar
pnpm dev

# Escanear QR Code com Expo Go app
```

---

## 🧪 Testes

### Testes Unitários

```bash
# Backend (Maven)
mvn test

# Frontend Web
pnpm test

# Frontend Mobile
pnpm test
```

### Testes de Integração

```bash
# Backend (com Testcontainers)
mvn verify

# Frontend (com Playwright)
pnpm test:e2e
```

### Testes de API (Postman/Insomnia)

Importe a collection:
```bash
curl -o postman-collection.json \
  https://raw.githubusercontent.com/rmaneschy/agendamento-docs/main/api/postman-collection.json
```

---

## 🐛 Troubleshooting

### Problema: Porta já em uso

**Erro**: `Error starting userland proxy: listen tcp4 0.0.0.0:8080: bind: address already in use`

**Solução**:
```bash
# Verificar processo usando a porta
lsof -i :8080

# Matar processo
kill -9 PID

# Ou alterar porta no docker-compose.yml
```

### Problema: MongoDB não inicializa

**Erro**: `MongoServerError: Authentication failed`

**Solução**:
```bash
# Remover volumes e reiniciar
docker-compose down -v
docker-compose up -d mongodb
```

### Problema: Keycloak demora para iniciar

**Sintoma**: Timeout ao acessar http://localhost:8090

**Solução**:
```bash
# Aumentar timeout no script
# Aguardar até 2 minutos na primeira inicialização
docker logs -f keycloak
```

### Problema: Erro de memória (OOM)

**Erro**: `java.lang.OutOfMemoryError: Java heap space`

**Solução**:
```bash
# Aumentar memória do Docker Desktop
# Settings → Resources → Memory: 8GB+

# Ou limitar memória dos containers
docker-compose.yml:
  services:
    clients-service:
      deploy:
        resources:
          limits:
            memory: 1G
```

### Problema: Frontend não conecta ao backend

**Erro**: `Network Error` ou `CORS Error`

**Solução**:
1. Verificar se API Gateway está rodando: `curl http://localhost:8080/actuator/health`
2. Verificar CORS no Gateway (`application.yml`):
```yaml
spring:
  cloud:
    gateway:
      globalcors:
        cors-configurations:
          '[/**]':
            allowedOrigins: "http://localhost:5173"
            allowedMethods: "*"
```

---

## 📊 Logs e Debugging

### Ver logs de um serviço específico

```bash
# Docker Compose
docker-compose logs -f clients-service

# Script helper
./scripts/logs.sh clients-service
```

### Aumentar nível de log

Edite `application.yml`:
```yaml
logging:
  level:
    root: INFO
    com.agendamento: DEBUG
    org.springframework.web: DEBUG
```

### Debug remoto (IntelliJ IDEA)

1. Adicionar ao `docker-compose.yml`:
```yaml
services:
  clients-service:
    environment:
      JAVA_TOOL_OPTIONS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
    ports:
      - "5005:5005"
```

2. IntelliJ: Run → Edit Configurations → Add → Remote JVM Debug
   - Host: `localhost`
   - Port: `5005`

---

## 🔄 Atualizações

### Atualizar imagens Docker

```bash
# Pull latest images
docker-compose pull

# Restart services
docker-compose up -d
```

### Atualizar código do repositório

```bash
git pull origin main
./scripts/rebuild.sh
```

---

## 📚 Próximos Passos

1. [Guia de Desenvolvimento](./development-guide.md) - Criar novos endpoints e features
2. [Guia de Deploy](./deployment-guide.md) - Deploy em produção (DigitalOcean/Azure)
3. [API Reference](../api/) - Documentação completa das APIs
4. [Arquitetura](../architecture/architecture-documentation.md) - Entender a arquitetura

---

## 🆘 Suporte

- **Issues**: [GitHub Issues](https://github.com/rmaneschy/agendamento-infra/issues)
- **Discussions**: [GitHub Discussions](https://github.com/rmaneschy/agendamento-infra/discussions)

---

**Desenvolvido por Debug Software** 🚀
