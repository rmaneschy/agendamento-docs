# Quick Start Guide

**Plataforma de Agendamento de Consultas**

Guia rápido para executar a plataforma completa em 5 minutos.

---

## ⚡ Início Rápido (5 minutos)

### Pré-requisitos

- Docker 24+ e Docker Compose 2.20+
- 8 GB RAM disponível
- 20 GB espaço em disco

### Passo 1: Clonar Repositórios

```bash
# Clonar backend e frontend
git clone https://github.com/rmaneschy/agendamento-backend.git
git clone https://github.com/rmaneschy/agendamento-web.git

cd agendamento-backend
```

### Passo 2: Iniciar Stack Completa

```bash
docker-compose up -d
```

Aguarde ~2 minutos para todos os serviços iniciarem.

### Passo 3: Verificar Status

```bash
docker-compose ps
```

Todos os serviços devem estar com status `healthy` ou `running`.

### Passo 4: Acessar Aplicação

Abra no navegador: **http://localhost:3000**

---

## 🎯 URLs Principais

| Serviço | URL | Descrição |
|---------|-----|-----------|
| **Aplicação Web** | http://localhost:3000 | Interface principal do sistema |
| **Keycloak** | http://localhost:8080 | Autenticação e autorização |
| **Clients API** | http://localhost:8081 | API de clientes |
| **Swagger** | http://localhost:8081/swagger-ui.html | Documentação interativa da API |
| **RabbitMQ** | http://localhost:15672 | Gerenciamento de filas |

---

## 🔑 Credenciais Padrão

### Keycloak (Admin)
- **URL**: http://localhost:8080
- **Usuário**: `admin`
- **Senha**: `admin123`

### RabbitMQ (Management)
- **URL**: http://localhost:15672
- **Usuário**: `admin`
- **Senha**: `admin123`

### MongoDB
- **Host**: `localhost:27017`
- **Usuário**: `admin`
- **Senha**: `admin123`
- **Database**: `agendamento`

### Redis
- **Host**: `localhost:6379`
- **Senha**: `redis123`

---

## 🧪 Testar a API

### 1. Health Check

```bash
curl http://localhost:8081/actuator/health
```

Resposta esperada:
```json
{"status":"UP"}
```

### 2. Obter Token JWT

```bash
curl -X POST http://localhost:8080/realms/agendamento/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=agendamento-client" \
  -d "client_secret=secret" \
  -d "username=admin" \
  -d "password=admin123" \
  -d "grant_type=password"
```

Copie o valor de `access_token` da resposta.

### 3. Criar um Cliente

```bash
curl -X POST http://localhost:8081/api/clients \
  -H "Authorization: Bearer SEU_TOKEN_AQUI" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "João Silva",
    "cpf": "12345678901",
    "email": "joao@example.com",
    "phone": "11987654321",
    "birthDate": "1990-01-15",
    "address": {
      "street": "Rua Exemplo",
      "number": "123",
      "city": "São Paulo",
      "state": "SP",
      "zipCode": "01234-567"
    }
  }'
```

### 4. Listar Clientes

```bash
curl http://localhost:8081/api/clients \
  -H "Authorization: Bearer SEU_TOKEN_AQUI"
```

---

## 🛑 Parar Serviços

```bash
docker-compose down
```

Para remover também os volumes (dados):
```bash
docker-compose down -v
```

---

## 📊 Monitoramento

### Logs em Tempo Real

```bash
# Todos os serviços
docker-compose logs -f

# Serviço específico
docker-compose logs -f clients-service
docker-compose logs -f web-app
```

### Estatísticas de Recursos

```bash
docker stats
```

---

## 🔧 Troubleshooting

### Serviço não inicia

```bash
# Verificar logs
docker-compose logs nome-do-servico

# Reiniciar serviço específico
docker-compose restart nome-do-servico
```

### Porta já em uso

Se alguma porta estiver em uso, edite `docker-compose.yml` e altere o mapeamento:

```yaml
ports:
  - "NOVA_PORTA:PORTA_INTERNA"
```

### Limpar tudo e recomeçar

```bash
docker-compose down -v
docker system prune -a
docker-compose up -d
```

---

## 📚 Próximos Passos

1. **Explorar a aplicação web**: http://localhost:3000
2. **Testar APIs no Swagger**: http://localhost:8081/swagger-ui.html
3. **Configurar usuários no Keycloak**: http://localhost:8080
4. **Ler documentação completa**: [Installation Guide](installation-guide.md)
5. **Ver arquitetura**: [Architecture Documentation](../architecture/architecture-documentation.md)

---

## 🆘 Suporte

- **Issues**: https://github.com/rmaneschy/agendamento-infra/issues
- **Documentação**: https://github.com/rmaneschy/agendamento-docs

---

**Desenvolvido por Debug Software** 🚀
