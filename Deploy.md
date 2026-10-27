# Deploy

## Hoje: ambiente local via Docker Compose

Pré-requisitos: Node.js 20+, Docker e Docker Compose.

```bash
git clone https://github.com/gustavovieiira/TCC-USAI2.0.git
cd TCC-USAI2.0
npm install
cp apps/backend/.env.example apps/backend/.env
cp apps/frontend/.env.example apps/frontend/.env

docker compose up -d mysql
npm run prisma:generate --workspace=apps/backend
npx prisma migrate deploy --schema apps/backend/prisma/schema.prisma
npm run prisma:seed --workspace=apps/backend

npm run dev:backend    # API em http://localhost:3000
npm run dev:frontend   # SPA em http://localhost:5173
```

O seed cria um condomínio de teste (`residencial-jardim-europa`, PIN `1234`) — acesse
`/cadastro?condominio=residencial-jardim-europa` no frontend pra testar o cadastro.

> Se a porta 3306 já estiver em uso na sua máquina por outro serviço MySQL, use um
> `docker-compose.override.yml` local (gitignorado) remapeando a porta do serviço `mysql` — não é
> necessário mexer no `docker-compose.yml` do repositório.

## Observabilidade (Prometheus + Grafana)

```bash
docker compose up -d prometheus grafana
```

- Prometheus: http://localhost:9090 — já vem configurado (`infra/prometheus.yml`) apontando pro
  backend (`backend:3000`, o nome do serviço Docker).
- Grafana: http://localhost:3001 (login padrão `admin`/`admin`) — o datasource do Prometheus e o
  dashboard "USAI Backend — Visão Geral" já vêm provisionados automaticamente (arquivos em
  `infra/grafana/`), sem precisar configurar nada na UI.

> **Atenção:** o alvo `backend:3000` do Prometheus só existe quando o backend também roda como
> container Docker (`docker compose up -d` incluindo o serviço `backend`). Se você estiver rodando o
> backend localmente via `npm run dev` (fluxo descrito acima), o Prometheus não vai conseguir raspar
> as métricas — é uma lacuna conhecida, ainda sem solução definitiva (ver `docs/progresso.md`).

## Pendente: ambiente produtivo em nuvem

O playbook do Portfólio exige a aplicação hospedada em um provedor de nuvem real com controle sobre a
infraestrutura (AWS, GCP, Azure, Hostinger, servidor institucional) — **Vercel, Netlify e Render estão
proibidos**, mesmo com backend próprio. Esse deploy ainda não foi feito; é um dos itens pendentes antes
do prazo de 30/11/2026.

Plano (a confirmar): build das imagens Docker já existentes
(`apps/backend/Dockerfile`, `apps/frontend/Dockerfile`) publicadas via o pipeline de CI/CD
(`.github/workflows/ci.yml`), rodando num VPS/instância de nuvem com MySQL gerenciado ou em container
próprio, atrás de HTTPS.

**Variáveis de ambiente do dia do deploy:**

| Variável | Para quê |
|---|---|
| `CORS_ORIGINS` | URL(s) do front (separadas por vírgula). **Sem ela só o front local é aceito** e o front publicado não consegue chamar a API nem o WebSocket |
| `ASAAS_API_KEY`, `ASAAS_BASE_URL`, `ASAAS_WEBHOOK_TOKEN` | Integração de pagamento; o webhook só pode ser registrado no Asaas depois que a URL pública existir |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `DATABASE_URL`, `UPLOADS_DIR` | Autenticação, banco e pasta de uploads |

Depois do deploy: revisar os **termos de responsabilidade** (aba Termos do Admin) e enviar a **logo
oficial** (aba Identidade) — enquanto isso valem os textos modelo e a marca padrão.

**Atenção pro dia do deploy:** o upload de fotos de item (`POST /api/itens/upload-imagem`) grava em
disco local (`apps/backend/uploads/`, configurável via env `UPLOADS_DIR`) — precisa de um **volume
persistente** montado nesse caminho, senão as fotos somem a cada novo deploy/restart do container.
O mesmo vale pra **logo oficial** (`uploads/marca/`).
