# USAI 2.0

Plataforma web para compartilhamento e locação de itens ociosos entre moradores de condomínios
residenciais. Projeto de Portfólio (TCC), Engenharia de Software, Católica SC, 2026/2.

> Esta Wiki está sendo construída **incrementalmente, junto com o código**: cada página reflete o que
> já está implementado e testado, não um planejamento à parte. Para o dia a dia de desenvolvimento
> (o que foi feito, por quê, onde encontrar no código), veja
> [`docs/progresso.md`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/docs/progresso.md) no
> repositório, esta Wiki é a versão organizada e pública desse trabalho.

## O problema

Hoje o empréstimo e locação de itens entre vizinhos de condomínio acontece de forma informal, via
grupos de WhatsApp: sem catálogo, sem histórico, sem controle de pagamento. A USAI organiza esse ciclo
inteiro, anúncio, solicitação, aprovação, pagamento, acompanhamento e devolução, dentro de um
ambiente privado por condomínio.

## Perfis de usuário

- **Morador**: anuncia, solicita e aluga itens dentro do próprio condomínio.
- **Síndico**: contrata o plano do condomínio (pagando por PIX), recebe o acesso por e-mail, convida os
  moradores com o link e o PIN, acompanha as locações ativas e, se o condomínio combinar uma comissão com a USAI, recebe uma porcentagem de cada aluguel.
- **Admin USAI**: controla o financeiro global da plataforma, aprova/rejeita saques, gerencia os
  condomínios cadastrados, define a comissão de cada condomínio e acompanha as **vendas da plataforma** (assinaturas dos
  condomínios e o que entrou e saiu no mês, com recibos e despesas).

## Stack

| Camada | Tecnologia |
|---|---|
| Frontend | React + Vite + TypeScript + Tailwind CSS (Node 24) |
| Backend | Node.js 24 + Express + TypeScript |
| Banco de dados | MySQL + Prisma ORM |
| Autenticação | JWT (access + refresh) + bcrypt |
| Tempo real | Socket.IO (chat, notificações e avisos de pagamento) |
| E-mail | Nodemailer por SMTP; em produção, Resend (domínio `usainet.com.br` com SPF, DKIM e DMARC), acesso do síndico após o pagamento |
| Pagamentos | Asaas (PIX; sandbox no desenvolvimento, produção no ar), ver [Requisitos Funcionais](Requisitos-Funcionais#pagamentos-m3-asaas) |
| Infraestrutura | Docker + Docker Compose; produção na DigitalOcean com Caddy (HTTPS automático) |
| CI/CD | GitHub Actions |
| Observabilidade | Prometheus + Grafana (4 painéis em português) + node-exporter (servidor) + cAdvisor (contêineres) |
| Testes | Jest + Supertest (backend) · Vitest + Testing Library (frontend) |

## Navegue pela Wiki

- **[Requisitos Funcionais](Requisitos-Funcionais)**: o que está especificado e o que já está
  implementado, com link direto para o código.
- **[Arquitetura](Arquitetura)**: diagramas C4 (contexto e containers).
- **[Decisões Técnicas](Decisoes-Tecnicas)**: por que o projeto foi construído do jeito que foi.
- **[Deploy](Deploy)**: como rodar o projeto localmente e como ele está publicado em produção.
- **[Testes e Qualidade](Testes-e-Qualidade)**: cobertura de testes, esteira de CI/CD, análise estática e monitoramento.

## Status atual

Versão final do Portfólio 2026/2 (entrega em 30/11/2026), **no ar em produção**. O backend cobre o RFC e o que veio do uso real: autenticação, catálogo de itens
(com identificação do bem), locações (da solicitação até o **pagamento via Asaas/PIX** e,
agora, até a **retirada e a devolução do item com termo de responsabilidade e aceite**), o **valor do
aluguel indo para o dono, menos a taxa do PIX do Asaas**, com uma **comissão opcional por condomínio** (definida só pelo Admin, padrão 0%) repassada ao síndico, registrada num **livro-razão** com extrato detalhado (e o
Admin vê o extrato de qualquer usuário), **chat único em Conversas**, **saques em duas etapas** com
recibo, **notificações persistidas**, documentos numerados com histórico, retificações e
**verificação de integridade**, **logo oficial** configurável pelo Admin, painel do síndico, painel do
Admin USAI e o Mural. A aplicação está **no ar em https://usainet.com.br** (DigitalOcean, Docker Compose, entrega automática pelo GitHub Actions), com o Asaas de produção e o e-mail pelo Resend; ver [Deploy](Deploy). O **frontend cobre o mesmo conjunto**,
com uma **identidade visual própria**, "A Fachada": um prédio brasileiro visto à noite, em que cada janela
acesa é um vizinho com algo para emprestar (paleta petróleo, coral e açafrão; Bricolage Grotesque nos
títulos; ver [Decisões Técnicas](Decisoes-Tecnicas#identidade-visual-a-fachada)). Listas e extratos têm
**filtros com contagem**, a tela inicial tem um rodapé de suporte completo e a aplicação roda em **Node 24**. A **segurança** foi reforçada (limites de tentativas, sessões que podem ser derrubadas, política de conteúdo, uploads conferidos) e a **LGPD** entrou no produto: Termos de Uso e Política de Privacidade, aceite registrado, cópia dos dados e exclusão da conta por anonimização (ver [Decisões Técnicas](Decisoes-Tecnicas#segurança-da-informação-o-servidor-não-sobe-inseguro)). Os Termos deixam claro que a **USAI fica por fora da responsabilidade pelos itens** (quem empresta e quem aluga resolvem entre si), o aceite é pedido **uma só vez, antes de criar a conta**, e a pessoa vê no perfil a data em que aceitou. O catálogo também recebe **serviços** (eletricista, maquiadora, unha...), em formato de vitrine com conversa, e os posts do **Mural aceitam até 4 fotos**. A sessão agora **se renova sozinha**, sem pedir novo login a cada 15 minutos. O isolamento lógico entre condomínios (RNF06) foi auditado
ponta a ponta, nenhuma violação encontrada. Ver [Requisitos Funcionais](Requisitos-Funcionais) para
o detalhamento módulo a módulo.

**Modelo de negócio (SaaS).** O condomínio contrata a USAI por **plano** (pelo número de contas de
morador: de R$ 149 a R$ 799 por mês) e **período** (mensal, trimestral, semestral ou anual, com até 20%
de desconto), tudo por PIX. Só quando o Asaas confirma que o dinheiro chegou, o síndico recebe por e-mail um link (sem
prazo, até criar a senha) com o **recibo do pagamento**, e no painel pega o link e o PIN para os moradores.
Quem esquecer a senha recupera a conta por um link de 1 hora enviado por e-mail. O suporte é pelo WhatsApp e
pelo e-mail da USAI, na tela inicial, no login e dentro da plataforma. Mensalidade vencida suspende o acesso dos
moradores (o síndico continua entrando para pagar). A **tela inicial pública** explica a plataforma, a
segurança das negociações, a responsabilidade pelo material alugado e a possibilidade de o condomínio ganhar uma comissão combinada com a USAI.
Os valores são fictícios; ver [Decisões Técnicas](Decisoes-Tecnicas#preços-posicionamento-premium-e-o-plano-que-se-paga)
e [Requisitos Funcionais](Requisitos-Funcionais#planos-e-contratação-pelo-síndico-saas).

Repositório: [github.com/gustavovieiira/TCC-USAI2.0](https://github.com/gustavovieiira/TCC-USAI2.0)
