# FrameFrog — Documentação

Plataforma de extração de frames de vídeo da FIAP X (Hackathon FIAP PósTech SOAT, Fase 5).
O usuário envia vídeos, o sistema extrai os frames de forma assíncrona e entrega um `.zip`
para download. O usuário acompanha o status em tempo real e recebe e-mail na conclusão e no erro.

Este repositório concentra a documentação do projeto inteiro, conduzida com o workflow
[AI-DLC](https://github.com/awslabs/aidlc-workflows): requisitos, ADRs, diagramas C4,
contratos, modelo de ameaças, `docker-compose` da plataforma e roteiro do vídeo de entrega.

> **Status:** Ideação concluída (30/11/2026). Próxima etapa: Requirements Analysis (AI-DLC).
> Detalhes marcados como *proposta* serão confirmados na Inception.

## Documentos

| Documento | Conteúdo |
|---|---|
| [docs/hackathon/enunciado-fase5-hackathon.pdf](docs/hackathon/enunciado-fase5-hackathon.pdf) | Enunciado oficial |
| [docs/00-ideacao/DECISOES-IDEACAO.md](docs/00-ideacao/DECISOES-IDEACAO.md) | Todas as decisões da ideação (fonte de verdade até a Inception) |
| [docs/00-ideacao/PROJETO-BASE.md](docs/00-ideacao/PROJETO-BASE.md) | Análise do protótipo apresentado aos investidores |
| `aidlc-docs/` / `aidlc/` | Artefatos e estado do AI-DLC (Inception, Construction, Operations) |
| `docs/adr/` *(Inception)* | Architecture Decision Records |
| `docs/c4/` *(Inception)* | Diagramas C4 de contexto e containers |
| `docker-compose.yml` *(Onda 1)* | Plataforma inteira local com LocalStack |

## Arquitetura (visão geral)

```mermaid
flowchart LR
  U[Usuário / navegador]
  U -->|HTTPS app.framefrog.com.br| CF[CloudFront + S3<br/>framefrog-web]
  U -->|login PKCE auth.framefrog.com.br| KC[Keycloak<br/>framefrog-identity]
  U -->|REST api.framefrog.com.br| APIGW[API Gateway REST]
  U -->|WSS ws.framefrog.com.br| WSGW[API Gateway WebSocket]
  U -->|partes do upload<br/>URLs pré-assinadas| S3[(S3<br/>vídeos e zips)]

  APIGW --> LA[Lambda authorizer<br/>framefrog-auth-lambda]
  WSGW --> LA
  LA -. JWKS .-> KC

  APIGW -->|VPC Link → NLB interno| VS[video-service]
  APIGW -->|VPC Link → NLB interno| NS[notification-service]
  VS -->|@connections| WSGW

  S3 -->|ObjectCreated via EventBridge| QU[[SQS upload-completed]] --> VS
  VS --> PG[(RDS PostgreSQL)]
  VS --> VK[(ElastiCache Valkey)]
  VS -->|outbox| SNS[[SNS]]
  SNS --> QP[[SQS processor + DLQ]] --> PS[processor-service<br/>FFmpeg, N réplicas]
  PS -->|lê vídeo / grava zip| S3
  PS -->|eventos de processamento| SNS
  SNS --> QV[[SQS video-status + DLQ]] --> VS
  SNS --> QN[[SQS notification + DLQ]] --> NS
  NS --> MDB[(MongoDB Atlas)]
  NS --> SES[Amazon SES]
  KC --> PGK[(RDS PostgreSQL<br/>Keycloak)]
```

Tudo roda em `us-east-1`, num cluster **EKS** com **Karpenter** (Spot para o processor,
On-Demand para o resto) e **HPA por CPU** em cada serviço.

### Fluxo principal (caminho feliz)

1. O usuário faz login no Keycloak pela SPA (Authorization Code + PKCE, MFA TOTP opcional).
2. A SPA pede ao `video-service` para iniciar um upload; recebe o ID do vídeo e URLs
   pré-assinadas para cada parte do multipart.
3. O navegador envia as partes direto ao S3, em paralelo e com retomada.
4. O S3 emite o evento de objeto criado; o `video-service` marca o vídeo como `RECEIVED` e,
   na mesma transação, grava o evento na outbox, que é publicado no SNS.
5. Um pod do `processor-service` consome a mensagem, valida o arquivo com `ffprobe`, extrai
   1 frame por segundo em PNG, gera o zip e grava no S3 com chave determinística.
6. O processor publica o resultado (`COMPLETED` ou `FAILED`). O `video-service` atualiza o
   status e avisa a SPA pelo WebSocket; o `notification-service` envia o e-mail.
7. O usuário baixa o zip por uma URL pré-assinada de curta duração, válida só para o dono.

### Garantias contra perda de requisição (RF-02)

Upload direto no S3, eventos duráveis em SNS/SQS, outbox transacional, retry com backoff
exponencial, DLQ por fila, consumidores idempotentes e mensagens removidas só depois do
processamento.

## Repositórios

| Repositório | Papel |
|---|---|
| [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs) | Este repositório: documentação e AI-DLC |
| [framefrog-video-service](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-video-service) | Upload, status, download, outbox, WebSocket, admin |
| [framefrog-processor-service](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-processor-service) | Worker FFmpeg: frames e zip |
| [framefrog-notification-service](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-notification-service) | E-mails (SES), preferências, histórico |
| [framefrog-auth-lambda](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-auth-lambda) | Lambda authorizer (valida JWT do Keycloak) |
| [framefrog-identity](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-identity) | Keycloak Operator e realm como código |
| [framefrog-web](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-web) | SPA React + Vite + TypeScript |
| [framefrog-infra-storage](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-infra-storage) | S3, CloudFront, KMS, Route 53, ACM (camada base) |
| [framefrog-infra-network-eks](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-infra-network-eks) | VPC, NAT, EKS, Karpenter, add-ons |
| [framefrog-infra-database](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-infra-database) | RDS PostgreSQL, ElastiCache, MongoDB Atlas |
| [framefrog-infra-messaging](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-infra-messaging) | SNS, SQS, DLQs, EventBridge |
| [framefrog-infra-gateway](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-infra-gateway) | API Gateway REST e WebSocket, VPC Link, NLBs |

## Padrões comuns a todos os repositórios

- **Arquitetura Hexagonal obrigatória** nos serviços Java e na Lambda, verificada por ArchUnit.
- **Java 21 + Spring Boot 4 + Gradle**; código em inglês, documentação em português.
- **Trunk-based**: `master` protegida, mudanças por PR com CI verde, Conventional Commits,
  versão e CHANGELOG por semantic-release.
- **Testes**: cobertura ≥ 80% (JaCoCo), unitários, integração (Testcontainers), BDD
  (Cucumber), contrato (Spring Cloud Contract), arquitetura (ArchUnit), mutação (PIT),
  E2E (Playwright).
- **DevSecOps**: SonarCloud, CodeQL, Dependabot, OWASP Dependency-Check, Gitleaks, Trivy,
  SBOM (Syft), Cosign, Checkov/tfsec, Kubescape, OWASP ZAP.
- **Deploy**: todo push na `master` publica na AWS; se a camada efêmera estiver desligada,
  o pipeline a sobe antes. Autenticação por OIDC do GitHub (sem chave fixa).
- **Observabilidade**: New Relic (APM, traces, logs via OpenTelemetry) + Prometheus/Grafana
  (métricas de infraestrutura e de negócio).
- **Segredos** só no AWS Secrets Manager, entregues aos pods pelo External Secrets.

## Custo

Duas camadas de infraestrutura: a **base** (sempre ligada, ~US$ 3–5/mês) e a **efêmera**
(~US$ 0,33/h, destruída manualmente após cada teste). AWS Budgets com teto de US$ 30/mês.

## Plano de entrega

| Onda | Até | Conteúdo |
|---|---|---|
| 1 — Local | ~20/12/2026 | Fluxo completo no Docker Compose + LocalStack (cobre todo o enunciado) |
| 2 — AWS | ~05/01/2027 | Terraform, EKS, RDS, API Gateway + Lambda, CI/CD, DevSecOps |
| 3 — Extras | ~14/01/2027 | Admin, preferências, WebSocket, LGPD, testes avançados, New Relic, Karpenter |
| Congelamento | 14–21/01/2027 | Correções, documentação final, gravação do vídeo |

## Pontos em aberto para a Inception

- Exposição pública do Keycloak (`auth.framefrog.com.br`): rota sem authorizer no API Gateway
  ou ALB público.
- Como o `notification-service` obtém o e-mail do usuário (consulta ao Keycloak por service
  account ou dado no evento, considerando a LGPD).
- Orquestração da exportação e da exclusão de conta (LGPD) entre os serviços.
- Onde fica o workflow reutilizável que sobe a camada efêmera antes do deploy.
- Leitura do vídeo pelo processor (stream do S3 ou volume efêmero) para arquivos de até 50 GB.
