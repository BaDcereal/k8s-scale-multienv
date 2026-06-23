<div align="center">
             <img src="multienv.png" alt="Multi-Environment Logo" width="256" />
             <h1>☸️ Escalabilidade e Multi-Environment em Kubernetes</h1>
</div>

### Kubernetes Multi-Environment: Escalabilidade, Governança e Deploys Seguros

![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29-blue)
![HPA](https://img.shields.io/badge/HPA-Enabled-success)
![Multi--Environment](https://img.shields.io/badge/Multi--Environment-dev%2Fstaging%2Fprod-blueviolet)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Isolated-blue)
![PDB](https://img.shields.io/badge/PodDisruptionBudget-Enabled-success)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📖 Descrição

Este é o **Artigo 3** da série sobre ambientes DevOps modernos.

Após realizar o deploy da aplicação FullStack em Kubernetes no [Artigo 2](https://github.com/BaDcereal/fullstack_k8s), agora vamos evoluir a arquitetura para um cenário mais próximo dos ambientes encontrados em empresas, introduzindo conceitos fundamentais de escalabilidade, isolamento de ambientes e governança de recursos.

Neste artigo implementamos:

- Namespaces independentes para dev, staging e prod
- ConfigMaps e Secrets por ambiente
- PostgreSQL isolado por ambiente
- ResourceQuota para controle de consumo
- LimitRange para padronização de recursos
- Horizontal Pod Autoscaler (HPA)
- PodDisruptionBudget (PDB)
- Rolling Updates
- Deploy automatizado por ambiente

Ao final teremos uma estrutura multi-environment preparada para evoluir futuramente com Helm, GitOps, observabilidade, segurança e pipelines CI/CD.

> 💡 Este artigo faz parte de uma série prática onde evoluo um ambiente DevOps do zero até um cenário próximo de produção.

> ⚠️ Apesar da evolução apresentada, ainda não utilizamos recursos como Helm, ArgoCD, Vault, NetworkPolicy ou RBAC refinado. Esses tópicos serão abordados nos próximos artigos da série.

---

# 🚀 TL;DR

| Implementação                   | Status |
| ------------------------------- | ------ |
| Namespaces (dev/staging/prod)   | ✅      |
| PostgreSQL isolado por ambiente | ✅      |
| ConfigMaps e Secrets            | ✅      |
| ResourceQuota                   | ✅      |
| LimitRange                      | ✅      |
| HPA                             | ✅      |
| PodDisruptionBudget             | ✅      |
| Rolling Update                  | ✅      |
| Scripts de Deploy               | ✅      |
| Preparação para CI/CD           | ✅      |

🎯 Resultado: ambiente Kubernetes multi-environment escalável, organizado e mais próximo de cenários corporativos.

⏱️ Tempo estimado: 30–60 minutos

---

# 📌 Objetivo do Artigo

Neste artigo vamos evoluir o ambiente Kubernetes criado no [Artigo 2](https://github.com/BaDcereal/fullstack_k8s) para um cenário mais próximo de ambientes reais de produção.

O foco agora deixa de ser apenas “rodar a aplicação” e passa a ser:

* Escalabilidade horizontal
* Separação de ambientes
* Configuração por ambiente
* Estratégia de deploy
* Estrutura preparada para CI/CD

Ao final deste artigo teremos:

* ✅ Namespaces separados (dev / staging / prod)
* ✅ Deploy independente por ambiente
* ✅ Configuração desacoplada por ambiente
* ✅ Horizontal Pod Autoscaler (HPA)
* ✅ Resource requests e limits ajustados
* ✅ Estratégia de rollout
* ✅ Estrutura pronta para CI/CD e Helm

---

# 🧠 Objetivo Técnico Real

Até o [Artigo 2](https://github.com/BaDcereal/fullstack_k8s) o cluster ainda era um ambiente único.

Embora funcional, ambientes reais normalmente possuem:

* Múltiplos ambientes isolados
* Configurações diferentes por ambiente
* Escalabilidade automática
* Estratégias de atualização
* Controle de recursos
* Estrutura preparada para pipelines

Neste artigo vamos aplicar exatamente esses conceitos.

---

# 🏗️ Arquitetura Final do Artigo 3

```mermaid
flowchart TB

    User([🌐 Usuário])

    subgraph Cluster["☸️ Kubernetes Cluster"]

        Ingress["🌐 Ingress NGINX"]

        %% ==========================
        %% DEV
        %% ==========================
        subgraph DEV["Namespace: dev"]

            DEVRQ["📏 ResourceQuota"]
            DEVLR["📐 LimitRange"]

            DEVFE["Frontend (1 Replica)"]
            DEVBE["Backend (1 Replica)"]
            DEVDB[("PostgreSQL")]

            DEVHPAFE["📈 Frontend HPA"]
            DEVHPABE["📈 Backend HPA"]

        end

        %% ==========================
        %% STAGING
        %% ==========================
        subgraph STAGING["Namespace: staging"]

            STGRQ["📏 ResourceQuota"]
            STGLR["📐 LimitRange"]

            STGFE["Frontend (2 Replicas)"]
            STGBE["Backend (2 Replicas)"]
            STGDB[("PostgreSQL")]

            STGHPAFE["📈 Frontend HPA"]
            STGHPABE["📈 Backend HPA"]

            STGFEPDB["🛡️ Frontend PDB"]
            STGBEPDB["🛡️ Backend PDB"]

        end

        %% ==========================
        %% PROD
        %% ==========================
        subgraph PROD["Namespace: prod"]

            PRODRQ["📏 ResourceQuota"]
            PRODLR["📐 LimitRange"]

            PRODFE["Frontend (3 Replicas)"]
            PRODBE["Backend (3 Replicas)"]
            PRODDB[("PostgreSQL")]

            PRODHPAFE["📈 Frontend HPA"]
            PRODHPABE["📈 Backend HPA"]

            PRODFEPDB["🛡️ Frontend PDB"]
            PRODBEPDB["🛡️ Backend PDB"]

        end
    end

    %% Entrada
    User --> Ingress

    %% Roteamento
    Ingress -->|dev.local| DEVFE
    Ingress -->|staging.local| STGFE
    Ingress -->|prod.local| PRODFE

    %% Backend
    DEVFE --> DEVBE
    DEVBE --> DEVDB

    STGFE --> STGBE
    STGBE --> STGDB

    PRODFE --> PRODBE
    PRODBE --> PRODDB

    %% HPA
    DEVHPAFE -. controla .-> DEVFE
    DEVHPABE -. controla .-> DEVBE

    STGHPAFE -. controla .-> STGFE
    STGHPABE -. controla .-> STGBE

    PRODHPAFE -. controla .-> PRODFE
    PRODHPABE -. controla .-> PRODBE

    %% PDB
    STGFEPDB -. protege .-> STGFE
    STGBEPDB -. protege .-> STGBE

    PRODFEPDB -. protege .-> PRODFE
    PRODBEPDB -. protege .-> PRODBE

    %% Quotas
    DEVRQ -. limita .-> DEVFE
    DEVRQ -. limita .-> DEVBE
    DEVLR -. padrões .-> DEVFE
    DEVLR -. padrões .-> DEVBE

    STGRQ -. limita .-> STGFE
    STGRQ -. limita .-> STGBE
    STGLR -. padrões .-> STGFE
    STGLR -. padrões .-> STGBE

    PRODRQ -. limita .-> PRODFE
    PRODRQ -. limita .-> PRODBE
    PRODLR -. padrões .-> PRODFE
    PRODLR -. padrões .-> PRODBE
```

**Camadas de Governança Kubernetes**

| Recurso	      | Função                            |
| ------------- | --------------------------------- |
| Namespace	    | Isolamento lógico                 |
| ResourceQuota	| Limite total do ambiente          |
| LimitRange	  | Padrão e limites por Pod          |
| HPA	          | Escalabilidade automática         |
| PDB	          | Proteção contra indisponibilidade |
| RollingUpdate	| Atualização sem downtime          |

---

# 📦 O que Vamos Implementar

| Recurso                 | Objetivo                     |
| ----------------------- | -----------------------------|
| Namespace por ambiente  | Isolamento lógico            |
| ConfigMap por ambiente  | Configuração desacoplada     |
| Secret por ambiente     | Credenciais isoladas         |
| HPA                     | Escalabilidade automática    |
| ResourceQuota           | Limitar consumo do namespace |
| Requests/Limits         | Controle de recursos         |
| PodDisruptionBudget     | Proteção de Pods             |
| Rolling Update          | Atualização sem downtime     |
| Estratégia por ambiente | Base para CI/CD              |

---

# ⚙️ Estratégia Recomendada

## 📌 Estrutura dos Ambientes

| Ambiente | Objetivo                         |
| -------- | -------------------------------- |
| dev      | Desenvolvimento e testes rápidos |
| staging  | Validação pré-produção           |
| prod     | Ambiente produtivo               |

---

## ⚙️ Pré-requisitos

- [Artigo 2](https://github.com/BaDcereal/fullstack_k8s)

---

# 📁 Nova Estrutura de Diretórios

```bash
k8s
├── base
│   ├── backend
│   └── frontend
└── environments
    ├── dev
    │   ├── backend-deployment.yaml
    │   ├── backend-hpa.yaml
    │   ├── backend-secret.yaml
    │   ├── backend-service.yaml
    │   ├── frontend-configmap.yaml
    │   ├── frontend-deployment.yaml
    │   ├── frontend-hpa.yaml
    │   ├── frontend-service.yaml
    │   ├── ingress.yaml
    │   ├── limitrange.yaml
    │   ├── namespace.yaml
    │   ├── postgres-headless-service.yaml
    │   ├── postgres-pv.yaml
    │   ├── postgres-secret.yaml
    │   ├── postgres-service.yaml
    │   ├── postgres-statefulset.yaml
    │   ├── prisma-migrate-job.yaml
    │   ├── prisma-seed-job.yaml
    │   └── resourcequota.yaml
    ├── prod
    │   ├── backend-deployment.yaml
    │   ├── backend-hpa.yaml
    │   ├── backend-pdb.yaml
    │   ├── backend-secret.yaml
    │   ├── backend-service.yaml
    │   ├── frontend-configmap.yaml
    │   ├── frontend-deployment.yaml
    │   ├── frontend-hpa.yaml
    │   ├── frontend-pdb.yaml
    │   ├── frontend-service.yaml
    │   ├── ingress.yaml
    │   ├── limitrange.yaml
    │   ├── namespace.yaml
    │   ├── postgres-headless-service.yaml
    │   ├── postgres-pv.yaml
    │   ├── postgres-secret.yaml
    │   ├── postgres-service.yaml
    │   ├── postgres-statefulset.yaml
    │   ├── prisma-migrate-job.yaml
    │   └── resourcequota.yaml
    └── staging
        ├── backend-deployment.yaml
        ├── backend-hpa.yaml
        ├── backend-pdb.yaml
        ├── backend-secret.yaml
        ├── backend-service.yaml
        ├── frontend-configmap.yaml
        ├── frontend-deployment.yaml
        ├── frontend-hpa.yaml
        ├── frontend-pdb.yaml
        ├── frontend-service.yaml
        ├── ingress.yaml
        ├── limitrange.yaml
        ├── namespace.yaml
        ├── postgres-headless-service.yaml
        ├── postgres-pv.yaml
        ├── postgres-secret.yaml
        ├── postgres-service.yaml
        ├── postgres-statefulset.yaml
        ├── prisma-migrate-job.yaml
        ├── prisma-seed-job.yaml
        └── resourcequota.yaml
```

E para o Banco de Dados

```bash
database
└── data
    ├── dev
    │   └── postgres
    ├── staging
    │   └── postgres
    └── prod
        └── postgres
```

---

# Preparação do Ambiente

Antes de iniciar você vai precisar da base do [Artigo 2](https://github.com/BaDcereal/fullstack_k8s) para dar continuidade. Execute os passos **1. Criar imagens backend e frontend** e **2. Criar Registry e enviar imagens**.
Um detalhe importante é que o backend e o frontend agora vão ficar dentro do diretório k8s/base e não mais na raiz do projeto como descrito no [Artigo 2](https://github.com/BaDcereal/fullstack_k8s). Você deve ajustar o comando git para copiar a aplicação para o diretório k8s/base como o exemplo abaixo:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ git clone https://github.com/gothinkster/node-express-realworld-example-app.git k8s/base/backend 
```
Faça o mesmo com os demais comandos para instalar o frontend.

> ⚠️ Atenção: Você também vai precisar das imagens do **prisma-runner** e do **prisma-seed** necessárias para criação da estrutura do Banco de Dados e dos dados de teste. Verifique o passo **8. Migração de Estrutura e Dados do Postgres** no [Artigo 2](https://github.com/BaDcereal/fullstack_k8s) para saber como criar as imagens, desconsidere a criação dos arquivos **prisma-migrate-job.yaml** e **prisma-seed-job.yaml** pois eles serão abordados nas seções mais abaixo.

Ajustar o **prisma-runner.Dockerfile** para a nova estrutura de diretório, o conteúdo deve ser conforme descrito abaixo:

```dockerfile
FROM node:20-slim

# Instalar dependências do sistema
RUN apt-get update && \
    apt-get install -y postgresql-client && \
    rm -rf /var/lib/apt/lists/* && \
    npm install -g prisma@5.22.0

# Criar usuário não-root (UID 1001 para compatibilidade com K8s)
RUN groupadd -r -g 1001 nodejs && \
    useradd -r -u 1001 -g nodejs -m -s /bin/bash nodejs && \
    mkdir -p /prisma && \
    chown -R nodejs:nodejs /prisma

# Copiar arquivos com owner correto
COPY --chown=nodejs:nodejs k8s/base/backend/src/prisma/schema.prisma /prisma/
COPY --chown=nodejs:nodejs k8s/base/backend/src/prisma/migrations /prisma/migrations

WORKDIR /prisma
USER nodejs

ENTRYPOINT ["prisma", "migrate", "deploy"]
```

Ajustar o **prisma-seed.Dockerfile** para a nova estrutura de diretório, o conteúdo deve ser conforme descrito abaixo:

```dockerfile
# Estágio 1: Builder (idêntico ao backend)
FROM node:20-alpine AS builder

WORKDIR /app

COPY k8s/base/backend/package*.json ./
RUN npm ci

COPY k8s/base/backend/ .
RUN npx prisma generate
RUN npx nx build api

# Estágio 2: Runtime para Seed
FROM node:20-alpine

ENV NODE_ENV=production

WORKDIR /app

# Instalar dependências do sistema
RUN apk add --no-cache openssl

# Criar usuário não-root (mas ainda não trocar)
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001

# Copiar apenas o necessário para o seed
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/package*.json ./
COPY --from=builder --chown=nodejs:nodejs /app/src/prisma ./prisma

# Gerar Prisma Client
RUN npx prisma generate --schema=./prisma/schema.prisma

# Criar script de entrypoint (ainda como root) com saída formatada
RUN echo '#!/bin/sh' > /app/run-seed.sh && \
    echo 'set -e' >> /app/run-seed.sh && \
    echo 'cd /app' >> /app/run-seed.sh && \
    echo 'node dist/api/src/prisma/seed.js' >> /app/run-seed.sh

# Dar permissão de execução ao script (ainda como root)
RUN chmod +x /app/run-seed.sh

# Ajustar owner do script para o usuário nodejs
RUN chown nodejs:nodejs /app/run-seed.sh

# AGORA SIM, trocar para usuário não-root
USER nodejs

ENTRYPOINT ["/app/run-seed.sh"]
```

Substituir o conteúdo do arquivo **k8s/base/backend/src/prisma/seed.ts** pelo conteúdo abaixo:

```js
import {
  randEmail,
  randFullName,
  randLines,
  randParagraph,
  randPassword,
  randPhrase,
  randWord
} from '@ngneat/falso';
import { PrismaClient } from '@prisma/client';
import { RegisteredUser } from '../app/routes/auth/registered-user.model';
import { createUser } from '../app/routes/auth/auth.service';
import { addComment, createArticle } from '../app/routes/article/article.service';

const prisma = new PrismaClient();

export const generateUser = async (): Promise<RegisteredUser> => {
  const username = randFullName() + '_' + Date.now() + Math.random().toString(36).substr(2, 5);
  const email = `user_${Date.now()}_${Math.random().toString(36).substr(2, 5)}@example.com`;
  
  return createUser({
    username,
    email,
    password: randPassword(),
    image: 'https://api.realworld.io/images/demo-avatar.png',
    demo: true,
  });
};

export const generateArticle = async (id: number) =>
  createArticle(
    {
      title: `${randPhrase()}-${crypto.randomUUID()}`,
      description: randParagraph(),
      body: randLines({ length: 10 }).join(' '),
      tagList: randWord({ length: 4 }).map(tag => `${tag}_${Date.now()}`), // Garante unicidade
    },
    id,
  );

export const generateComment = async (id: number, slug: string) =>
  addComment(randParagraph(), slug, id);

const main = async () => {
  console.log('🌱 Iniciando seed do banco de dados...');
  
  // Verificar se já existem dados
  const articleCount = await prisma.article.count();

  if (articleCount > 0) {
    console.log('⏭️ Banco já contém dados.');
    return;
  }

  try {
    const users: RegisteredUser[] = [];

    for (let i = 0; i < 12; i++) {
      users.push(await generateUser());
    }
    
    for (const user of users) {
      const articles = [];

      for (let i = 0; i < 12; i++) {
        articles.push(await generateArticle(user.id));
      }
      
      for (const article of articles) {
        for (const userItem of users) {
          await generateComment(userItem.id, article.slug);
        }
      }
    }

    console.log('🌱 The seed command has been executed.');
    console.log('✅ Seed completado com sucesso!');
    
  } catch (e) {
    // Ignorar erro P2002 (duplicação) - significa que dados já existem
    if (e.code === 'P2002') {
      console.log('⏭️  Dados já existem no banco. Seed ignorado.');
      console.log('🌱 The seed command has been executed.');
      return;
    }
    console.error('❌ Erro durante o seed:', e);
    throw e;
  }
};

main()
  .then(async () => {
    await prisma.$disconnect();
  })
  .catch(async (e) => {
    console.error(e);
    await prisma.$disconnect();
    process.exit(1);
  });
```

> ⚠️ Observação: Os Jobs Prisma (migration e seed) são idempotentes. Caso o deploy seja executado novamente, os recursos já aplicados não serão recriados desnecessariamente.


> ⚠️ Atenção: Após executar o passo **8. Migração de Estrutura e Dados do Postgres** e enviar imagens você deve parar o container do Registry pois será criado um script onde o Registry será executado automaticamente junto com o cluster. Execute o comando abaixo para parar o Registry:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ docker compose down 
```

Ajuste o arquivo **kind-config.yaml**

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: devops-cluster
containerdConfigPatches:
- |-
    [plugins."io.containerd.grpc.v1.cri".registry]
      config_path = "/etc/containerd/certs.d"
nodes:
- role: control-plane
  extraMounts:
    - hostPath: /Users/faustor/projetos/artigo_3/database/data # Diretório na sua máquina onde será armazenado os dados persistentes do postgres
      containerPath: /mnt/data  # Aqui deve ser /mnt/data 
  extraPortMappings:
    - containerPort: 80
      hostPort: 80
      protocol: TCP
    - containerPort: 443
      hostPort: 443
      protocol: TCP 
```

Com o **hostPath** e **containerPath** configurado conforme o exemplo acima, funcionará da seguinte forma:

| host Local                                                        | Dentro do Kind               |
| ----------------------------------------------------------------- | ---------------------------- |
| `/Users/faustor/projetos/artigo_3/database/data/dev/postgres`     | `/mnt/data/dev/postgres`     |
| `/Users/faustor/projetos/artigo_3/database/data/staging/postgres` | `/mnt/data/staging/postgres` |
| `/Users/faustor/projetos/artigo_3/database/data/prod/postgres`    | `/mnt/data/prod/postgres`    |


# Criação de scripts para automatizar o boot do cluster

No [Artigo 2](https://github.com/BaDcereal/fullstack_k8s) fizemos toda a configuração de boot do cluster manualmente, agora nós vamos automatizar o processo utilizando 2 scripts, um para iniciar "**start_cluster.sh**" e outro para encerrar o cluster "**stop_cluster.sh**".

Crie o arquivo **start_cluster.sh** com o conteúdo abaixo:

```bash
#!/bin/bash

set -e

CLUSTER_NAME="devops-cluster"
KIND_CONFIG="kind-config.yaml"
KIND_NODE="${CLUSTER_NAME}-control-plane"

echo "🚀 Iniciando ambiente Kubernetes..."

# ---------------------------------------------------
# Subir Registry Local
# ---------------------------------------------------
echo ""
echo "📦 Iniciando Registry Docker local..."
docker compose up -d

# ---------------------------------------------------
# Verificar se cluster já existe
# ---------------------------------------------------
if kind get clusters | grep -q "^${CLUSTER_NAME}$"; then
    echo ""
    echo "⚠️ Cluster '${CLUSTER_NAME}' já existe. Pulando criação."
else
    echo ""
    echo "☸️ Criando cluster Kind..."
    kind create cluster --name "${CLUSTER_NAME}" --config="${KIND_CONFIG}"
fi

# ---------------------------------------------------
# Configurar Registry no containerd do Kind
# ---------------------------------------------------
echo ""
echo "🔧 Configurando containerd para usar registry local..."

cat <<EOF | docker exec -i "${KIND_NODE}" bash
mkdir -p /etc/containerd/certs.d/localhost:5000

cat <<EOC > /etc/containerd/certs.d/localhost:5000/hosts.toml
server = "http://localhost:5000"

[host."http://local-registry:5000"]
  capabilities = ["pull", "resolve", "push"]
  skip_verify = true
EOC

systemctl restart containerd
EOF

# ---------------------------------------------------
# Instalar Ingress NGINX
# ---------------------------------------------------
echo ""
echo "🌐 Instalando Ingress NGINX..."

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# ---------------------------------------------------
# Aguardar Ingress ficar pronto
# ---------------------------------------------------
echo ""
echo "⏳ Aguardando Ingress Controller ficar READY..."

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s

# ---------------------------------------------------
# Instalar Metrics Server
# ---------------------------------------------------
echo ""
echo "📊 Instalando Metrics Server..."

kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# ---------------------------------------------------
# Ajustar Metrics Server para Kind
# ---------------------------------------------------
echo ""
echo "🔧 Aplicando ajuste --kubelet-insecure-tls..."

kubectl patch deployment metrics-server \
  -n kube-system \
  --type='json' \
  -p='[
    {
      "op": "add",
      "path": "/spec/template/spec/containers/0/args/-",
      "value": "--kubelet-insecure-tls"
    }
  ]'

# ---------------------------------------------------
# Reiniciar Metrics Server
# ---------------------------------------------------
echo ""
echo "🔄 Reiniciando Metrics Server..."

kubectl rollout restart deployment metrics-server -n kube-system

# ---------------------------------------------------
# Aguardar Metrics Server ficar READY
# ---------------------------------------------------
echo ""
echo "⏳ Aguardando Metrics Server ficar READY..."

kubectl wait --namespace kube-system \
  --for=condition=available deployment/metrics-server \
  --timeout=90s

echo ""
echo "✅ Cluster Kubernetes iniciado com sucesso!"
echo ""
echo "📌 Cluster: ${CLUSTER_NAME}"
echo "📌 Registry: localhost:5000"
echo "📌 Ingress NGINX: READY"
echo "📌 Metrics Server: READY"
```

Crie o arquivo **stop_cluster.sh** com o conteúdo abaixo:

```bash
#!/bin/bash

set -e

CLUSTER_NAME="devops-cluster"

echo "🛑 Encerrando ambiente Kubernetes..."

# ---------------------------------------------------
# Deletar cluster Kind
# ---------------------------------------------------
if kind get clusters | grep -q "^${CLUSTER_NAME}$"; then
    echo ""
    echo "☸️ Removendo cluster Kind..."
    kind delete cluster --name "${CLUSTER_NAME}"
else
    echo ""
    echo "⚠️ Cluster '${CLUSTER_NAME}' não existe."
fi

# ---------------------------------------------------
# Encerrar Registry
# ---------------------------------------------------
echo ""
echo "📦 Encerrando Registry Docker local..."
docker compose down

echo ""
echo "✅ Ambiente encerrado com sucesso!"
```

## 🔐 Dar permissão de execução

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ chmod +x start_cluster.sh

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ chmod +x stop_cluster.sh
```

## 🚀 Uso

**Iniciar ambiente**

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ ./start_cluster.sh
```

**Encerrar ambiente**

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ ./stop_cluster.sh
```


# 🧩 Parte 1 — Namespaces por Ambiente

## 🎯 Objetivo

Separar os ambientes logicamente dentro do cluster.

---

## 💡 Por que isso é importante?

Sem namespaces:

* Todos os recursos ficam misturados
* Um ambiente pode impactar outro
* Fica difícil aplicar políticas
* Não existe separação organizacional

Com namespaces:

* Isolamento lógico
* Melhor organização
* Base para RBAC
* Base para quotas
* Base para GitOps

---

Crie o aquivo abaixo para o ambiente dev

### 📄 namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

---

Crie o aquivo abaixo para o ambiente staging

### 📄 namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: staging
```

---

Crie o aquivo abaixo para o ambiente prod

### 📄 namespace-prod.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod
```

---

## Parte 1.1 — ResourceQuota

O que é ResourceQuota?

O ResourceQuota permite limitar quanto um namespace pode consumir de:
* CPU
* Memória
* Quantidade de Pods
* PVCs
* Services
* ConfigMaps
* Secrets

Exemplo:

Sem quota:
```bash
Namespace dev
└─ pode criar 100 pods
└─ pode consumir toda CPU do cluster
```

Com quota:
```bash
Namespace dev
└─ máximo 10 pods
└─ máximo 2 CPUs
└─ máximo 4Gi RAM
```

Crie o arquivo **resourcequota.yaml** para o ambiente dev

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: namespace-quota
  namespace: dev

spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi

    limits.cpu: "2"
    limits.memory: 2Gi

    pods: "10"
```

Crie o arquivo **resourcequota.yaml** para o ambiente staging

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: namespace-quota
  namespace: staging

spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi

    limits.cpu: "4"
    limits.memory: 4Gi

    pods: "20"
```

Crie o arquivo **resourcequota.yaml** para o ambiente prod

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: namespace-quota
  namespace: prod

spec:
  hard:
    requests.cpu: "4"
    requests.memory: 4Gi

    limits.cpu: "8"
    limits.memory: 8Gi

    pods: "50"
```

---

## Parte 1.2 — LimitRange

O que é LimitRange?

LimitRange é um recurso do Kubernetes que permite definir restrições de recursos (CPU e memória) em nível de namespace. Ele funciona como políticas padrão que se aplicam automaticamente a todos os Pods e containers criados dentro daquele namespace.

Sem LimitRange:

* o usuário pode esquecer requests/limits
* pode solicitar recursos exagerados
* o HPA pode não funcionar corretamente

Com LimitRange:

* Kubernetes aplica valores padrão
* impede configurações absurdas
* melhora previsibilidade do cluster

Crie o arquivo **limitrange.yaml** para o ambiente dev

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: namespace-limits
  namespace: dev

spec:
  limits:
  - type: Container

    min:
      cpu: 100m
      memory: 128Mi

    max:
      cpu: "500m"
      memory: 512Mi
```

Crie o arquivo **limitrange.yaml** para o ambiente staging

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: namespace-limits
  namespace: staging

spec:
  limits:
  - type: Container

    max:
      cpu: "1"
      memory: 1Gi

    min:
      cpu: 200m
      memory: 256Mi
```

Crie o arquivo **limitrange.yaml** para o ambiente prod

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: namespace-limits
  namespace: prod

spec:
  limits:
  - type: Container

    max:
      cpu: "2"
      memory: 2Gi

    min:
      cpu: 500m
      memory: 512Mi
```

> ⚠️ Observação 1: Os valores utilizados acima para configuração do **ResourceQuota e LimitRange** não devem ser usados em ambientes reais, para isso utilize ferramentas de monitoramento para identificar os limites da aplicação e adicionar os valores adequados.

> ⚠️ Observação 2: Como os Deployments já definem requests e limits explicitamente, o LimitRange foi configurado apenas para impor limites mínimos e máximos aceitáveis dentro do namespace. Essa abordagem é comum em ambientes corporativos, onde cada aplicação possui requisitos próprios de recursos.

---

## Parte 1.3 — PodDisruptionBudget

### O que é um PodDisruptionBudget?

O PDB protege seus Pods contra interrupções voluntárias, por exemplo:

* kubectl drain
* Atualização de nós
* Manutenção do cluster
* Atualização do próprio Kubernetes

Sem PDB:
```bash
Backend
├─ Pod 1
├─ Pod 2
└─ Pod 3

Drain do nó

=> Kubernetes pode remover todos
```

Com PDB:
```bash
Backend
├─ Pod 1
├─ Pod 2
└─ Pod 3

PDB:
minAvailable: 2

=> Kubernetes só pode remover 1 Pod por vez
```

Crie os arquivos backend-pdb.yaml e frontend-pdb.yaml no ambiente **staging** com o conteúdo abaixo:

**backend-pdb.yaml**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: backend-pdb
  namespace: staging

spec:
  minAvailable: 1

  selector:
    matchLabels:
      app: backend
```

**frontend-pdb.yaml**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: frontend-pdb
  namespace: staging

spec:
  minAvailable: 1

  selector:
    matchLabels:
      app: frontend
```

Crie os arquivos backend-pdb.yaml e frontend-pdb.yaml no ambiente **prod** com o conteúdo abaixo:

**backend-pdb.yaml**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: backend-pdb
  namespace: prod

spec:
  minAvailable: 2

  selector:
    matchLabels:
      app: backend
```

**frontend-pdb.yaml**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: frontend-pdb
  namespace: prod

spec:
  minAvailable: 2

  selector:
    matchLabels:
      app: frontend
```

> 💡 Como o dev possui **replicas: 1** não faz sentido usar PDB. Em ambientes reais normalmente DEV não se usa PDB.

---

# 🧩 Parte 2 — Configuração por Ambiente

## 🎯 Objetivo

Cada ambiente deve possuir configurações independentes.

**Tabela de configuração de host para cada ambiente:**

| Ambiente | host           |
| -------- | -------------- |
| dev      | dev.local      |
| staging  | staging.local  |
| prod     | prod.local     |

---

# 🌐 Configuração de Resolução de Nomes Local

## 🎯 Objetivo

Como estamos utilizando um ambiente local com Ingress NGINX e domínios customizados, precisamos configurar o sistema operacional para resolver o host dos ambientes. Sem essa configuração, ao acessar:

```bash
http://dev.local
http://staging.local
http://prod.local
```
o navegador não conseguirá localizar o endereço.

## 💡 Como funciona?

O arquivo hosts permite associar nomes de domínio a endereços IP localmente.
Vamos apontar todos os ambientes para:

```bash
127.0.0.1
```

Assim o tráfego será enviado para o Ingress NGINX executando no cluster local.

## 📄 Entrada Necessária

Adicione as linhas abaixo ao arquivo hosts do seu sistema operacional:

```bash
127.0.0.1 dev.local
127.0.0.1 staging.local
127.0.0.1 prod.local
```

## 🍎 macOS

Abra um terminal e execute:

```bash
sudo nano /etc/hosts
```

Adicione ao final do arquivo:

```bash
127.0.0.1 dev.local
127.0.0.1 staging.local
127.0.0.1 prod.local
```

Salve o arquivo:

```bash
CTRL + O
ENTER
CTRL + X
```

Limpe o cache DNS:

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

Teste a resolução:

```bash
ping dev.local
```

Resultado esperado:

```bash
PING dev.local (127.0.0.1)
```

## 🐧 Linux

Abra um terminal e execute:

```bash
sudo nano /etc/hosts
```

Adicione ao final do arquivo:

```bash
127.0.0.1 dev.local
127.0.0.1 staging.local
127.0.0.1 prod.local
```

Salve o arquivo. Dependendo da distribuição Linux, pode ser necessário limpar o cache DNS.

Ubuntu (systemd-resolved)
```bash
sudo resolvectl flush-caches
```

Distribuições com nscd
```bash
sudo systemctl restart nscd
```

Teste:

```bash
ping dev.local
```

Resultado esperado:

```bash
PING dev.local (127.0.0.1)
```

## 🪟 Windows

Abra o Bloco de Notas como Administrador.
Abra o arquivo:
```bash
C:\Windows\System32\drivers\etc\hosts
```

Adicione ao final:

```bash
127.0.0.1 dev.local
127.0.0.1 staging.local
127.0.0.1 prod.local
```

Salve o arquivo. Abra o Prompt de Comando como Administrador e execute:

```bash
ipconfig /flushdns
```

Teste:

```bash
ping dev.local
```

Resultado esperado:

```bash
Pinging dev.local [127.0.0.1]
```

## 🧪 Verificando a Configuração

Após realizar o deploy dos ambientes, os endereços abaixo deverão responder através do Ingress NGINX:

| Ambiente | URL                  |
| -------- | -------------------- |
| Dev	     | http://dev.local     |
| Staging	 | http://staging.local |
| Produção | http://prod.local    |

Você pode validar a resolução utilizando:

```bash
ping dev.local
ping staging.local
ping prod.local
```

Todos devem resolver para:

```bash
127.0.0.1
```

---

## 💡 Conceito Importante

A imagem Docker deve ser:

* Imutável
* Reutilizável
* Igual entre ambientes

O que muda:

* ConfigMap
* Secret
* Quantidade de réplicas
* Recursos
* Estratégia de deploy

---

> ⚠️ Observação: Copie o conteúdo abaixo para cada um dos ambientes ajustando o namespace para cada um deles.

## 📄 frontend-configmap.yaml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-env-config
  namespace: dev    # Ajuste o namespace para staging e prod

data:
  env-config.js: |
    window.__RUNTIME_CONFIG__ = {
      REACT_APP_API_ROOT: "/api"
    };
```

## 📄 frontend-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: dev    # Ajuste o namespace para staging e prod
spec:
  type: ClusterIP
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 8080
```

## 📄 backend-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
  namespace: dev    # Ajuste o namespace para staging e prod
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 3000
      targetPort: 3000
```

## 🌐 Configurar o Ingress Controller (NGINX)

Crie o arquivo **ingress.yaml** para cada um dos ambientes usando conteúdo do arquivo abaixo e faça os ajustes necessários.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fullstack-ingress
  namespace: dev    # Ajuste o namespace para staging e prod
spec:
  ingressClassName: nginx
  rules:
  - host: dev.local   # Ajuste o host para staging e prod de acordo com a Tabela de configuração de host para cada ambiente
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend-service
            port:
              number: 3000
      
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

> ⚠️ Observação: Utilize a tabela apresentada anteriormente na **Parte 2 — Configuração por Ambiente**.

---

# 🐘 Parte 3 — Banco de Dados por Ambiente

Cada ambiente possuirá seu próprio banco PostgreSQL isolado dentro do cluster. Isso evita que alterações em desenvolvimento afetem homologação ou produção. Também permite executar migrations, testes e cargas de trabalho de forma isolada.

| Ambiente | Banco     | 
| -------- | --------- |
| dev	     | devdb     |
| staging	 | stagingdb |
| prod	   | proddb    |

No [Artigo 2](https://github.com/BaDcereal/fullstack_k8s) usamos somente um Banco de Dados, agora vamos utilizar um para cada ambiente.

Copie os arquivos **postgres-pv.yaml**, **postgres-statefulset.yaml**, **postgres-headless-service.yaml**, **postgres-service.yaml** e **prisma-migrate-job.yaml** do [Artigo 2](https://github.com/BaDcereal/fullstack_k8s) para cada um dos diretórios dos ambientes dev, staging e prod e ajuste o namespace para cada um dos arquivos em cada ambiente.

Copie o arquivo **prisma-seed-job.yaml** para os ambientes dev e staging e ajuste o namespace para cada um dos arquivos em cada ambiente.

Para o ambiente **staging** ajuste o argumento **readinessProbe/livenessProbe** no arquivo **postgres-statefulset.yaml** conforme mostrado abaixo:

```yaml
# Remover as linhas
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", "devuser", "-d", "devdb"]
          initialDelaySeconds: 5
          periodSeconds: 10
          failureThreshold: 3
        livenessProbe:
          exec:
            command: ["pg_isready", "-U", "devuser", "-d", "devdb"]
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3

# Adicionar as linhas
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", "devuser", "-d", "stagingdb"]
          initialDelaySeconds: 5
          periodSeconds: 10
          failureThreshold: 3
        livenessProbe:
          exec:
            command: ["pg_isready", "-U", "devuser", "-d", "stagingdb"]
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
```

Para o ambiente **prod** ajuste o argumento **resources** e o argumento **readinessProbe/livenessProbe** no arquivo **postgres-statefulset.yaml** conforme mostrado abaixo:

```yaml
# Remover as linhas
        resources:
          requests:
            cpu: "200m"
            memory: "256Mi"          
          limits:
            cpu: "500m"
            memory: "512Mi"  

# Adicionar as linhas
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "1"
            memory: "1Gi"   
.
.
.
# Remover as linhas
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", "devuser", "-d", "devdb"]
          initialDelaySeconds: 5
          periodSeconds: 10
          failureThreshold: 3
        livenessProbe:
          exec:
            command: ["pg_isready", "-U", "devuser", "-d", "devdb"]
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3

# Adicionar as linhas
        readinessProbe:
          exec:
            command: ["pg_isready", "-U", "devuser", "-d", "proddb"]
          initialDelaySeconds: 5
          periodSeconds: 10
          failureThreshold: 3
        livenessProbe:
          exec:
            command: ["pg_isready", "-U", "devuser", "-d", "proddb"]
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
```

Ajuste o arquivo **postgres-pv.yaml** em cada um dos ambientes colocando o diretório de cada ambiente. Exemplo /mnt/data/**dev**/postgres

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: dev-postgres-pv-0   # Adicionar o nome do ambiente + nome do pv aqui Exep.: dev-postgres-pv-0
  labels:
    type: local
    app: postgres
    environment: dev  # Adicionar este label para cada um dos ambientes.
spec:
  storageClassName: manual
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data/dev/postgres/postgres-0"  # Ajuste o diretorio para cada ambiente
    type: DirectoryOrCreate
  persistentVolumeReclaimPolicy: Retain
  claimRef:
    namespace: dev    # Ajuste o namespace para cada ambiente
    name: postgres-data-postgres-0  # Nome específico que o StatefulSet criará
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: dev-postgres-pv-1 # Adicionar o nome do ambiente + nome do pv aqui Exep.: dev-postgres-pv-1
  labels:
    type: local
    app: postgres
    environment: dev  # Adicionar este label para cada um dos ambientes.
spec:
  storageClassName: manual
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data/dev/postgres/postgres-1"  # Ajuste o diretorio para cada ambiente
    type: DirectoryOrCreate
  persistentVolumeReclaimPolicy: Retain
  claimRef:
    namespace: dev    # Ajuste o namespace para cada ambiente
    name: postgres-data-postgres-1
```

> ⚠️ Importante: PV é um recurso cluster-wide, não pertence a namespace. Sem os ajustes em **name** o segundo ambiente aplicado vai falhar. Para suportar os três ambientes simultaneamente faça o ajuste com **nome_ambiente + nome do pv** como mostrado acima no exemplo. Isso é um ponto importante demonstrando multi-environment simultâneo no mesmo cluster.

> ⚠️ Observação: [Clique aqui para maiores detelhes sobre o arquivo **postgres-secret.yaml**](https://github.com/BaDcereal/fullstack_k8s/tree/main#secret---postgres-secretyaml).

Crie o arquivo **postgres-secret.yaml** para o ambiente **dev** com o conteúdo mostrado abaixo:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: dev
type: Opaque
data:
  POSTGRES_USER: ZGV2dXNlcg==       # devuser
  POSTGRES_PASSWORD: ZGV2cGFzcw==   # devpass
  POSTGRES_DB: ZGV2ZGI=             # devdb
  DATABASE_URL: cG9zdGdyZXNxbDovL2RldnVzZXI6ZGV2cGFzc0Bwb3N0Z3Jlcy1zZXJ2aWNlOjU0MzIvZGV2ZGI=  # postgresql://devuser:devpass@postgres-service:5432/devdb
```

Crie o arquivo **backend-secret.yaml.yaml** para o ambiente **dev** com o conteúdo mostrado abaixo:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: backend-secret
  namespace: dev
type: Opaque
data:
  DATABASE_URL: cG9zdGdyZXNxbDovL2RldnVzZXI6ZGV2cGFzc0Bwb3N0Z3Jlcy1zZXJ2aWNlOjU0MzIvZGV2ZGI=  # postgresql://devuser:devpass@postgres-service:5432/devdb
  JWT_SECRET: c3VwZXJzZWdyZWRvMTIz   # supersegredo123
```

Crie o arquivo **postgres-secret.yaml** para o ambiente **staging** com o conteúdo mostrado abaixo:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: staging
type: Opaque
data:
  POSTGRES_USER: ZGV2dXNlcg==       # devuser
  POSTGRES_PASSWORD: ZGV2cGFzcw==   # devpass
  POSTGRES_DB: c3RhZ2luZ2Ri             # stagingdb
  DATABASE_URL: cG9zdGdyZXNxbDovL2RldnVzZXI6ZGV2cGFzc0Bwb3N0Z3Jlcy1zZXJ2aWNlOjU0MzIvc3RhZ2luZ2Ri  # postgresql://devuser:devpass@postgres-service:5432/stagingdb
```

Crie o arquivo **backend-secret.yaml.yaml** para o ambiente **staging** com o conteúdo mostrado abaixo:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: backend-secret
  namespace: staging
type: Opaque
data:
  DATABASE_URL: cG9zdGdyZXNxbDovL2RldnVzZXI6ZGV2cGFzc0Bwb3N0Z3Jlcy1zZXJ2aWNlOjU0MzIvc3RhZ2luZ2Ri  # postgresql://devuser:devpass@postgres-service:5432/staging
  JWT_SECRET: c3VwZXJzZWdyZWRvMTIz   # supersegredo123
```

Crie o arquivo **postgres-secret.yaml** para o ambiente **prod** com o conteúdo mostrado abaixo:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: prod
type: Opaque
data:
  POSTGRES_USER: ZGV2dXNlcg==       # devuser
  POSTGRES_PASSWORD: ZGV2cGFzcw==   # devpass
  POSTGRES_DB: cHJvZGRi             # proddb
  DATABASE_URL: cG9zdGdyZXNxbDovL2RldnVzZXI6ZGV2cGFzc0Bwb3N0Z3Jlcy1zZXJ2aWNlOjU0MzIvcHJvZGRi  # postgresql://devuser:devpass@postgres-service:5432/proddb
```

Crie o arquivo **backend-secret.yaml.yaml** para o ambiente **prod** com o conteúdo mostrado abaixo:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: backend-secret
  namespace: prod
type: Opaque
data:
  DATABASE_URL: cG9zdGdyZXNxbDovL2RldnVzZXI6ZGV2cGFzc0Bwb3N0Z3Jlcy1zZXJ2aWNlOjU0MzIvcHJvZGRi  # postgresql://devuser:devpass@postgres-service:5432/proddb
  JWT_SECRET: c3VwZXJzZWdyZWRvMTIz   # supersegredo123
```

> ⚠️ Observação: As credênciais mostradas acima são somente para fins educativos e não devem ser usadas em ambientes reais.

## 🗄️ Parte 3.1 — Migrations por Ambiente

Cada ambiente deve executar migrations de forma independente. 

Isso garante que:

* dev possa evoluir rapidamente
* staging valide alterações antes da produção
* prod receba apenas migrations aprovadas

| Ambiente |	Migration |
| -------- | ---------- |
| dev	     | Sim        |
| staging	 | Sim        |
| prod	   | Sim        |

Ajuste o **namespace** do arquivo **prisma-migrate-job.yaml** em cada um dos ambientes.

# 🌱 Parte 3.2 — Seed por Ambiente

| Ambiente | Seed     |
| -------- | -------- |
| dev      | Sim      |
| staging  | Opcional |
| prod     | Não      |

Ajuste o **namespace** do arquivo **prisma-seed-job.yaml** nos ambientes dev e staging.

> ⚠️ Importante: O seed é utilizado para popular o banco com dados de exemplo. Em ambientes produtivos normalmente não executamos seeds automáticos, evitando a criação de dados artificiais ou inconsistentes.

---

# 🧩 Parte 4 — Réplicas por Ambiente

## 🎯 Objetivo

Cada ambiente possui necessidade diferente.

---

| Ambiente | Réplicas Backend | Réplicas Frontend |
| -------- | ---------------- | ----------------- |
| dev      | 1                | 1                 |
| staging  | 2                | 2                 |
| prod     | 3                | 3                 |

> ⚠️ Importante: O valor replicas do Deployment representa apenas o estado inicial. Após a criação do HPA, a quantidade de Pods passa a ser controlada pelo Horizontal Pod Autoscaler. Por isso mantemos replicas igual a minReplicas.

---

# 💡 Conceito Importante

Em produção:

* Nunca depender de uma única réplica
* Evitar single point of failure
* Permitir rolling updates seguros

---

# 🧩 Parte 5 — Resource Requests e Limits

## 🎯 Objetivo

Controlar consumo de CPU e memória.

No [Artigo 2](https://github.com/BaDcereal/fullstack_k8s) já definimos requests/limits para Backend e Frontend mas agora requests/limits são diferentes para cada um dos ambientes. Abaixo os arquivos ajustados.

---

# 💡 Por que isso importa?

Sem requests/limits:

* Pods podem consumir recursos excessivos
* Um container pode afetar todo cluster
* O scheduler perde previsibilidade
* HPA funciona pior

---

### 📄 Backend - backend-deployment.yaml ambiente dev

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: dev
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001

      containers:
        - name: backend
          image: localhost:5000/realworld-backend:latest
          imagePullPolicy: Always

          ports:
            - containerPort: 3000

          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: false
            capabilities:
              drop:
                - ALL

          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "250m"
              memory: "256Mi"

          envFrom:
            - secretRef:
                name: backend-secret

          livenessProbe:
            httpGet:
              path: /api/health/live
              port: 3000
            initialDelaySeconds: 15
            periodSeconds: 10

          readinessProbe:
            httpGet:
              path: /api/health/ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
```

### 📄 Frontend - frontend-deployment.yaml ambiente dev

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: dev
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      securityContext:
        fsGroup: 101  # Para permissões nos volumes

      containers:
        - name: frontend
          image: localhost:5000/realworld-frontend:latest
          imagePullPolicy: Always

          ports:
            - containerPort: 8080

          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
                - ALL
            runAsNonRoot: true
            runAsUser: 101  # UID do nginx-unprivileged

          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "250m"
              memory: "256Mi"

          volumeMounts:
            - name: env-config
              mountPath: /usr/share/nginx/html/env-config.js
              subPath: env-config.js

          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10

          livenessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20

      volumes:
        - name: env-config
          configMap:
            name: frontend-env-config
```

---

### 📄 Backend - backend-deployment.yaml ambiente staging

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: staging
spec:
  replicas: 2

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001

      containers:
        - name: backend
          image: localhost:5000/realworld-backend:latest
          imagePullPolicy: Always

          ports:
            - containerPort: 3000

          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: false
            capabilities:
              drop:
                - ALL

          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"

          envFrom:
            - secretRef:
                name: backend-secret

          livenessProbe:
            httpGet:
              path: /api/health/live
              port: 3000
            initialDelaySeconds: 15
            periodSeconds: 10

          readinessProbe:
            httpGet:
              path: /api/health/ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
```

### 📄 Frontend - frontend-deployment.yaml ambiente staging

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: staging
spec:
  replicas: 2

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      securityContext:
        fsGroup: 101  # Para permissões nos volumes

      containers:
        - name: frontend
          image: localhost:5000/realworld-frontend:latest
          imagePullPolicy: Always

          ports:
            - containerPort: 8080

          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
                - ALL
            runAsNonRoot: true
            runAsUser: 101  # UID do nginx-unprivileged

          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"

          volumeMounts:
            - name: env-config
              mountPath: /usr/share/nginx/html/env-config.js
              subPath: env-config.js

          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10

          livenessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20

      volumes:
        - name: env-config
          configMap:
            name: frontend-env-config
```

---

### 📄 Backend - backend-deployment.yaml ambiente prod

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: prod
spec:
  replicas: 3

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001

      containers:
        - name: backend
          image: localhost:5000/realworld-backend:latest
          imagePullPolicy: Always

          ports:
            - containerPort: 3000

          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: false
            capabilities:
              drop:
                - ALL

          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1Gi"

          envFrom:
            - secretRef:
                name: backend-secret

          livenessProbe:
            httpGet:
              path: /api/health/live
              port: 3000
            initialDelaySeconds: 15
            periodSeconds: 10

          readinessProbe:
            httpGet:
              path: /api/health/ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
```

### 📄 Frontend - frontend-deployment.yaml ambiente prod

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: prod
spec:
  replicas: 3

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      securityContext:
        fsGroup: 101  # Para permissões nos volumes

      containers:
        - name: frontend
          image: localhost:5000/realworld-frontend:latest
          imagePullPolicy: Always

          ports:
            - containerPort: 8080

          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
                - ALL
            runAsNonRoot: true
            runAsUser: 101  # UID do nginx-unprivileged

          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1Gi"

          volumeMounts:
            - name: env-config
              mountPath: /usr/share/nginx/html/env-config.js
              subPath: env-config.js

          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10

          livenessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20

      volumes:
        - name: env-config
          configMap:
            name: frontend-env-config
```

> ⚠️ Observação: Foram realizados ajustes na quantidade de réplicas de cada ambiente de acordo com item **Parte 4 — Réplicas por Ambiente** em dev, staging e prod para demonstrarmos uma estratégia diferente por ambiente reforçando o conceito de multi-environment que está sendo introduzido no **Artigo 3**.

---

# 🧩 Parte 6 — HPA (Horizontal Pod Autoscaler)

## 🎯 Objetivo

Escalar automaticamente a aplicação conforme carga.

> ⚠️ Observação: Em um cluster Kind de nó único, o HPA cria novos Pods, porém a capacidade física continua limitada ao mesmo nó.

> ⚠️ Importante:
Após a criação do HPA, o campo replicas do Deployment passa a ser gerenciado pelo Kubernetes.
Em ambientes reais normalmente mantemos o valor inicial igual ao minReplicas para evitar comportamentos inesperados.

---

### 💡 Como o HPA funciona?

O Kubernetes monitora:

* CPU
* Memória
* Métricas customizadas

Quando o uso ultrapassa um limite:

* Novos Pods são criados automaticamente

---

### ⚠️ Pré-requisito

O HPA depende do Metrics Server.

---

> ⚠️ Observação: O Metrics Server já é instalado automaticamente pelo script start_cluster.sh. A seção abaixo é apresentada apenas para fins educacionais.

### 📦 Instalar Metrics Server no Kind

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

---

### ⚠️ Ajuste no Kind

O ajuste mostrado abaixo faz parte das configurações do Metrics Server e já foi adicionado no script **start_cluster.sh**:

```yaml
args:
- --kubelet-insecure-tls
```

---

### 📄 backend-hpa.yaml ambiente **dev**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
  namespace: dev  # Ajuste o namespace para cada um dos ambientes
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend

  minReplicas: 1  # Valor 1 somente para ambiente dev
  maxReplicas: 5

  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```
> ⚠️ Observação: Ajuste o minReplicas em staging e prod de acordo com a tabela localizada na **Parte 4 — Réplicas por Ambiente**

---

### 💡 Explicação

| Configuração       | Significado       |
| ------------------ | ----------------- |
| minReplicas        | Quantidade mínima |
| maxReplicas        | Limite máximo     |
| averageUtilization | Meta média de CPU |

---

### 📄 frontend-hpa.yaml ambiente **dev**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: frontend-hpa
  namespace: dev  # Ajuste o namespace para cada um dos ambientes
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: frontend

  minReplicas: 1  # Valor 1 somente para ambiente dev
  maxReplicas: 5

  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```
> ⚠️ Observação: Ajuste o minReplicas em staging e prod de acordo com a tabela localizada na **Parte 4 — Réplicas por Ambiente**

---

# 🧩 Parte 7 — Estratégia de Deploy

## 🎯 Objetivo

Aplicar estratégias diferentes conforme ambiente.

---

## 💡 Estratégia Recomendada

| Ambiente | Estratégia                |
| -------- | ------------------------- |
| dev      | Deploy rápido             |
| staging  | RollingUpdate             |
| prod     | RollingUpdate conservador |

> ⚠️ Observação: No ambiente dev, onde a estabilidade não é crítica, o custo extra e a complexidade raramente se justificam, sendo mais eficiente usar o método padrão.

## 📄 Rolling Update

Na **Parte 5 — Resource Requests e Limits** foram exemplificados os arquivos **backend-deployment.yaml** e **frontend-deployment.yaml** já com os ajustes necessários para o **Rolling Update**. Para fins educacionais o exemplo abaixo mostra os argumentos para a configuração do **Rolling Update**.


```yaml
.
.
.

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

.
.
.
```

---

## 🚀 Parte 7.1 — Ordem Recomendada de Deploy

Crie a estrutura de diretório abaixo:

```bash
deploy
├── deploy-common.sh
├── deploy-dev.sh
├── deploy-prod.sh
└── deploy-staging.sh
```

**Conteúdo do arquivo deploy-common.sh**

```bash
#!/bin/bash

set -euo pipefail

NAMESPACE="$1"
ENV_DIR="$2"
RUN_SEED="$3"
HOST="$4"

error_exit() {
    echo ""
    echo "❌ ERRO: $1"
    exit 1
}

wait_deployment() {
    local deployment=$1

    kubectl rollout status deployment/$deployment \
        -n "$NAMESPACE" \
        --timeout=180s \
        || error_exit "$deployment não ficou pronto."
}

wait_job() {
    local job=$1

    kubectl wait \
        --for=condition=complete \
        job/$job \
        -n "$NAMESPACE" \
        --timeout=300s \
        || error_exit "$job falhou."
}

echo "📦 Namespace"

kubectl apply -f "$ENV_DIR/namespace.yaml"

echo "📏 ResourceQuota"

kubectl apply -f "$ENV_DIR/resourcequota.yaml"

echo "📐 LimitRange"

kubectl apply -f "$ENV_DIR/limitrange.yaml"

echo "🐘 PostgreSQL"

kubectl apply -f "$ENV_DIR/postgres-secret.yaml"
kubectl apply -f "$ENV_DIR/postgres-pv.yaml"

kubectl apply -f "$ENV_DIR/postgres-headless-service.yaml"
kubectl apply -f "$ENV_DIR/postgres-service.yaml"
kubectl apply -f "$ENV_DIR/postgres-statefulset.yaml"

kubectl rollout status statefulset/postgres \
    -n "$NAMESPACE" \
    --timeout=180s \
    || error_exit "Postgres não ficou pronto."

echo "⏳ Aguardando PostgreSQL aceitar conexões..."

DATABASE_URL=$(kubectl get secret postgres-secret \
    -n "$NAMESPACE" \
    -o jsonpath='{.data.DATABASE_URL}' | base64 -d)

DB_USER=$(echo "$DATABASE_URL" | sed -E 's#postgres(ql)?://([^:]+):.*#\2#')

DB_NAME=$(echo "$DATABASE_URL" | sed -E 's#.*/([^?]+).*#\1#')

until kubectl exec -n "$NAMESPACE" postgres-0 -- \
    pg_isready -U "$DB_USER" -d "$DB_NAME" >/dev/null 2>&1
do
    echo "Postgres não está pronto..."
    sleep 5
done

echo "✅ PostgreSQL pronto para conexões."

echo "🧩 Prisma Migrate"

MIGRATE_STATUS=$(kubectl get job prisma-migrate \
    -n "$NAMESPACE" \
    -o jsonpath='{.status.succeeded}' 2>/dev/null || true)

if [ "$MIGRATE_STATUS" = "1" ]; then
    echo "ℹ️ Migration já executada com sucesso."
else
    kubectl delete job prisma-migrate \
        -n "$NAMESPACE" \
        --ignore-not-found

    kubectl apply -f "$ENV_DIR/prisma-migrate-job.yaml"

    wait_job prisma-migrate
fi

if [ "$RUN_SEED" = "true" ]; then

    echo "🌱 Prisma Seed"

    SEED_STATUS=$(kubectl get job prisma-seed \
        -n "$NAMESPACE" \
        -o jsonpath='{.status.succeeded}' 2>/dev/null || true)

    if [ "$SEED_STATUS" = "1" ]; then
        echo "ℹ️ Seed já executado com sucesso."
    else
        kubectl delete job prisma-seed \
            -n "$NAMESPACE" \
            --ignore-not-found

        kubectl apply -f "$ENV_DIR/prisma-seed-job.yaml"

        wait_job prisma-seed
    fi

fi

echo "⚙️ Backend"

kubectl apply -f "$ENV_DIR/backend-secret.yaml"
kubectl apply -f "$ENV_DIR/backend-service.yaml"
kubectl apply -f "$ENV_DIR/backend-deployment.yaml"

wait_deployment backend

echo "🌐 Frontend"

kubectl apply -f "$ENV_DIR/frontend-configmap.yaml"
kubectl apply -f "$ENV_DIR/frontend-service.yaml"
kubectl apply -f "$ENV_DIR/frontend-deployment.yaml"

wait_deployment frontend

echo "🛡️ Pod Disruption Budget"

if [ -f "$ENV_DIR/backend-pdb.yaml" ]; then
    kubectl apply -f "$ENV_DIR/backend-pdb.yaml"
else
    echo "ℹ️ backend-pdb.yaml não encontrado. Ignorando."
fi

if [ -f "$ENV_DIR/frontend-pdb.yaml" ]; then
    kubectl apply -f "$ENV_DIR/frontend-pdb.yaml"
else
    echo "ℹ️ frontend-pdb.yaml não encontrado. Ignorando."
fi

echo "📈 HPA"

kubectl apply -f "$ENV_DIR/backend-hpa.yaml"
kubectl apply -f "$ENV_DIR/frontend-hpa.yaml"

echo "🚪 Ingress"

kubectl apply -f "$ENV_DIR/ingress.yaml"

echo ""
echo "✅ Deploy concluído com sucesso!"
echo ""
echo "🌐 Aplicação:"
echo "http://$HOST"
echo ""
echo "📊 Pods:"
echo "kubectl get pods -n $NAMESPACE"
echo ""
echo "📈 HPA:"
echo "kubectl get hpa -n $NAMESPACE"
```

> 💡 O script extrai automaticamente o usuário e o banco a partir da variável DATABASE_URL, permitindo reutilização em diferentes ambientes sem necessidade de alterar o código.

**Conteúdo do arquivo deploy-dev.sh**

```bash
#!/bin/bash

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

"$SCRIPT_DIR/deploy-common.sh" \
dev \
"$SCRIPT_DIR/../k8s/environments/dev" \
true \
dev.local
```

**Conteúdo do arquivo deploy-staging.sh**

```bash
#!/bin/bash

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

"$SCRIPT_DIR/deploy-common.sh" \
staging \
"$SCRIPT_DIR/../k8s/environments/staging" \
true \
staging.local
```

**Conteúdo do arquivo deploy-prod.sh**

```bash
#!/bin/bash

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

"$SCRIPT_DIR/deploy-common.sh" \
prod \
"$SCRIPT_DIR/../k8s/environments/prod" \
false \
prod.local
```

## 🔐 Dar permissão de execução

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ chmod +x ./deploy/deploy-common.sh

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ chmod +x ./deploy/deploy-dev.sh

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ chmod +x ./deploy/deploy-staging.sh

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ chmod +x ./deploy/deploy-prod.sh
```

## 🚀 Uso

Inicie o cluster se ainda não estiver iniciado.

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ ./start_cluster.sh
```

**Deploy no ambiente Dev**

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ ./deploy/deploy-dev.sh
```

**Deploy no ambiente Staging**

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ ./deploy/deploy-staging.sh
```

**Deploy no ambiente Prod**

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ ./deploy/deploy-prod.sh
```



---

## 💡 Benefícios

* Atualização gradual
* Sem downtime
* Rollback facilitado
* Mais estabilidade

---

# 🧩 Parte 8 — Validações do Ambiente e Testes

## Validando Namespaces

Para verificar se todos os ambientes foram criados com sucesso execute o comando abaixo:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get ns
NAME                 STATUS   AGE
default              Active   56m
dev                  Active   8m1s
ingress-nginx        Active   55m
kube-node-lease      Active   56m
kube-public          Active   56m
kube-system          Active   56m
local-path-storage   Active   55m
prod                 Active   3m19s
staging              Active   4m44s
```

## Validando ResourceQuota

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get resourcequota -A
NAMESPACE   NAME              REQUEST                                                          LIMIT                                            AGE
dev         namespace-quota   pods: 3/10, requests.cpu: 400m/1, requests.memory: 512Mi/1Gi     limits.cpu: 1/2, limits.memory: 1Gi/2Gi          5h46m
prod        namespace-quota   pods: 7/50, requests.cpu: 3500m/4, requests.memory: 3584Mi/4Gi   limits.cpu: 7/8, limits.memory: 7Gi/8Gi          80m
staging     namespace-quota   pods: 5/20, requests.cpu: 1/2, requests.memory: 1280Mi/2Gi       limits.cpu: 2500m/4, limits.memory: 2560Mi/4Gi   81m

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl describe resourcequota namespace-quota -n dev
Name:            namespace-quota
Namespace:       dev
Resource         Used   Hard
--------         ----   ----
limits.cpu       1      2
limits.memory    1Gi    2Gi
pods             3      10
requests.cpu     400m   1
requests.memory  512Mi  1Gi

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl describe resourcequota namespace-quota -n staging
Name:            namespace-quota
Namespace:       staging
Resource         Used    Hard
--------         ----    ----
limits.cpu       2500m   4
limits.memory    2560Mi  4Gi
pods             5       20
requests.cpu     1       2
requests.memory  1280Mi  2Gi

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl describe resourcequota namespace-quota -n prod   
Name:            namespace-quota
Namespace:       prod
Resource         Used    Hard
--------         ----    ----
limits.cpu       7       8
limits.memory    7Gi     8Gi
pods             7       50
requests.cpu     3500m   4
requests.memory  3584Mi  4Gi
```

Para testar se ResourceQuota está funcionando crie o arquivo **pod-excedente.yaml** no ambiente dev:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ touch k8s/environments/dev/pod-excedente.yaml
```

Adicione o conteúdo abaixo no arquivo criado:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-excedente
  namespace: dev
spec:
  containers:
  - name: nginx
    image: nginx:latest
    resources:
      requests:
        cpu: "3"        # Excede o limite total de CPU requests (2) configurado no ambiente dev
        memory: "2Gi"
      limits:
        cpu: "3"
        memory: "4Gi"
```

Veja que ao executar o comando abaixo para aplicar o manifest uma mensagem de erro é retornanda confirmando a funcionalidade do recurso **ResourceQuota**. 

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl apply -f k8s/environments/dev/pod-excedente.yaml 
Error from server (Forbidden): error when creating "k8s/environments/dev/pod-excedente.yaml": pods "pod-excedente" is forbidden: [maximum cpu usage per Container is 500m, but limit is 3, maximum memory usage per Container is 512Mi, but limit is 4Gi]
```

Remova o arquivo **pod-excedente.yaml** após o teste:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ rm k8s/environments/dev/pod-excedente.yaml 
```

Para simular o teste de réplicas excedidas execute o comando abaixo:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl create deployment nginx-deploy -n dev --image=nginx:latest --replicas=15
deployment.apps/nginx-deploy created
```

Verifique a saída usando o comando abaixo e veja a a mensagem "is forbidden: exceeded quota: namespace-quota, requested: requests." indicando que a criação de pods não foi possível devido ao limite de quota, confirmando a funcionalidade do recurso **ResourceQuota**. 

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get events -n dev --sort-by='.lastTimestamp' | tail -5          
7s          Normal    Pulling             pod/nginx-deploy-5fd59755db-2fhlt    Pulling image "nginx:latest"
6s          Normal    Pulled              pod/nginx-deploy-5fd59755db-2fhlt    Successfully pulled image "nginx:latest" in 1.875s (1.875s including waiting). Image size: 63125971 bytes.
5s          Normal    Started             pod/nginx-deploy-5fd59755db-2fhlt    Container started
5s          Normal    Created             pod/nginx-deploy-5fd59755db-2fhlt    Container created
3s          Warning   FailedCreate        replicaset/nginx-deploy-5fd59755db   (combined from similar events): Error creating: pods "nginx-deploy-5fd59755db-dgklw" is forbidden: exceeded quota: namespace-quota, requested: requests.cpu=500m,requests.memory=512Mi, used: requests.cpu=900m,requests.memory=1Gi, limited: requests.cpu=1,requests.memory=1Gi
```


## Validando LimitRange

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get limitrange -A
NAMESPACE   NAME               CREATED AT
dev         namespace-limits   2026-06-16T13:44:42Z
prod        namespace-limits   2026-06-16T18:10:33Z
staging     namespace-limits   2026-06-16T18:09:33Z

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl describe limitrange namespace-limits -n dev
Name:       namespace-limits
Namespace:  dev
Type        Resource  Min    Max    Default Request  Default Limit  Max Limit/Request Ratio
----        --------  ---    ---    ---------------  -------------  -----------------------
Container   cpu       100m   500m   500m             500m           -
Container   memory    128Mi  512Mi  512Mi            512Mi          -

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl describe limitrange namespace-limits -n staging
Name:       namespace-limits
Namespace:  staging
Type        Resource  Min    Max  Default Request  Default Limit  Max Limit/Request Ratio
----        --------  ---    ---  ---------------  -------------  -----------------------
Container   cpu       200m   1    1                1              -
Container   memory    256Mi  1Gi  1Gi              1Gi            -

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl describe limitrange namespace-limits -n prod   
Name:       namespace-limits
Namespace:  prod
Type        Resource  Min    Max  Default Request  Default Limit  Max Limit/Request Ratio
----        --------  ---    ---  ---------------  -------------  -----------------------
Container   memory    512Mi  2Gi  2Gi              2Gi            -
Container   cpu       500m   2    2                2              -
```

## Validando Isolamento

Faça a verificação executando os comandos abaixo para ver se cada ambiente possui seus próprios recursos.

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get pods -n dev
NAME                        READY   STATUS    RESTARTS   AGE
backend-6dd88dcc4b-vrrdb    1/1     Running   0          7m10s
frontend-66c968f556-8sr8j   1/1     Running   0          6m44s
postgres-0                  1/1     Running   0          9m2s

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get pods -n staging
NAME                       READY   STATUS    RESTARTS   AGE
backend-6dd88dcc4b-2kqgj   1/1     Running   0          5m39s
backend-6dd88dcc4b-fbt85   1/1     Running   0          5m39s
frontend-97647f95b-24dcs   1/1     Running   0          5m30s
frontend-97647f95b-h4vq6   1/1     Running   0          5m30s
postgres-0                 1/1     Running   0          6m7s


┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get pods -n prod
NAME                       READY   STATUS      RESTARTS   AGE
backend-6dd88dcc4b-bdcwj   1/1     Running     0          4m52s
backend-6dd88dcc4b-nwcvw   1/1     Running     0          4m52s
backend-6dd88dcc4b-tmszk   1/1     Running     0          4m52s
frontend-97647f95b-6xfv7   1/1     Running     0          4m43s
frontend-97647f95b-9jz2n   1/1     Running     0          4m43s
frontend-97647f95b-z4zqs   1/1     Running     0          4m43s
postgres-0                 1/1     Running     0          5m20s

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get pods -A
NAMESPACE            NAME                                                   READY   STATUS    RESTARTS   AGE
dev                  backend-6dd88dcc4b-vrrdb                               1/1     Running   0          22m
dev                  frontend-66c968f556-8sr8j                              1/1     Running   0          21m
dev                  postgres-0                                             1/1     Running   0          23m
ingress-nginx        ingress-nginx-controller-56dc4b4c6-8gjwk               1/1     Running   0          71m
kube-system          coredns-7d764666f9-n7zbv                               1/1     Running   0          71m
kube-system          coredns-7d764666f9-rhkzm                               1/1     Running   0          71m
kube-system          etcd-devops-cluster-control-plane                      1/1     Running   0          71m
kube-system          kindnet-75c9p                                          1/1     Running   0          71m
kube-system          kube-apiserver-devops-cluster-control-plane            1/1     Running   0          71m
kube-system          kube-controller-manager-devops-cluster-control-plane   1/1     Running   0          71m
kube-system          kube-proxy-p8mx2                                       1/1     Running   0          71m
kube-system          kube-scheduler-devops-cluster-control-plane            1/1     Running   0          71m
kube-system          metrics-server-5cd858bc45-skrm8                        1/1     Running   0          70m
local-path-storage   local-path-provisioner-67b8995b4b-66xbn                1/1     Running   0          71m
prod                 backend-6dd88dcc4b-bdcwj                               1/1     Running   0          18m
prod                 backend-6dd88dcc4b-nwcvw                               1/1     Running   0          18m
prod                 backend-6dd88dcc4b-tmszk                               1/1     Running   0          18m
prod                 frontend-97647f95b-6xfv7                               1/1     Running   0          18m
prod                 frontend-97647f95b-9jz2n                               1/1     Running   0          18m
prod                 frontend-97647f95b-z4zqs                               1/1     Running   0          18m
prod                 postgres-0                                             1/1     Running   0          19m
staging              backend-6dd88dcc4b-2kqgj                               1/1     Running   0          20m
staging              backend-6dd88dcc4b-fbt85                               1/1     Running   0          20m
staging              frontend-97647f95b-24dcs                               1/1     Running   0          20m
staging              frontend-97647f95b-h4vq6                               1/1     Running   0          20m
staging              postgres-0                                             1/1     Running   0          20m
```

> ⚠️ Observação: O **NAME** dos pods é diferente em cada execução do Deployment, o que deve ser observado é o **NAMESPACE** e a quantidade de réplicas em cada um dos ambientes demonstrando o conceito de Multi-environment dentro de um único cluster.

## Validando HPA

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get hpa -A
NAMESPACE   NAME           REFERENCE             TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
dev         backend-hpa    Deployment/backend    cpu: 0%/70%   1         5         1          8m45s
dev         frontend-hpa   Deployment/frontend   cpu: 0%/70%   1         5         1          8m45s
prod        backend-hpa    Deployment/backend    cpu: 0%/70%   3         5         3          5m46s
prod        frontend-hpa   Deployment/frontend   cpu: 1%/70%   3         5         3          5m46s
staging     backend-hpa    Deployment/backend    cpu: 0%/70%   2         5         2          7m11s
staging     frontend-hpa   Deployment/frontend   cpu: 1%/70%   2         5         2          7m11s
```

Verificar uso de recursos em cada ambiente:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl top pods -n dev
NAME                        CPU(cores)   MEMORY(bytes)   
backend-6dd88dcc4b-vrrdb    2m           25Mi            
frontend-66c968f556-8sr8j   1m           7Mi             
postgres-0                  12m          30Mi       

┌──(user@localhost)-[projetos/scale_multi_env]
└─$  kubectl top pods -n staging
NAME                       CPU(cores)   MEMORY(bytes)   
backend-6dd88dcc4b-2kqgj   2m           27Mi            
backend-6dd88dcc4b-fbt85   1m           25Mi            
frontend-97647f95b-24dcs   1m           7Mi             
frontend-97647f95b-h4vq6   1m           7Mi             
postgres-0                 18m          31Mi      

┌──(user@localhost)-[projetos/scale_multi_env]
└─$  kubectl top pods -n prod   
NAME                       CPU(cores)   MEMORY(bytes)   
backend-6dd88dcc4b-bdcwj   2m           26Mi            
backend-6dd88dcc4b-nwcvw   2m           27Mi            
backend-6dd88dcc4b-tmszk   1m           28Mi            
frontend-97647f95b-6xfv7   1m           7Mi             
frontend-97647f95b-9jz2n   1m           7Mi             
frontend-97647f95b-z4zqs   1m           7Mi             
postgres-0                 22m          34Mi            
```

## Validando PDBs

Listar os PDBs:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$  kubectl get pdb -A
NAMESPACE   NAME           MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
prod        backend-pdb    2               N/A               1                     23m
prod        frontend-pdb   2               N/A               1                     23m
staging     backend-pdb    1               N/A               1                     85m
staging     frontend-pdb   1               N/A               1                     85m
```

Detalhar um PDB:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$  kubectl describe pdb backend-pdb -n prod
Name:           backend-pdb
Namespace:      prod
Min available:  2
Selector:       app=backend
Status:
    Allowed disruptions:  1
    Current:              3
    Desired:              2
    Total:                3
Events:                   <none>
```

Usando comando drain para simular a a preparação de um nó para manutenção, removendo todos os Pods de forma segura:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$  kubectl get nodes
NAME                           STATUS   ROLES           AGE     VERSION
devops-cluster-control-plane   Ready    control-plane   6h26m   v1.35.0

┌──(user@localhost)-[projetos/scale_multi_env]
└─$  kubectl drain devops-cluster-control-plane --ignore-daemonsets --delete-emptydir-data
node/devops-cluster-control-plane cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/kindnet-lksbr, kube-system/kube-proxy-wncwx
evicting pod dev/frontend-97647f95b-8d7nk
evicting pod kube-system/coredns-7d764666f9-ttcck
evicting pod prod/frontend-7b68c59f48-nqzzj
evicting pod prod/frontend-7b68c59f48-zc6cc
evicting pod dev/postgres-0
evicting pod local-path-storage/local-path-provisioner-67b8995b4b-6hqwn
evicting pod staging/postgres-0
evicting pod prod/backend-d46bdb654-hzhq5
evicting pod staging/frontend-66c968f556-hc5dg
evicting pod staging/frontend-66c968f556-zcczv
evicting pod ingress-nginx/ingress-nginx-controller-56dc4b4c6-9qs7r
evicting pod staging/backend-6dd88dcc4b-4jrwt
evicting pod prod/backend-d46bdb654-d7pxt
evicting pod kube-system/coredns-7d764666f9-vbzln
evicting pod prod/backend-d46bdb654-x8pbt
evicting pod prod/frontend-7b68c59f48-sh8lx
evicting pod dev/backend-799d6d5d4b-ph746
evicting pod staging/backend-6dd88dcc4b-j7xxd
evicting pod kube-system/metrics-server-554bdf4849-zdkm4
evicting pod prod/postgres-0
error when evicting pods/"frontend-66c968f556-zcczv" -n "staging" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
pod/ingress-nginx-controller-56dc4b4c6-9qs7r evicted
error when evicting pods/"backend-6dd88dcc4b-4jrwt" -n "staging" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
error when evicting pods/"backend-d46bdb654-x8pbt" -n "prod" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
I0616 17:07:51.498728   71870 request.go:729] Waited for 1.199331693s due to client-side throttling, not priority and fairness, request: POST:https://127.0.0.1:49484/api/v1/namespaces/prod/pods/frontend-7b68c59f48-zc6cc/eviction
error when evicting pods/"frontend-7b68c59f48-zc6cc" -n "prod" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
error when evicting pods/"frontend-7b68c59f48-sh8lx" -n "prod" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
error when evicting pods/"backend-d46bdb654-d7pxt" -n "prod" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
pod/frontend-97647f95b-8d7nk evicted
pod/backend-799d6d5d4b-ph746 evicted
pod/postgres-0 evicted
pod/backend-d46bdb654-hzhq5 evicted
pod/local-path-provisioner-67b8995b4b-6hqwn evicted
pod/postgres-0 evicted
pod/frontend-7b68c59f48-nqzzj evicted
pod/frontend-66c968f556-hc5dg evicted
pod/postgres-0 evicted
pod/metrics-server-554bdf4849-zdkm4 evicted
pod/backend-6dd88dcc4b-j7xxd evicted
evicting pod staging/frontend-66c968f556-zcczv
error when evicting pods/"frontend-66c968f556-zcczv" -n "staging" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod staging/backend-6dd88dcc4b-4jrwt
error when evicting pods/"backend-6dd88dcc4b-4jrwt" -n "staging" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod prod/backend-d46bdb654-x8pbt
error when evicting pods/"backend-d46bdb654-x8pbt" -n "prod" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod prod/frontend-7b68c59f48-zc6cc
error when evicting pods/"frontend-7b68c59f48-zc6cc" -n "prod" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod prod/frontend-7b68c59f48-sh8lx
error when evicting pods/"frontend-7b68c59f48-sh8lx" -n "prod" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod prod/backend-d46bdb654-d7pxt
error when evicting pods/"backend-d46bdb654-d7pxt" -n "prod" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
pod/coredns-7d764666f9-vbzln evicted
pod/coredns-7d764666f9-ttcck evicted
```

> ⚠️ Observação: Na saída do comando você pode observar a mensagem "Cannot evict pod as it would violate the pod's disruption budget." isso quer dizer que o pod não pode ser removido devido as configurações de PDBs realizadas na **Parte 1.3 — PodDisruptionBudget** comprovando a funcionalidade do recurso.

## Validando Rollout

Para monitorar e aguardar a conclusão da atualização do deployment backend no namespace staging e no prod execute os comandos abaixo, o resultado esperado é "deployment "backend" successfully rolled out".

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl rollout status deployment/backend -n staging
deployment "backend" successfully rolled out

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl rollout status deployment/backend -n prod
deployment "backend" successfully rolled out
```

## Rollback

O comando abaixo reverte (desfaz) a última atualização do deployment backend no namespace staging.

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl rollout undo deployment/backend -n staging
deployment.apps/backend rolled back
```

Detalhes:

* Volta o deployment para a revisão anterior estável
* Útil quando uma nova versão apresenta problemas
* Pode especificar uma revisão específica com --to-revision=N
* Preserva o histórico de rollouts (padrão: 10 revisões)

## Validando o Ingress

Para validar o host execute os comandos abaixo. O resultado esperado é a mensagem "Conexão com host OK" para cada um dos comando, validando a conexão.

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ curl -s -f -o /dev/null http://dev.local && echo "Conexão com host OK" || echo "Falha na tentativa de conectar ao host."
Conexão com host OK

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ curl -s -f -o /dev/null http://staging.local && echo "Conexão com host OK" || echo "Falha na tentativa de conectar ao host."
Conexão com host OK

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ curl -s -f -o /dev/null http://prod.local && echo "Conexão com host OK" || echo "Falha na tentativa de conectar ao host."
Conexão com host OK
```

## Parte 8.1 — Teste de Resource Requests e Limits

Crie um Pod sem resources:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-limits
  namespace: dev

spec:
  containers:
  - name: nginx
    image: nginx
```

Aplicar:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl apply -f test-pod.yaml
```

Depois:

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl describe pod test-limits -n dev
```

Você verá que o Kubernetes aplicou automaticamente:

```yaml
Requests:
  cpu: 100m
  memory: 128Mi

Limits:
  cpu: "500m"
  memory: 512Mi
```

> 💡 Neste exemplo você consegue visualizar o benefício do LimitRange.

---

## Parte 8.2 — 🧪 Teste de Escalabilidade no ambiente dev

## 📦 Instalação da ferramenta de carga (Hey) por SO

### 🍎 macOS

```bash
brew install hey
```

### 🐧 Linux (Ubuntu/Debian)

Download do binário

```bash
wget https://hey-release.s3.us-east-2.amazonaws.com/hey_linux_amd64
chmod +x hey_linux_amd64
sudo mv hey_linux_amd64 /usr/local/bin/hey
```

Ou usando Snap (se disponível)

```bash
sudo snap install hey
```

### 🪟 Windows (PowerShell)

Opção 1: Usando Chocolatey

```bash
choco install hey
```

Opção 2: Download manual (PowerShell)

```bash
Invoke-WebRequest -Uri "https://hey-release.s3.us-east-2.amazonaws.com/hey_windows_amd64" -OutFile "hey.exe"
# Mova hey.exe para uma pasta no PATH (ex: C:\tools\)
```

---

# 🚀 Gerar carga no backend

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ hey -n 500 -c 20 http://dev.local/api/articles
Summary:
  Total:        25.1086 secs
  Slowest:      5.0193 secs
  Fastest:      0.0012 secs
  Average:      0.2123 secs
  Requests/sec: 19.9135
  
  Total data:   91200 bytes


  Size/request: 190 bytes

Response time histogram:
  0.001 [1]     |
  0.503 [459]   |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  1.005 [0]     |
  1.507 [0]     |
  2.008 [0]     |
  2.510 [0]     |
  3.012 [0]     |
  3.514 [0]     |
  4.016 [0]     |
  4.518 [0]     |
  5.019 [20]    |■■


Latency distribution:
  10%% in 0.0022 secs
  25%% in 0.0027 secs
  50%% in 0.0032 secs
  75%% in 0.0040 secs
  90%% in 0.0060 secs
  95%% in 0.0096 secs
  99%% in 5.0180 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.2085 secs, 0.0000 secs, 5.0047 secs
  DNS-lookup:   0.2084 secs, 0.0000 secs, 5.0027 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0012 secs
  resp wait:    0.0037 secs, 0.0011 secs, 0.0149 secs
  resp read:    0.0001 secs, 0.0000 secs, 0.0024 secs

Status code distribution:
  [503] 480 responses

Error distribution:
  [20]  Get "http://dev.local/api/articles": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
```

---

# 📊 Monitorar HPA

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get hpa -n dev -w
NAME           REFERENCE             TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
backend-hpa    Deployment/backend    cpu: 2%/70%   1         5         1          19m
frontend-hpa   Deployment/frontend   cpu: 1%/70%   1         5         1          19m
backend-hpa    Deployment/backend    cpu: 3%/70%   1         5         1          19m
backend-hpa    Deployment/backend    cpu: 1%/70%   1         5         1          19m
backend-hpa    Deployment/backend    cpu: 2%/70%   1         5         1          20m
backend-hpa    Deployment/backend    cpu: 4%/70%   1         5         1          21m
backend-hpa    Deployment/backend    cpu: 1%/70%   1         5         1          21m
backend-hpa    Deployment/backend    cpu: 2%/70%   1         5         1          21m
backend-hpa    Deployment/backend    cpu: 88%/70%   1         5         1          22m
backend-hpa    Deployment/backend    cpu: 251%/70%   1         5         2          22m
backend-hpa    Deployment/backend    cpu: 251%/70%   1         5         4          22m
backend-hpa    Deployment/backend    cpu: 126%/70%   1         5         4          22m
backend-hpa    Deployment/backend    cpu: 64%/70%    1         5         4          23m
```

---

# 📊 Monitorar Pods

```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get pods -n dev -w
NAME                       READY   STATUS    RESTARTS   AGE
backend-799d6d5d4b-2xvrf   1/1     Running   0          20m
frontend-97647f95b-z2zwd   1/1     Running   0          19m
postgres-0                 1/1     Running   0          22m
backend-799d6d5d4b-2xvrf   0/1     Running   0          22m
backend-799d6d5d4b-dmr54   0/1     Pending   0          0s
backend-799d6d5d4b-dmr54   0/1     Pending   0          0s
backend-799d6d5d4b-dmr54   0/1     ContainerCreating   0          0s
backend-799d6d5d4b-dmr54   0/1     Running             0          2s
backend-799d6d5d4b-dmr54   1/1     Running             0          10s
backend-799d6d5d4b-9mc44   0/1     Pending             0          0s
backend-799d6d5d4b-9mc44   0/1     Pending             0          0s
backend-799d6d5d4b-jczpf   0/1     Pending             0          0s
backend-799d6d5d4b-jczpf   0/1     Pending             0          0s
backend-799d6d5d4b-9mc44   0/1     ContainerCreating   0          0s
backend-799d6d5d4b-jczpf   0/1     ContainerCreating   0          0s
backend-799d6d5d4b-jczpf   0/1     Running             0          2s
backend-799d6d5d4b-9mc44   0/1     Running             0          2s
backend-799d6d5d4b-jczpf   1/1     Running             0          9s
backend-799d6d5d4b-9mc44   1/1     Running             0          10s
backend-799d6d5d4b-2xvrf   1/1     Running             0          23m
```

> ⚠️ Observação: Durante os testes de carga no ambiente **dev** observamos respostas HTTP 503 mesmo com o HPA escalando corretamente os pods. O backend atingiu rapidamente seus limites de CPU e, enquanto novas réplicas eram criadas e passavam pelas Readiness Probes, o Ingress NGINX retornou respostas 503 temporariamente. Esse comportamento demonstra que o autoscaling reduz o impacto da carga, mas não elimina períodos transitórios de indisponibilidade quando os recursos disponíveis são insuficientes.
>
> Quando os mesmos testes foram executados no ambiente **staging**, o HPA escalou automaticamente o backend de 2 para 5 réplicas. Mesmo assim foi possível observar momentos de saturação de CPU e falhas temporárias de readiness, demonstrando que o HPA ajuda a absorver picos de carga, mas não substitui otimizações na aplicação, no banco de dados e no dimensionamento adequado do cluster.
>
> Foi possível observar que o HPA consegue criar novas réplicas, porém em um cluster Kind de nó único a capacidade física continua limitada. Em cargas muito agressivas (200 conexões simultâneas), o Ingress NGINX passou a retornar respostas 503 temporariamente, demonstrando que o autoscaling não substitui a necessidade de capacidade computacional suficiente no cluster.

### ✅ Resultados observados

* O HPA detectou corretamente o aumento de utilização de CPU
* Novas réplicas foram criadas automaticamente durante o teste
* O EndpointSlice foi atualizado conforme os pods ficaram prontos
* O ambiente dev apresentou degradação mais rapidamente devido ao menor número de réplicas
* O ambiente staging absorveu melhor a carga inicial e escalou até o limite configurado
* Em cargas extremas, respostas HTTP 503 ainda podem ocorrer durante o processo de escalonamento
* O comportamento observado evidencia a importância de dimensionamento adequado, probes bem configuradas e capacidade suficiente no cluster

### 💡 O que aprendemos

O HPA não adiciona capacidade computacional ao cluster. Ele apenas distribui a carga entre mais réplicas quando existem recursos disponíveis para agendamento.

Em ambientes locais utilizando Kind e um único nó Kubernetes, o ganho obtido pelo autoscaling é limitado pela capacidade física da máquina hospedeira. Em provedores cloud, normalmente o HPA é combinado com Cluster Autoscaler para permitir que novos nós sejam adicionados automaticamente quando necessário.

---

# 🧩 Parte 9 — Organização para CI/CD

## 🎯 Objetivo

Preparar estrutura para pipelines.

---

## 💡 O que muda agora?

A pipeline poderá:

* Fazer deploy apenas no namespace desejado
* Aplicar manifests específicos por ambiente
* Usar variáveis independentes
* Escalar ambientes separadamente

---

## 📌 Exemplo de Fluxo Futuro

| Branch  | Ambiente |
| ------- | -------- |
| develop | dev      |
| release | staging  |
| main    | prod     |

---

## 🧠 Conceitos Profissionais Introduzidos

| Conceito                 | Importância          |
| ------------------------ | -------------------- |
| Multi-environment        | Produção real        |
| HPA                      | Escalabilidade       |
| Requests/Limits          | Controle de recursos |
| RollingUpdate            | Alta disponibilidade |
| Namespaces               | Isolamento           |
| Configuração desacoplada | Reutilização         |

---

## 🏢 Como isso aparece em empresas

A estrutura criada neste artigo é semelhante ao que encontramos em muitos ambientes corporativos.

Normalmente:

* Desenvolvedores realizam deploy em dev
* Equipes de QA validam alterações em staging
* Apenas versões aprovadas seguem para produção

A separação por namespaces, configurações independentes e estratégias de deploy distintas permite reproduzir esse fluxo dentro de um único cluster Kubernetes.

---

# Tabela de evolução dos ambientes

| Recurso | Dev | Staging | Prod |
|----------|-----|----------|------|
| Namespace | ✅ | ✅ | ✅ |
| ResourceQuota | ✅ | ✅ | ✅ |
| LimitRange | ✅ | ✅ | ✅ |
| HPA | ✅ | ✅ | ✅ |
| PDB | ❌ | ✅ | ✅ |
| RollingUpdate | ❌ | ✅ | ✅ |
| Seed | ✅ | Opcional | ❌ |
| Réplicas Backend | 1 | 2 | 3 |
| Réplicas Frontend | 1 | 2 | 3 |

---

## ⚠️ Limitações Atuais

Mesmo com a evolução deste artigo, ainda não temos:

* Helm
* ArgoCD
* Vault
* GitOps
* CI/CD automatizado
* Observabilidade
* Service Mesh
* Network Policies
* RBAC refinado

Esses tópicos serão abordados nos próximos artigos tornando o ambiente mais próximo de uma **Arquitetura Corporativa**.

---

# 🛠️ Troubleshooting

### 🔍 Diagnóstico de Falhas de Criação de Pods

Erros comuns:

| Erro	                                |  Causa                      |
| ------------------------------------- | --------------------------- | 
| Exceeded quota	                      | ResourceQuota insuficiente  |
| must be less than or equal to max cpu |	LimitRange                  |
| PVC Pending	                          | Problema de armazenamento   |
| ImagePullBackOff	                    | Imagem não encontrada       | 
| CrashLoopBackOff	                    | Erro da aplicação           |

> 💡 Dica: Pod não inicia? Verifique o arquivo **limitrange.yaml** e o argumento **requests/limits** no manifest do deploy, se o limite configurado no manifest for menor do que o minimo configurado no arquivo **limitrange.yaml** o pod não vai iniciar retornando uma mensagem similar a mostrada abaixo:


```bash
┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get pods -n prod   
No resources found in prod namespace.

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get statefulset -n prod
NAME       READY   AGE
postgres   0/1     37m

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl get events -n prod --sort-by=.metadata.creationTimestamp
LAST SEEN   TYPE      REASON             OBJECT                 MESSAGE
38m         Normal    SuccessfulCreate   statefulset/postgres   Create Claim postgres-data-postgres-0 Pod postgres-0 in StatefulSet postgres success
16m         Warning   FailedCreate       statefulset/postgres   Create Pod postgres-0 in StatefulSet postgres failed error: pods "postgres-0" is forbidden: [minimum cpu usage per Container is 500m, but request is 200m, minimum memory usage per Container is 512Mi, but request is 256Mi]

┌──(user@localhost)-[projetos/scale_multi_env]
└─$ kubectl describe statefulset postgres -n prod
Name:               postgres
Namespace:          prod
CreationTimestamp:  Tue, 16 Jun 2026 15:10:36 -0300
Selector:           app=postgres
Labels:             <none>
Annotations:        <none>
Replicas:           1 desired | 0 total
Update Strategy:    RollingUpdate
  Partition:        0
  MaxUnavailable:   1
Pods Status:        0 Running / 0 Waiting / 0 Succeeded / 0 Failed
Pod Template:
  Labels:  app=postgres
  Containers:
   postgres:
    Image:      postgres:16
    Port:       5432/TCP
    Host Port:  0/TCP
    Limits:
      cpu:     500m
      memory:  512Mi
    Requests:
      cpu:      200m
      memory:   256Mi
    Liveness:   exec [pg_isready -U devuser -d devdb] delay=30s timeout=1s period=10s #success=1 #failure=3
    Readiness:  exec [pg_isready -U devuser -d devdb] delay=5s timeout=1s period=10s #success=1 #failure=3
    Environment:
      POSTGRES_USER:      <set to the key 'POSTGRES_USER' in secret 'postgres-secret'>      Optional: false
      POSTGRES_PASSWORD:  <set to the key 'POSTGRES_PASSWORD' in secret 'postgres-secret'>  Optional: false
      POSTGRES_DB:        <set to the key 'POSTGRES_DB' in secret 'postgres-secret'>        Optional: false
      PGDATA:             /var/lib/postgresql/data/pgdata
    Mounts:
      /var/lib/postgresql/data from postgres-data (rw)
  Volumes:         <none>
  Node-Selectors:  <none>
  Tolerations:     <none>
Volume Claims:
  Name:          postgres-data
  StorageClass:  manual
  Labels:        <none>
  Annotations:   <none>
  Capacity:      1Gi
  Access Modes:  [ReadWriteOnce]
Events:
  Type     Reason            Age                 From                    Message
  ----     ------            ----                ----                    -------
  Normal   SuccessfulCreate  38m                 statefulset-controller  Create Claim postgres-data-postgres-0 Pod postgres-0 in StatefulSet postgres success
  Warning  FailedCreate      16m (x19 over 38m)  statefulset-controller  Create Pod postgres-0 in StatefulSet postgres failed error: pods "postgres-0" is forbidden: [minimum cpu usage per Container is 500m, but request is 200m, minimum memory usage per Container is 512Mi, but request is 256Mi]
```

---

# 🧠 Lições Aprendidas

## 1. Escalabilidade depende de Requests/Limits

Sem requests definidos:

* O HPA não funciona corretamente
* O scheduler perde previsibilidade

---

## 2. Namespaces não são segurança completa

Namespaces oferecem:

* Organização
* Isolamento lógico

Mas não substituem:

* RBAC
* NetworkPolicy
* Security Policies

---

## 3. Ambientes devem ser independentes

Cada ambiente:

* Deve possuir configuração própria
* Deve possuir Secrets próprios
* Deve possuir estratégia própria

## 4. Imagem desatualizada

Durante os testes do ambiente multi-environment, encontrei uma falha no processo de seed do banco de dados. Após investigar logs, Jobs e Pods do Kubernetes, identifiquei que o problema não estava no código corrigido, mas sim em uma imagem Docker desatualizada que ainda estava sendo utilizada pelo cluster. Esse tipo de situação é comum em ambientes reais e reforça a **importância de validar o ciclo completo de build, push e deploy durante atividades de troubleshooting**.

---

# Competências Desenvolvidas

- Kubernetes
- Kind
- Ingress NGINX
- HPA
- ResourceQuota
- LimitRange
- PodDisruptionBudget
- StatefulSets
- Rolling Updates
- Troubleshooting
- Multi-environment
- CI/CD Readiness

---

# 🎯 Conclusão

Ao final deste artigo temos:

* ✅ Cluster multi-environment
* ✅ Namespaces independentes
* ✅ Backend isolado por ambiente
* ✅ Frontend isolado por ambiente
* ✅ PostgreSQL isolado por ambiente
* ✅ Configurações independentes
* ✅ Secrets independentes
* ✅ Escalabilidade horizontal automática
* ✅ Deploys mais seguros
* ✅ Estratégias de rollout
* ✅ Estrutura mais próxima de produção
* ✅ Ambiente preparado para CI/CD
* ✅ Base sólida para Helm e GitOps

---

# 📚 Roadmap DevOps – Série Completa
- ✅ [Artigo 1](https://github.com/BaDcereal/vscode-devcontainer) — Dev Containers - (Concluído)
- ✅ [Artigo 2](https://github.com/BaDcereal/fullstack_k8s) — Deploy no Kubernetes (Kind) - (Concluído)
- ✅ Artigo 3 — Escalabilidade + Multi-Environment - (Concluído)
- 🚧 Artigo 4 — Organização com Helm - (Em desenvolvimento)
- 🚧 Artigo 5 — Pipeline CI/CD com GitLab - (Em desenvolvimento)
- 🚧 Artigo 6 — Segurança no Pipeline - (Em desenvolvimento)
- 🚧 Artigo 7 — Observabilidade Completa - (Em desenvolvimento)
- 🚧 Artigo 8 — Segurança no Cluster - (Em desenvolvimento)
- 🚧 Artigo 9 — Estratégias de Deploy - (Em desenvolvimento)
- 🚧 Artigo 10 — Deploy no GKE - (Em desenvolvimento)
- 🚧 Artigo 11 — Terraform (Infra Completa) - (Em desenvolvimento)
- 🚧 Artigo 12 — Integração Final (GitOps opcional) - (Em desenvolvimento)

---

# 📌 Próximos Passos

# 📦 Artigo 4 — Organização com Helm

## Tema

Padronização e reuso

Vamos implementar:

* Helm Charts
* values.yaml
* Templates
* Estrutura reutilizável
* Deploy parametrizado

📌 Resultado:
Manifests organizados, reutilizáveis e preparados para múltiplos ambientes.
