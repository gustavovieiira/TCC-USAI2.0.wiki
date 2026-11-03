# Arquitetura

Diagramas C4 — as mesmas 3 figuras da RFC (Seção 5.1, Figuras 27-29), não uma versão redesenhada.
Cópia idêntica também em [`docs/architecture/`](https://github.com/gustavovieiira/TCC-USAI2.0/tree/main/docs/architecture)
no repositório principal.

## Nível 1 — Contexto

Quem usa a USAI e com quais sistemas externos ela conversa.

![Diagrama C4 — Nível 1: Diagrama de Contexto](img/c4-contexto.png)

*Figura 27: Diagrama C4 — Nível 1: Diagrama de Contexto*

## Nível 2 — Containers

Como a USAI é dividida por dentro: frontend, backend, banco de dados e a integração externa com o
Asaas.

![Diagrama C4 — Nível 2: Diagrama de Containers](img/c4-containers.png)

*Figura 28: Diagrama C4 — Nível 2: Diagrama de Containers*

## Nível 3 — Componentes

Os componentes internos do Backend API e como se relacionam.

![Diagrama C4 — Nível 3: Diagrama de Componentes](img/c4-componentes.png)

*Figura 29: Diagrama C4 — Nível 3: Diagrama de Componentes*

> **Nota:** este é o modelo original da RFC. O código atual organiza as mesmas responsabilidades em
> módulos por domínio (`auth`, `itens`, `locacoes`, `saques`, `sindico`, `admin`) mais `mural`,
> `conversas` (que absorveu o antigo módulo `mensagens`), `pagamentos`, `notificacoes`, `lancamentos`
> (livro-razão), `movimentacoes` (retirada/devolução, termos e aceite), `configuracao` (logo e identidade) e `assinaturas` (planos, contratação e cobrança do condomínio), adicionados
> depois da RFC — sem correspondência direta nesta figura. Ver
> [Requisitos Funcionais](Requisitos-Funcionais) para o mapeamento módulo a módulo com o código.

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
middleware central de tratamento de erro, guarda de autenticação JWT + RBAC (`authGuard`/`requireRole`), envio de e-mail (`mailer`), limitador de requisições por IP (`rateLimit`), validação de CPF/CNPJ (`documento`) e o valor mínimo de cobrança (`valores`).

Módulos implementados até agora: `auth`, `itens`, `locacoes`, `pagamentos`, `saques`, `sindico`,
`admin`, `mural`, `conversas`, `notificacoes`, `lancamentos`, `movimentacoes`, `configuracao` e `assinaturas` (os oito
últimos sem numeração própria na RFC original — ver [Requisitos Funcionais](Requisitos-Funcionais)). O chat da locação vive em
`conversas` (antes era o módulo `mensagens`). Mais detalhes de cada um em
[Requisitos Funcionais](Requisitos-Funcionais).
