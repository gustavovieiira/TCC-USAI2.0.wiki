# Arquitetura

Diagramas C4. O nível de contexto e o de containers refletem o que está implementado hoje; o nível de
componentes será adicionado conforme os módulos que faltam (síndico, admin, pagamentos) forem
implementados.

## Nível 1 — Contexto

Quem usa a USAI e com quais sistemas externos ela conversa.

```mermaid
C4Context
    title USAI — Diagrama de Contexto

    Person(morador, "Morador", "Anuncia, solicita e aluga itens dentro do condomínio")
    Person(sindico, "Síndico", "Gerencia acesso e visibilidade das locações do condomínio")
    Person(admin, "Admin USAI", "Controla o financeiro global e os condomínios cadastrados")

    System(usai, "USAI", "Plataforma web de locação de itens ociosos entre moradores de condomínio")

    System_Ext(asaas, "Asaas", "Gateway de pagamentos: cobrança PIX/checkout e webhooks (planejado)")

    Rel(morador, usai, "Usa", "HTTPS")
    Rel(sindico, usai, "Usa", "HTTPS")
    Rel(admin, usai, "Usa", "HTTPS")
    Rel(usai, asaas, "Gera cobranças e recebe confirmação de pagamento", "REST/Webhook")
```

## Nível 2 — Containers

Como a USAI é dividida por dentro hoje: uma SPA, uma API que também fala WebSocket, um banco
relacional e a stack de observabilidade — tudo orquestrado via Docker Compose.

```mermaid
C4Container
    title USAI — Diagrama de Containers

    Person(morador, "Morador / Síndico / Admin")

    System_Boundary(usai, "USAI") {
        Container(spa, "Frontend SPA", "React + Vite + TypeScript + Tailwind", "Telas de autenticação hoje; catálogo/locações/chat em construção")
        Container(api, "Backend API", "Node.js + Express + TypeScript", "REST (auth, itens, locações, mensagens, saques) + WebSocket (Socket.IO) no mesmo processo")
        ContainerDb(db, "MySQL", "MySQL 8 + Prisma ORM", "Condominios, Users, Itens, Locacoes, Mensagens, SolicitacaoSaque, LogAuditoria")
        Container(prom, "Prometheus", "Prometheus", "Coleta métricas HTTP expostas em /metrics")
        Container(graf, "Grafana", "Grafana", "Dashboards sobre as métricas do Prometheus")
    }

    System_Ext(asaas, "Asaas", "Gateway de pagamentos (planejado)")

    Rel(morador, spa, "Usa", "HTTPS")
    Rel(spa, api, "Consome API REST e conecta ao WebSocket", "JSON / WebSocket, JWT")
    Rel(api, db, "Lê e escreve", "Prisma / SQL")
    Rel(prom, api, "Coleta métricas", "GET /metrics")
    Rel(graf, prom, "Consulta métricas", "PromQL")
    Rel(api, asaas, "Cobrança e webhook de confirmação", "REST/Webhook")
```

## Organização do backend

O backend segue arquitetura em camadas, um módulo por domínio
(`apps/backend/src/modules/<dominio>/`):

```
<dominio>.routes.ts      → monta as rotas Express, aplica authGuard/requireRole
<dominio>.controller.ts  → traduz Request/Response, chama o service, nada de regra de negócio aqui
<dominio>.service.ts     → regra de negócio, testável isoladamente com o Prisma mockado
<dominio>.schemas.ts     → validação de entrada com Zod
<dominio>.types.ts       → tipos/DTOs do módulo
```

Camada `common/` (`apps/backend/src/common/`) concentra o que é transversal: cliente Prisma singleton,
logger (Winston), erros de domínio tipados (`AppError`/`NotFoundError`/`ForbiddenError`/...),
middleware central de tratamento de erro, guarda de autenticação JWT + RBAC (`authGuard`/`requireRole`).

Módulos implementados até agora: `auth`, `itens`, `locacoes`, `mensagens`, `saques`, `sindico`,
`admin`, `mural` e `conversas` (estes dois últimos sem numeração própria na RFC original — ver
[Requisitos Funcionais](Requisitos-Funcionais)). Mais detalhes de cada um em
[Requisitos Funcionais](Requisitos-Funcionais).
