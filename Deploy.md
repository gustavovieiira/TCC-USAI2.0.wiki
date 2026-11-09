# Deploy

## Hoje: ambiente local via Docker Compose

Pré-requisitos: Node.js 24+ (o repositório traz um `.nvmrc`), Docker e Docker Compose.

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

O seed cria um condomínio de teste (`residencial-jardim-europa`, PIN `1234`), acesse
`/cadastro?condominio=residencial-jardim-europa` no frontend pra testar o cadastro.

> **Chave do Asaas no `.env`:** a chave começa com `$` (`$aact_...`) e precisa ficar entre **aspas simples**:
> `ASAAS_API_KEY='$aact_...'`. Sem as aspas, o `docker compose` lê o `$` como variável e a chave chega vazia
> no contêiner. O `apps/backend/.env.example` já traz o aviso.

> Se a porta 3306 já estiver em uso na sua máquina por outro serviço MySQL, use um
> `docker-compose.override.yml` local (gitignorado) remapeando a porta do serviço `mysql`, não é
> necessário mexer no `docker-compose.yml` do repositório.

## Imagens Docker

As duas imagens (`apps/backend/Dockerfile` e `apps/frontend/Dockerfile`) usam `node:24-alpine`; o frontend é
servido pelo nginx. Dois cuidados do backend, descobertos ao subir a imagem de produção de verdade pela
primeira vez:

- o estágio final copia o `node_modules` do estágio de **build**, onde o `prisma generate` rodou; copiar de
  outro estágio deixava o cliente do Prisma sem ser gerado e o contêiner não iniciava;
- a imagem instala o `openssl`, que o Prisma precisa no Alpine para escolher o motor certo.

Em redes corporativas com inspeção de HTTPS, o `npm ci` dentro do `docker build` pode falhar com
`SELF_SIGNED_CERT_IN_CHAIN` (o certificado do proxy não é conhecido pelo contêiner). É um limite do ambiente de
rede, não do projeto; o CI do GitHub e redes sem esse proxy não são afetados.

## Segurança da imagem e da esteira

- O backend roda como o usuário `node` (não root). A pasta `uploads/` é dele, e o volume persistente montado nela
  precisa permitir escrita por esse usuário.
- O front usa o nginx com a política de segurança de conteúdo (`nginx.conf.template`): ao subir o contêiner, o nginx
  troca `API_ORIGIN` e `API_WS_ORIGIN` no modelo. Na hora de publicar, confira os cabeçalhos com
  `curl -I https://seu-dominio` (deve haver `Content-Security-Policy`, `X-Frame-Options` e `X-Content-Type-Options`).
- O CI roda `npm audit` das dependências de produção e o Dependabot abre PRs semanais de atualização.
- As imagens não puderam ser construídas na rede em que o projeto foi desenvolvido (o proxy do Docker interrompia o
  `npm ci` com erros de TLS); valide o `docker build` no primeiro deploy.

## Observabilidade (Prometheus + Grafana)

```bash
docker compose up -d prometheus grafana
```

- Prometheus: http://localhost:9090, já vem configurado (`infra/prometheus.yml`) apontando pro
  backend (`backend:3000`, o nome do serviço Docker).
- Grafana: http://localhost:3001 (login padrão `admin`/`admin`), o datasource do Prometheus e o
  dashboard "USAI Backend, Visão Geral" já vêm provisionados automaticamente (arquivos em
  `infra/grafana/`), sem precisar configurar nada na UI.

> **Atenção:** o alvo `backend:3000` do Prometheus só existe quando o backend também roda como
> container Docker (`docker compose up -d` incluindo o serviço `backend`). Se você estiver rodando o
> backend localmente via `npm run dev` (fluxo descrito acima), o Prometheus não vai conseguir raspar
> as métricas, é uma lacuna conhecida, ainda sem solução definitiva (ver `docs/progresso.md`).

## Pendente: ambiente produtivo em nuvem

O playbook do Portfólio exige a aplicação hospedada em um provedor de nuvem real com controle sobre a
infraestrutura (AWS, GCP, Azure, Hostinger, servidor institucional), **Vercel, Netlify e Render estão
proibidos**, mesmo com backend próprio. Esse deploy ainda não foi feito; é um dos itens pendentes antes
do prazo de 30/11/2026.

Plano (a confirmar): build das imagens Docker já existentes
(`apps/backend/Dockerfile`, `apps/frontend/Dockerfile`) publicadas via o pipeline de CI/CD
(`.github/workflows/ci.yml`), rodando num VPS/instância de nuvem com MySQL gerenciado ou em container
próprio, atrás de HTTPS.

**Variáveis de ambiente do dia do deploy:**

| Variável | Para quê |
|---|---|
| `CORS_ORIGINS` | URL(s) do front (separadas por vírgula). **Obrigatória em produção**: sem ela o servidor não sobe (o front publicado não conseguiria chamar a API nem o WebSocket) |
| `TRUST_PROXY` | **Quantos proxies** (nginx, balanceador) ficam entre a internet e a API, como número (ex.: `1`). Nunca use `true`. Sem isso os limites de tentativas de login e de PIN valem para todo mundo junto, ou o IP pode ser forjado |
| `API_ORIGIN`, `API_WS_ORIGIN` | Variáveis do **contêiner do front** (nginx): a origem da API (`https://api.seudominio.com.br`) e a do WebSocket (`wss://api.seudominio.com.br`), usadas na política de segurança de conteúdo. Sem elas valem os endereços locais |
| `ASAAS_API_KEY`, `ASAAS_BASE_URL`, `ASAAS_WEBHOOK_TOKEN` | Integração de pagamento; o webhook só pode ser registrado no Asaas depois que a URL pública existir. Com a chave ligada, o token do webhook é **obrigatório em produção** |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | **Obrigatórios em produção**: dois valores diferentes, aleatórios, com 32 caracteres ou mais (sem eles o servidor não sobe). Gere cada um com `node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"` |
| `DATABASE_URL`, `UPLOADS_DIR` | Banco e pasta de uploads |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`, `MAIL_REPLY_TO` | Envio do e-mail de acesso do síndico e do "esqueci minha senha". **Sem `SMTP_HOST` o e-mail não sai**: o conteúdo (com o link) vai só para o log do servidor. Funciona com Gmail (senha de app), Outlook ou o SMTP da instituição; em produção prefira um domínio próprio com SPF, DKIM e DMARC, ou o e-mail cai no spam. `MAIL_REPLY_TO` é opcional (endereço que recebe as respostas) |
| `APP_URL` | Endereço público do front, usado nos links dos e-mails (ex.: `https://usai.exemplo.com`) |
| `PLANO_TESTE_ATIVO` | Deixe `false`. Só ligue durante o teste do Asaas em produção (ver abaixo) |

Depois do deploy: revisar os **termos de responsabilidade** (aba Termos do Admin) e enviar a **logo
oficial** (aba Identidade), enquanto isso valem os textos modelo e a marca padrão.

**Atenção pro dia do deploy:** o upload de fotos de item (`POST /api/itens/upload-imagem`) grava em
disco local (`apps/backend/uploads/`, configurável via env `UPLOADS_DIR`), precisa de um **volume
persistente** montado nesse caminho, senão as fotos somem a cada novo deploy/restart do container.
O mesmo vale pras **fotos do Mural** (`uploads/mural/`) e pra **logo oficial** (`uploads/marca/`).

**Antes de abrir para o público:**

- Os limitadores (contratação, login, PIN) são **em memória** e valem para uma instância só. Atrás de proxy ou
  balanceador defina `TRUST_PROXY` com o número de proxies, senão todos os visitantes aparecem com o mesmo IP.
- Servir tudo por **HTTPS** (o certificado fica no proxy ou balanceador). A API só envia o cabeçalho HSTS quando a
  requisição chega por HTTPS, o que depende do `TRUST_PROXY` correto.
- **Não publicar** a porta do `/metrics` nem a do Prometheus e do Grafana na internet: o `/metrics` só responde para
  a rede interna, e o Grafana ainda traz o login padrão `admin`/`admin` (troque a senha).
- Backups do banco e do volume de uploads, e um plano de resposta a incidentes (a Política de Privacidade promete
  avisar as pessoas e a ANPD se houver um incidente que cause dano).
- Rodar `npx prisma migrate deploy` (as migrações de assinatura e de períodos criam `assinaturas`,
  `cobrancas_assinatura` e `tokens_acesso`; as seguintes tornam o link de acesso sem prazo e adicionam o
  tipo do link, usado pelo "esqueci minha senha").
- Conferir o e-mail antes de abrir: `npm run smtp:testar --workspace=apps/backend -- voce@exemplo.com` valida a conexão e o login
  do SMTP e envia um e-mail de teste, e `npm run email:previa --workspace=apps/backend` gera uma prévia do e-mail de acesso.
- O build do backend (`npm run build`) roda `tsc` e `tsc-alias`; sem o segundo passo o `node dist/server.js`
  não encontra os módulos importados com `@/`. Vale rodar o servidor compilado uma vez antes do deploy.
- A senha de app do Gmail usada nos testes não deve ir para produção: **revogue-a e crie outra** (ou use o SMTP
  do domínio próprio).
- A página da fatura do Asaas mostra o nome do titular da conta. Se isso não for desejado, o ideal é uma
  conta Asaas com CNPJ.

## Testar o Asaas em produção (plano de teste de R$ 5,00)

O Asaas **recusa cobranças abaixo de R$ 5,00** (por isso o plano de teste custa R$ 5,00, e não R$ 2,00).
Para validar a conta de produção gastando o mínimo:

1. No ambiente de produção, configure `ASAAS_API_KEY` e `ASAAS_BASE_URL` de produção e registre o webhook
   do Asaas apontando para `https://<seu-dominio>/api/webhooks/asaas`, com o mesmo `ASAAS_WEBHOOK_TOKEN`.
2. Configure o SMTP e o `APP_URL` (o e-mail de acesso depende deles).
3. Ligue `PLANO_TESTE_ATIVO=true` e reinicie o backend: o card **Plano de teste** aparece abaixo dos planos.
4. Contrate o plano de teste, pague o PIX de R$ 5,00 e confira: status vira "ativa", o e-mail chega e o link
   cria a senha.
5. **Desligue `PLANO_TESTE_ATIVO` e reinicie.** Se ficasse ligado, qualquer visitante poderia contratar um
   condomínio por R$ 5. Assinaturas já criadas no plano de teste continuam funcionando.

Se a rede oscilar, o cliente do Asaas tenta de novo (até 3 vezes) apenas quando o pedido comprovadamente
não chegou; cada falha vai para o log com o código do erro (`ENOTFOUND`, `UND_ERR_CONNECT_TIMEOUT`...).
