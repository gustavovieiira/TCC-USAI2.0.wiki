# Requisitos Funcionais

Esta página lista os requisitos **já implementados e testados**, com o código onde cada um vive. Ela
cresce junto com o projeto — só entra aqui o que existe e passa nos testes, não o planejamento
inteiro da RFC.

> Numeração (RF/RN) conforme a RFC original do projeto. Funcionalidades ainda sem número consolidado
> nesta Wiki aparecem descritas por nome, a numeração é ajustada conforme reconciliamos com a RFC.

## Autenticação

| Requisito | Descrição | Código |
|---|---|---|
| RF01 | Cadastro do morador através de link exclusivo do condomínio | [`auth.service.ts#cadastrarMorador`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/auth/auth.service.ts) |
| RF02 | Validação do PIN do condomínio no momento do cadastro | mesmo local — `condominio.pin !== input.pin` |
| RF03 | Login por e-mail e senha, válido para os três perfis (Morador/Síndico/Admin) | `auth.service.ts#login` |
| RN03 | O PIN é validado apenas no cadastro; não é reutilizado depois do vínculo criado | `auth.service.ts#cadastrarMorador` |
| RNF08 | Todas as rotas de itens/locações/mensagens/saques exigem token JWT válido | [`authGuard.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/common/authGuard.ts), testado em [`rotas-protegidas.test.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/tests/app/rotas-protegidas.test.ts) |

## Catálogo de itens

| Requisito | Descrição | Código |
|---|---|---|
| RF06 | Morador publica item pra locação, vinculado ao próprio condomínio | [`itens.service.ts#criar`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/itens/itens.service.ts) |
| RF07 | Dono edita ou remove o próprio item (remoção é lógica — `ativo=false` — pra preservar histórico de locações) | `itens.service.ts#atualizar` / `#remover` |
| RF08 | Catálogo lista apenas itens ativos, com filtro por categoria | `itens.service.ts#listarPorCondominio` |
| RN02 | Catálogo é escopado por condomínio — morador só vê itens do próprio condomínio | mesmo local — `where: { condominioId }` |

## Locações

| Requisito | Descrição | Código |
|---|---|---|
| RF10 | Morador solicita a locação de um item por um período | [`locacoes.service.ts#solicitar`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/locacoes/locacoes.service.ts) |
| RF11 | Valor total calculado automaticamente (`valorDiaria × dias`) | mesmo local — `calcularDias` |
| RF12 | Dono do item aprova ou rejeita a solicitação (só enquanto `PENDENTE`) | `locacoes.service.ts#aprovar` / `#rejeitar` |
| RF14 | Morador acompanha as locações como locatário e como proprietário (duas visões) | `locacoes.service.ts#listarComoLocatario` / `#listarComoProprietario` |
| RN04 | Dono do item não pode solicitar a locação do próprio item | `locacoes.service.ts#solicitar` |
| — | Bloqueio de sobreposição de datas: um item não pode ter duas locações **pagas** no mesmo período. Locação `PENDENTE`/`APROVADA` sem pagamento **não trava** o período — vários moradores podem pedir o mesmo item, e só quem paga primeiro garante (ver [Pagamentos](#pagamentos-m3--asaas)) | mesmo local — `STATUS_QUE_OCUPAM_PERIODO` (`PAGA`/`EM_ANDAMENTO`) |

**Estado atual:** a máquina de estados completa é
`PENDENTE → APROVADA → PAGA → EM_ANDAMENTO → CONCLUÍDA` (ou `CANCELADA`). Está implementado até
`PAGA`: a transição `APROVADA → PAGA` acontece quando o Asaas confirma o PIX (webhook), ver a seção
[Pagamentos](#pagamentos-m3--asaas) logo abaixo. `EM_ANDAMENTO` e `CONCLUIDA` ainda não têm
transição automática.

## Pagamentos (M3 — Asaas)

| Descrição | Código |
|---|---|
| Locatário gera o link de pagamento **PIX** de uma locação já aprovada (botão "Pagar agora" em Minhas locações, abre o Asaas em aba nova). Idempotente: se a cobrança já existe, reaproveita o link em vez de criar outra | `pagamentos.service.ts#criarCobranca` — `POST /api/locacoes/:id/pagamento` |
| Só o locatário da locação pode gerar a cobrança, e só enquanto ela está `APROVADA` | mesmo local (`ForbiddenError` / `INVALID_STATUS`) |
| O Asaas exige CPF pra criar o cliente da cobrança — o morador cadastra no próprio Perfil antes do primeiro pagamento (sem CPF, o sistema avisa em vez de falhar no Asaas) | `auth.service.ts#atualizarPerfil`, `PerfilPage.tsx` |
| Quando o Asaas confirma o PIX (eventos `PAYMENT_CONFIRMED` ou `PAYMENT_RECEIVED`), a locação vai pra `PAGA` e o `Pagamento` fica `PAGO` | `pagamentos.service.ts#confirmarPagamento` — `POST /api/webhooks/asaas` |
| No mesmo instante, toda outra locação `PENDENTE`/`APROVADA` do mesmo item com período sobreposto é **cancelada automaticamente** — quem pagou primeiro leva o item | mesmo local, dentro da mesma transação |
| Webhook protegido por token (`ASAAS_WEBHOOK_TOKEN`, header `asaas-access-token`) e idempotente: a mesma notificação entregue duas vezes não altera nada na segunda | `pagamentos.controller.ts#asaasWebhookController` |
| **Taxa da plataforma de 10%**: o locatário paga o valor cheio, o dono vê 90% como saldo sacável | `TAXA_PLATAFORMA` em `locacoes.service.ts`, aplicada em `saques.service.ts#calcularSaldo` |
| O dono recebe pelo saque manual que já existia (Admin aprova e paga fora do app) — o Asaas não faz split nem subconta | `saques.service.ts` |
| **Atualização em tempo real, sem botão de atualizar:** quem pagou vê a locação virar `Paga` e quem perdeu a corrida vê `Cancelada` na hora, pela sala pessoal do Socket.IO (evento `locacao:atualizada`) | `realtime/emitter.ts`, `useLocacaoAtualizada.ts` |

**Limitação conhecida (pagamento órfão):** se duas pessoas pagam quase no mesmo segundo, a que perde a
corrida teve o dinheiro recebido pelo Asaas mas a locação já foi cancelada. O `Pagamento` fica marcado
como `PAGO_ORFAO` e um erro é logado, para o Admin reembolsar manualmente pelo painel do Asaas — não há
estorno automático nesta versão. Ver [Decisões Técnicas](Decisoes-Tecnicas).

## Mensagens (chat da locação)

| Descrição | Código |
|---|---|
| Locatário e proprietário trocam mensagens dentro de uma locação | [`mensagens.service.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/mensagens/mensagens.service.ts) |
| Histórico via REST (`GET/POST /api/locacoes/:id/mensagens`) | `mensagens.routes.ts` |
| Envio/recebimento em tempo real via WebSocket | [`realtime/socket.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/realtime/socket.ts) |
| Só locatário e dono do item têm acesso à conversa | `mensagens.service.ts#verificarParticipante` |

## Saques

| Descrição | Código |
|---|---|
| Morador solicita saque informando valor e chave PIX — **rejeitado se passar do saldo disponível** | [`saques.service.ts#solicitar`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/saques/saques.service.ts) |
| Saldo líquido calculado dinamicamente: soma das locações pagas ao dono, menos o que já foi sacado (Aprovado) e o que está em análise (Pendente) — nunca fica negativo, recalculado dentro de uma transação a cada solicitação | `saques.service.ts#calcularSaldo` / `#solicitar` — endpoint `GET /api/saques/saldo` |
| Admin USAI lista, aprova ou rejeita solicitações (`requireRole('ADMIN')`), com nome de quem solicitou | `saques.service.ts#aprovar` / `#rejeitar` / `#listarTodas` |
| Rejeição de saque restaura o saldo automaticamente — não existe um número de saldo armazenado pra "corrigir", ele é sempre recalculado | `saques.service.ts#calcularSaldo` |
| Toda decisão do Admin é registrada em log de auditoria | `saques.service.ts#registrarAuditoria` → tabela `LogAuditoria` |

> **Nota:** o saldo é a soma das locações pagas (`PAGA`/`EM_ANDAMENTO`/`CONCLUIDA`) **já com a taxa
> da plataforma de 10% descontada** — R$ 100 de locação viram R$ 90 sacáveis. Uma locação passa a
> contar no saldo no momento em que o Asaas confirma o pagamento. Ver [Pagamentos](#pagamentos-m3--asaas)
> e [Decisões Técnicas](Decisoes-Tecnicas).

## Mural (feed único do condomínio)

> Funcionalidade sem numeração RF própria — adicionada depois da RFC original, a partir de um pedido
> direto de uso. Pensada como um feed estilo rede social (Twitter/X): um único fluxo de posts, não
> páginas separadas por tipo de conteúdo.

| Descrição | Código |
|---|---|
| Qualquer morador, síndico ou admin publica um post — tipo `AVISO` (post livre, sem status) ou `PEDIDO` (pedido de ajuda, com status `ABERTO`/`ATENDIDO`) | [`mural.service.ts#criarPost`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/mural/mural.service.ts) |
| Qualquer morador do condomínio pode comentar — **comentários são públicos**, não mensagens privadas (decisão consciente, diferente do chat de locação) | `mural.service.ts#responder` |
| Só o autor do post pode marcar um `PEDIDO` como atendido | `mural.service.ts#marcarAtendido` — `ForbiddenError` para quem não é autor ou pra posts do tipo `AVISO` |
| Autor pode excluir o próprio post; **síndico pode excluir qualquer post do próprio condomínio** (moderação) | `mural.service.ts#excluir` |
| Posts e comentários sempre escopados por `condominioId` (mesmo padrão RN02); Admin USAI (sem condomínio próprio) precisa informar explicitamente pra qual condomínio o post é | `mural.service.ts#resolverCondominioId` |

## Conversas privadas (chat efêmero a partir do Mural)

> Também sem numeração RF própria. Pedido direto de uso: "abrir um chat com a pessoa, deixar o
> chat lá por no máximo 7 dias".

| Descrição | Código |
|---|---|
| Abre (ou reaproveita) um chat 1:1 com o autor de um post ou de um comentário do Mural | [`conversas.service.ts#abrirOuContinuar`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/conversas/conversas.service.ts) |
| Busca por nome entre todos os moradores/síndico do condomínio, pra abrir uma conversa sem precisar de um post de origem | `conversas.service.ts#listarUsuariosDoCondominio` |
| Efêmero por design: expira 7 dias após a criação e é **apagado de vez** (não só ocultado) — checagem em toda operação + varredura periódica global (`server.ts`) | `conversas.service.ts#expirarAntigas` |
| Envio/recebimento em tempo real via WebSocket, no mesmo servidor do chat de locação (salas `conversa:<id>`) | [`realtime/socket.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/realtime/socket.ts) |
| Escopado por condomínio; só os dois participantes têm acesso | `conversas.service.ts#buscarEVerificarOuFalhar` |
| Notificação chega mesmo numa conversa recém-criada: todo socket entra numa sala pessoal (`usuario:<id>`) ao conectar, e o envio transmite pra essa sala além da sala da conversa — sem isso, quem recebe a primeira mensagem de um chat novo só via o aviso depois de recarregar a página | `realtime/socket.ts`, `conversas.service.ts#buscarOutroParticipanteId` |

## Painel do síndico

| Descrição | Código |
|---|---|
| Síndico lista os moradores vinculados ao próprio condomínio | [`sindico.service.ts#listarMoradores`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/sindico/sindico.service.ts) |
| Síndico acompanha as locações ativas do condomínio | `sindico.service.ts#listarLocacoesAtivas` |
| Síndico gerencia o PIN de acesso do condomínio | `sindico.service.ts#atualizarPin` |
| Síndico remove um morador quando precisar — remoção lógica (`User.ativo=false`), preserva itens/locações/mensagens já existentes e bloqueia login futuro | `sindico.service.ts#removerMorador` |
| Acesso restrito ao papel `SINDICO` | `sindico.routes.ts` — `requireRole('SINDICO')` |

## Painel do Admin USAI

| Descrição | Código |
|---|---|
| Admin cadastra novos condomínios na plataforma (nome, link de acesso, PIN) | [`admin.service.ts#criarCondominio`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/admin/admin.service.ts) |
| Admin lista e ativa/desativa condomínios cadastrados | `admin.service.ts#listarCondominios` / `#atualizarCondominio` |
| Admin cria a conta de síndico de um condomínio (não há autocadastro para esse papel) | `admin.service.ts#criarSindico` |
| Financeiro global: totais de saques por status (pendente/aprovado/rejeitado) + condomínios ativos | `admin.service.ts#resumoFinanceiro` |
| Acesso restrito ao papel `ADMIN` | `admin.routes.ts` — `requireRole('ADMIN')` |

## Frontend

| Tela | Descrição | Código |
|---|---|---|
| Catálogo | Grid responsivo, busca por texto e filtro por categoria | [`CatalogoPage.tsx`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/frontend/src/pages/CatalogoPage.tsx) |
| Publicar item | Formulário de criação com upload de foto de verdade (JPEG/PNG/WebP, disco local via Multer) | `PublicarItemPage.tsx`, `apps/backend/src/modules/itens/upload.middleware.ts` |
| Detalhe do item | Solicitar locação com cálculo de diárias/valor em tempo real; esconde o formulário se o usuário logado for o dono (RN04 refletida na UI) | `ItemDetalhePage.tsx` |
| Minhas locações | Abas "Como locatário"/"Recebidas"; aprovar/rejeitar em locações pendentes; link para o chat de cada locação | `MinhasLocacoesPage.tsx` |
| Chat da locação | Histórico via REST + envio/recebimento em tempo real via WebSocket (Socket.IO) | `MensagensLocacaoPage.tsx`, `lib/socket.ts` |
| Saques (morador) | Solicitar saque (valor + chave PIX) e ver histórico próprio com status/motivo | `SaquesPage.tsx` |
| Mural | Feed único estilo rede social — composer "o que está acontecendo?" (toggle Post/Preciso de ajuda), avatar, selo de papel (Síndico/Admin), tempo relativo, comentários públicos, "marcar como atendido" e exclusão (autor ou síndico) | `MuralPage.tsx`, `PostDetalhePage.tsx`, `features/mural/PostCard.tsx` |
| Conversas | Chat privado 1:1 aberto a partir do Mural (`ConversarButton` no post ou no comentário) ou por busca direta por nome; lista "Minhas conversas" com prévia e prazo de expiração; chat em tempo real via WebSocket | `MinhasConversasPage.tsx`, `ConversaPage.tsx`, `features/conversas/` |
| Painel do síndico | Dados do condomínio (link, PIN editável), moradores e locações ativas | `SindicoPage.tsx` |
| Painel do Admin USAI | Abas Financeiro (resumo + aprovar/rejeitar saques, com nome do solicitante), Condomínios (cadastrar/ativar), Síndicos (criar conta) | `AdminPage.tsx` |
| Perfil | Dados da conta (nome, e-mail, apartamento, papel), edição do próprio nome/apartamento/CPF, e um dashboard de indicadores por papel — saldo/itens/locações pro morador, moradores/locações ativas pro síndico, condomínios/saques pendentes pro admin. Acessado pelo chip no header; "Sair" mora aqui, não solto no header | `PerfilPage.tsx`, `AuthService.atualizarPerfil` |

Navegação (`components/layout/AppShell.tsx`) é **baseada no papel do usuário** — cada um vê só as
telas do próprio papel (`RoleRoute` redireciona se não bate), mais `/perfil`, comum a todos. O
**Mural é a página inicial** de morador e síndico — `homeRouteFor(papel)` (`lib/authStorage.ts`)
resolve pra onde vai o login, o clique no logo "USAI" e o fallback do `RoleRoute` (Admin USAI, que
ainda não acessa o Mural, cai no próprio painel). Layout responsivo: nav superior no desktop, barra
de navegação inferior fixa no mobile. Identidade visual própria — ver
[Decisões Técnicas](Decisoes-Tecnicas). 116 testes (Vitest + Testing Library), cobertura ~84%
(meta do playbook: 25%).

## Pendente

- **Credenciais reais do Asaas** — `ASAAS_API_KEY` e `ASAAS_WEBHOOK_TOKEN` de uma conta sandbox. Sem
  elas, "Pagar agora" retorna erro; a confirmação de pagamento foi validada via webhook simulado.
- **Deploy em nuvem pública** — ver [Deploy](Deploy).
