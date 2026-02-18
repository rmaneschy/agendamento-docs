# 🚀 Guia de Deploy em Produção

**Plataforma de Agendamento de Consultas**

Este guia detalha como fazer deploy da plataforma em ambientes de produção usando Kubernetes na DigitalOcean ou Azure.

---

## 📋 Índice

1. [Pré-requisitos](#pré-requisitos)
2. [Deploy na DigitalOcean](#deploy-na-digitalocean)
3. [Deploy no Azure](#deploy-no-azure)
4. [Configuração de DNS e SSL](#configuração-de-dns-e-ssl)
5. [Monitoramento e Alertas](#monitoramento-e-alertas)
6. [Backup e Disaster Recovery](#backup-e-disaster-recovery)
7. [Troubleshooting](#troubleshooting)

---

## 🎯 Pré-requisitos

### Ferramentas Necessárias

| Ferramenta | Versão | Instalação |
|------------|--------|------------|
| **kubectl** | 1.28+ | [kubernetes.io/docs/tasks/tools](https://kubernetes.io/docs/tasks/tools/) |
| **helm** | 3.12+ | [helm.sh/docs/intro/install](https://helm.sh/docs/intro/install/) |
| **doctl** (DigitalOcean) | 1.100+ | [docs.digitalocean.com/reference/doctl](https://docs.digitalocean.com/reference/doctl/) |
| **az** (Azure) | 2.50+ | [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli) |

### Contas Cloud

- **DigitalOcean**: Conta ativa com billing configurado
- **Azure**: Subscription ativa

### Domínio

- Domínio registrado (ex: `agendamento.com.br`)
- Acesso ao painel de DNS

---

## 🌊 Deploy na DigitalOcean

### Passo 1: Criar Kubernetes Cluster

#### Via Web Console

1. Acesse [cloud.digitalocean.com/kubernetes](https://cloud.digitalocean.com/kubernetes)
2. Clique em "Create Kubernetes Cluster"
3. Configurações:
   - **Datacenter**: São Paulo (spo1) ou New York (nyc1)
   - **Version**: 1.28.x (latest stable)
   - **Node Pool**:
     - **Size**: Basic - 4 vCPUs, 8GB RAM ($48/month)
     - **Count**: 3 nodes
   - **Name**: `agendamento-prod`
4. Clique em "Create Cluster"

#### Via CLI (doctl)

```bash
# Autenticar
doctl auth init

# Criar cluster
doctl kubernetes cluster create agendamento-prod \
  --region spo1 \
  --version 1.28.2-do.0 \
  --size s-4vcpu-8gb \
  --count 3 \
  --wait

# Configurar kubectl
doctl kubernetes cluster kubeconfig save agendamento-prod
```

**Tempo estimado**: 5-10 minutos

### Passo 2: Criar Container Registry

```bash
# Criar registry
doctl registry create agendamento

# Autenticar Docker
doctl registry login

# Tag e push das imagens
docker tag agendamento-gateway:latest registry.digitalocean.com/agendamento/gateway:latest
docker push registry.digitalocean.com/agendamento/gateway:latest

# Repetir para todos os serviços
```

### Passo 3: Configurar Secrets

```bash
# Criar namespace
kubectl create namespace agendamento-prod

# Criar secret para registry
doctl registry kubernetes-manifest | kubectl apply -f -

# Criar secrets da aplicação
kubectl create secret generic app-secrets \
  --from-literal=mongo-password=SENHA_SEGURA \
  --from-literal=redis-password=SENHA_SEGURA \
  --from-literal=rabbitmq-password=SENHA_SEGURA \
  --from-literal=keycloak-password=SENHA_SEGURA \
  --from-literal=smtp-password=SUA_SENHA_GMAIL \
  --from-literal=twilio-auth-token=SEU_TOKEN \
  --from-literal=firebase-private-key=SUA_KEY \
  -n agendamento-prod
```

### Passo 4: Deploy da Infraestrutura

```bash
# Clonar repositório
git clone https://github.com/rmaneschy/agendamento-infra.git
cd agendamento-infra/kubernetes

# Deploy MongoDB
kubectl apply -f mongodb-statefulset.yaml -n agendamento-prod

# Aguardar MongoDB estar pronto
kubectl wait --for=condition=ready pod -l app=mongodb -n agendamento-prod --timeout=300s

# Deploy Redis
kubectl apply -f redis-statefulset.yaml -n agendamento-prod

# Deploy RabbitMQ
kubectl apply -f rabbitmq-statefulset.yaml -n agendamento-prod

# Deploy Keycloak
kubectl apply -f keycloak-deployment.yaml -n agendamento-prod
```

### Passo 5: Deploy dos Microserviços

```bash
# Deploy API Gateway
kubectl apply -f gateway-deployment.yaml -n agendamento-prod

# Deploy Clients Service
kubectl apply -f clients-deployment.yaml -n agendamento-prod

# Deploy Appointments Service
kubectl apply -f appointments-deployment.yaml -n agendamento-prod

# Deploy Notifications Service
kubectl apply -f notifications-deployment.yaml -n agendamento-prod

# Deploy Reports Service
kubectl apply -f reports-deployment.yaml -n agendamento-prod
```

### Passo 6: Configurar Load Balancer e Ingress

```bash
# Instalar Nginx Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/do/deploy.yaml

# Aguardar Load Balancer ser provisionado
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Obter IP externo
kubectl get svc -n ingress-nginx ingress-nginx-controller

# Deploy Ingress
kubectl apply -f ingress.yaml -n agendamento-prod
```

### Passo 7: Configurar DNS

```bash
# Obter IP do Load Balancer
LB_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

echo "Configure os seguintes registros DNS:"
echo "A    api.agendamento.com.br    $LB_IP"
echo "A    app.agendamento.com.br    $LB_IP"
echo "A    keycloak.agendamento.com.br    $LB_IP"
```

### Passo 8: Configurar SSL/TLS com Cert-Manager

```bash
# Instalar Cert-Manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.2/cert-manager.yaml

# Criar ClusterIssuer para Let's Encrypt
kubectl apply -f - <<EOF
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: seu-email@exemplo.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
EOF

# Atualizar Ingress para usar TLS
kubectl apply -f ingress-tls.yaml -n agendamento-prod
```

---

## ☁️ Deploy no Azure

### Passo 1: Criar AKS Cluster

```bash
# Login
az login

# Criar Resource Group
az group create \
  --name agendamento-rg \
  --location brazilsouth

# Criar AKS Cluster
az aks create \
  --resource-group agendamento-rg \
  --name agendamento-aks \
  --node-count 3 \
  --node-vm-size Standard_D4s_v3 \
  --enable-addons monitoring \
  --generate-ssh-keys \
  --network-plugin azure

# Configurar kubectl
az aks get-credentials \
  --resource-group agendamento-rg \
  --name agendamento-aks
```

### Passo 2: Criar Azure Container Registry

```bash
# Criar ACR
az acr create \
  --resource-group agendamento-rg \
  --name agendamentoacr \
  --sku Standard

# Integrar ACR com AKS
az aks update \
  --resource-group agendamento-rg \
  --name agendamento-aks \
  --attach-acr agendamentoacr

# Login no ACR
az acr login --name agendamentoacr

# Push images
docker tag agendamento-gateway:latest agendamentoacr.azurecr.io/gateway:latest
docker push agendamentoacr.azurecr.io/gateway:latest
```

### Passo 3: Deploy (Similar ao DigitalOcean)

Os passos 3-8 são similares ao deploy na DigitalOcean, substituindo:
- Registry URL: `agendamentoacr.azurecr.io`
- Ingress Controller: Use Azure Application Gateway Ingress Controller (AGIC)

```bash
# Instalar AGIC
az aks enable-addons \
  --resource-group agendamento-rg \
  --name agendamento-aks \
  --addon ingress-appgw \
  --appgw-name agendamento-appgw \
  --appgw-subnet-cidr "10.2.0.0/16"
```

---

## 🌐 Configuração de DNS e SSL

### Configurar DNS (Cloudflare / Route53 / Azure DNS)

**Registros necessários**:

```
A    api.agendamento.com.br       → IP_DO_LOAD_BALANCER
A    app.agendamento.com.br       → IP_DO_LOAD_BALANCER
A    keycloak.agendamento.com.br  → IP_DO_LOAD_BALANCER
A    grafana.agendamento.com.br   → IP_DO_LOAD_BALANCER
```

### SSL/TLS com Let's Encrypt

O Cert-Manager já foi configurado no Passo 8 do deploy DigitalOcean.

**Verificar certificados**:

```bash
kubectl get certificate -n agendamento-prod
kubectl describe certificate api-tls -n agendamento-prod
```

**Renovação automática**: Cert-Manager renova automaticamente 30 dias antes do vencimento.

---

## 📊 Monitoramento e Alertas

### Deploy Prometheus + Grafana

```bash
# Adicionar repo Helm
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Instalar kube-prometheus-stack
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.ingress.enabled=true \
  --set grafana.ingress.hosts[0]=grafana.agendamento.com.br

# Obter senha do Grafana
kubectl get secret -n monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode
```

### Configurar Alertas

Edite `prometheus-values.yaml`:

```yaml
alertmanager:
  config:
    global:
      resolve_timeout: 5m
    route:
      group_by: ['alertname', 'cluster', 'service']
      receiver: 'email'
    receivers:
    - name: 'email'
      email_configs:
      - to: 'ops@agendamento.com.br'
        from: 'alertas@agendamento.com.br'
        smarthost: 'smtp.gmail.com:587'
        auth_username: 'alertas@agendamento.com.br'
        auth_password: 'SENHA'
```

### Dashboards Grafana

Importe dashboards pré-configurados:
- ID 6417: Kubernetes Cluster Monitoring
- ID 315: Kubernetes Cluster Monitoring (Prometheus)
- ID 1860: Node Exporter Full

---

## 💾 Backup e Disaster Recovery

### Backup MongoDB

```bash
# Criar CronJob para backup diário
kubectl apply -f - <<EOF
apiVersion: batch/v1
kind: CronJob
metadata:
  name: mongodb-backup
  namespace: agendamento-prod
spec:
  schedule: "0 2 * * *"  # 2 AM diariamente
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: mongo:7.0
            command:
            - /bin/sh
            - -c
            - |
              mongodump --uri="mongodb://admin:PASSWORD@mongodb:27017/agendamento?authSource=admin" --gzip --archive=/backup/backup-\$(date +%Y%m%d).gz
              # Upload para S3/Azure Blob
          restartPolicy: OnFailure
EOF
```

### Backup Redis

```bash
# Redis faz snapshot automático (RDB)
# Configurar persistência no redis-statefulset.yaml:
volumeMounts:
- name: redis-data
  mountPath: /data
```

### Disaster Recovery Plan

1. **Backup diário** de MongoDB e Redis
2. **Retenção**: 30 dias para backups diários, 1 ano para backups mensais
3. **Testes de restore**: Mensalmente
4. **RTO (Recovery Time Objective)**: 4 horas
5. **RPO (Recovery Point Objective)**: 24 horas

---

## 🐛 Troubleshooting

### Pods não iniciam

```bash
# Verificar status
kubectl get pods -n agendamento-prod

# Ver logs
kubectl logs POD_NAME -n agendamento-prod

# Descrever pod
kubectl describe pod POD_NAME -n agendamento-prod
```

### Problemas de rede

```bash
# Testar conectividade entre pods
kubectl run -it --rm debug --image=busybox --restart=Never -- sh
wget -O- http://clients-service:8081/actuator/health
```

### Problemas de autenticação

```bash
# Verificar secrets
kubectl get secrets -n agendamento-prod
kubectl describe secret app-secrets -n agendamento-prod

# Ver logs do Keycloak
kubectl logs -f deployment/keycloak -n agendamento-prod
```

### Alta latência

```bash
# Verificar métricas de recursos
kubectl top nodes
kubectl top pods -n agendamento-prod

# Escalar horizontalmente
kubectl scale deployment clients-service --replicas=5 -n agendamento-prod
```

---

## 🔄 CI/CD com GitHub Actions

O repositório já inclui workflows prontos em `.github/workflows/`.

### Configurar Secrets no GitHub

1. Acesse Settings → Secrets and variables → Actions
2. Adicione:
   - `DIGITALOCEAN_ACCESS_TOKEN` ou `AZURE_CREDENTIALS`
   - `DOCKER_REGISTRY_URL`
   - `DOCKER_USERNAME`
   - `DOCKER_PASSWORD`
   - `KUBECONFIG` (base64 encoded)

### Workflow de Deploy

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build and Push Docker Image
        run: |
          docker build -t ${{ secrets.DOCKER_REGISTRY_URL }}/gateway:${{ github.sha }} .
          docker push ${{ secrets.DOCKER_REGISTRY_URL }}/gateway:${{ github.sha }}
      
      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/gateway gateway=${{ secrets.DOCKER_REGISTRY_URL }}/gateway:${{ github.sha }} -n agendamento-prod
```

---

## 📈 Escalabilidade

### Horizontal Pod Autoscaler (HPA)

```bash
# Criar HPA para Gateway
kubectl autoscale deployment gateway \
  --cpu-percent=70 \
  --min=2 \
  --max=10 \
  -n agendamento-prod

# Verificar HPA
kubectl get hpa -n agendamento-prod
```

### Cluster Autoscaler

**DigitalOcean**:
```bash
doctl kubernetes cluster update agendamento-prod \
  --auto-upgrade=true \
  --surge-upgrade=true \
  --maintenance-window "sunday=02:00"
```

**Azure**:
```bash
az aks update \
  --resource-group agendamento-rg \
  --name agendamento-aks \
  --enable-cluster-autoscaler \
  --min-count 3 \
  --max-count 10
```

---

## 💰 Estimativa de Custos

### DigitalOcean

| Recurso | Especificação | Custo Mensal |
|---------|---------------|--------------|
| Kubernetes Cluster | 3 nodes (4 vCPU, 8GB RAM) | $144 |
| Load Balancer | 1 | $12 |
| Block Storage | 150GB SSD | $15 |
| Container Registry | 500GB transfer | $5 |
| **Total** | | **~$176/mês** |

### Azure

| Recurso | Especificação | Custo Mensal |
|---------|---------------|--------------|
| AKS Cluster | 3 nodes (Standard_D4s_v3) | $350 |
| Application Gateway | Standard_v2 | $125 |
| Managed Disks | 150GB Premium SSD | $30 |
| Container Registry | Basic | $5 |
| **Total** | | **~$510/mês** |

---

## 📚 Próximos Passos

1. [Monitoramento Avançado](../architecture/architecture-documentation.md#monitoramento) - Configurar Jaeger e ELK
2. [Segurança](../architecture/architecture-documentation.md#segurança) - Implementar mTLS e Vault
3. [Performance](../analysis/solution-analysis.md) - Otimizações e cache

---

## 🆘 Suporte

- **Issues**: [GitHub Issues](https://github.com/rmaneschy/agendamento-infra/issues)
- **Discussions**: [GitHub Discussions](https://github.com/rmaneschy/agendamento-infra/discussions)

---

**Desenvolvido por Debug Software** 🚀
