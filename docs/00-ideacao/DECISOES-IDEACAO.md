# FrameFrog — Decisões da Ideação

> Hackathon FIAP PósTech SOAT, Fase 5 — Sistema de Processamento de Vídeos FIAP X.
> Sessão de ideação de 30/11/2026. Entrega final: **21/01/2027**. Time: 1 pessoa + IA.
>
> Fontes: [enunciado](../hackathon/enunciado-fase5-hackathon.pdf), [análise do projeto base](PROJETO-BASE.md)
> e a Ideação/Inception anterior em `Hackathon-FIAP-SOAT-27/docs` (usada como base e revisada
> decisão por decisão).
>
> Este documento é a entrada da etapa **Requirements Analysis** do AI-DLC. Itens marcados
> como *Alterado* divergem da Inception anterior.

## 1. Requisitos do enunciado

| ID | Requisito | Onde é atendido |
|---|---|---|
| RF-01 | Processar mais de um vídeo ao mesmo tempo | Fila SQS com *competing consumers* + HPA no `processor-service` + Karpenter (§5, §8) |
| RF-02 | Em picos, não perder nenhuma requisição | Upload direto no S3, evento durável SNS/SQS, outbox transacional, retry com backoff, DLQ, consumo idempotente (§5) |
| RF-03 | Protegido por usuário e senha | Keycloak (cadastro, login, MFA opcional) + Lambda authorizer no API Gateway (§6) |
| RF-04 | Listagem de status dos vídeos do usuário | `video-service` + cache Valkey + status em tempo real via WebSocket (§4) |
| RF-05 | Notificar o usuário em caso de erro | `notification-service` via SES; e-mail de erro sempre ligado (§4) |
| RT-01 | Persistir os dados | RDS PostgreSQL, MongoDB Atlas, S3 (§7) |
| RT-02 | Arquitetura escalável | Microsserviços stateless no EKS, HPA, Karpenter, mensageria (§8) |
| RT-03 | Versionado no GitHub | Org `Hackathon-FIAP-SOAT-27`, um repositório por serviço/bloco (§3) |
| RT-04 | Testes que garantam a qualidade | Estratégia de testes com cobertura ≥ 80% (§10) |
| RT-05 | CI/CD | GitHub Actions, DevSecOps, deploy na AWS a cada push na `master` (§9, §11) |

## 2. Identidade do projeto

| Item | Decisão |
|---|---|
| Nome do produto | **FrameFrog** |
| Domínio | **`framefrog.com.br`** — registrado no Registro.br em 30/11/2026, expira em 30/11/2027. DNS será delegado para uma hosted zone no Route 53 (`app.`, `api.`, `auth.`, `ws.`) |
| groupId / pacote base | `com.fiap.soat.framefrog` (ex.: `com.fiap.soat.framefrog.video`) |
| Org GitHub | `Hackathon-FIAP-SOAT-27`, repositórios com prefixo `framefrog-*` |
| Idioma | Documentação em português; código, endpoints, eventos e commits em inglês; SPA e e-mails em português |
| Status do vídeo | `RECEIVED`, `PROCESSING`, `COMPLETED`, `FAILED` (detalhar na Requirements Analysis) |

## 3. Repositórios

Um repositório por serviço e por bloco de infraestrutura (*polyrepo*).

| Repositório | Conteúdo |
|---|---|
| `framefrog-docs` | Documentos AI-DLC, ADRs, C4, `docker-compose` da plataforma, roteiro do vídeo |
| `framefrog-video-service` | Upload multipart, status, download, outbox, WebSocket push, área admin (API). **Primeiro serviço; criado a partir do starter `group97`** |
| `framefrog-processor-service` | Worker FFmpeg: consome fila, extrai frames, gera zip |
| `framefrog-notification-service` | E-mails via SES, preferências por usuário, histórico e idempotência |
| `framefrog-auth-lambda` | Lambda authorizer (Java 21) que valida o JWT do Keycloak |
| `framefrog-identity` | Keycloak Operator + realm como código via keycloak-config-cli (Job no cluster) |
| `framefrog-web` | SPA React + Vite + TypeScript |
| `framefrog-infra-network-eks` | VPC, EKS, Karpenter, add-ons do cluster |
| `framefrog-infra-database` | RDS PostgreSQL, ElastiCache, integração com MongoDB Atlas |
| `framefrog-infra-messaging` | SNS, SQS, DLQs, EventBridge (eventos do S3) |
| `framefrog-infra-gateway` | API Gateway REST, WebSocket API, Lambda authorizer, VPC Link, NLBs |
| `framefrog-infra-storage` | S3, CloudFront, KMS, Route 53, ACM |

Estado do Terraform: bucket S3 com lock, um estado por repositório, leitura cruzada via `remote_state`.

## 4. Produto (funcionalidades)

| Tema | Decisão |
|---|---|
| Front-end | SPA React + Vite + TypeScript no S3 + CloudFront; login no Keycloak com Authorization Code + PKCE |
| Upload | URL pré-assinada **multipart** direto no S3 (paralelo, retomável); conclusão detectada por evento do S3 |
| Tamanho | Sem limite de produto; **teto técnico de 50 GB por arquivo** + tempo máximo de processamento. *Design deve tratar leitura em streaming do S3 ou volume efêmero grande* |
| Formatos | Qualquer formato que o `ffprobe` reconheça como vídeo (validação pelo conteúdo, não pela extensão) |
| Frames | 1 fps em PNG, como o projeto base; configurável por variável de ambiente |
| Notificação | E-mail (SES) + status em tempo real na SPA (API Gateway WebSocket, `wss://ws.framefrog.com.br`) + preferências por usuário. **Padrão: e-mail no erro e na conclusão.** E-mail de erro não pode ser desligado (RF-05). E-mail de conclusão aponta para o painel, nunca para a URL pré-assinada |
| Papéis | `user` e `admin`. Admin vê metadados de todos os vídeos (sem baixar conteúdo), reprocessa itens da DLQ, bloqueia usuários e vê cotas. Toda ação admin gera log de auditoria |
| Cadastro | Aberto, com verificação de e-mail, política de senha forte, bloqueio por tentativas, recuperação de senha, **MFA TOTP opcional** |
| Retenção | Vídeo original apagado após o processamento; zip expira em 7 dias (lifecycle S3); metadados enquanto a conta existir |
| LGPD | Exportação dos dados do usuário, exclusão de conta (Keycloak + metadados + S3), logs sem dados pessoais (e-mail mascarado), política de retenção de logs. Dados em `us-east-1` = transferência internacional, documentada em ADR e na política de privacidade |

## 5. Arquitetura e mensageria

| Tema | Decisão |
|---|---|
| Estilo | Microsserviços por bounded context; **Arquitetura Hexagonal (Ports and Adapters) obrigatória** em todos os serviços Java e na Lambda (ver §5.1) |
| Linguagem | Java 21 + Spring Boot 4 em todos os serviços e na Lambda |
| Build | **Gradle** (*Alterado*: era Maven) |
| Mensageria | SNS + SQS, DLQ por redrive policy, LocalStack no ambiente local |
| Garantias | Outbox transacional no `video-service`, retry com backoff exponencial, consumidores idempotentes, zip com chave determinística no S3 |
| Segurança do FFmpeg | Lista restrita de protocolos (sem `http`, `concat`, playlists externas), container sem privilégios, limites de CPU, memória e tempo |

### 5.1 Arquitetura Hexagonal (obrigatória)

Estrutura de pacotes de cada serviço (exemplo do `video-service`):

```text
com.fiap.soat.framefrog.video
├── domain/                     # Java puro: entidades, value objects, eventos de domínio, regras, exceções
├── application/
│   ├── port/in/                # Interfaces dos casos de uso (ex.: RequestUploadUseCase)
│   ├── port/out/               # Interfaces de saída (ex.: VideoRepositoryPort, EventPublisherPort, StoragePort)
│   └── usecase/                # Uma classe por caso de uso, implementando port/in
├── adapter/
│   ├── in/web/                 # Controllers REST, DTOs, mapeadores
│   ├── in/messaging/           # Consumidores SQS
│   ├── out/persistence/        # Entidades JPA, repositórios Spring Data, mapeadores
│   ├── out/messaging/          # Publicação SNS, outbox relay
│   └── out/storage/            # S3 (URLs pré-assinadas, multipart)
└── config/                     # Wiring do Spring (beans dos casos de uso, segurança)
```

Regras:

- As dependências apontam para dentro: `adapter` → `application` → `domain`.
- `domain` e `application` não importam Spring, JPA, AWS SDK, driver do MongoDB nem nenhum adapter.
- Entidades JPA e documentos Mongo ficam só em `adapter.out.persistence` e são mapeados para objetos de domínio.
- Casos de uso são instanciados no `config`, sem anotações do Spring dentro de `application`.
- **ArchUnit** verifica essas regras em cada serviço e falha o build se alguma for quebrada.

Essas regras também estão gravadas como *Mandated* na memória do AI-DLC
(`aidlc/spaces/default/memory/project.md`), então valem em todas as etapas do workflow.

## 6. Identidade e entrada de tráfego

| Tema | Decisão |
|---|---|
| IdP | **Keycloak no EKS** (*Alterado*: era `user-service` + Lambda issuer). Sem `user-service` e sem Lambda issuer |
| Deploy do Keycloak | Keycloak Operator; realm, clients, papéis, política de senha, MFA, tema e SMTP (SES) como código via **keycloak-config-cli** em Job no cluster (API admin nunca exposta) |
| Entrada | API Gateway **REST** + **Lambda authorizer** (valida assinatura via JWKS, `iss`, `aud`, `exp`; repassa usuário e papéis) + **VPC Link** + **NLBs internos**. Cache do authorizer: 5 min por token |
| Defesa em profundidade | Cada serviço também valida o JWT (Spring Security resource server) e filtra por dono |
| Lambda | Java 21 **sem SnapStart** (risco de cold start aceito, mitigado pelo cache do authorizer) |

## 7. Dados

| Componente | Banco | Observação |
|---|---|---|
| `video-service` | **RDS PostgreSQL** (instância dedicada) + **ElastiCache Serverless (Valkey)** | Vídeos, histórico de status, cotas, outbox. Valkey: cache da listagem e conexões WebSocket |
| Keycloak | **RDS PostgreSQL** (instância dedicada) | Exigência do Keycloak |
| `notification-service` | **MongoDB Atlas M0** (`US_EAST_1`) | Preferências, histórico de envios, idempotência, TTL. M0 não tem PrivateLink: acesso por IP allowlist (EIP do NAT), TLS, usuário com escopo no próprio banco, senha no Secrets Manager |
| `processor-service` | Nenhum (stateless) | Idempotência pela chave do zip no S3 |
| Arquivos | S3 criptografado com KMS | Vídeos, zips, SPA |

Mínimo exigido pelo time: um banco SQL e um NoSQL — atendido.

## 8. Infraestrutura AWS

| Tema | Decisão |
|---|---|
| Região | **`us-east-1`** |
| Conta | Conta AWS própria (já existe) |
| Orquestração | **EKS** |
| Escala de pods | **HPA por CPU** em todos os serviços; serviços HTTP com no mínimo 2 réplicas em AZs diferentes |
| Balanceamento | Fila SQS faz o balanceamento entre workers (*competing consumers*); NLB interno + Service distribuem o tráfego HTTP |
| Escala de nós | **Karpenter**: Spot para o processor, On-Demand para o resto |
| Segurança AWS/cluster | Essencial: Secrets Manager + External Secrets, IRSA/Pod Identity com privilégio mínimo, KMS em S3/RDS/SQS, TLS externo, subnets privadas |
| Ambiente | Um ambiente, `prod` |

### Custo (decisão: o menor possível)

- **Camada base, sempre ligada** (~US$ 3–5/mês): bucket de estado Terraform, hosted zone Route 53, ECR, KMS, Secrets Manager, Budgets, role OIDC do GitHub.
- **Camada efêmera** (~US$ 0,33/h): EKS, NAT, RDS, NLBs, ElastiCache, API Gateway, Lambda, CloudFront, Keycloak, serviços.
- **AWS Budgets: US$ 30/mês**, alertas em 50/80/100% e de previsão; Cost Anomaly Detection; tags de custo por repositório.
- **Sem auto-destroy.** A camada efêmera só é destruída por workflow manual. Risco aceito: os alertas do Budget são o único aviso.

## 9. Fluxo de trabalho e deploy

| Tema | Decisão |
|---|---|
| Branches | Trunk-based; `master` protegida; PR com 1 aprovação e CI verde; sem push direto |
| Commits | Conventional Commits; versão e CHANGELOG por semantic-release |
| Deploy | **Todo push na `master` faz deploy na AWS.** Se a camada efêmera estiver desligada, o pipeline roda `terraform apply` antes (~20–25 min). Lock compartilhado (lock do Terraform + `concurrency` do GitHub Actions) evita applies simultâneos |
| Autenticação da pipeline | OIDC do GitHub → IAM role (sem chave fixa) |

## 10. Qualidade

| Tipo | Ferramenta |
|---|---|
| Cobertura | **≥ 80%** por serviço (JaCoCo; build falha abaixo) |
| Unitário | JUnit 5 + Mockito |
| Integração | Testcontainers (PostgreSQL, Redis/Valkey, LocalStack, Keycloak) |
| BDD | Cucumber nos casos de uso principais |
| Contrato | **Spring Cloud Contract** entre serviços Java e eventos; contrato com a SPA via OpenAPI + E2E |
| Arquitetura | ArchUnit (camadas hexagonais) |
| Mutação | PIT |
| E2E | Playwright na SPA |
| Carga | **Fora do escopo (sem k6).** RF-02 demonstrado por testes de retry, DLQ e idempotência e pela durabilidade da fila |

## 11. Segurança no pipeline (DevSecOps completo)

PR falha em achado crítico ou alto.

- SAST: SonarCloud + CodeQL
- SCA: Dependabot + OWASP Dependency-Check
- Segredos: Gitleaks
- Imagem: Trivy + SBOM (Syft) + assinatura (Cosign)
- IaC: Checkov ou tfsec (Terraform) + Kubescape (manifests)
- DAST: OWASP ZAP contra o ambiente publicado

## 12. Observabilidade

| Ferramenta | Papel |
|---|---|
| **New Relic** | APM, traces distribuídos e logs via OpenTelemetry (OTLP). Plano Free (100 GB/mês): logs fora de DEBUG |
| **Prometheus + Grafana** | Métricas de infraestrutura e de negócio no cluster (pods, HPA, filas, vídeos por status, tempo de processamento, DLQ) |

## 13. Plano de entrega (ondas)

| Onda | Até | Conteúdo |
|---|---|---|
| 1 — Local | ~20/12/2026 | Fluxo completo no Docker Compose + LocalStack: Keycloak, upload multipart, processamento, zip, listagem, download, e-mails de erro e conclusão. Unitários, integração e BDD com 80%. **Cobre todo o enunciado** |
| 2 — AWS | ~05/01/2027 | Camada base + efêmera em Terraform, EKS, RDS, API Gateway + Lambda authorizer, CI/CD com deploy na `master`, DevSecOps. Pedido de saída do sandbox do SES no início |
| 3 — Extras | ~14/01/2027 | Área admin, preferências, tempo real (WebSocket), LGPD (exportar/excluir), contrato, ArchUnit, PIT, Playwright, New Relic, Karpenter |
| Congelamento | 14–21/01/2027 | Só correções, documentação final, roteiro, gravação do vídeo (≤ 10 min). Infra sobe para gravar e é destruída depois |

## 14. Contas e pendências

| Item | Situação |
|---|---|
| Admin da org GitHub | OK |
| Conta AWS | OK |
| MongoDB Atlas | OK. Existe `~/Downloads/atlas-credentials.env` (não lido): migrar para o Secrets Manager e apagar o arquivo local |
| SonarCloud | OK (configurar `SONAR_TOKEN` nos secrets da org) |
| New Relic | **Pendente**: criar conta Free antes da onda 3 |
| SES produção | **Pendente**: pedir *production access* após verificar o domínio (início da onda 2) |
| Delegação DNS | **Pendente**: trocar nameservers no Registro.br quando a hosted zone existir |

## 15. Riscos aceitos

| Risco | Mitigação |
|---|---|
| Escopo grande para 1 pessoa em ~7 semanas | Entrega em ondas; onda 1 já cobre o enunciado |
| Ambiente esquecido ligado (sem auto-destroy) e todo merge na `master` sobe a infra | Budget de US$ 30 com alertas; destroy manual |
| Cold start da Lambda Java sem SnapStart | Cache de 5 min do authorizer |
| Vídeos de até 50 GB | Streaming do S3 ou volume efêmero, tempo máximo de processamento, Spot com retry |
| Atlas M0 exposto por IP allowlist (sem PrivateLink) | TLS, usuário com escopo mínimo, senha no Secrets Manager, allowlist só do EIP do NAT |
| Sem teste de carga | Testes de retry/DLQ/idempotência; registrar como premissa |
| FFmpeg processando arquivos arbitrários | Protocolos restritos, container sem privilégios, limites de recurso |

## 16. Para a Requirements Analysis do AI-DLC

Ainda a detalhar: máquina de estados completa (cancelar? reprocessar pelo usuário?), cotas por
usuário, limites do WebSocket, critérios de aceite em Given/When/Then, contratos de API e eventos,
modelo de ameaças.
