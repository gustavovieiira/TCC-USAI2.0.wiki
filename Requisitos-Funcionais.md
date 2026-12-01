# Requisitos Funcionais

Esta página lista os requisitos **já implementados e testados**, com o código onde cada um vive. Ela
cresce junto com o projeto, só entra aqui o que existe e passa nos testes, não o planejamento
inteiro da RFC.

> Numeração (RF/RN) conforme a RFC original do projeto. Funcionalidades ainda sem número consolidado
> nesta Wiki aparecem descritas por nome, a numeração é ajustada conforme reconciliamos com a RFC.

## Autenticação

| Requisito | Descrição | Código |
|---|---|---|
| RF01 | Cadastro do morador através de link exclusivo do condomínio | [`auth.service.ts#cadastrarMorador`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/auth/auth.service.ts) |
| RF02 | Validação do PIN do condomínio no momento do cadastro | mesmo local, `condominio.pin !== input.pin` |
| RF03 | Login por e-mail e senha, válido para os três perfis (Morador/Síndico/Admin) | `auth.service.ts#login` |
| RN03 | O PIN é validado apenas no cadastro; não é reutilizado depois do vínculo criado | `auth.service.ts#cadastrarMorador` |
| RNF08 | Todas as rotas de itens/locações/conversas/saques/notificações exigem token JWT válido | [`authGuard.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/common/authGuard.ts), testado em [`rotas-protegidas.test.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/tests/app/rotas-protegidas.test.ts) |

## Catálogo de itens

| Requisito | Descrição | Código |
|---|---|---|
| RF06 | Morador publica item pra locação, vinculado ao próprio condomínio | [`itens.service.ts#criar`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/itens/itens.service.ts) |
| Extra | **Identificação do bem** (todos opcionais, o que o dono souber informar): fabricante, modelo, número de série e lista de acessórios que acompanham. Aparece no detalhe do item e no documento de retirada/devolução; item sem esses dados continua válido | `itens.schemas.ts`, `Item` em `schema.prisma`, `PublicarItemPage.tsx` |
| RF07 | Dono edita ou remove o próprio item (remoção é lógica, `ativo=false`, pra preservar histórico de locações) | `itens.service.ts#atualizar` / `#remover` |
| Extra | **Diária mínima de R$ 5,00** ao publicar ou editar um item: é o menor valor que o Asaas aceita numa cobrança, e como toda locação tem ao menos 1 dia, o total sempre pode ser cobrado por PIX. O pedido de locação e a geração da cobrança também recusam total abaixo do mínimo (protege itens antigos com diária menor) | `common/valores.ts`, `itens.schemas.ts`, `locacoes.service.ts`, `pagamentos.service.ts`, `features/itens/valores.ts` |
| Extra | **Catálogo de serviços** (vitrine + conversa): o morador anuncia um serviço que presta (eletricista, maquiagem, unha, aulas...) cobrando **por hora** ou **por serviço** (preço fechado). Não há pedido, PIX nem taxa: quem se interessa conversa com quem presta pelo chat e combina data e pagamento por fora, e a USAI fica fora (item 5.7 dos Termos). Serviço não tem o piso de R$ 5,00 (o piso existe por causa do PIX) e não tem a identificação do bem. Pedir a locação de um serviço devolve 400 `SERVICO_NAO_ALUGAVEL`. O anúncio mostra quem presta (nome e apartamento) e o catálogo aceita `?tipo=SERVICO` | `itens.tipo` (`ITEM`/`SERVICO`) e `itens.unidadeCobranca` (`DIA`/`HORA`/`SERVICO`) em `schema.prisma`, `itens.schemas.ts`, `itens.service.ts`, `locacoes.service.ts` |
| RF08 | Catálogo lista apenas itens ativos, com filtro por categoria e por tipo (itens ou serviços) | `itens.service.ts#listarPorCondominio` |
| RN02 | Catálogo é escopado por condomínio, morador só vê itens do próprio condomínio | mesmo local, `where: { condominioId }` |

## Locações

| Requisito | Descrição | Código |
|---|---|---|
| RF10 | Morador solicita a locação de um item por um período | [`locacoes.service.ts#solicitar`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/locacoes/locacoes.service.ts) |
| Extra | **Finalidade do uso**: o locatário pode informar, no pedido, pra que vai usar o item (até 500 caracteres), o dono vê no cartão da locação e o texto vai pro documento de retirada | `locacoes.schemas.ts`, `Locacao.finalidade` |
| RF11 | Valor total calculado automaticamente (`valorDiaria × dias`) | mesmo local, `calcularDias` |
| RF12 | Dono do item aprova ou rejeita a solicitação (só enquanto `PENDENTE`) | `locacoes.service.ts#aprovar` / `#rejeitar` |
| RF14 | Morador acompanha as locações como locatário e como proprietário (duas visões) | `locacoes.service.ts#listarComoLocatario` / `#listarComoProprietario` |
| RN04 | Dono do item não pode solicitar a locação do próprio item | `locacoes.service.ts#solicitar` |
| Extra | Bloqueio de sobreposição de datas: um item não pode ter duas locações **pagas** no mesmo período. Locação `PENDENTE`/`APROVADA` sem pagamento **não trava** o período, vários moradores podem pedir o mesmo item, e só quem paga primeiro garante (ver [Pagamentos](#pagamentos-m3-asaas)) | mesmo local, `STATUS_QUE_OCUPAM_PERIODO` (`PAGA`/`EM_ANDAMENTO`) |

**Estado atual:** a máquina de estados está completa:
`PENDENTE → APROVADA → PAGA → EM_ANDAMENTO → CONCLUIDA` (ou `CANCELADA`). `APROVADA → PAGA` acontece
quando o Asaas confirma o PIX (ver [Pagamentos](#pagamentos-m3-asaas)); `PAGA → EM_ANDAMENTO` quando
o locatário aceita o termo de **retirada** do item, e `EM_ANDAMENTO → CONCLUIDA` quando o dono aceita
o termo de **devolução** (ver [Retirada e devolução](#retirada-e-devolução-termo-de-responsabilidade-e-aceite)).

## Pagamentos (M3: Asaas)

| Descrição | Código |
|---|---|
| Locatário gera o link de pagamento **PIX** de uma locação já aprovada (botão "Pagar agora" em Minhas locações, abre o Asaas em aba nova). Idempotente: se a cobrança já existe, reaproveita o link em vez de criar outra | `pagamentos.service.ts#criarCobranca`, `POST /api/locacoes/:id/pagamento` |
| Só o locatário da locação pode gerar a cobrança, e só enquanto ela está `APROVADA` | mesmo local (`ForbiddenError` / `INVALID_STATUS`) |
| O Asaas exige CPF pra criar o cliente da cobrança, o morador cadastra no próprio Perfil antes do primeiro pagamento (sem CPF, o sistema avisa em vez de falhar no Asaas) | `auth.service.ts#atualizarPerfil`, `PerfilPage.tsx` |
| Quando o Asaas confirma o PIX (eventos `PAYMENT_CONFIRMED` ou `PAYMENT_RECEIVED`), a locação vai pra `PAGA` e o `Pagamento` fica `PAGO` | `pagamentos.service.ts#confirmarPagamento`, `POST /api/webhooks/asaas` |
| No mesmo instante, toda outra locação `PENDENTE`/`APROVADA` do mesmo item com período sobreposto é **cancelada automaticamente**: quem pagou primeiro leva o item | mesmo local, dentro da mesma transação |
| Webhook protegido por token (`ASAAS_WEBHOOK_TOKEN`, header `asaas-access-token`) e idempotente: a mesma notificação entregue duas vezes não altera nada na segunda | `pagamentos.controller.ts#asaasWebhookController` |
| **Sem taxa fixa da plataforma**: o locatário paga o valor cheio e o dono recebe o valor pago **menos a taxa do Asaas** (R$ 100,00 pagos deixam R$ 98,01 para o dono; um PIX de R$ 5,00 deixa R$ 3,01). A taxa não é um número no código: ao confirmar o pagamento o backend consulta a cobrança no Asaas e usa `value - netValue`. Se o Asaas não responder, o aluguel confirma mesmo assim, com taxa 0 e um aviso no log. **Comissão do condomínio opcional**: o Admin define um percentual por condomínio (0 a 100). **Todo condomínio nasce com 0%**, inclusive os criados pela contratação do síndico, e o percentual só muda depois, quando o Admin o negocia com o síndico: **a taxa do Asaas sempre é descontada, a comissão só existe depois de combinada**. Quando maior que 0, vale sobre o valor pago, sai da parte do dono e vai para o(s) síndico(s) (ver [Taxa do condomínio e livro-razão](#taxa-do-condomínio-e-livro-razão)). `taxa do Asaas + comissão + líquido = valor pago`, sempre, e o líquido nunca fica negativo. Tudo fica **gravado na locação** quando o pagamento confirma (`taxaAsaas`, `taxaPlataforma`, `valorLiquido`), então o histórico não muda se o percentual mudar depois | `calcularRepasse` em `locacoes.service.ts`, `pagamentos.service.ts#confirmarPagamento`, `condominios.percentualComissao` |
| O dono (e o síndico, com a comissão) recebe pelo saque manual: o Admin aprova, transfere o PIX por fora e marca como pago no painel, o Asaas não faz split nem subconta | `saques.service.ts`, ver [Saques](#saques) |
| **Conferência periódica (rede de segurança do webhook):** a cada 30 s o backend consulta no Asaas as cobranças pendentes das últimas 2 semanas e confirma as já pagas. Idempotente com o webhook, se os dois chegarem, só o primeiro tem efeito. Só liga quando `ASAAS_API_KEY` está configurada | `pagamentos.service.ts#conferirPendentes`, `asaas.client.ts#buscarCobranca`, intervalo em `server.ts` |
| Na mesma transação que passa a locação para `PAGA`, o pagamento grava no **livro-razão** o que entrou em cada conta (dono, síndicos ou USAI, registro do locatário); se gravar falhar, a locação não vira `PAGA` | `lancamentos.service.ts#registrarPagamentoConfirmado` |
| Cada ponto do fluxo gera [notificação](#notificações): pagamento confirmado (locatário e dono), locação cancelada por outro pagamento, reembolso pendente (locatário e Admin) | `pagamentos.service.ts` |
| **Atualização em tempo real, sem botão de atualizar:** quem pagou vê a locação virar `Paga` e quem perdeu a corrida vê `Cancelada` na hora, pela sala pessoal do Socket.IO (evento `locacao:atualizada`) | `realtime/emitter.ts`, `useLocacaoAtualizada.ts` |

**Limitação conhecida (pagamento órfão):** se duas pessoas pagam quase no mesmo segundo, a que perde a
corrida teve o dinheiro recebido pelo Asaas mas a locação já foi cancelada. O `Pagamento` fica marcado
como `PAGO_ORFAO` e um erro é logado, para o Admin reembolsar manualmente pelo painel do Asaas, não há
estorno automático nesta versão. Ver [Decisões Técnicas](Decisoes-Tecnicas).

## Conversas (chat da locação e do Mural, num só lugar)

> O chat da locação deixou de ser um módulo à parte: hoje é uma `ConversaPrivada` ligada à locação
> (`locacaoId`), e aparece na mesma página de Conversas das conversas abertas pelo Mural.

| Descrição | Código |
|---|---|
| Locatário e dono do item trocam mensagens sobre a locação: o botão **Mensagens** em Minhas locações abre (criando na primeira vez) o chat da locação na página de Conversas. Uma conversa por locação (`locacaoId` único, `upsert` evita duplicar se os dois clicarem juntos) | [`conversas.service.ts#abrirPorLocacao`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/conversas/conversas.service.ts), `POST /api/conversas/locacao/:locacaoId` |
| Só quem participa da locação (e só dentro do próprio condomínio) acessa; Admin (sem condomínio) recebe 403 | mesmo local |
| O chat da locação **não expira** (dura enquanto a locação existe); a conversa aberta pelo Mural continua expirando em 7 dias | `expiraEm` opcional em `ConversaPrivada` |
| Lista única "Conversas": locações e Mural juntos, a mais recente primeiro, cada uma com a legenda do tipo ("Locação · Projetor" ou "expira em X dias") | `conversas.service.ts#listarMinhas`, `MinhasConversasPage.tsx` |
| **Não lidas gravadas no servidor** (`participanteALidoEm`/`participanteBLidoEm`): contador por conversa e bolinha do menu sobrevivem a recarregar a página e a trocar de aparelho. Abrir a conversa (ou receber mensagem com ela aberta) marca como lida; quem envia já fica lido até ali | `conversas.service.ts#marcarComoLida` / `#contarNaoLidas`, `POST /api/conversas/:id/lida`, `GET /api/conversas/nao-lidas` |
| Envio/recebimento em tempo real via WebSocket, uma sala por conversa (`conversa:<id>`) + sala pessoal por usuário | [`realtime/socket.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/realtime/socket.ts) |
| A migration converteu o histórico do chat antigo: uma conversa por locação que tinha mensagens, com os mesmos ids e datas | `prisma/migrations/*_chat_unificado` |

## Saques

O saque tem **duas etapas do Admin**: decidir (aprovar/rejeitar) e depois confirmar que o PIX foi
transferido. Estados: `PENDENTE → APROVADO | REJEITADO`, e `APROVADO → PAGO`.

| Descrição | Código |
|---|---|
| Morador solicita saque informando valor e chave PIX, **rejeitado se passar do saldo disponível** | [`saques.service.ts#solicitar`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/saques/saques.service.ts) |
| Saldo: soma dos lançamentos do livro-razão que afetam o saldo (aluguel recebido já sem a taxa, e, pro síndico, comissões do condomínio), menos saques `APROVADO`/`PAGO` e menos os `PENDENTE`, nunca negativo, recalculado dentro de uma transação a cada solicitação. O valor sai do saldo **na aprovação**, antes do PIX ser transferido, pra ninguém sacar duas vezes | `saques.service.ts#calcularSaldo`, `GET /api/saques/saldo` |
| Admin USAI lista, aprova ou rejeita (com motivo) solicitações, com nome e condomínio de quem pediu | `saques.service.ts#aprovar` / `#rejeitar` / `#listarTodas` |
| **Admin marca como pago** depois de transferir o PIX: grava `pagoEm`, avisa o usuário e o saque aparece como "Pago" no extrato dele | `saques.service.ts#marcarComoPago`, `POST /api/saques/:id/pagar` |
| Rejeição restaura o saldo automaticamente, não há saldo armazenado pra "corrigir" | `saques.service.ts#calcularSaldo` |
| Toda decisão do Admin (aprovar, rejeitar, pagar) é registrada em log de auditoria | `saques.service.ts#registrarAuditoria` → `LogAuditoria` |
| **Extrato do usuário**, montado do livro-razão: o que **entrou**: aluguel recebido (quem pagou, valor pago − taxa do PIX − comissão do condomínio, se houver, = líquido, período, locação de origem) e, pro síndico, a **comissão do condomínio** (base de cálculo, percentual, divisão entre síndicos, quem alugou de quem), o que **saiu** (saques: em análise / aprovado / pago / rejeitado com motivo, chave PIX mascarada) e, numa seção à parte, o que ele **pagou** como locatário (com a quebra "quanto foi pro dono, quanto foi a taxa do PIX e quanto foi comissão" e "aguardando reembolso" no pagamento órfão). Do outro morador só sai o nome, nunca e-mail, CPF ou chave PIX | `saques.service.ts#extrato`, `GET /api/saques/extrato` |
| Resumo no topo do extrato: disponível, aluguéis recebidos, comissões do condomínio (só quem recebe), já sacado, aprovado a caminho e em análise, os números batem com o saldo porque os dois usam o mesmo livro-razão | `ExtratoDTO.resumo` |

> **Nota:** R$ 100 de locação viram R$ 98,01 sacáveis pelo dono (descontada a taxa do PIX do Asaas). Se o condomínio
> combinou uma comissão (por exemplo 10%), ela sai dessa parte e entra na conta do síndico (ou da USAI, se o condomínio não tem
> síndico ativo): R$ 88,01 para o dono e R$ 10,00 de comissão. A partir do instante em que o Asaas confirma o pagamento. Ver
> [Pagamentos](#pagamentos-m3-asaas) e [Decisões Técnicas](Decisoes-Tecnicas).

## Taxa do condomínio e livro-razão

> Ideia do usuário: "a comissão do condomínio poderia ir tudo para a conta do síndico, tudo registrando de onde veio e
> pra que taxa; extrato detalhado, inclusive de qualquer usuário". A regra fixa de 10% foi retirada: o percentual é negociado
> com cada síndico e definido só pelo Admin, e o padrão é 0%.

| Descrição | Código |
|---|---|
| **Livro-razão** (`Lancamento`): cada centavo que entra numa conta vira um registro imutável com a origem (locação), a base de cálculo, o percentual aplicado e, nas comissões, em quantos síndicos foi dividida. Tipos: `ALUGUEL_RECEBIDO` (dono, líquido), `COMISSAO_CONDOMINIO` (síndico), `TAXA_PLATAFORMA` (USAI, `userId` nulo) e `ALUGUEL_PAGO` (locatário, informativo, não mexe no saldo) | [`lancamentos.service.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/lancamentos/lancamentos.service.ts), `model Lancamento` |
| Quando há comissão, os **síndicos ativos do condomínio a dividem igualmente**, em centavos (o que sobra vai, um centavo por vez, pros primeiros, a soma fecha sempre). **Sem síndico ativo, a taxa fica com a USAI** e o registro diz isso | `lancamentos.service.ts#dividirTaxa` |
| Sem comissão (percentual 0), só o dono e o registro informativo do locatário são lançados: nada vai para o síndico nem para a USAI. A soma do que entra nas contas mais a taxa do Asaas é sempre igual ao que o locatário pagou | testado em `lancamentos.service.test.ts` |
| Aluguéis pagos **antes** da mudança não foram alterados: a migration criou os lançamentos deles com a taxa na conta da USAI (saldos idênticos antes e depois) | `prisma/migrations/*_lancamentos` |
| O síndico recebe aviso a cada comissão, tem **Saques** no menu e pede o saque no mesmo fluxo dos moradores (Admin aprova e paga) | `pagamentos.service.ts`, `AppShell.tsx` |
| **Admin vê o extrato completo de QUALQUER usuário** (busca por nome/e-mail; chave PIX sem máscara, pois ele a usa pra pagar) e a **conta da USAI** (tudo que ficou com a plataforma, linha a linha, com origem e taxa). Cada um vê só o próprio; síndico e morador recebem 403 nessas rotas | `admin.service.ts#listarUsuarios` / `#extratoPlataforma`, `GET /api/admin/usuarios`, `/usuarios/:id/extrato`, `/plataforma/extrato` |
| O Admin **define a comissão de cada condomínio** na aba Condomínios (janela "Comissão": vírgula aceita, de 0 a 100, até 2 casas; o servidor valida de novo). Vale para os aluguéis pagos dali em diante | `PATCH /api/admin/condominios/:id`, `admin.schemas.ts`, `ComissaoDoCondominio.tsx` |
| O resumo financeiro do Admin mostra a comissão **repassada aos síndicos** e a **retida pela USAI** | `admin.service.ts#resumoFinanceiro` |

## Retirada e devolução (termo de responsabilidade e aceite)

> Pedido de "versão corporativa", adaptado ao que a USAI é: aluguel de itens entre vizinhos. Não há
> matrícula, setor, filial, cargo nem patrimônio, o documento usa o que o sistema realmente tem.

| Descrição | Código |
|---|---|
| **Quem entrega registra, quem recebe confere e aceita.** Retirada: o dono registra a entrega (estado de conservação, conferência dos acessórios, observações) e o locatário aceita → locação `EM_ANDAMENTO`. Devolução: o locatário registra e o dono aceita → `CONCLUIDA`. A mudança da locação e o aceite são gravados na mesma transação, com compare-and-swap | [`movimentacoes.service.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/movimentacoes/movimentacoes.service.ts), `POST /api/locacoes/:id/movimentacoes`, `POST /api/movimentacoes/:id/aceite` |
| Cada documento tem **número sequencial** (`USAI-2026-000123`) e guarda uma **foto** (snapshot) de item, partes e locação no momento do registro, não muda se o perfil ou o item mudarem depois | `Movimentacao.numero`, `Movimentacao.snapshot` |
| **Termos configuráveis e versionados** (um por tipo de operação, com cláusulas e declarações de aceite). Editar cria uma nova versão; as anteriores ficam intactas porque os aceites apontam pra elas. Todo termo nasce como **modelo pendente de revisão jurídica**: o documento imprime esse aviso, e só vira "aprovado" quando o Admin registra a revisão (quem e quando, auditado) | `termos.service.ts`, aba **Termos** do Admin |
| **Aceite obrigatório**: nenhuma caixa vem marcada; só conclui com TODAS as declarações marcadas e a **senha reconfirmada** (assinatura eletrônica simples). Fica gravado o texto exato de cada declaração, a versão do termo, data/hora, quem aceitou, uma assinatura SHA-256 e IP/navegador (esses dois só o Admin vê) | `AceiteTermo`, `movimentacoes.service.ts#aceitar` |
| Só quem **recebe** aceita; só quem registrou cancela (enquanto aguarda aceite); as duas partes retificam. Estranhos e síndico recebem 403; o Admin consulta tudo (auditoria) | `movimentacoes.service.ts` |
| **Imutabilidade**: concluído, o documento não muda. Correção = **retificação**, um evento no histórico com autor e data (a outra parte é avisada). O histórico só acrescenta: criada, aceite, cancelada, retificação | `EventoMovimentacao` |
| **Integridade verificável**: ao concluir, grava-se o SHA-256 do documento inteiro + aceite, reverificado a cada abertura; adulterar o banco "em silêncio" faz o documento mostrar "divergência" | `movimentacoes.integridade.ts`, `Movimentacao.hashIntegridade` |
| **Documento** (`/movimentacoes/:id`): logo, número, partes, item identificado, locação (período, valor, finalidade), operação (data/hora, estado, acessórios), termo completo com status de revisão, declarações aceitas, assinaturas, histórico e integridade. Imprime em A4 com "Página X de Y" e rodapé institucional; salva em PDF pelo navegador | `DocumentoMovimentacao.tsx`, `MovimentacaoPage.tsx`, `@page` em `index.css` |
| Avisos: quem recebe é notificado pra conferir e aceitar; quem registrou, quando é aceito, cancelado ou retificado | `NotificacoesService` |
| Admin audita os documentos recentes da plataforma (aba **Documentos**) | `GET /api/admin/movimentacoes` |

## Identidade da plataforma (logo oficial)

| Descrição | Código |
|---|---|
| O Admin envia a **logo oficial** (PNG, JPEG ou WebP, até 2 MB; **SVG é recusado**, pois pode carregar script). O arquivo é guardado como veio, sem recompressão, com a proporção original, e a logo anterior é apagada | [`configuracao.service.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/configuracao/configuracao.service.ts), `POST /api/admin/configuracao/logo` |
| Nome e rodapé institucionais editáveis pelo Admin; saem no cabeçalho e na base dos documentos | `PUT /api/admin/configuracao` |
| A configuração é lida **sem login** (o login e a tela inicial já precisam da logo); sem nada configurado, vale a marca padrão da USAI, o sistema nunca fica sem identidade | `GET /api/configuracao`, `ConfiguracaoContext.tsx` |
| A logo aparece no cabeçalho, na tela inicial, no login e nos documentos e recibos; trocar vale pro app inteiro na hora | `components/ui/Logo.tsx` |

## Notificações

> Pedido dos testes de usabilidade: "para cada ação uma notificação". Avisos persistidos (sino +
> página), não só efêmeros.

| Descrição | Código |
|---|---|
| Aviso gravado (`Notificacao`: tipo, título, mensagem, link pra tela do assunto, lida/não lida) e empurrado ao vivo pela sala pessoal do Socket.IO (`notificacao:nova`) | [`notificacoes.service.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/notificacoes/notificacoes.service.ts), `realtime/emitter.ts` |
| Quem avisa quem: pedido de locação → dono; aprovada/recusada → locatário; pagamento confirmado → locatário e dono (com líquido e taxa); concorrente cancelado → locatário; pagamento órfão → locatário e Admins; saque pedido → Admins; saque aprovado/rejeitado/**pago** → quem pediu; resposta no seu post do Mural → autor | `locacoes.service.ts`, `pagamentos.service.ts`, `saques.service.ts`, `mural.service.ts` |
| `GET /api/notificacoes`, `POST /:id/lida`, `POST /ler-todas`, sempre escopados pelo usuário do token; a de outra pessoa responde 404 | `notificacoes.controller.ts` |
| Falha ao criar a notificação **nunca derruba** a ação que a originou (vira log) | `NotificacoesService#notificar` |
| Notificações com mais de 30 dias são apagadas (varredura de hora em hora) | `NotificacoesService#removerAntigas`, `server.ts` |

## Mural (feed único do condomínio)

> Funcionalidade sem numeração RF própria, adicionada depois da RFC original, a partir de um pedido
> direto de uso. Pensada como um feed estilo rede social (Twitter/X): um único fluxo de posts, não
> páginas separadas por tipo de conteúdo.

| Descrição | Código |
|---|---|
| Qualquer morador, síndico ou admin publica um post, tipo `AVISO` (post livre, sem status) ou `PEDIDO` (pedido de ajuda, com status `ABERTO`/`ATENDIDO`) | [`mural.service.ts#criarPost`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/mural/mural.service.ts) |
| **Até 4 fotos por post** (JPEG, PNG ou WebP, 5 MB cada), enviadas para `POST /api/mural/upload-imagem` (pasta `uploads/mural`). O servidor confere o conteúdo real do arquivo e o post só aceita endereços da própria plataforma (`/uploads/mural/`). Ao excluir o post, as fotos saem do disco | `mural.controller.ts#uploadImagem`, `mural.schemas.ts`, `mural/upload.middleware.ts`, `common/uploads.ts#removerArquivosDeUpload`, coluna `pedidos.imagens` |
| Qualquer morador do condomínio pode comentar, **comentários são públicos**, não mensagens privadas (decisão consciente, diferente do chat de locação) | `mural.service.ts#responder` |
| Só o autor do post pode marcar um `PEDIDO` como atendido | `mural.service.ts#marcarAtendido`, `ForbiddenError` para quem não é autor ou pra posts do tipo `AVISO` |
| Autor pode excluir o próprio post; **síndico pode excluir qualquer post do próprio condomínio** (moderação) | `mural.service.ts#excluir` |
| Posts e comentários sempre escopados por `condominioId` (mesmo padrão RN02); Admin USAI (sem condomínio próprio) precisa informar explicitamente pra qual condomínio o post é | `mural.service.ts#resolverCondominioId` |

## Conversas privadas do Mural (chat efêmero)

> Também sem numeração RF própria. Pedido direto de uso: "abrir um chat com a pessoa, deixar o
> chat lá por no máximo 7 dias". Aparecem na mesma lista do chat das locações, ver
> [Conversas](#conversas-chat-da-locação-e-do-mural-num-só-lugar).

| Descrição | Código |
|---|---|
| Abre (ou reaproveita) um chat 1:1 com o autor de um post ou de um comentário do Mural (nunca reaproveita o chat de uma locação) | [`conversas.service.ts#abrirOuContinuar`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/conversas/conversas.service.ts) |
| Busca por nome entre todos os moradores/síndico do condomínio, pra abrir uma conversa sem precisar de um post de origem | `conversas.service.ts#listarUsuariosDoCondominio` |
| Efêmero por design: expira 7 dias após a criação e é **apagado de vez** (não só ocultado), checagem em toda operação + varredura periódica global (`server.ts`) | `conversas.service.ts#expirarAntigas` |
| Envio/recebimento em tempo real via WebSocket, no mesmo servidor (salas `conversa:<id>`) | [`realtime/socket.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/realtime/socket.ts) |
| Escopado por condomínio; só os dois participantes têm acesso | `conversas.service.ts#buscarEVerificarOuFalhar` |
| Notificação chega mesmo numa conversa recém-criada: todo socket entra numa sala pessoal (`usuario:<id>`) ao conectar, e o envio transmite pra essa sala além da sala da conversa, sem isso, quem recebe a primeira mensagem de um chat novo só via o aviso depois de recarregar a página | `realtime/socket.ts`, `conversas.service.ts#buscarOutroParticipanteId` |

## Segurança da conta e LGPD

| RF | Descrição | Código |
|---|---|---|
| Extra | Sair da conta derruba as sessões abertas; trocar a senha pelo link do e-mail também | `POST /api/auth/logout`, `AuthService#encerrarSessoes`, `users.tokenVersion` |
| Extra | Limite de tentativas que erram: login (8 por conta e 40 por endereço em 15 min), cadastro/PIN (10 por endereço e 20 por condomínio em 1 h), renovação de sessão e troca de senha | `common/rateLimit.ts#limitarFalhas`, `auth.limites.ts` |
| Extra | Senha de 8 a 72 caracteres, sem as senhas mais óbvias; o front mostra o motivo da recusa | `common/senha.ts`, `lib/apiClient.ts#extractErrorMessage` |
| Extra | O servidor não sobe em produção sem segredos do JWT, `CORS_ORIGINS` e (com o Asaas) `ASAAS_WEBHOOK_TOKEN` | `common/config.ts` |
| Extra | Upload só aceita JPEG, PNG ou WebP de verdade (confere os primeiros bytes); o anúncio só aceita imagens da própria plataforma | `common/imagem.ts`, `itens.schemas.ts` |
| Extra | Termos de Uso e Política de Privacidade completos e públicos, linkados nas telas de acesso, no rodapé e no perfil. A seção 5 dos Termos diz que a responsabilidade por perda, furto, dano ou atraso é **só de quem empresta e de quem aluga**, que resolvem entre si; a USAI não media, não decide e não garante (item 5.7 vale também para serviços) | `TermosPage.tsx`, `PrivacidadePage.tsx`, `features/privacidade/` |
| Extra | Aceite dos termos **uma única vez, antes de criar a conta** (cadastro e contratação), gravado com data e versão e mostrado no perfil ("Aceite registrado") | `aceitouTermosEm`, `versaoTermos`, `common/termos.ts` |
| Extra | Cópia dos próprios dados em arquivo JSON, sem a senha (LGPD, art. 18) | `GET /api/privacidade/meus-dados`, `privacidade.service.ts#exportarDados` |
| Extra | Exclusão da própria conta por anonimização, com senha e confirmação; barrada com locação em andamento, saque em aberto, saldo a sacar ou assinatura sob responsabilidade; os registros financeiros e os documentos continuam, sem identificar a pessoa; as fotos dos anúncios e dos posts da pessoa saem do disco | `POST /api/privacidade/excluir-conta`, `privacidade.service.ts#excluirConta`, `SeusDados.tsx` |

| Extra | **A sessão se renova sozinha**: quando o token de acesso (15 min) vence, o front usa o token de renovação e repete a chamada; várias chamadas vencidas ao mesmo tempo compartilham uma só renovação. Se a sessão acabou de verdade, volta ao login. O servidor devolve o código `TOKEN_INVALIDO` nesse caso, e o socket lê o token de novo a cada conexão | `lib/apiClient.ts`, `lib/authStorage.ts`, `lib/socket.ts`, `common/authGuard.ts` |

Detalhes e justificativas em [Decisões Técnicas](Decisoes-Tecnicas#segurança-da-informação-o-servidor-não-sobe-inseguro).

## Planos e contratação pelo síndico (SaaS)

O condomínio contrata a USAI por **plano** (pelo número de contas de morador) e por **período**
(mensal, trimestral, semestral ou anual, com desconto), sempre por PIX. Os valores abaixo são
**fictícios** (projeto acadêmico) e ficam todos num só arquivo, [`planos.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/assinaturas/planos.ts); a vitrine, a cobrança e o
limite leem dele.

| Plano | Contas de morador | Mensal | Trimestral (−5%) | Semestral (−10%) | Anual (−20%) |
|---|---|---|---|---|---|
| Essencial | até 20 | R$ 149 | R$ 425 | R$ 805 | R$ 1.430 |
| Condomínio | até 60 | R$ 299 | R$ 852 | R$ 1.615 | R$ 2.870 |
| Grande | até 150 | R$ 499 | R$ 1.422 | R$ 2.695 | R$ 4.790 |
| Premium | até 300 | R$ 799 | R$ 2.277 | R$ 4.315 | R$ 7.670 |

O valor de cada período é meses × mensalidade, menos o desconto, arredondado para reais inteiros.

| Requisito | Descrição | Código |
|---|---|---|
| Extra | Vitrine pública (sem login): planos e períodos, com o preço de cada combinação | `GET /api/assinaturas/planos`, [`assinaturas.service.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/assinaturas/assinaturas.service.ts) `#listarPlanos` |
| Extra | **Contratação pública**: valida CPF/CNPJ, cria condomínio e síndico **inativos** e gera cliente e cobrança PIX no Asaas. Repetir com o mesmo e-mail devolve a mesma contratação; voltar antes de pagar trocando plano ou período cancela o PIX antigo e abre outro. Se o Asaas falhar, o cadastro é desfeito (não sobra condomínio pendente) | `assinaturas.service.ts#contratar` / `#reconfigurarPendente` |
| Extra | **Confirmação do pagamento** (webhook e conferência periódica de 30 s): só com o PIX **recebido** (`RECEIVED`) ativa condomínio e síndico, libera os dias do período pago somados ao que já vale (30, 90, 180 ou 365) e envia o e-mail de acesso com o **recibo**. Reentrega do mesmo evento não ativa nem soma de novo | `assinaturas.service.ts#confirmarCobranca`, `pagamentos.service.ts#confirmarPagamento` |
| Extra | **E-mail de acesso do síndico**: HTML com a marca (tabelas e CSS inline, logo anexada), versão em texto, recibo do pagamento (número, data, pagador com documento mascarado, plano, período, vigência e valor), explicação do login e próximos passos; cabeçalhos para reduzir spam e contatos de suporte no rodapé | [`assinaturas.emails.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/assinaturas/assinaturas.emails.ts), `common/mailer.ts` |
| Extra | **Criação da senha pelo link do e-mail** (código de 43 caracteres, **sem prazo** até a senha ser criada, só o hash SHA-256 fica no banco); já devolve a sessão. Reenviar o e-mail não derruba os links anteriores; criar a senha invalida todos. Link cortado avisa que está incompleto. A senha nunca viaja por e-mail | `auth.service.ts#definirSenha`, `TokenAcesso` em `schema.prisma` |
| Extra | Acompanhamento público da contratação: status, link do PIX e reenvio do e-mail de acesso (no mínimo 1 min entre pedidos; recusado se a senha já foi criada) | `#consultarStatus`, `#reenviarAcesso` |
| Extra | **Esqueci minha senha**: pede o link pelo e-mail (resposta sempre igual, exista a conta ou não; 1 pedido por minuto por conta, 10 por hora por IP); o link vale **1 hora**, é de uso único, e ao trocar a senha todos os links pendentes da conta deixam de valer. Não faz login: a pessoa entra depois por **Entrar** | `auth.service.ts#solicitarRedefinicaoSenha` / `#redefinirSenha`, [`auth.emails.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/auth/auth.emails.ts), `POST /api/auth/esqueci-senha` e `/redefinir-senha` |
| Extra | **Limite de moradores**: com o plano cheio, novos cadastros são recusados (`LIMITE_MORADORES`); conta só moradores ativos | `auth.service.ts#cadastrarMorador` |
| Extra | **Renovação**: o síndico gera o PIX da próxima cobrança e pode trocar de período (o painel mostra o preço e a economia de cada um). O preço contratado vale nas renovações mesmo que a tabela mude | `#gerarCobrancaRenovacao`, `#obterPainel` |
| Extra | **Suspensão**: vencida há mais de 5 dias, a assinatura é suspensa e o condomínio fica inativo. Moradores não entram; o síndico sim (precisa pagar). Pagando, reativa | `#suspenderVencidas`, `auth.service.ts#garantirCondominioEmDia` |
| Extra | Condomínios cadastrados antes pelo Admin não têm assinatura nem limite | `#obterPainel` devolve `null` |
| Extra | Proteção das rotas públicas: limitador por IP (8 contratações por hora) e validação de CPF/CNPJ pelos dígitos verificadores | `common/rateLimit.ts`, `common/documento.ts` |
| Extra | **Plano de teste de R$ 5,00** (o mínimo do Asaas), usado só para validar a conta em produção: fica fora da vitrine e da contratação a menos que `PLANO_TESTE_ATIVO=true`, e nunca entra na recomendação do calculador | `planos.ts#planosDisponiveis` |
| Extra | E-mail por SMTP configurável (`SMTP_*`, `MAIL_FROM`, `MAIL_REPLY_TO`, `APP_URL`); sem SMTP o conteúdo vai para o log do servidor, o que permite testar o fluxo inteiro localmente. Cada envio registra no log se foi aceito ou recusado. `npm run smtp:testar` valida a conexão e `npm run email:previa` gera uma prévia em HTML | `common/mailer.ts`, `scripts/smtp-testar.ts`, `scripts/email-previa.ts` |
| Extra | O cliente criado no Asaas fica com as **notificações do Asaas desligadas** (elas expunham o nome e o CPF do titular da conta); a USAI avisa por conta própria | `pagamentos/asaas.client.ts#criarCliente` |
| Extra | Falha de rede ao chamar o Asaas é repetida até 3 vezes, só quando o pedido comprovadamente não chegou | `asaas.client.ts#enviar` |

## Painel do síndico

| Descrição | Código |
|---|---|
| Síndico lista os moradores vinculados ao próprio condomínio | [`sindico.service.ts#listarMoradores`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/sindico/sindico.service.ts) |
| Síndico acompanha as locações ativas do condomínio | `sindico.service.ts#listarLocacoesAtivas` |
| Síndico recebe a **comissão** combinada para o condomínio (um percentual de cada aluguel pago, se o Admin definiu um; o padrão é 0%), vê o extrato detalhado (com origem e taxa) e saca pelo mesmo fluxo dos moradores | `lancamentos.service.ts`, `SaquesPage.tsx` |
| **Convidar moradores**: o painel mostra o link completo de cadastro e o PIN, com botões para copiar cada um e uma mensagem de convite pronta | `ConviteMoradores.tsx` |
| **Plano**: nome e período, moradores usados × limite (barra de uso), vencimento, aviso 7 dias antes, PIX da renovação com troca de período | `CartaoAssinatura.tsx`, `assinaturas.service.ts#obterPainel` |
| Síndico gerencia o PIN de acesso do condomínio | `sindico.service.ts#atualizarPin` |
| Síndico remove um morador quando precisar, remoção lógica (`User.ativo=false`), preserva itens/locações/mensagens já existentes e bloqueia login futuro | `sindico.service.ts#removerMorador` |
| Acesso restrito ao papel `SINDICO` | `sindico.routes.ts`, `requireRole('SINDICO')` |

## Painel do Admin USAI

| Descrição | Código |
|---|---|
| Admin cadastra novos condomínios na plataforma (nome, link de acesso, PIN) | [`admin.service.ts#criarCondominio`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/admin/admin.service.ts) |
| Admin lista e ativa/desativa condomínios cadastrados | `admin.service.ts#listarCondominios` / `#atualizarCondominio` |
| Admin cria a conta de síndico de um condomínio (não há autocadastro para esse papel) | `admin.service.ts#criarSindico` |
| Financeiro global: totais de saques por status (pendente / aprovado a pagar / pago / rejeitado), taxa repassada aos síndicos e retida pela USAI, condomínios ativos | `admin.service.ts#resumoFinanceiro` |
| **Extratos**: busca qualquer usuário e abre o extrato completo; mostra a conta da USAI, ver [Taxa do condomínio](#taxa-do-condomínio-e-livro-razão) | `AbaExtratos.tsx` |
| **Plataforma** (vendas da plataforma, separadas das locações): **assinaturas dos condomínios** do que vence primeiro ao que vence depois, com a situação ("Vence em 3 dias", "Vence hoje", "Vencida há 2 dias", "Suspensa", "Aguardando o 1º pagamento"), filtros com contagem (vencem em 7, 15 ou 30 dias, vencidas, aguardando pagamento) e busca por condomínio ou síndico | `plataforma.service.ts#listarAssinaturas`, `GET /api/admin/plataforma/assinaturas`, `AbaPlataforma.tsx` |
| **Entrou, taxas do Asaas, despesas e resultado do mês** (entrou − taxas − despesas), com navegação entre meses (horário de Brasília). Só conta as mensalidades que os síndicos pagam; o dinheiro das locações fica na aba Financeiro | `plataforma.service.ts#vendasDoMes`, `GET /api/admin/plataforma/vendas?mes=AAAA-MM` |
| **Pagamentos recebidos** de cada síndico (condomínio, plano, valor, taxa do Asaas, líquido), cada um com **recibo** para imprimir ou salvar em PDF, com o mesmo número do e-mail que o síndico recebeu (`USAI-XXXXXXXX`), a vigência paga e o documento mascarado | `RecebimentoDTO`, `detalheRecebimento` em `plataforma.logica.ts` |
| **Despesas da plataforma** lançadas à mão (servidor, domínio, e-mail, taxas, outro) com data, valor e descrição, e removíveis com confirmação; entram na conta do mês da data | `POST /api/admin/plataforma/despesas`, `DELETE /api/admin/plataforma/despesas/:id`, tabela `despesas_plataforma` |
| A **taxa do Asaas de cada mensalidade** é lida do Asaas ao confirmar o pagamento (`value - netValue`) e gravada em `cobrancas_assinatura.taxaAsaas`, junto com até quando o pagamento deixou o condomínio ativo (`ativaAteApos`). Mensalidades pagas antes disso ficam sem taxa e a tela avisa quantas são | `assinaturas.service.ts#confirmarCobranca`, `pagamentos/taxaAsaas.ts` |
| **Documentos**: auditoria dos termos de retirada/devolução; **Termos**: versões, nova versão, registrar revisão; **Identidade**: logo oficial, nome e rodapé, ver [Retirada e devolução](#retirada-e-devolução-termo-de-responsabilidade-e-aceite) | `AbaDocumentos.tsx`, `AbaTermos.tsx`, `AbaIdentidade.tsx` |
| Acesso restrito ao papel `ADMIN` | `admin.routes.ts`, `requireRole('ADMIN')` |

## Frontend

| Tela | Descrição | Código |
|---|---|---|
| Tela inicial (pública) | Explica a plataforma: itens, serviços e ajuda entre vizinhos (pelo Mural), como funciona, **segurança em cada negociação** (só vizinhos, aprovação do dono, PIX confirmado, termo, aceite com senha, documento e histórico), **quem responde pelo material alugado** (cláusulas do termo), a possibilidade de o **condomínio ganhar uma comissão combinada** (seção "O condomínio também pode ganhar", com o exemplo de R$ 100 num condomínio que combinou 10%: R$ 88,01 + R$ 10,00 + R$ 1,99 de taxa do PIX; a comissão pode ser zero), planos e preços com calculador, perguntas frequentes e chamadas para contratar. Só afirma o que o sistema faz hoje | `LandingPage.tsx`, `PlanosPrecos.tsx` |
| Contratar | Plano (linhas compactas com limite de moradores e preço), período (seletor de uma linha com o desconto e o valor por mês), dados do condomínio e do síndico em duas colunas, resumo com o valor e a economia; no celular, o total aparece antes da declaração | `ContratarPage.tsx` |
| Acompanhar contratação | Valor e link do PIX; consulta o status a cada 5 s e, confirmado, avisa que o acesso foi enviado por e-mail (com reenvio) | `AcompanharContratacaoPage.tsx` |
| Criar senha | Destino do link do e-mail: define a primeira senha e entra direto no painel do síndico; explica que o login daqui em diante é pelo e-mail e a senha, e leva à página Entrar | `DefinirSenhaPage.tsx` |
| Esqueci minha senha / Nova senha | Atalho na tela de login; pede o e-mail, confirma sem dizer se a conta existe e, pelo link recebido, troca a senha e manda entrar | `EsqueciSenhaPage.tsx`, `RedefinirSenhaPage.tsx` |
| Suporte | Rodapé da tela inicial com **WhatsApp e e-mail em botões com ícone**, assuntos que abrem o WhatsApp com a mensagem pronta (contratação e planos, PIX, acesso e convite, locações e termos) e atalhos de navegação; bloco "Precisa de ajuda?" com WhatsApp e e-mail nas telas de acesso; botão "Suporte" no cabeçalho de quem está logado, que abre o WhatsApp com uma mensagem pronta | `RodapeLanding.tsx`, `ContatoSuporte.tsx`, `IconesContato.tsx`, `lib/suporte.ts`, `AppShell.tsx` |
| Catálogo | Grid responsivo; **chips Tudo, Itens para alugar e Serviços** (serviço tem a etiqueta "Serviço" e o valor por hora ou por serviço no cartão); busca por título, categoria, descrição, fabricante e modelo; filtro por categoria; contador "N itens de M" e "Limpar filtros"; **lista com rolagem própria** (a página não cresce) | [`CatalogoPage.tsx`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/frontend/src/pages/CatalogoPage.tsx) |
| Publicar item | Escolha entre "Item para alugar" e "Serviço" (serviço sem a identificação do bem, com "por hora" ou "por serviço"), aviso curto de responsabilidade com link para os Termos e formulário de criação com upload de foto (JPEG/PNG/WebP, disco local via Multer) e a **identificação do bem** opcional: fabricante, modelo, nº de série e lista de acessórios | `PublicarItemPage.tsx`, `apps/backend/src/modules/itens/upload.middleware.ts` |
| Detalhe do item | No serviço: quem presta e o botão "Conversar com ..." no lugar do formulário de locação. No item: identificação do bem (quando informada); solicitar locação com cálculo de diárias/valor em tempo real e campo de finalidade do uso; esconde o formulário se o usuário logado for o dono (RN04 refletida na UI) | `ItemDetalhePage.tsx` |
| Minhas locações | Abas "Como locatário"/"Recebidas"; **filtro por situação** (todas, em aberto, ativas, encerradas) com contagem; aprovar/rejeitar; pagar via PIX; finalidade do uso; **retirada e devolução** dentro do cartão (registrar entrega/devolução, lista de documentos, convite pra aceitar o termo); botão **Mensagens** que abre o chat da locação em Conversas; recarrega sozinha quando chega aviso | `MinhasLocacoesPage.tsx`, `MovimentacoesLocacao.tsx` |
| Saques e extrato | (morador e síndico) Resumo (disponível / aluguéis recebidos / comissões / sacado / a caminho / em análise); abas **Extrato**: entradas em verde com a origem e a conta da taxa, saídas em vermelho, quem pagou, e **Pedir saque**; seção "O que você pagou" com a quebra dono × taxa. Listas com rolagem; **filtros por tipo** (tudo, aluguéis recebidos, comissões, saques) e **por período** (todo o período, 7, 30 e 90 dias), com o total que **entrou** e que **saiu** no que está na tela (saque rejeitado não conta); **cada card abre os detalhes e gera recibo** | `SaquesPage.tsx`, `ExtratoView.tsx`, `features/saques/extrato.filtros.ts`, `features/saques/detalhes.ts` |
| Notificações | Sino no header com contador de não lidas (todos os papéis), aviso no canto ao chegar uma nova e página `/notificacoes` (filtro **Todas / Não lidas** com contagem; marcar uma ou todas como lidas; clicar abre a tela do assunto) | `NotificacoesBell.tsx`, `NotificacoesPage.tsx`, `features/notificacoes/` |
| Documento de retirada/devolução | Documento numerado, pronto pra imprimir/salvar em PDF, com formulário de **conferência e aceite** (declarações desmarcadas + senha), cancelar registro e registrar retificação | `MovimentacaoPage.tsx`, `DocumentoMovimentacao.tsx` |
| Mural | Feed com **filtro por tipo** (avisos, pedidos de ajuda) e rolagem própria; estilo rede social, composer "o que está acontecendo?" (toggle Post/Preciso de ajuda) com **botão Foto** (até 4 fotos, prévias com remoção), fotos no cartão e no detalhe do post com **foto ampliada** (setas, Esc e clique fora), avatar, selo de papel (Síndico/Admin), tempo relativo, comentários públicos, "marcar como atendido" e exclusão (autor ou síndico) | `MuralPage.tsx`, `PostDetalhePage.tsx`, `features/mural/PostCard.tsx` |
| Conversas | Um só lugar para os chats das locações e os abertos pelo Mural (`ConversarButton` ou busca por nome): prévia, contador de não lidas, legenda do tipo, chat em tempo real via WebSocket; a conversa de locação mostra o item e leva pra Locações | `MinhasConversasPage.tsx`, `ConversaPage.tsx`, `features/conversas/` |
| Painel do síndico | Cartão do plano; **prédio de moradores** (uma janela acesa por morador); convite para moradores (link, PIN e mensagem prontos, com **compartilhamento por WhatsApp**), PIN editável; moradores com busca e filtro (todos ou em locação); locações ativas com filtro por situação (aguardando pagamento, pagas a retirar, em andamento) | `SindicoPage.tsx`, `features/sindico/PredioMoradores.tsx`, `features/sindico/sindico.filtros.ts` |
| Painel do Admin USAI | **Cabeçalho com as pendências** (saques aguardando decisão e PIX a transferir, com selo na aba Financeiro), busca de saques e de condomínios, filtros do histórico (todos, pagos, rejeitados) e dos condomínios (todos, ativos, inativos), e confirmação em janela ao desativar um condomínio. Abas Financeiro (resumo e taxas; saques em três blocos com recibo), **Plataforma** (assinaturas, entrou e saiu no mês, recibos e despesas), **Extratos** (qualquer usuário e conta da USAI), **Documentos**, **Termos**, **Identidade** (logo oficial), Condomínios (cadastrar/ativar) e Síndicos (criar conta) | `AdminPage.tsx`, `features/admin/`, `features/admin/admin.filtros.ts` |
| Perfil | Dados da conta (nome, e-mail, apartamento, papel), edição do próprio nome/apartamento/CPF, e um dashboard de indicadores por papel, saldo/itens/locações pro morador, moradores/locações ativas pro síndico, condomínios/saques pendentes pro admin. Acessado pelo chip no header; "Sair" mora aqui, não solto no header (e derruba as sessões no servidor). **Engrenagem discreta** ao lado de "Editar", com o menu de "Baixar meus dados" e "Excluir minha conta" (e os links dos Termos e da Política), mais a data do aceite | `PerfilPage.tsx`, `AuthService.atualizarPerfil` |

Navegação (`components/layout/AppShell.tsx`) é **baseada no papel do usuário**: cada um vê só as
telas do próprio papel (`RoleRoute` redireciona se não bate), mais `/perfil`, comum a todos. O
**Mural é a página inicial** de morador e síndico, `homeRouteFor(papel)` (`lib/authStorage.ts`)
resolve pra onde vai o login, o clique no logo "USAI" e o fallback do `RoleRoute` (Admin USAI, que
ainda não acessa o Mural, cai no próprio painel). Layout até 1536 px de largura, com listas de altura limitada e rolagem própria (`ListaRolavel`) e filtros com contagem (`FiltroChips`). Layout responsivo: nav superior no desktop, barra
de navegação inferior fixa no mobile. Identidade visual própria ("A Fachada"), ver
[Decisões Técnicas](Decisoes-Tecnicas#identidade-visual-a-fachada). 537 testes (Vitest + Testing Library, 87,22% de cobertura); o backend tem 795 testes (Jest + Supertest, 97,66%) e o
SonarCloud analisa o código a cada execução do CI (metas do playbook: 75% no backend e 25% no frontend). Detalhes e como rodar
em [Testes e Qualidade](Testes-e-Qualidade).

### Recibo e detalhes

Clicar num card de saque, aluguel recebido ou aluguel pago abre uma janela com todos os dados
(solicitante, condomínio, chave PIX, completa pro Admin, mascarada pro usuário, valores, período,
data de cada etapa, motivo da rejeição e protocolo). **Gerar recibo** usa a impressão do navegador com
CSS de impressão (`@media print` em `index.css`): só o bloco do recibo sai, e o próprio diálogo permite
salvar em PDF, sem biblioteca extra. Só operação concluída (saque pago, aluguel recebido/pago) vira
"recibo"; as demais oferecem "Imprimir detalhes".

## Pendente

- **Plano de teste de R$ 5,00 ligado em produção** (`PLANO_TESTE_ATIVO=true`) para os testes com PIX de verdade; **desligar ao
  terminar**, senão qualquer visitante pode contratar um condomínio por R$ 5 (ver [Deploy](Deploy)).
- **Agendamento e pagamento de serviços**: o catálogo de serviços é uma vitrine com conversa; pedido,
  agenda e PIX para serviços não existem (decisão de projeto, ver [Decisões Técnicas](Decisoes-Tecnicas#serviços-no-catálogo-vitrine-e-conversa-sem-pix)).
- **Cancelamento de assinatura**: ainda não existe. PIX Automático (cobrança recorrente sem ação do
  síndico) também ficou como melhoria futura.
- **Revogar a senha de app do Gmail** usada nos testes (já não está no servidor, mas continua válida na conta Google).
