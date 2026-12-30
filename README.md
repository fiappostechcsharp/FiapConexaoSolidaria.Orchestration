# Conexão Solidária

Plataforma da ONG Esperança Solidária para cadastrar doadores, gerir campanhas e receber doações. Este repositório sobe o sistema inteiro.

| Repositório | Papel |
|---|---|
| [Campaigns](https://github.com/fiappostechcsharp/FiapConexaoSolidaria.Campaigns) | API: usuários, campanhas e doação (PostgreSQL) |
| [Donations](https://github.com/fiappostechcsharp/FiapConexaoSolidaria.Donations) | Worker: processa as doações e soma o total (MongoDB) |
| [Contracts](https://github.com/fiappostechcsharp/FiapConexaoSolidaria.Contracts) | Evento trocado entre os dois |
| Orchestration | Docker Compose, Kubernetes e documentação |

Quando alguém doa, a API publica um evento no RabbitMQ e o Worker atualiza o total arrecadado. Todas as requisições entram pelo API Gateway (Kong).

> **Em andamento:** o Worker ainda não está ligado nos manifestos (issue #3). Até lá, a doação responde 503, porque não há fila para recebê-la.

## Subir no Kubernetes

### 1. Instale

- [Git](https://git-scm.com/downloads)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/), aberto, com pelo menos 4 GB de memória
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)

As portas **8080** e **15672** precisam estar livres. Os comandos abaixo funcionam no PowerShell e no bash.

### 2. Baixe os repositórios, um ao lado do outro

```bash
git clone https://github.com/fiappostechcsharp/FiapConexaoSolidaria.Campaigns.git
git clone https://github.com/fiappostechcsharp/FiapConexaoSolidaria.Orchestration.git
cd FiapConexaoSolidaria.Orchestration
```

Rode todos os próximos comandos dentro da pasta `FiapConexaoSolidaria.Orchestration`.

### 3. Crie o arquivo de senhas

```bash
cp .env.example .env
```

Os valores do exemplo já funcionam no ambiente local.

### 4. Gere a imagem

```bash
docker build -t conexao-solidaria/campaigns-api:local ../FiapConexaoSolidaria.Campaigns
```

### 5. Crie o cluster e carregue a imagem

```bash
kind create cluster --config kind-config.yaml
kind load docker-image conexao-solidaria/campaigns-api:local --name conexao-solidaria
```

O `kind` passa a ser o cluster atual do `kubectl`.

### 6. Suba tudo

```bash
kubectl apply -k .
kubectl config set-context --current --namespace=conexao-solidaria
kubectl wait deployment --all --for=condition=Available --timeout=10m
kubectl get pods
```

A primeira vez demora alguns minutos, porque o cluster baixa as imagens dos bancos. No fim, todos os pods devem aparecer como `Running` e `1/1`.

## Usar

| O quê | Endereço | Acesso |
|---|---|---|
| Swagger da API | <http://localhost:8080/swagger> | veja abaixo |
| Saúde da API | <http://localhost:8080/health> | livre |
| Painel do RabbitMQ | <http://localhost:15672> | usuário `conexao`, senha `conexaolocal` |

1. **Entre como gestor** em `POST /api/usuarios/login`, com `gestor@conexaosolidaria.org` e `Gestor123`. Copie o `token`, clique em **Authorize** e cole.
2. **Crie uma campanha** em `POST /api/campanhas` e guarde o `id`:

   ```json
   {
     "titulo": "Natal Solidário",
     "descricao": "Brinquedos para as crianças da ONG",
     "dataInicio": "2026-12-01T00:00:00Z",
     "dataFim": "2030-12-31T00:00:00Z",
     "metaFinanceira": 5000,
     "status": "Ativa"
   }
   ```

3. **Cadastre um doador** em `POST /api/usuarios`:

   ```json
   {
     "nomeCompleto": "Maria Doadora",
     "email": "maria@exemplo.com",
     "cpf": "529.982.247-25",
     "senha": "SenhaForte1"
   }
   ```

4. **Entre como o doador** e troque o token no **Authorize**.
5. **Doe** em `POST /api/doacoes`, com o `id` da campanha:

   ```json
   { "idCampanha": "<id da campanha>", "valorDoacao": 50 }
   ```

## Remover

```bash
kind delete cluster --name conexao-solidaria
```

## Se algo der errado

| Sintoma | O que fazer |
|---|---|
| `port is already allocated` ao criar o cluster | Libere a 8080 ou a 15672. Se o Docker Compose estiver no ar, rode `docker compose --profile api down` |
| `campaigns-api` em `ErrImagePull` | A imagem não foi carregada: repita os passos 4 e 5 (só o `kind load`) |
| Mudou uma senha no `.env` e a conexão falha | Os bancos guardam a senha da primeira subida: remova o cluster e suba de novo |
| Pod reiniciando | `kubectl logs deployment/campaigns-api` ou `kubectl describe pod <nome>` |

## Desenvolver com Docker Compose

O Compose sobe só a infraestrutura, e os serviços rodam pela IDE. Não use junto com o kind, porque as portas são as mesmas.

```bash
docker compose up -d
```

| Serviço | Endereço |
|---|---|
| PostgreSQL | `localhost:5433` |
| MongoDB | `localhost:27017` |
| RabbitMQ | `localhost:5672`, painel em <http://localhost:15672> |

O usuário é `conexao` nos três, com as senhas do `.env`. Para subir também a API em contêiner, na porta 8080, use `docker compose --profile api up -d --build`.

## Estrutura

```
docker-compose.yml     infraestrutura para desenvolvimento
kind-config.yaml       cluster local e portas publicadas
kustomization.yaml     ambiente local: manifestos + senhas do .env
k8s/                   Deployments, Services e ConfigMaps
k8s/gateway/           API Gateway (Kong) e suas rotas
```

Para ligar o Worker, quando a imagem dele existir, tire o comentário de `donations-worker.yaml` em `k8s/kustomization.yaml`.
