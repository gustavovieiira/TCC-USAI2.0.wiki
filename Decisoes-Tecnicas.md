# Decisões Técnicas

Registro das escolhas de engenharia que não são óbvias só de ler o código, o "por quê" por trás da
arquitetura. Para o histórico completo, dia a dia, veja
[`docs/progresso.md`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/docs/progresso.md) no
repositório; esta página resume as decisões que devem sobreviver mesmo que o diário cresça muito.

## Regra de negócio em `services/`, não no controller

Os controllers só traduzem `Request`/`Response` e chamam o service, nenhuma regra de negócio mora
ali. Isso permite testar toda a lógica (cálculo de valor, RN de sobreposição de datas, permissões de
dono/locatário) com o Prisma mockado, sem precisar de HTTP nem banco real. É o que viabiliza os
testes unitários rápidos que sustentam a meta de cobertura de 75% no backend.

## Erros de domínio tipados em vez de `throw new Error(string)`

`AppError`/`NotFoundError`/`UnauthorizedError`/`ForbiddenError`/`ConflictError`
([`errors.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/common/errors.ts))
carregam `statusCode` e `code` próprios. Um middleware central (`errorHandler.ts`) sabe transformar
cada um no status HTTP certo, sem `try/catch` repetido em cada controller.

## Remoção de item é lógica (soft delete), não física

Quando um morador remove um item do catálogo, o registro vira `ativo=false` em vez de ser apagado.
Um item removido pode ter locações no histórico; apagar o registro quebraria essas referências.

## Prometheus + Grafana em vez de um APM pago

É item obrigatório do playbook ("observabilidade") e roda de graça em Docker junto do resto da stack,
sem depender de conta em serviço externo.

**Painéis explicativos e a infraestrutura do servidor.** O primeiro painel só mostrava o backend, em gráficos sem explicação. Em produção o monitoramento
ficou em quatro painéis em português (Visão geral, Servidor, Contêineres e API), cada um com texto de ajuda e uma descrição em cada gráfico dizendo o que
mede, o que é normal e o que fazer, porque quem olha na banca ou no dia a dia nem sempre sabe ler uma métrica. A máquina é pequena (1 processador, 2 GB, 50 GB),
então os sinais que mais importam são a memória disponível, a carga por processador, o espaço de disco (com previsão de 7 dias) e as mortes por falta de
memória, e eles ganharam destaque. Os painéis são gerados e conferidos antes de ir ao ar: cada consulta de cada painel foi testada pelo próprio Grafana numa
cópia isolada no servidor, o que achou uma consulta vazia e o cAdvisor antigo que não enxergava os contêineres do Docker 29.

## Chat em tempo real via WebSocket reaproveitando o JWT do REST

O módulo de conversas (`apps/backend/src/modules/conversas/`) expõe o histórico via REST, mas o
envio/recebimento ao vivo é via Socket.IO
([`realtime/socket.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/realtime/socket.ts)).
Em vez de inventar um esquema de autenticação novo pro socket, o handshake usa o mesmo JWT de acesso
do REST (`verifyAccessToken`, extraído de `authGuard.ts` pra ser reaproveitado fora do ciclo HTTP),
um único mecanismo de autenticação para toda a API.

## Pagamentos (Asaas): implementados por último, com repasse manual e a taxa do Asaas descontada do dono

A integração com o Asaas, e a transição `APROVADA → PAGA` da locação, foi deliberadamente deixada
pro fim do desenvolvimento: é a peça mais arriscada (webhook, estado financeiro) e fazia mais sentido
construí-la depois que catálogo, locação, chat e saque estivessem estáveis e testados. Só PIX nesta
versão (menos estados de erro pra tratar), usando o sandbox do Asaas.

**O dinheiro passa pela plataforma e o dono recebe por saque manual.** O Asaas cobra o locatário e o
valor fica na conta da plataforma; o dono pede saque e o Admin aprova e paga fora do app, o fluxo de
saque que já existia, sem mudança. Descartamos o split/subconta automática do Asaas porque exigiria
que cada morador passasse por cadastro (KYC) no Asaas, e nada disso existe no modelo de dados.

**Taxa do Asaas descontada do dono, comissão opcional por condomínio, tudo gravado.** O locatário paga o valor cheio da
locação; o dono recebe o valor pago menos a taxa que o Asaas cobrou pelo PIX e, se o condomínio negociou uma comissão, menos essa
comissão (`calcularRepasse` em `locacoes.service.ts`). A primeira versão tinha uma taxa fixa de 10% (`valorTotal × 0,9`) e foi
retirada (ver [Sem taxa fixa](#sem-taxa-fixa-a-taxa-do-asaas-sai-do-dono-e-a-comissão-é-por-condomínio)). Ao montar o extrato ficou claro
que recalcular na hora faria o histórico mudar retroativamente; por isso a taxa do Asaas, a comissão e o líquido são **gravados na
locação** quando o pagamento confirma e registrados no livro-razão (ver [livro-razão](#a-taxa-do-condomínio-vai-pros-síndicos-registrada-num-livro-razão)).
Tudo é arredondado a centavos e `taxa do Asaas + comissão + líquido` fecha sempre com o valor pago, a mesma lógica de uma nota fiscal:
o valor do momento da venda não muda.

## Backend antes do frontend (a partir do M4)

Depois do módulo de autenticação (que já nasceu com UI), a decisão foi terminar os módulos de backend
que faltam (mensagens, saques, síndico, admin) antes de construir as telas correspondentes no
frontend, evita retrabalho de UI caso a API mude durante o desenvolvimento, e permite validar cada
regra de negócio via testes + chamadas diretas (curl / cliente WebSocket) antes de haver interface.

## Primeiro uso de `requireRole` (RBAC por papel)

O guard `requireRole(...papeis)` existia desde o M0 mas só passou a ser usado a partir do módulo de
saques (rotas de avaliação, aprovar/rejeitar, exclusivas do papel `ADMIN`). É o primeiro módulo do
projeto com controle de acesso por papel, não só por dono do recurso.

## Identidade visual própria em vez de tema genérico

O visual inicial (paleta azul/cinza, cantos arredondados, spinner circular) tinha cara de "SaaS
genérico", o oposto do que o playbook pede ("interface genérica ou desorganizada" é item de "o que deve
ser evitado"). A primeira resposta foi um sistema próprio batizado de "o mural da portaria" (terracota e
jade sobre papel, tipografia serifada, "canto recortado" como motivo). Ela foi **substituída** pelo visual
descrito em [Identidade visual: A Fachada](#identidade-visual-a-fachada), porque o resultado ainda parecia
genérico demais para quem avalia. Estados vazios usam texto de primeira pessoa em vez de mensagens
genéricas de sistema.

## Identidade visual: A Fachada

O redesenho total (em 5 etapas, um commit aprovado por etapa) partiu de uma imagem: **um prédio brasileiro
visto à noite, em que cada janela acesa é um vizinho com algo para emprestar**. Só o nome USAI era fixo; logo,
paleta, fonte e formas mudaram.

- **Paleta:** petróleo (`#0D3B44`, `#14505B`) para o prédio, açafrão (`#FFC24B`) para a luz das janelas, coral
  (`#FF6B4A`) para a ação principal, folha (verde) para confirmação e papel (`#FFF8EC`) para fundos claros. Os
  tokens `fachada-*` ficam em `tailwind.config.ts`; a versão completa está em `apps/frontend/DESIGN.md`.
- **Tipografia:** Bricolage Grotesque nos títulos e preços, Public Sans no texto e Caveat em anotações à mão.
- **Cena da tela inicial** (`CenaHero.tsx`): SVG do prédio com 16 janelas que acendem em sequência; cada janela
  com item é clicável e abre os detalhes, e uma cesta desce por uma corda entre os andares.
- **O prédio reaparece no produto:** no painel do síndico, as janelas acesas representam os moradores
  (`PredioMoradores.tsx`); nas telas de acesso, `JanelasAcendendo.tsx` repete o motivo.
- **Acessibilidade e movimento:** contraste conferido (textos amarelos sobre fundo claro usam o tom escuro),
  foco visível, rótulos nas janelas e `prefers-reduced-motion` desliga as animações.
- **Texto:** sem travessão nos textos da interface, sem depoimentos nem números inventados (ver
  [A tela inicial só promete o que o sistema faz](#a-tela-inicial-só-promete-o-que-o-sistema-faz)).

## A janela da tela inicial tremia sob o mouse

No SVG do prédio, cada janela era um `<g transform="translate(x y)">` com um efeito de hover feito em CSS
(`transform: scale(1.06)`). Uma propriedade `transform` de CSS **substitui** o atributo `transform` do mesmo
elemento, então ao passar o mouse a janela perdia o `translate`, deslizava para o canto do SVG, o mouse saía de
cima dela e ela voltava, em ciclo. A correção separa os dois papéis: o grupo de fora guarda a posição e o grupo
de dentro recebe o hover. Um teste (`CenaHero.test.tsx`) garante que o grupo clicável não tem `transform` e que o
de fora tem o `translate`. A regra vale para qualquer elemento SVG: posição e efeito CSS não podem dividir o
mesmo elemento.

## Contratação mais curta

A tela de contratação ficou longa demais depois do redesenho (cerca de 1.100 px no desktop, com o botão fora da
primeira tela). Os planos viraram **linhas compactas** (nome e limite à esquerda, preço mensal à direita), o
período virou um **seletor de uma linha** (nome, desconto e valor por mês) e os dados do síndico ficam em duas
colunas, num card de cerca de 955 px. No celular, o total a pagar aparece logo antes da declaração, para o valor
ser visto antes de confirmar. Campos, rótulos e regras são os mesmos.

## Node 24 e uma imagem de produção que nunca tinha subido

O Node 20 saiu de suporte em abril de 2026, então a aplicação migrou para o **Node 24** (CI, Dockerfiles,
`.nvmrc`, `engines` do `package.json` e `@types/node` 24). Efeito colateral: o `@types/node` 24 deixou de
trazer a biblioteca ES2022 para o TypeScript e o frontend passou a declará-la (`target` e `lib` `ES2022` no
`tsconfig.app.json`). A migração foi validada com `tsc`, lint, os dois builds, todos os testes e as imagens
Docker rodando. Ao subir a imagem do backend de verdade, apareceram dois defeitos antigos (cliente do Prisma não
gerado na imagem final e falta de `openssl` no Alpine) e um do `docker compose`, em que a `ASAAS_API_KEY`,
que começa com `$`, chegava vazia; ver [Deploy](Deploy#imagens-docker).

## Saldo de saque calculado dinamicamente, nunca armazenado

`SaquesService.calcularSaldo` soma os lançamentos do livro-razão que afetam o saldo de quem pede
(aluguel recebido já sem a taxa e, pro síndico, as comissões) e subtrai o que já foi aprovado/pago
(`APROVADO` e `PAGO`) e o que está em análise (`PENDENTE`), não existe uma coluna "saldo" na tabela
`User` pra manter sincronizada. Vantagem: rejeitar um saque "restaura" o saldo de graça (é só
matemática, não uma escrita a mais que alguém possa esquecer), e aprovar um saque não precisa de
nenhum passo extra de "debitar". O valor sai do saldo **na aprovação**, não só quando o PIX é
transferido: assim ninguém consegue pedir de novo o mesmo dinheiro enquanto o Admin ainda não pagou.
`solicitar` recalcula o saldo dentro de uma transação Prisma (`$transaction`) pra que duas
solicitações simultâneas não consigam, juntas, passar do saldo real disponível. O extrato é montado
das mesmas linhas, então tela de extrato e saldo nunca divergem.

## Saque em duas etapas: aprovar e depois marcar como pago

Antes, "aprovado" e "pago" eram a mesma coisa: o Admin aprovava e fazia o PIX por fora, mas o usuário
não tinha como saber se o dinheiro já tinha saído. O estado `PAGO` (com `pagoEm`) separa as duas
coisas: o Admin aprova, transfere o PIX e clica em "Marcar como pago", o que avisa o usuário e libera o
recibo. A migration converteu os saques `APROVADO` antigos em `PAGO` (eram "aprovado e pago por fora"),
senão ficariam eternamente "aguardando o PIX". Toda ação é auditada em `LogAuditoria`.

## Confirmação de pagamento por webhook **e** por conferência periódica

O webhook do Asaas exige uma URL pública; no ambiente de desenvolvimento (rede corporativa que
bloqueia túneis como o ngrok) ele simplesmente não chega. Em vez de contornar o bloqueio, o backend
ganhou uma conferência periódica: a cada 30 s consulta no Asaas (`GET /payments/{id}`) as cobranças
pendentes das últimas 2 semanas e confirma as já recebidas. `confirmarPagamento` já era idempotente
(`updateMany` guardado por status), então webhook e conferência convivem sem risco de confirmar duas
vezes, no deploy o webhook dá a resposta imediata e a conferência é a rede de segurança caso ele
falhe ou atrase. Só liga com `ASAAS_API_KEY` configurada e nunca roda duas conferências ao mesmo
tempo. Validado ponta a ponta no sandbox real (cobrança criada, PIX pago, locação virando `PAGA`,
saldo refletindo a taxa).

## Notificações persistidas que nunca derrubam a ação principal

Cada ação relevante gera uma `Notificacao` gravada (sino + página) e empurrada ao vivo pela sala
pessoal do Socket.IO. Duas decisões: (1) `NotificacoesService#notificar` **nunca lança**: a
notificação é consequência de algo que já deu certo (um pagamento confirmado não pode "desfazer"
porque o aviso falhou), então uma falha vira log; (2) os services recebem o `NotificacoesService` como
dependência **opcional**, o que manteve os testes antigos verdes sem alteração e permitiu testar cada
aviso (quem recebe, tipo e texto) separadamente. Notificação de outra pessoa responde 404, não 403, pra
não vazar que ela existe. Mensagens de chat ficam de fora de propósito (seriam ruído), têm o contador
de não lidas por conversa.

## Chat da locação e do Mural unificados, com não lidas gravadas

O chat da locação nasceu como um módulo próprio (`Mensagem`, rotas e eventos de socket à parte), com um
segundo chat, o do Mural, ao lado. Nos testes de usabilidade ficou claro que o usuário esperava ver
todas as mensagens num lugar só. O chat da locação virou uma `ConversaPrivada` com `locacaoId` único e
`expiraEm` opcional (sem expiração), criada na primeira vez que alguém abre a conversa
(`upsert` por `locacaoId`, que evita duplicar se os dois clicarem juntos). Um único tipo de sala de
socket, um único histórico, uma única lista. A migration copiou o histórico (mesmos ids e datas) antes
de apagar a tabela antiga. O "não lido" também deixou de viver só na memória do navegador: cada
participante tem um `LidoEm` na conversa, e não lidas = mensagens do outro depois dele, sobrevive a
recarregar a página e a trocar de aparelho.

## Recibo pela impressão do navegador, sem biblioteca de PDF

Os cards de saque e de aluguel abrem os detalhes e geram recibo. Em vez de uma biblioteca de PDF (mais
uma dependência pra manter), "Gerar recibo" chama `window.print()` com CSS de impressão que esconde
tudo menos o bloco do recibo, o diálogo do navegador já permite salvar em PDF. O card clicável
ignora cliques nos controles internos (botão, campo, formulário) e existe também um botão explícito
"Ver detalhes" pro teclado e leitores de tela; o fundo do modal só fecha quando o clique é nele mesmo
(corrige os avisos S6848 do SonarCloud sem perder acessibilidade).

## A taxa do condomínio vai pros síndicos, registrada num livro-razão

Quando a comissão passou a ir para o síndico do condomínio, "o que cada conta recebeu" deixou de
caber em colunas da locação. O `Lancamento` é um **livro-razão**: cada entrada numa conta é um
registro que não se edita, com a origem (locação), a base de cálculo, o percentual e, nas comissões,
em quantos síndicos foi dividida, pra responder "de onde veio, que taxa foi, quem recebeu" sem
reconstruir nada. Decisões: (1) os síndicos **ativos** do condomínio dividem em partes iguais, em
centavos, e o que sobra vai um centavo por vez pros primeiros, então a soma fecha sempre; (2) sem
síndico ativo a taxa fica com a USAI (conta com `userId` nulo), e o texto do lançamento diz isso;
(3) os lançamentos são gravados na **mesma transação** que passa a locação a `PAGA`, se gravar falhar,
a locação não avança sem o dinheiro registrado; (4) os aluguéis já pagos **não foram alterados**: a
migration os transformou em lançamentos com a taxa na conta da USAI, e conferimos que o saldo de
todas as contas ficou idêntico antes e depois; (5) o Admin vê o extrato de qualquer usuário (chave PIX
sem máscara, que ele usa pra pagar) e cada usuário vê só o próprio.

## Retirada e devolução: quem recebe aceita, o documento não muda e prova que não mudou

A locação nunca saía de `PAGA`: `EM_ANDAMENTO` e `CONCLUIDA` existiam no modelo, mas ninguém as
alcançava. Elas passaram a ser as consequências do aceite do termo de **retirada** (locatário
recebe) e de **devolução** (dono recebe). Quem entrega registra; quem recebe confere e assina, a
confirmação de quem recebe é a que vale. O aceite e o avanço da locação acontecem na mesma transação,
com compare-and-swap, então duas confirmações simultâneas ou uma locação que mudou no meio não geram
estado pela metade. Três mecanismos tornam o documento confiável: (1) um **snapshot** de item, partes
e locação gravado no registro, o documento não muda se o perfil ou o item mudarem depois; (2) o
histórico **só acrescenta**, e correção é uma **retificação** com autor e data, nunca uma edição; (3)
um **hash SHA-256** do documento inteiro + aceite, gravado ao concluir e reverificado a cada
abertura, adulterar o banco "em silêncio" faz o documento mostrar "divergência" (coberto por teste).
A ordenação das chaves do JSON que entra no hash é explícita, por unidade de código, pra que a
impressão digital de um documento já assinado nunca dependa de locale.

## Termos de responsabilidade versionados, e modelo até alguém revisar

Os textos dos termos são configuráveis pelo Admin, mas editar **nunca altera** uma versão existente:
cria a próxima, porque os aceites já dados apontam para a versão exata que a pessoa leu. Toda versão
nasce como `MODELO` (pendente de revisão jurídica) e o documento imprime esse aviso; só vira
`APROVADO` quando o Admin registra a revisão (quem e quando, auditado). Foi uma decisão deliberada
não apresentar cláusulas como validadas por quem não é jurídico: os textos iniciais são um ponto de
partida. A assinatura eletrônica é **simples**: o usuário reconfirma a senha, e o aceite guarda o
texto exato de cada declaração, a versão do termo, data/hora, uma assinatura SHA-256 e IP/navegador
(esses dois só aparecem pro Admin, e são dado pessoal, a empresa pode decidir parar de gravá-los). A
senha errada responde 403 (e não 401) porque o cliente HTTP trata 401 como sessão expirada e
derrubaria o login.

## Logo oficial por upload, sem SVG e sem recompressão

A identidade (logo, nome e rodapé institucionais) é configuração da plataforma, editável pelo Admin e
lida **sem login**: o login e a tela inicial já precisam dela. Sem nada configurado, vale a marca
padrão da USAI: o sistema nunca fica sem identidade. O upload aceita só PNG, JPEG e WebP (SVG pode
carregar script e virar XSS armazenado se aberto direto) e guarda o arquivo exatamente como veio, sem
recompressão, pra preservar qualidade e proporção; a imagem é exibida com altura fixa e largura
automática, sem distorcer. Ao trocar a logo, o arquivo antigo é apagado, e só se estiver dentro da
pasta de logos, nunca um caminho qualquer vindo do banco.

## CORS restrito às origens do front

A API e o WebSocket aceitavam qualquer origem (`cors()` e `origin: '*'`). Agora só o front autorizado:
por padrão `localhost:5173` (Vite ou o container do compose) e, em produção, as URLs de
`CORS_ORIGINS` (separadas por vírgula). Chamadas sem cabeçalho `Origin` (curl, servidor a servidor,
testes) seguem funcionando, o CORS é uma proteção do navegador. Esqueceu de configurar no deploy: o
front não consegue chamar a API, por isso a variável está na lista do [Deploy](Deploy).

## Auditoria de isolamento entre condomínios (RNF06)

Antes de mexer em qualquer coisa nova envolvendo dados sensíveis, foi feita uma auditoria dedicada:
conferido que `condominioId` nunca é lido de `req.body`/`query`/`params` em nenhum controller (sempre
vem do JWT assinado pelo servidor), que toda busca por id combina `id + condominioId` no mesmo
`where`, e que o servidor de WebSocket reaplica a mesma checagem antes de deixar um socket entrar
numa sala. Nenhuma violação encontrada. A única exceção, Admin USAI pode postar no mural de qualquer
condomínio informando o id, só é alcançável por contas com papel `ADMIN`, que nunca têm
`condominioId` fixo.

## Menu de conta como página, não dropdown

A primeira versão do chip de conta no header abria um pequeno dropdown com nome/e-mail/"Sair". Virou
uma página própria (`/perfil`) por dois motivos: o dropdown escondia informação que valia a pena
mostrar de verdade (saldo, contadores por papel), e uma página é mais simples de manter do que um
componente com `useEffect` de clique-fora e z-index pra gerenciar.

## Remoção de morador é lógica (soft delete), assim como item e condomínio

Quando o síndico remove um morador, o registro vira `User.ativo=false` em vez de ser apagado, mesmo
padrão já usado em `Item.ativo` e `Condominio.ativo`. Um morador removido pode ter itens publicados,
locações no histórico e mensagens trocadas; apagar o registro quebraria essas referências. Login e
refresh de token passam a rejeitar contas inativas com 401; o registro só some de `listarMoradores`.

## Notificação de conversa nova exige sala pessoal, não só a sala da conversa

A primeira versão do aviso em tempo real de "chegou mensagem" reaproveitava a sala socket.io por
conversa (`conversa:<id>`) que o chat já usava, cada cliente entrava nela via `conversa:entrar` ao
carregar a lista de conversas existentes. Isso falha exatamente no caso mais comum: a **primeira**
mensagem de uma conversa **nova**, porque quem recebe nunca entrou numa sala que não existia até
aquele momento. A correção foi dar a cada socket uma sala pessoal (`usuario:<id>`), entrada
automaticamente na conexão, e transmitir toda mensagem privada pra essa sala além da sala da conversa
(`realtime/socket.ts`, `ConversasService.buscarOutroParticipanteId`). Achado testando manualmente com
dois usuários (um deles simulado por script, sem UI) antes de considerar a feature pronta, não é um
caso hipotético, é o fluxo real de "alguém te manda a primeira mensagem".

## Locação só trava o período quando é paga, não quando é aprovada

Antes do M3, uma locação `APROVADA` já bloqueava o item no período pra todo mundo. Agora
`STATUS_QUE_OCUPAM_PERIODO` é só `PAGA`/`EM_ANDAMENTO`: vários moradores podem pedir, e o dono pode
aprovar, o mesmo item no mesmo fim de semana, quem **paga primeiro** leva. É mais realista pro uso
(vários vizinhos interessados) e dispensa um job periódico de expiração ("cancela se não pagar em
48h"). Efeito colateral intencional: o painel do síndico, que reaproveita a mesma constante, passa a
mostrar como "locações ativas" só o que está de fato pago.

## A corrida entre dois pagamentos é resolvida no banco, com compare-and-swap

Ao confirmar um pagamento, a locação só vira `PAGA` via `updateMany` com a condição `status = 'APROVADA'`
na própria cláusula `where`, um `UPDATE ... WHERE status = 'APROVADA'` é uma leitura "atual" no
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
repetidamente (e pode até desativar a fila), e retry não conserta bug, só duplica ruído. Então ele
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
(`CANCELADA`), e a tela de Minhas locações atualiza sozinha.

## Planos por número de contas, com períodos que dão desconto

O condomínio paga por **plano** (quantas contas de morador ativas cabem: 20, 60, 150 ou 300) e por
**período** (mensal, trimestral, semestral ou anual, com 0%, 5%, 10% e 20% de desconto). Contar **contas
cadastradas**, e não todos os moradores do prédio, é proposital: nem todo mundo se cadastra, e a tela inicial
pergunta "quantas pessoas devem usar a USAI?" para o síndico não comprar plano maior que o necessário.
Faixas, preços e descontos moram num único arquivo ([`planos.ts`](https://github.com/gustavovieiira/TCC-USAI2.0/blob/main/apps/backend/src/modules/assinaturas/planos.ts)); a cobrança, o limite e a vitrine leem dele,
então mudar um número não exige tocar em mais nada. O **preço contratado vale nas renovações** (fica gravado
na assinatura), mesmo que a tabela mude depois, e cada cobrança carrega o valor e os **dias** do período pago.

## Preços: posicionamento premium e o plano que se paga

Os valores (de R$ 149 a R$ 799 por mês) são **fictícios**, de um projeto acadêmico, e foram definidos pelo autor
para posicionar o produto como premium. Os descontos crescem com o prazo (o mensal é o mais caro por mês)
para incentivar pagamento adiantado.

Dois argumentos sustentam o preço, e vale conhecer os limites de cada um:

- **A taxa do Asaas é pequena perto da mensalidade.** Segundo um artigo do próprio Asaas, cobrar por PIX tem
  tarifa só quando o cliente paga: R$ 0,99 por cobrança nos três primeiros meses e R$ 1,99 depois. Isso é cerca
  de 1,3% do plano mais barato (R$ 149) e menos de 0,3% do mais caro. **Confirmado na prática** em produção: um PIX de R$ 5,00
  deixou R$ 3,01 na conta (R$ 1,99 de tarifa). A tabela pode mudar, então a taxa é lida do Asaas em cada pagamento, não fixada no código.
- **Uma comissão combinada pode ajudar a pagar o plano.** Se o condomínio negociar, por exemplo, 10% de cada locação, o plano de
  R$ 149 se paga sozinho com cerca de R$ 1.490 por mês em aluguéis entre os moradores. Quanto mais caro o plano, mais volume é
  preciso, então esse argumento é mais forte nos planos menores. A comissão é opcional (o padrão é 0%) e vale só para locações
  pagas pela plataforma, não para serviços combinados fora dela.

Não há comparação com preços de outros sistemas de condomínio nesta Wiki porque nenhuma foi levantada com
fonte; se a banca perguntar, esse é o ponto a pesquisar.

## O condomínio nasce inativo e só ativa quando o PIX é confirmado

Na contratação, o condomínio e a conta do síndico são criados **inativos**, junto com a cobrança no Asaas.
Só a confirmação do pagamento (webhook ou conferência periódica) ativa os dois e dispara o e-mail de acesso.
Assim ninguém usa a plataforma sem pagar, e uma contratação abandonada não vira condomínio fantasma: ela
fica pendente, e repetir a contratação com o mesmo e-mail retoma a mesma. Se o Asaas falhar logo depois de
gravarmos o cadastro, o cadastro é **desfeito** na hora. A confirmação é idempotente: o mesmo evento chegando
duas vezes não ativa nem soma período duas vezes (a cobrança só vira "paga" uma vez, via atualização
condicional).

## O acesso do síndico é um link para criar a senha, nunca uma senha por e-mail

Depois do pagamento, o síndico recebe um **link** para criar a própria senha, e não uma senha provisória.
Senha em texto num e-mail é má prática (fica na caixa de entrada, em backups e em encaminhamentos). O código
do link tem 32 bytes aleatórios (43 caracteres em base64url) e só o **hash SHA-256** dele fica no banco: quem
ler o banco não consegue usar um link pendente.

**O link não tem prazo: vale até o síndico criar a senha.** A versão anterior vencia em 48 horas e um reenvio
derrubava o e-mail anterior; no teste real isso fez o síndico clicar num link "inválido" e ficar sem saber o
que fazer. Agora qualquer e-mail enviado funciona até a senha ser criada; ao criá-la, **todos** os links
pendentes daquele síndico deixam de valer de uma vez (uma transação marca todos como usados). Se o link vier
**cortado** na hora de copiar e colar (o tamanho confere com os 43 caracteres), a resposta é
`TOKEN_INCOMPLETO` com uma explicação clara, em vez de um "link inválido" genérico; link já usado devolve
`SENHA_JA_CRIADA` e explica que o acesso agora é pela página **Entrar**, com e-mail e senha. O pedido de novo
e-mail na tela de acompanhamento tem intervalo de 1 minuto e é recusado depois que a senha foi criada.

## O e-mail só sai depois que o dinheiro cai, e leva o recibo

O e-mail de acesso é o comprovante de que o condomínio está ativo, então ele só é enviado quando o Asaas
confirma o **recebimento** do PIX (status `RECEIVED`): o webhook passa a distinguir `PAYMENT_RECEIVED` dos
demais eventos, e a conferência periódica só confirma cobranças `RECEIVED`. O e-mail traz o **recibo do
pagamento** (número, data e hora, forma, pagador com o CPF/CNPJ mascarado, plano, período, vigência e valor),
a explicação do login (e-mail e senha criada, pelo botão "Entrar") e os próximos passos.

O layout é feito de tabelas com CSS inline (clientes de e-mail não leem CSS externo nem SVG), a logo vai
**anexada ao e-mail** (`cid:`) porque imagem em `localhost` não carrega, e há uma versão em texto simples. Para
reduzir a chance de cair no spam: assunto específico com o nome do condomínio, cabeçalhos
`Auto-Submitted` e `X-Auto-Response-Suppress`, `Reply-To` configurável (`MAIL_REPLY_TO`) e o resultado de cada
envio registrado no log (aceito ou recusado, com a resposta do servidor). No teste com Gmail o primeiro e-mail
caiu no spam; por isso o e-mail e a tela de acompanhamento orientam a marcar "não é spam". **A solução de
verdade é um domínio próprio com SPF, DKIM e DMARC**, que fica para o deploy.

Dois comandos ajudam a conferir sem enviar para um cliente: `npm run smtp:testar -- voce@exemplo.com` valida a
conexão e o login do SMTP e envia o e-mail de acesso de teste para o endereço informado, e `npm run email:previa` gera
`previa-email-acesso.html` para ver o e-mail no navegador. A prévia grava sempre num arquivo de nome fixo,
sem aceitar caminho pela linha de comando (apontamento S8707, "path traversal", do SonarCloud).

## O Asaas não envia e-mail ao cliente

Ao criar o cliente no Asaas, as notificações dele ficam desligadas (`notificationDisabled`). No teste real o
Asaas mandou "Seu pagamento foi confirmado" para o e-mail informado **com o nome e o CPF do titular da conta
Asaas**, como se ele fosse o vendedor, e ainda duplicava o que a USAI já envia. A USAI avisa o cliente por
conta própria, com o recibo. Um ponto que continua: a página da fatura do Asaas (o comprovante do PIX) mostra o
nome do titular da conta; para esconder isso seria preciso uma conta com CNPJ, decisão do deploy.

## "Esqueci minha senha": link curto, uso único e resposta que não entrega nada

Quem perde a senha pede um link em `/esqueci-senha`. O link vale **1 hora** (muito menos que o de primeiro
acesso, porque aqui já existe uma senha a proteger) e serve uma vez. Escolhas de segurança:

- A resposta é **sempre a mesma** (202 e a mesma mensagem), exista a conta ou não, e o e-mail é enviado em
  segundo plano. Nem o texto nem o tempo de resposta revelam quais e-mails estão cadastrados.
- Só o hash SHA-256 do código fica no banco, como no link de primeiro acesso.
- Limites: 1 pedido por minuto por conta e 10 por hora por IP. Conta desativada não recebe o e-mail.
- O link tem um **tipo** (`tokens_acesso.tipo`: `ACESSO` ou `REDEFINICAO`): um não serve no lugar do outro.
- Ao trocar a senha, todos os links pendentes da conta deixam de valer. Não há login automático: a pessoa
  volta para **Entrar** e usa a senha nova, o que evita que um link vazado já abra uma sessão.

## Canais de suporte num lugar só

O e-mail e o WhatsApp de suporte moram em `apps/frontend/src/lib/suporte.ts` e aparecem no rodapé da tela
inicial, nas telas de acesso (entrar, cadastro, criar senha, contratar), no cabeçalho de quem está logado
(botão "Suporte" que abre o WhatsApp com uma mensagem pronta) e no rodapé dos e-mails. No e-mail os contatos
estão escritos à parte (o backend não importa código do frontend), então trocar um contato exige mexer nos dois
lugares.

## Testes automatizados nunca mandam e-mail de verdade

O `.env` local tem o SMTP configurado e o Prisma carrega o `.env` sozinho, então um teste que chegasse ao
`SmtpMailer` enviaria e-mail real. Aconteceu uma vez, ao testar o "esqueci minha senha". Por isso
`tests/setupEnv.ts` (configurado em `setupFiles` do Jest) esvazia `SMTP_HOST` antes de cada arquivo de teste:
sem host, o e-mail só vai para o log.

## O build compilado precisa trocar o alias `@/`

O código usa `@/` como atalho de importação. O `tsc` não reescreve esse atalho no JavaScript gerado, então
`node dist/server.js` quebrava com `Cannot find module '@/common/cors'`, e isso só aparece ao rodar o build
(os testes e o `tsx` entendem o alias). O script de build agora roda `tsc` e depois `tsc-alias`, e o
Dockerfile do backend usa o mesmo caminho.

## Suspensão por falta de pagamento: o morador para, o síndico continua entrando

Mensalidade vencida há mais de 5 dias suspende a assinatura e inativa o condomínio. **Moradores não conseguem
entrar** (nem renovar a sessão), mas o **síndico continua entrando**, porque é ele quem precisa pagar para
reativar. Pagar reativa na hora, a partir da data do pagamento. Condomínios criados antes dos planos não têm
assinatura e nunca são suspensos.

## O valor mínimo de R$ 5,00 vem do Asaas, não de um palpite

Ao testar um plano de R$ 2,00 no sandbox, o Asaas respondeu que a cobrança "não pode ser menor que R$ 5,00".
Esse é o piso, então ele virou regra da plataforma: **diária mínima de R$ 5,00** ao publicar ou editar um
item. Como toda locação tem pelo menos 1 dia, a diária mínima garante que o total sempre possa ser cobrado.
A regra vive em `common/valores.ts` e é aplicada em três pontos: o schema do item, o pedido de locação (que
protege itens antigos com diária menor) e a geração da cobrança, que nem chama o Asaas se o total estiver
abaixo. No frontend o mesmo valor está em `features/itens/valores.ts`; os dois precisam ficar iguais.

## O plano de teste fica atrás de uma chave de ambiente

Para validar a conta do Asaas em produção sem comprar um plano de verdade, existe o plano `TESTE` (R$ 5,00,
até 3 contas). Se ele fosse público, qualquer visitante poderia contratar um condomínio por R$ 5 e o produto
perderia o valor que o preço premium quer passar. Por isso ele só aparece (na vitrine e na contratação)
quando `PLANO_TESTE_ATIVO=true`, aparece num card separado e **nunca é recomendado** pelo calculador. É para
ligar durante o teste e desligar depois; assinaturas já criadas nele continuam funcionando.

## Nova tentativa na chamada ao Asaas só quando o pedido não chegou

Em desenvolvimento a chamada ao Asaas falhava de vez em quando por DNS e conexão instáveis na rede
(`ENOTFOUND`, `UND_ERR_CONNECT_TIMEOUT`), em rajadas curtas. O cliente agora tenta de novo, **até 3 vezes com
pausa crescente**, mas **só** nos erros em que o pedido comprovadamente não chegou ao Asaas (conexão
reaproveitada já fechada, recusa, DNS, timeout ao conectar). Erro devolvido pelo Asaas e timeout de resposta
**nunca** são repetidos: repetir uma cobrança que talvez tenha sido criada duplicaria o pedido. Cada falha vai
para o log com o código do erro.

## A tela inicial só promete o que o sistema faz

A pedido do autor, a tela pública passou a explicar a plataforma, a segurança e a possibilidade de o condomínio ganhar uma comissão combinada (no
condicional: "pode ganhar", nunca "ganha"). A regra
foi **afirmar só o que existe**: sem depoimentos nem números de usuários (seriam inventados) e sem promessa de
validade jurídica do termo. Serviços como eletricista e maquiadora aparecem como o que são: uma **vitrine** no
catálogo, combinada pelo chat privado, sem pedido nem pagamento pela plataforma (ver
[Serviços no catálogo](#serviços-no-catálogo-vitrine-e-conversa-sem-pix)).

## Listas com rolagem própria e filtros com contagem

Listas longas (catálogo, mural, locações, conversas, comentários, moradores) esticavam a página inteira. O
componente `ListaRolavel` limita a altura à janela e rola por dentro, mantendo cabeçalho, filtros e formulários
sempre à vista; ele é focável pelo teclado (`role="region"` + `tabindex`), pois uma região rolável precisa de
foco para ser rolada sem mouse. `FiltroChips` traz filtros em botões com contagem (`aria-pressed`). Junto
vieram melhorias de uso: o catálogo busca por categoria, descrição, fabricante e modelo (antes só o título,
embora o campo prometesse mais), as locações filtram por situação e o mural por tipo.

## Limitador de requisições nas rotas públicas

A contratação é pública e cada uma cria cliente e cobrança no Asaas, então ela tem um limitador por IP (8 por
hora); o reenvio do acesso (10 por hora) e o "esqueci minha senha" (10 por hora) também têm o seu. É **em memória**, suficiente para uma instância; atrás de proxy é preciso informar `TRUST_PROXY`, e
com várias instâncias seria necessário um armazenamento compartilhado. Fica desligado nos testes automatizados
(o teste do próprio limitador o liga explicitamente). Os limites de login e de PIN são de outro tipo, descritos em
[Limites que contam só as falhas](#limites-que-contam-só-as-falhas).

## Segurança da informação: o servidor não sobe inseguro

Em produção o backend **recusa iniciar** sem `JWT_ACCESS_SECRET` e `JWT_REFRESH_SECRET` (diferentes entre si e com 32
caracteres ou mais), sem `CORS_ORIGINS` e, com o Asaas ligado, sem `ASAAS_WEBHOOK_TOKEN` (`common/config.ts`). Antes,
a falta de um segredo caía em um valor padrão do código, e quem o conhecesse poderia forjar um login de Admin. Falhar
no início é melhor do que rodar inseguro sem ninguém notar. Em desenvolvimento os valores padrão continuam valendo.
Dois detalhes que acompanham: o algoritmo do JWT é fixado em HS256, e a comparação do PIN e do token do webhook é
feita em tempo constante, para o tempo de resposta não revelar quantos caracteres batem.

## Limites que contam só as falhas

O PIN do condomínio tem 4 dígitos e a senha pode ser adivinhada por tentativa e erro, então login e cadastro ganharam
limites que **só contam as respostas de falha** (`limitarFalhas` em `common/rateLimit.ts`): quem acerta de primeira nunca
é barrado. No login são 8 falhas por conta e 40 por endereço, em 15 minutos; no cadastro, 10 falhas por endereço e 20
por condomínio, em uma hora (um acerto zera a contagem da conta e do condomínio, nunca a do endereço). Também há limite
na renovação da sessão, na troca de senha e na exclusão de conta (senha errada). Como o limite é por endereço, o
`TRUST_PROXY` precisa dizer **quantos proxies** ficam na frente da API (um número, nunca `true`); sem isso todos os
visitantes parecem ter o mesmo IP, ou o IP pode ser forjado.

## Sessões que podem ser derrubadas

O refresh token vale 7 dias e antes não havia como cancelá-lo. A conta ganhou um `tokenVersion`: o refresh token guarda
esse número e só vale enquanto ele não mudar. **Sair da conta** (`POST /api/auth/logout`) e **trocar a senha** pelo link
do e-mail aumentam o número e derrubam as sessões de todos os aparelhos. O token de acesso dura 15 minutos e expira
sozinho. O login de um e-mail que não existe compara a senha com um hash falso, para levar o mesmo tempo da senha errada.

## Senha e entradas

A senha tem de 8 a 72 caracteres (o bcrypt ignora o que passa de 72) e uma lista curta de senhas óbvias é barrada
(`12345678`, `password`...); o front mostra o motivo, em vez de só "Dados inválidos". Todos os campos de texto têm tamanho
máximo, o corpo da requisição é limitado a 100 kb e um corpo grande demais ou um JSON malformado dá 413 ou 400, não 500.

## Uploads: o conteúdo manda, não o tipo declarado

O navegador informa o tipo do arquivo (`image/png`), mas qualquer um pode mentir. Depois do upload, o servidor lê os
primeiros bytes e só aceita JPEG, PNG ou WebP de verdade; qualquer outra coisa é apagada e recusada. Além disso o
anúncio só aceita imagens que foram enviadas pela própria plataforma (`/uploads/itens/...`): uma imagem hospedada em
outro site serviria para rastrear quem abre o anúncio.

## Cabeçalhos de segurança e política de conteúdo (CSP)

A API responde com uma CSP restritiva (`default-src 'none'`), `Permissions-Policy`, `Cross-Origin-Opener-Policy` e
`Cache-Control: no-store` em tudo que está em `/api` (dados pessoais e financeiros não ficam em cache). O nginx do front
envia a CSP do site: script só do próprio endereço, estilos e fontes só do site e do Google Fonts, e conexões e imagens
só para a origem da API. Essa origem varia por ambiente, então o nginx lê `API_ORIGIN` e `API_WS_ORIGIN` ao iniciar
(`nginx.conf.template`). A política foi testada no navegador com o build de produção e os mesmos cabeçalhos, em todas as
telas, sem nenhuma violação. O endpoint `/metrics` só responde para a rede interna (o Prometheus, no Docker).

## Dependências e a esteira

As dependências que vão para produção estão sem falhas conhecidas (Zod 4, React Router 7 e multer 2 vieram dessa
revisão). O CI roda `npm audit --omit=dev --audit-level=high` e falha se uma dependência de produção tiver falha alta
ou crítica; o Dependabot abre PRs semanais. Sobram avisos de nível baixo e moderado só em ferramentas de desenvolvimento
(ESLint e Jest), que não vão para o servidor. O contêiner do backend roda como o usuário `node`, não como root.

## LGPD: aceite registrado, cópia dos dados e exclusão por anonimização

- **Documentos públicos:** `/termos` (Termos de Uso) e `/privacidade` (Política de Privacidade), escritos a partir do que
  o sistema realmente coleta e faz (dados, bases legais, compartilhamento com o Asaas, prazos, direitos). Ficam
  linkados nas telas de acesso, no rodapé da tela inicial e no perfil.
- **Aceite com prova:** o cadastro do morador exige marcar o aceite, e a declaração da contratação do síndico inclui o
  aceite. O servidor grava a data e a versão (`aceitouTermosEm`, `versaoTermos`); mudar o texto muda a versão.
- **Cópia dos dados** (`GET /api/privacidade/meus-dados`): um arquivo JSON com o perfil, anúncios, locações, posts,
  comentários, mensagens, saques, lançamentos, notificações e aceites da pessoa, sem a senha.
- **Exclusão** (`POST /api/privacidade/excluir-conta`): **anonimiza** em vez de apagar a linha. Nome, e-mail, CPF, chave
  PIX e apartamento deixam de existir, os anúncios saem do ar, o que a pessoa escreveu no Mural e as notificações são
  apagados e as sessões caem. Os registros financeiros, as locações e os documentos de retirada e devolução continuam,
  sem identificar ninguém: a LGPD permite guardar o que a lei manda (art. 16, I) e esses registros protegem a outra
  parte de cada transação. A exclusão pede a senha e é barrada enquanto houver locação em andamento, saque em aberto,
  saldo a sacar ou assinatura de condomínio sob a responsabilidade da pessoa, para ninguém ficar sem destino para o
  dinheiro. Administradores não se excluem por aqui.
- **Aceite uma vez só:** o aceite é pedido antes de criar a conta e fica registrado no usuário, com data e versão, e
  aparece no perfil. Contas de síndico criadas pelo Admin não passam pelo cadastro e ficam sem esse registro.
- **Contato do titular:** hoje é o e-mail de suporte.

## A USAI fica por fora da responsabilidade pelos itens

A plataforma conecta vizinhos, mas não é parte do empréstimo. A seção 5 dos Termos diz que perda, furto, roubo, dano,
defeito, atraso e qualquer prejuízo ligado ao item são de responsabilidade **exclusiva de quem empresta e de quem
aluga**, que resolvem entre si, de comum acordo (conserto, substituição, pagamento do valor, desconto, perdão ou outra
solução). A USAI não media, não decide, não garante e não oferece seguro nem caução; se as partes quiserem, o síndico
pode ajudar como mediador. O mesmo sentido está nas cláusulas do termo de retirada e devolução (nova versão, migration
`20261109100000_termo_locacao_usai_fora_da_relacao`) e no **aviso curto** (`AvisoResponsabilidade`) mostrado ao pedir e
ao anunciar, com link para a regra completa. Foi uma decisão do autor, para não responder por itens danificados ou
roubados.

## Serviços no catálogo: vitrine e conversa, sem PIX

Moradores podem anunciar serviços (eletricista, maquiagem, unha, aulas...), cobrando por hora ou por serviço. Entre
"vitrine + conversa" e "serviço com pedido e pagamento", ficou a primeira: quem se interessa fala com quem presta pelo
chat e combinam data e pagamento por fora. Motivos: o fluxo de locação (retirada, devolução, termo, PIX, taxa) foi feito
para um objeto que muda de mãos e não faz sentido para uma hora de trabalho; cobrar pela plataforma traria
responsabilidade sobre a qualidade do serviço; e a USAI fica fora, como nos itens (item 5.7 dos Termos).

No modelo, o anúncio ganhou `tipo` (`ITEM` ou `SERVICO`) e `unidadeCobranca` (`DIA`, `HORA`, `SERVICO`) numa migration
aditiva (`20261109200000_catalogo_de_servicos`): o que já existia continua sendo item por dia. O piso de R$ 5,00 vale só
para item, porque vem do PIX; serviço não passa por PIX. O servidor protege a regra: pedir locação de um serviço devolve
400 `SERVICO_NAO_ALUGAVEL`, mesmo que alguém chame a API direto.

## A sessão se renova sozinha

O token de acesso dura 15 minutos, e o front nunca usava o token de renovação: passado esse tempo toda tela mostrava
"Token inválido ou expirado" até a pessoa sair e entrar de novo. Agora o cliente HTTP trata a resposta 401 com o código
`TOKEN_INVALIDO`: renova com o token de renovação e repete a chamada. Várias chamadas vencidas ao mesmo tempo
**compartilham uma única renovação** (senão uma consumiria o token das outras). Se a renovação falha, a sessão é
limpa e a pessoa volta ao login. O código `TOKEN_INVALIDO` existe para o front não confundir token vencido com "senha
incorreta" (que também é 401), e o socket lê o token de novo a cada conexão, em vez de guardar o antigo.

## Fotos no Mural

O post aceita até 4 fotos, com as mesmas defesas dos anúncios: o servidor lê os primeiros bytes e só aceita JPEG, PNG
ou WebP de verdade (um HTML com extensão `.png` é recusado e apagado) e o post só aceita endereços de
`/uploads/mural/`, nunca de outro site (que serviria para rastrear quem abre o post). A foto é enviada primeiro e o post
leva só os endereços, guardados na coluna JSON `pedidos.imagens` (migration `20261109300000_mural_com_imagens`). Para
não deixar arquivo esquecido no disco, excluir um post apaga as fotos dele, e a exclusão de conta (LGPD) apaga as fotos
dos posts e dos anúncios da pessoa. Essa limpeza (`removerArquivosDeUpload`) resolve o caminho e só apaga dentro da pasta
de uploads, então um endereço adulterado como `../../` não consegue apagar nada fora dela.

## Sem taxa fixa: a taxa do Asaas sai do dono e a comissão é por condomínio

A regra "10% de cada locação vai para o condomínio" foi retirada. O autor prefere **negociar o percentual com o síndico de cada
condomínio**, então ele deixou de ser uma constante e virou um dado do condomínio (`percentualComissao`, de 0 a 100, padrão 0),
alterável **só pelo Admin**. Todo condomínio **começa com 0%**, seja cadastrado pelo Admin ou criado pela contratação do síndico, e o percentual é negociado depois; até lá, o que prevalece é a taxa do Asaas. Decisões: (1) o dono recebe o valor pago menos as taxas do Asaas, como o autor pediu ("100 menos as taxas do
Asaas"); (2) a taxa do Asaas **não é um valor fixo no código**: o backend consulta a cobrança ao confirmar o pagamento e usa
`value - netValue`, que é o que o Asaas realmente cobrou; se a consulta falhar, o aluguel confirma mesmo assim (um PIX pago não pode ficar
sem efeito) com taxa 0 e um aviso no log; (3) a comissão é calculada sobre o **valor pago** e sai da parte do dono; (4) ela é limitada ao que
sobra depois da taxa do Asaas, então o líquido nunca fica negativo (um aluguel de R$ 5 com comissão de 100% deixa R$ 3,01 para o síndico e
0 para o dono, em vez de um saldo negativo); (5) só vale para aluguéis pagos dali em diante, e cada locação guarda `taxaAsaas`,
`taxaPlataforma` e `valorLiquido`, então o histórico não muda; (6) os textos da tela inicial, dos planos e dos Termos deixaram de prometer
10% e passaram ao condicional, e a versão dos Termos virou `2026-11-09.2`. Um ponto de atenção para a regra do aluguel mínimo de R$ 5: a
taxa de R$ 1,99 pesa 40% num aluguel desse valor, e o dono recebe R$ 3,01.

## Produção: Asaas ligado e e-mail pelo Resend, porque a DigitalOcean bloqueia SMTP

O Asaas de produção foi ligado com a chave guardada só no `.env` do servidor (digitada num terminal, nunca em chat nem em arquivo), o
webhook foi registrado por API (URL `https://usainet.com.br/api/webhooks/asaas`, token compartilhado, eventos `PAYMENT_CONFIRMED` e
`PAYMENT_RECEIVED`) e um webhook antigo, de uma versão anterior do sistema, foi apagado da conta para o Asaas não ficar entregando avisos
a uma rota que não existe mais. O teste com um PIX real de R$ 5,00 passou ponta a ponta (cobrança paga, condomínio ativado, e-mail do
síndico entregue).

O e-mail precisou mudar: a DigitalOcean **bloqueia as portas 25, 465 e 587** de saída em droplets (o teste de conexão com o Gmail travava, e a
porta 443 funcionava normalmente como controle). Em vez de abrir um chamado de desbloqueio, o envio passou ao **Resend** na porta 2587, que
não é bloqueada, enviando como `nao-responda@usainet.com.br` com respostas para o e-mail de suporte. Mandar como `@gmail.com` por um serviço
de terceiros tende a cair no spam, então o domínio da USAI foi verificado no Resend com SPF, DKIM e DMARC (registros no DNS da DigitalOcean).
O código não mudou: só as variáveis `SMTP_*` do `.env`.

## Financeiro da plataforma: as vendas separadas das locações, e o "saiu" é a taxa do Asaas mais as despesas lançadas à mão

O Admin precisava acompanhar o dinheiro **da própria plataforma** (as mensalidades que os síndicos pagam), e não o das locações entre moradores,
que já tem a aba Financeiro e o livro-razão. Por isso a aba **Plataforma** é separada e só olha `cobrancas_assinatura`. Decisões: (1) o "saiu" é a
**taxa do Asaas de cada mensalidade** (lida do Asaas ao confirmar o pagamento, com o mesmo helper dos aluguéis) mais as **despesas que o Admin lança
à mão** (servidor, domínio, e-mail...), escolha do autor entre contar só a taxa ou também as despesas; assim o resultado do mês é "entrou menos taxas
menos despesas"; (2) o mês é o de **Brasília**: o intervalo vai da meia-noite do dia 1 até a meia-noite do dia 1 seguinte em `-03:00`, e a despesa é
guardada ao meio-dia do dia informado, para cair no dia certo em qualquer fuso; (3) cada mensalidade paga vira um **recibo** com o mesmo número do
e-mail enviado ao síndico (`USAI-` mais 8 caracteres do id da cobrança), então o Admin e o síndico falam do mesmo documento; (4) a vigência paga
(`ativaAteApos`) é gravada na própria cobrança, porque a data de vencimento da assinatura muda a cada renovação e não dá para reconstruí-la depois;
(5) mensalidades anteriores à gravação da taxa ficam sem ela e **a tela avisa quantas são**, em vez de inventar um valor; (6) as assinaturas são
ordenadas do vencimento mais próximo ao mais distante e os filtros (7, 15 e 30 dias, vencidas, aguardando pagamento) são calculados no navegador, a
partir dos dias restantes que o servidor devolve, para o Admin trocar de filtro sem esperar uma nova consulta.
