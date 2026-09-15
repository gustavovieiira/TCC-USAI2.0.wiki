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

## Pagamentos (Asaas) adiados para uma fase final

A integração com o Asaas — e a transição de estado `APROVADA → PAGA` da locação — foi deliberadamente
deixada para o fim do desenvolvimento. É a peça mais arriscada (webhook, estado financeiro) e faz mais
sentido implementá-la depois que o restante do fluxo (catálogo, locação, chat, saque) estiver estável
e testado. Por isso a solicitação de saque hoje também não valida contra saldo real — não há ainda
pagamentos confirmados no banco pra calcular esse saldo contra.

## Backend antes do frontend (a partir do M4)

Depois do módulo de autenticação (que já nasceu com UI), a decisão foi terminar os módulos de backend
que faltam (mensagens, saques, síndico, admin) antes de construir as telas correspondentes no
frontend — evita retrabalho de UI caso a API mude durante o desenvolvimento, e permite validar cada
regra de negócio via testes + chamadas diretas (curl / cliente WebSocket) antes de haver interface.

## Primeiro uso de `requireRole` (RBAC por papel)

O guard `requireRole(...papeis)` existia desde o M0 mas só passou a ser usado a partir do módulo de
saques (rotas de avaliação — aprovar/rejeitar — exclusivas do papel `ADMIN`). É o primeiro módulo do
projeto com controle de acesso por papel, não só por dono do recurso.
