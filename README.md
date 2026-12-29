# g52-api-tech-challenge-v1-ext

Esse repo guarda o contrato OpenAPI da API do G52 | Tech Challenge, é o que vira a especificação importada no API Gateway da AWS (por isso o `-ext`, de extensions do `x-amazon-apigateway-integration`).

## Links

| | |
|---|---|
| Documentação da API (Swagger) | https://teplotax.github.io/doc-api-g52-tech-challenge-v1/ |
| Collection Postman/Insomnia | Enviada no PDF de entrega, porque contém CPFs de teste do seed |
| Arquitetura da solução (diagramas, RFCs, ADRs) | [`g52-app-tech-challenge/docs/arquitetura`](https://github.com/Teplotax/g52-app-tech-challenge/tree/main/docs/arquitetura) |
| Pipelines | [GitHub Actions](https://github.com/Teplotax/g52-api-tech-challenge-v1-ext/actions) |

### Deploys

Todos os ambientes respondem pelo mesmo API Gateway, com um stage por ambiente:

| Ambiente | URL base | Healthcheck |
|---|---|---|
| dev | https://08onkvn4jb.execute-api.us-east-1.amazonaws.com/dev | [`/dev/health`](https://08onkvn4jb.execute-api.us-east-1.amazonaws.com/dev/health) |
| hom | https://08onkvn4jb.execute-api.us-east-1.amazonaws.com/hom | [`/hom/health`](https://08onkvn4jb.execute-api.us-east-1.amazonaws.com/hom/health) |
| prod | https://08onkvn4jb.execute-api.us-east-1.amazonaws.com/prod | [`/prod/health`](https://08onkvn4jb.execute-api.us-east-1.amazonaws.com/prod/health) |

Para economizar, os ambientes ficam desligados quando não estão em uso ([ADR-003](https://github.com/Teplotax/g52-app-tech-challenge/blob/main/docs/arquitetura/adrs/ADR-003-ambientes.md)). O healthcheck mostra se um ambiente está no ar.

## Sobre a API

API de gerenciamento de ordens de serviço para oficinas mecânicas. Permite controlar o ciclo de vida
completo de uma OS, desde a abertura até a entrega do veículo, além de clientes, veículos, catálogo e estoque.

Três microsserviços atendem as rotas, e o OS Service coordena o fluxo entre eles com uma saga:

| Serviço | Rotas |
|---------|-------|
| **OS Service** | `/ordensDeServico`, `/clientes`, `/veiculos`, `/marcas` |
| **Billing Service** | `/ordensDeServico/{osId}/aprovar` e `/recusar`, `/orcamentos`, `/pagamentos`, `/aprovacao`, `/webhooks/mercadopago` |
| **Execution Service** | `/execucoes`, `/aquisicao`, `/servicos`, `/pecas`, `/insumos`, `/estoque` |

### Fluxo de uma OS

As etapas entre serviços são assíncronas: a resposta de uma chamada confirma só o que aquele serviço fez,
e o status da OS muda logo depois. Acompanhe em `GET /ordensDeServico/{osId}`.

| Passo | Quem chama | Status da OS |
|-------|------------|--------------|
| `POST /ordensDeServico` | Equipe | `RECEBIDA`, depois `EM_DIAGNOSTICO` |
| `POST /execucoes/{osId}/diagnostico` | Equipe | `AGUARDANDO_APROVACAO`, com o orçamento enviado por e-mail |
| `POST /ordensDeServico/{osId}/aprovar` ou o link do e-mail | Cliente | Reserva as peças. `APROVADA`, ou `AGUARDANDO_AQUISICAO` se faltar peça |
| Link do e-mail de compras (`/aquisicao/{osId}`) | Almoxarifado | `APROVADA`, só quando faltou peça |
| `POST /execucoes/{osId}/iniciar` | Equipe | `EM_EXECUCAO` |
| `POST /execucoes/{osId}/finalizar` | Equipe | `FINALIZADA`, com baixa no estoque. Depois `AGUARDANDO_PAGAMENTO`, com o link enviado por e-mail |
| Pagamento no link do Mercado Pago (`GET /pagamentos/{osId}`) | Cliente | `PAGA`, quando o webhook confirma |
| `POST /ordensDeServico/{osId}/entregar` | Equipe | `ENTREGUE`, com nota fiscal. Se a OS foi cancelada, `DEVOLVIDO` |

### Cancelamento

A OS é cancelada quando o cliente recusa o orçamento, a aquisição é recusada, o prazo de um dos dois vence
ou a equipe chama `POST /ordensDeServico/{osId}/cancelar`. A saga desfaz o que já foi feito, na ordem inversa:
tira a OS da fila, libera a reserva de estoque e cancela o orçamento, e a OS termina `CANCELADA`.

Com o serviço finalizado não há mais cancelamento. Pagamento recusado pode ser tentado de novo no mesmo link,
link vencido é renovado, e o veículo só é entregue com a OS `PAGA`.

### Estoque

O saldo tem três valores: `estoque` (real), `reservado` (separado para OS aprovadas) e `disponivel` (a diferença).
A reserva é feita na aprovação, e a baixa no estoque real só na finalização.

### Autenticação

O cliente se autentica pelo CPF e recebe um JWT, emitido pela Function Serverless do repositório [`g52-lambda-tech-challenge`](https://github.com/Teplotax/g52-lambda-tech-challenge):

```
POST /auth                    {"cpf": "555.632.710-64"}  -> token de cliente (roles: CLIENTE)
POST /auth/token              grant_type=client_credentials&client_id=...&client_secret=...  -> token administrativo (roles: ADMIN)
GET  /.well-known/jwks.json   chave pública para validar o JWT
```

Essas três rotas são públicas e usam integração `aws_proxy` com a Lambda `g52-lambda-auth-<ambiente>`. Todas as outras exigem `Authorization: Bearer <jwt>` e passam pelo **Lambda Authorizer** (`g52-lambda-auth-authorizer`, tipo TOKEN, com cache de 5 min):

- Sem token, ou com token inválido ou expirado: `401`, antes de chegar na aplicação.
- Token de **cliente** em rota administrativa: `403`. O cliente acessa o próprio cadastro e veículos (`GET /clientes/documento/{documento}` e `/veiculos`), as próprias OS (`GET /ordensDeServico` e `/ordensDeServico/{osId}`), o orçamento e o pagamento delas (`GET /orcamentos/{osId}` e `/pagamentos/{osId}`), e aprova ou recusa (`POST /ordensDeServico/{osId}/aprovar` e `/recusar`).
- Token **administrativo**: todas as rotas.

Cada serviço repete a validação do JWT e da role e, para o cliente, garante que ele só veja e decida as próprias OS.

As outras rotas públicas são os healthchecks (`/health` e `/{os,billing,execution}/info`) e estas, que têm validação própria no serviço:

| Rota | Validação |
|---|---|
| `POST /webhooks/mercadopago` | Assinatura do Mercado Pago no header `x-signature` |
| `GET` e `POST /aprovacao/{osId}` | Token HMAC do link do e-mail do orçamento |
| `GET` e `POST /aquisicao/{osId}` | Token HMAC do link do e-mail de compras |

Os nomes das duas funções de cada ambiente ficam em `infra/inventories/<ambiente>/terraform.tfvars` (`auth_function_name`, `authorizer_function_name`) e viram stage variables. As funções precisam existir antes do deploy do stage.

### Recursos

| Recurso | Descrição |
|---------|-----------|
| **Autenticação** | Autenticação por CPF (JWT) e JWKS |
| **Ordens de Serviço** | Abertura, consulta, cancelamento, entrega e saga da OS |
| **Orçamento e pagamento** | Orçamento, aprovação, cobrança e webhook do Mercado Pago |
| **Diagnóstico e execução** | Diagnóstico, fila de execução e aquisição de peças |
| **Clientes** | Cadastro e consulta de clientes |
| **Veículos** | Cadastro de veículos vinculados a clientes, marcas e modelos |
| **Peças** | Cadastro de peças e dos modelos em que servem |
| **Insumos** | Cadastro de insumos |
| **Serviços** | Catálogo de serviços oferecidos pela oficina |
| **Estoque** | Saldo, entrada e saída por SKU |

## Arquitetura

```mermaid
flowchart LR
    yaml["g52-api-tech-challenge-v1-ext.yaml<br/>+ schemas, responses, examples"]
    bundle["redocly bundle<br/>(spec resolvido)"]
    docs["doc-api-g52-tech-challenge-v1<br/>GitHub Pages"]

    subgraph apigw["REST API api-g52-tech-challenge-v1"]
        st["stages /dev, /hom, /prod<br/>stage variables"]
    end

    auth["Lambda g52-lambda-auth-{env}"]
    authz["Lambda Authorizer"]
    alb["ALB dos serviços {env}"]
    svc["OS, Billing e Execution"]
    mp["NLB do MailPit {env}"]

    yaml --> bundle
    bundle -- "put-rest-api --mode overwrite" --> apigw
    bundle -- "sem /mailpit (só no hom)" --> docs
    st -- "authFunction, AWS_PROXY" --> auth
    st -- "authorizerFunction" --> authz
    st -- "albHost, HTTP_PROXY" --> alb
    alb -- "por caminho" --> svc
    st -- "mailpitHost" --> mp
```

## Tecnologias

OpenAPI 3.0 com extensões `x-amazon-apigateway-*`, Redocly CLI, AWS CLI, Terraform (provider `aws`), Amazon API Gateway (REST) e GitHub Actions com OIDC.

## Estrutura do repo

- `g52-api-tech-challenge-v1-ext.yaml`: arquivo principal do contrato (OpenAPI 3.0)
- `schemas/`, `responses/`, `examples/`, `parameters/`: pedaços reaproveitáveis referenciados via `$ref`
- `infra/`: Terraform do stage de cada ambiente (deployment, stage variables e access log). O REST API já existe e é gerenciado no `g52-infra-gateway-tech-challenge`
- `infra/inventories/{dev,hom,prod}/terraform.tfvars`: funções Lambda de cada ambiente

## Execução local

Para validar e resolver o contrato, como o pipeline faz:

```bash
npm install -g @redocly/cli
redocly lint g52-api-tech-challenge-v1-ext.yaml
redocly bundle g52-api-tech-challenge-v1-ext.yaml -o openapi-resolved.json --ext json --dereferenced
```

O import manual no API Gateway mantém o `info.title` igual ao nome do REST API, senão o import renomeia o API e os outros repositórios deixam de encontrá-lo:

```bash
API_ID=$(aws apigateway get-rest-apis --query "items[?name=='api-g52-tech-challenge-v1'].id" --output text)
jq '.info.title = "api-g52-tech-challenge-v1"' openapi-resolved.json > openapi-import.json
aws apigateway put-rest-api --rest-api-id "$API_ID" --mode overwrite --body fileb://openapi-import.json
```

## Deploy (CI/CD)

Mesmo fluxo de branches dos outros repos do grupo (`feature -> develop -> release -> main`), só que aqui o que rola é deploy do contrato, não de aplicação:

- **1 - Build & PR** (`feature/**` para `develop`): push numa `feature/*` abre PR pra `develop` automaticamente.
- **2 - Build and Deploy** (`develop`): empacota e resolve o OpenAPI (`redocly`), importa o spec resolvido no API Gateway via AWS CLI, roda o Terraform pra garantir o deploy do stage e cria a branch/PR de release.
- **3 - [HOM] Deploy & Promote** (`release/**`): PR de `develop` pra `release/*` mergeado faz o deploy do stage **hom**, sobe o spec resolvido do hom pro repo de docs (`doc-api-g52-tech-challenge-v1`), que publica o Swagger no GitHub Pages, e abre PR de `release/*` pra `main` automaticamente.
- **5 - [PROD] Deploy** (`main`): merge na `main` faz o deploy do stage **prod**.

Os três chamam o workflow reutilizável `deploy.yml`, passando o ambiente.

### Stages e stage variables

O REST API é um só (`g52-infra-gateway-tech-challenge`), com um stage por ambiente: `/dev`, `/hom` e `/prod`. O contrato é igual para todos. O destino de cada stage vem de *stage variables*:

| Stage variable | Uso |
|---|---|
| `albHost` | DNS do ALB compartilhado pelos três serviços, nas integrações `http_proxy`. O ALB separa por caminho |
| `mailpitHost` | Host:porta da NLB do MailPit do ambiente (rota `/mailpit`) |
| `authFunction` | Lambda de autenticação (`POST /auth`, `POST /auth/token`, JWKS) |
| `authorizerFunction` | Lambda Authorizer |
| `stage` | Nome do stage (prefixo do MailPit) |

O pipeline acha o ALB pela tag `ingress.k8s.aws/stack = g52-<ambiente>` e grava o `albHost`. O Terraform ignora mudanças nessa variável, porque o deploy de cada serviço também corrige o valor quando o ALB é recriado. O contrato pode subir antes dos serviços: até o ALB existir, as rotas deles respondem erro.

O import usa `--mode overwrite`, então uma rota que sai do contrato sai do REST API. Os outros stages continuam com o contrato do último deploy deles.

O `MAILPIT_BASE_URL` vem do ambiente de mesmo nome deste repositório no GitHub. Sem ele, só a rota `/mailpit` não funciona.

A rota `/mailpit` faz parte do OpenAPI importado, mas é removida da cópia publicada na documentação. A role de logs da conta do API Gateway fica no `g52-infra-gateway-tech-challenge`, porque vale para os três stages.

Auth com AWS via OIDC, sem credenciais fixas.

## Repositórios do projeto

| Repositório | Conteúdo |
|---|---|
| [g52-os-service-tech-challenge](https://github.com/Teplotax/g52-os-service-tech-challenge) | OS Service: clientes, veículos, ordens de serviço e orquestração da saga |
| [g52-billing-service-tech-challenge](https://github.com/Teplotax/g52-billing-service-tech-challenge) | Billing Service: orçamento, pagamento e nota fiscal |
| [g52-execution-service-tech-challenge](https://github.com/Teplotax/g52-execution-service-tech-challenge) | Execution Service: catálogo, estoque, diagnóstico e execução |
| [g52-app-tech-challenge](https://github.com/Teplotax/g52-app-tech-challenge) | Monolito da Fase 3 e documentação de arquitetura |
| [g52-lambda-tech-challenge](https://github.com/Teplotax/g52-lambda-tech-challenge) | Function Serverless de autenticação (CPF e `client_credentials`) e Lambda Authorizer |
| [g52-infra-eks-tech-challenge](https://github.com/Teplotax/g52-infra-eks-tech-challenge) | Cluster EKS, ECR, add-ons e observabilidade (New Relic) |
| [g52-infra-rds-tech-challenge](https://github.com/Teplotax/g52-infra-rds-tech-challenge) | Banco gerenciado (RDS PostgreSQL) e modelo de dados |
| [g52-infra-sqs-tech-challenge](https://github.com/Teplotax/g52-infra-sqs-tech-challenge) | Filas SQS e DLQs de todos os serviços |
| [g52-infra-gateway-tech-challenge](https://github.com/Teplotax/g52-infra-gateway-tech-challenge) | REST API do API Gateway e roles da conta |
| **g52-api-tech-challenge-v1-ext** (este) | Contrato OpenAPI importado no API Gateway (stages dev/hom/prod) |
| [doc-api-g52-tech-challenge-v1](https://github.com/Teplotax/doc-api-g52-tech-challenge-v1) | Swagger publicado no GitHub Pages |
