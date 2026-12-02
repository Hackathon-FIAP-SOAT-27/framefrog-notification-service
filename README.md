# framefrog-notification-service

Serviço de notificações do FrameFrog. Consome os resultados do processamento e envia e-mails
pelo **Amazon SES**, respeitando as preferências de cada usuário. Atende o requisito do
enunciado de avisar o usuário em caso de erro (RF-05).

> **Status:** repositório inicializado. Código será gerado na Construction (AI-DLC).
> Detalhes marcados como *proposta* serão confirmados na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## Responsabilidades

- Consumir `VideoProcessingCompleted` e `VideoProcessingFailed` da fila SQS de notificação.
- Enviar e-mail de **erro** (sempre ligado, não pode ser desativado) e de **conclusão**
  (ligado por padrão, o usuário pode desligar).
- O e-mail de conclusão leva um link para o painel em `app.framefrog.com.br`, nunca a URL
  pré-assinada do zip.
- Guardar as preferências do usuário e o histórico de envios.
- Garantir **idempotência**: o mesmo evento nunca gera dois e-mails.

## Arquitetura

```mermaid
flowchart LR
  Q[[SQS notification + DLQ]] --> C[adapter.in.messaging]
  API[API Gateway REST] --> W[adapter.in.web<br/>preferências]
  C --> UC[application<br/>SendNotificationUseCase]
  W --> UC2[application<br/>Get/UpdatePreferencesUseCase]
  UC --> M[(MongoDB Atlas)]
  UC2 --> M
  UC --> SES[adapter.out.email<br/>Amazon SES]
```

### Estrutura de pacotes (hexagonal, obrigatória)

```text
com.fiap.soat.framefrog.notification
├── domain/              # Notification, NotificationPreferences, NotificationType, regras (erro sempre ligado)
├── application/
│   ├── port/in/         # SendNotificationUseCase, GetPreferencesUseCase, UpdatePreferencesUseCase
│   ├── port/out/        # PreferencesRepositoryPort, NotificationHistoryPort, EmailSenderPort, RecipientResolverPort
│   └── usecase/
├── adapter/
│   ├── in/messaging/    # Consumidor SQS
│   ├── in/web/          # REST de preferências
│   ├── out/persistence/ # Documentos MongoDB e mapeadores
│   ├── out/email/       # SES + templates em PT-BR
│   └── out/identity/    # Resolução do e-mail do destinatário (proposta: Keycloak)
└── config/
```

## Interfaces (proposta)

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/notifications/preferences` | Preferências do usuário autenticado |
| `PUT` | `/notifications/preferences` | Atualiza (o e-mail de erro não pode ser desligado) |

## Dados — MongoDB Atlas (M0, `US_EAST_1`)

| Coleção | Conteúdo |
|---|---|
| `preferences` | Uma por usuário (`userId`) |
| `notifications` | Histórico de envios, com TTL |
| `processed_events` | Chave de idempotência (`eventId`, índice único), com TTL |

O M0 não suporta PrivateLink: acesso restrito ao IP fixo do NAT Gateway, TLS obrigatório,
usuário com permissão apenas neste banco e senha no Secrets Manager.

## Segurança e LGPD

- E-mails e nomes não aparecem nos logs (mascarados).
- Remetente `no-reply@framefrog.com.br` com SPF, DKIM e DMARC.
- *Em aberto:* como obter o e-mail do usuário (consulta ao Keycloak por service account ou
  dado no evento) e como tratar a exclusão de conta.

## Stack

Java 21, Spring Boot 4 (Web, Data MongoDB, Security, Actuator), Gradle, AWS SDK v2 (SQS, SES),
OpenTelemetry, Micrometer/Prometheus.

## Testes

Cobertura ≥ 80%. Unitários, integração (Testcontainers: MongoDB, LocalStack com SES/SQS),
BDD, contrato como consumidor dos eventos (Spring Cloud Contract), ArchUnit e PIT. Casos
obrigatórios: evento duplicado, preferência desligada, falha temporária do SES.

## CI/CD

PR: build, testes, cobertura, SonarCloud, CodeQL, Dependency-Check, Gitleaks.
`master`: imagem → Trivy → SBOM → Cosign → ECR → deploy no EKS.
