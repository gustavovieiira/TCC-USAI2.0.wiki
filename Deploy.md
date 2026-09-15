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

## Pendente: ambiente produtivo em nuvem

O playbook do Portfólio exige a aplicação hospedada em um provedor de nuvem real com controle sobre a
infraestrutura (AWS, GCP, Azure, Hostinger, servidor institucional) — **Vercel, Netlify e Render estão
proibidos**, mesmo com backend próprio. Esse deploy ainda não foi feito; é um dos itens pendentes antes
do prazo de 30/11/2026.

Plano (a confirmar): build das imagens Docker já existentes
(`apps/backend/Dockerfile`, `apps/frontend/Dockerfile`) publicadas via o pipeline de CI/CD
(`.github/workflows/ci.yml`), rodando num VPS/instância de nuvem com MySQL gerenciado ou em container
próprio, atrás de HTTPS.
