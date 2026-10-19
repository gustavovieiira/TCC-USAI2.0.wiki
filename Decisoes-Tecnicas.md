# Decisões Técnicas

Registro das escolhas de engenharia que não são óbvias só de ler o código — o "por quê" por trás da
arquitetura. Para o histórico completo, dia a dia, veja
[`docs/progresso.md`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/docs/progresso.md) no
repositório; esta página resume as decisões que devem sobreviver mesmo que o diário cresça muito.

## Regra de negócio em `services/`, não no controller

Os controllers só traduzem `Request`/`Response` e chamam o service — nenhuma regra de negócio mora
ali. Isso permite testar toda a lógica (cálculo de valor, RN de sobreposição de datas, permissões de
dono/locatário) com o Prisma mockado, sem precisar de HTTP nem banco real. É o que viabiliza os
testes unitários rápidos que sustentam a meta de cobertura de 75% no backend.

## Erros de domínio tipados em vez de `throw new Error(string)`

`AppError`/`NotFoundError`/`UnauthorizedError`/`ForbiddenError`/`ConflictError`
([`errors.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/common/errors.ts))
carregam `statusCode` e `code` próprios. Um middleware central (`errorHandler.ts`) sabe transformar
cada um no status HTTP certo — sem `try/catch` repetido em cada controller.

## Remoção de item é lógica (soft delete), não física

Quando um morador remove um item do catálogo, o registro vira `ativo=false` em vez de ser apagado.
Um item removido pode ter locações no histórico; apagar o registro quebraria essas referências.

## Prometheus + Grafana em vez de um APM pago

É item obrigatório do playbook ("observabilidade") e roda de graça em Docker junto do resto da stack,
sem depender de conta em serviço externo.

## Chat em tempo real via WebSocket reaproveitando o JWT do REST

O módulo de mensagens (`apps/backend/src/modules/mensagens/`) expõe o histórico via REST, mas o
envio/recebimento ao vivo é via Socket.IO
([`realtime/socket.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/realtime/socket.ts)).
Em vez de inventar um esquema de autenticação novo pro socket, o handshake usa o mesmo JWT de acesso
do REST (`verifyAccessToken`, extraído de `authGuard.ts` pra ser reaproveitado fora do ciclo HTTP) —
um único mecanismo de autenticação para toda a API.

## Pagamentos (Asaas): implementados por último, com repasse manual e taxa de 10%

A integração com o Asaas — e a transição `APROVADA → PAGA` da locação — foi deliberadamente deixada
pro fim do desenvolvimento: é a peça mais arriscada (webhook, estado financeiro) e fazia mais sentido
construí-la depois que catálogo, locação, chat e saque estivessem estáveis e testados. Só PIX nesta
versão (menos estados de erro pra tratar), usando o sandbox do Asaas.

**O dinheiro passa pela plataforma e o dono recebe por saque manual.** O Asaas cobra o locatário e o
valor fica na conta da plataforma; o dono pede saque e o Admin aprova e paga fora do app — o fluxo de
saque que já existia, sem mudança. Descartamos o split/subconta automática do Asaas porque exigiria
que cada morador passasse por cadastro (KYC) no Asaas, e nada disso existe no modelo de dados.

**Taxa de 10%, aplicada só no saldo.** O locatário paga o valor cheio da locação; o desconto de 10% só
entra no cálculo do saldo sacável (`TAXA_PLATAFORMA` em `locacoes.service.ts`, usada em
`saques.service.ts`) — o dono vê 90%. Como o saldo já era sempre calculado e nunca armazenado, a taxa
não exigiu nenhuma coluna nova. O valor é arredondado a centavos antes de descontar saques pra não
vazar erro de ponto flutuante.

## Backend antes do frontend (a partir do M4)

Depois do módulo de autenticação (que já nasceu com UI), a decisão foi terminar os módulos de backend
que faltam (mensagens, saques, síndico, admin) antes de construir as telas correspondentes no
frontend — evita retrabalho de UI caso a API mude durante o desenvolvimento, e permite validar cada
regra de negócio via testes + chamadas diretas (curl / cliente WebSocket) antes de haver interface.

## Primeiro uso de `requireRole` (RBAC por papel)

O guard `requireRole(...papeis)` existia desde o M0 mas só passou a ser usado a partir do módulo de
saques (rotas de avaliação — aprovar/rejeitar — exclusivas do papel `ADMIN`). É o primeiro módulo do
projeto com controle de acesso por papel, não só por dono do recurso.

## Identidade visual própria em vez de tema genérico

O visual inicial (paleta azul/cinza, cantos arredondados, spinner circular) tinha cara de "SaaS
genérico" — o oposto do que o playbook pede ("interface genérica ou desorganizada" é item de
"o que deve ser evitado"). A solução: um sistema de design próprio, batizado internamente de
"o mural da portaria, não o dashboard" — paleta terracota/jade sobre papel, tipografia serifada
(Zilla Slab) pra títulos, avatares quadrados com hash de cor por nome, e principalmente um motivo
visual assinatura (o "canto recortado", um `clip-path` aplicado via plugin Tailwind próprio a quase
todo componente que "segura conteúdo"). Estados vazios ganharam texto de primeira pessoa
("O mural tá em branco hoje") em vez de mensagens genéricas de sistema.

## Saldo de saque calculado dinamicamente, nunca armazenado

`SaquesService.calcularSaldo` soma as locações pagas ao dono (`PAGA`/`EM_ANDAMENTO`/`CONCLUIDA`) e
subtrai o que já foi sacado (`APROVADO`) e o que está em análise (`PENDENTE`) — não existe uma coluna
"saldo" na tabela `User` pra manter sincronizada. Vantagem: rejeitar um saque "restaura" o saldo de
graça (é só matemática, não uma escrita a mais que alguém possa esquecer), e aprovar um saque não
precisa de nenhum passo extra de "debitar". `solicitar` recalcula o saldo dentro de uma transação
Prisma (`$transaction`) pra que duas solicitações simultâneas não consigam, juntas, passar do saldo
real disponível.

## Auditoria de isolamento entre condomínios (RNF06)

Antes de mexer em qualquer coisa nova envolvendo dados sensíveis, foi feita uma auditoria dedicada:
conferido que `condominioId` nunca é lido de `req.body`/`query`/`params` em nenhum controller (sempre
vem do JWT assinado pelo servidor), que toda busca por id combina `id + condominioId` no mesmo
`where`, e que o servidor de WebSocket reaplica a mesma checagem antes de deixar um socket entrar
numa sala. Nenhuma violação encontrada. A única exceção — Admin USAI pode postar no mural de qualquer
condomínio informando o id — só é alcançável por contas com papel `ADMIN`, que nunca têm
`condominioId` fixo.

## Menu de conta como página, não dropdown

A primeira versão do chip de conta no header abria um pequeno dropdown com nome/e-mail/"Sair". Virou
uma página própria (`/perfil`) por dois motivos: o dropdown escondia informação que valia a pena
mostrar de verdade (saldo, contadores por papel), e uma página é mais simples de manter do que um
componente com `useEffect` de clique-fora e z-index pra gerenciar.

## Remoção de morador é lógica (soft delete), assim como item e condomínio

Quando o síndico remove um morador, o registro vira `User.ativo=false` em vez de ser apagado — mesmo
padrão já usado em `Item.ativo` e `Condominio.ativo`. Um morador removido pode ter itens publicados,
locações no histórico e mensagens trocadas; apagar o registro quebraria essas referências. Login e
refresh de token passam a rejeitar contas inativas com 401; o registro só some de `listarMoradores`.

## Notificação de conversa nova exige sala pessoal, não só a sala da conversa

A primeira versão do aviso em tempo real de "chegou mensagem" reaproveitava a sala socket.io por
conversa (`conversa:<id>`) que o chat já usava — cada cliente entrava nela via `conversa:entrar` ao
carregar a lista de conversas existentes. Isso falha exatamente no caso mais comum: a **primeira**
mensagem de uma conversa **nova**, porque quem recebe nunca entrou numa sala que não existia até
aquele momento. A correção foi dar a cada socket uma sala pessoal (`usuario:<id>`), entrada
automaticamente na conexão, e transmitir toda mensagem privada pra essa sala além da sala da conversa
(`realtime/socket.ts`, `ConversasService.buscarOutroParticipanteId`). Achado testando manualmente com
dois usuários (um deles simulado por script, sem UI) antes de considerar a feature pronta — não é um
caso hipotético, é o fluxo real de "alguém te manda a primeira mensagem".

## Locação só trava o período quando é paga, não quando é aprovada

Antes do M3, uma locação `APROVADA` já bloqueava o item no período pra todo mundo. Agora
`STATUS_QUE_OCUPAM_PERIODO` é só `PAGA`/`EM_ANDAMENTO`: vários moradores podem pedir, e o dono pode
aprovar, o mesmo item no mesmo fim de semana — quem **paga primeiro** leva. É mais realista pro uso
(vários vizinhos interessados) e dispensa um job periódico de expiração ("cancela se não pagar em
48h"). Efeito colateral intencional: o painel do síndico, que reaproveita a mesma constante, passa a
mostrar como "locações ativas" só o que está de fato pago.

## A corrida entre dois pagamentos é resolvida no banco, com compare-and-swap

Ao confirmar um pagamento, a locação só vira `PAGA` via `updateMany` com a condição `status = 'APROVADA'`
na própria cláusula `where` — um `UPDATE ... WHERE status = 'APROVADA'` é uma leitura "atual" no
InnoDB, então duas transações concorrentes se serializam sozinhas e a segunda enxerga `count: 0`. Um
`findUnique` seguido de `update` **não** serviria: seria uma leitura sem trava, e as duas transações
poderiam ler `APROVADA` antes de qualquer uma gravar. Sem SQL cru nem `SELECT FOR UPDATE`, no mesmo estilo
de `$transaction` já usado em `saques.service.ts`. Quem perde a corrida fica com o `Pagamento`
marcado `PAGO_ORFAO` e um erro no log; o reembolso é manual (sem integração com a API de estorno do
Asaas, decisão de escopo). A mesma proteção garante que a entrega repetida do mesmo webhook é um
no-op.

## O webhook do Asaas sempre responde 200 depois de validar o token

Todos os outros controllers lançam erros de domínio e deixam o `errorHandler` virar 4xx/5xx. O webhook
é de propósito a exceção: se respondesse erro por um bug nosso, o Asaas reenviaria o mesmo evento
repetidamente (e pode até desativar a fila), e retry não conserta bug — só duplica ruído. Então ele
rejeita com 401 só token ausente/errado (e **nunca** compara `undefined === undefined`: sem
`ASAAS_WEBHOOK_TOKEN` configurado, rejeita tudo), e depois de autenticado captura qualquer falha, loga e
responde 200. Fica fora do `asyncHandler` por isso.

## Aviso de pagamento por socket, sem botão de atualizar

O webhook roda fora de qualquer requisição do navegador, então não há resposta HTTP pra avisar o
locatário que o pagamento foi confirmado. Em vez de um botão "Atualizar" (descartado por decisão de
produto: tudo automático), reaproveitamos a **sala pessoal** `usuario:<id>` do Socket.IO, a mesma das
notificações de conversa. `realtime/emitter.ts` guarda a instância do servidor de sockets criada em
`server.ts` pra que o serviço de pagamentos consiga avisar um usuário específico fora do ciclo de
conexão. São avisados quem pagou (`PAGA`), o dono do item e cada locatário que perdeu a corrida
(`CANCELADA`) — e a tela de Minhas locações atualiza sozinha.
