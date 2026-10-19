# USAI 2.0

Plataforma web para compartilhamento e locação de itens ociosos entre moradores de condomínios
residenciais. Projeto de Portfólio (TCC) — Engenharia de Software, Católica SC, 2026/2.

> Esta Wiki está sendo construída **incrementalmente, junto com o código** — cada página reflete o que
> já está implementado e testado, não um planejamento à parte. Para o dia a dia de desenvolvimento
> (o que foi feito, por quê, onde encontrar no código), veja
> [`docs/progresso.md`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/docs/progresso.md) no
> repositório — esta Wiki é a versão organizada e pública desse trabalho.

## O problema

Hoje o empréstimo e locação de itens entre vizinhos de condomínio acontece de forma informal, via
grupos de WhatsApp: sem catálogo, sem histórico, sem controle de pagamento. A USAI organiza esse ciclo
inteiro — anúncio, solicitação, aprovação, pagamento, acompanhamento e devolução — dentro de um
ambiente privado por condomínio.

## Perfis de usuário

- **Morador** — anuncia, solicita e aluga itens dentro do próprio condomínio.
- **Síndico** — gerencia o link de acesso e o PIN do condomínio, acompanha as locações ativas.
- **Admin USAI** — controla o financeiro global da plataforma, aprova/rejeita saques, gerencia os
  condomínios cadastrados.

## Stack

| Camada | Tecnologia |
|---|---|
| Frontend | React + Vite + TypeScript + Tailwind CSS |
| Backend | Node.js + Express + TypeScript |
| Banco de dados | MySQL + Prisma ORM |
| Autenticação | JWT (access + refresh) + bcrypt |
| Tempo real | Socket.IO (chats e avisos de pagamento) |
| Pagamentos | Asaas (PIX, sandbox) — ver [Requisitos Funcionais](Requisitos-Funcionais#pagamentos-m3--asaas) |
| Infraestrutura | Docker + Docker Compose |
| CI/CD | GitHub Actions |
| Observabilidade | Prometheus + Grafana |
| Testes | Jest + Supertest (backend) · Vitest + Testing Library (frontend) |

## Navegue pela Wiki

- **[Requisitos Funcionais](Requisitos-Funcionais)** — o que está especificado e o que já está
  implementado, com link direto para o código.
- **[Arquitetura](Arquitetura)** — diagramas C4 (contexto e containers).
- **[Decisões Técnicas](Decisoes-Tecnicas)** — por que o projeto foi construído do jeito que foi.
- **[Deploy](Deploy)** — como rodar o projeto hoje (local) e o que falta para produção.

## Status atual

Em desenvolvimento. Backend cobre o RFC: autenticação, catálogo de itens, locações (da solicitação
até o **pagamento via Asaas/PIX**, com taxa de 10% da plataforma), mensagens em tempo real por locação, solicitação de saque (agora com **saldo
líquido calculado de verdade** — ver [Requisitos Funcionais](Requisitos-Funcionais)), painel do
síndico, painel do Admin USAI, o Mural (feed único do condomínio, estilo rede social, com moderação
do síndico) e conversas privadas efêmeras abertas a partir do Mural (7 dias) — o que falta é configurar as
credenciais reais do Asaas e o deploy em nuvem. **Frontend cobre o mesmo conjunto**, com uma **identidade visual própria**
("o mural da portaria, não o dashboard" — paleta terracota/jade sobre papel, tipografia serifada,
cantos recortados como motivo assinatura, ver [Decisões Técnicas](Decisoes-Tecnicas)): catálogo,
publicar item, solicitar locação, minhas locações, chat em tempo real, saques, Mural, conversas
privadas, uma página de **Perfil** com indicadores por papel, e os painéis de síndico e Admin USAI —
navegação baseada no papel do usuário, responsivo para mobile e desktop. O isolamento lógico entre
condomínios (RNF06) foi auditado ponta a ponta — nenhuma violação encontrada. Ver
[Requisitos Funcionais](Requisitos-Funcionais) para o detalhamento módulo a módulo.

Repositório: [github.com/gustavovieiira/TCC-USAI2.0](https://github.com/gustavovieiira/TCC-USAI2.0)
