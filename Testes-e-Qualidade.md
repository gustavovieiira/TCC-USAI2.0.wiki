# Testes e Qualidade

Cobertura medida em 24/11/2026, rodando cada suíte sozinha (as mudanças posteriores foram correções de segurança e de interface, sem alterar a contagem de testes). Os números mudam a cada entrega; o CI recalcula a cada push.

## Cobertura de testes

| | Ferramenta | Testes | Arquivos de teste | Cobertura (linhas de código executadas) | Meta do playbook |
|---|---|---|---|---|---|
| **Backend** | Jest + Supertest | 795 | 56 | **97,66%** | 75% |
| **Frontend** | Vitest + Testing Library | 537 | 55 | **87,22%** | 25% |

**O que a cobertura significa:** é a parte do código que foi *executada* pelos testes. Ela mostra o que foi exercitado, mas não prova
sozinha que não há bugs: o que dá confiança é a cobertura alta somada a testes que conferem as regras importantes (saldo, permissões,
pagamento, isolamento entre condomínios).

**Como os testes são feitos**

- **Backend:** testes de *service* (regras de negócio, com o Prisma simulado) e de *controller/rotas* (Supertest, sem banco real).
  Cada módulo tem os dois tipos.
- **Frontend:** testes de componentes e páginas com Testing Library, simulando o que o usuário vê e clica.

## Como rodar

Na raiz do repositório, **um de cada vez** (rodar os dois juntos sobrecarrega a máquina e causa falhas por tempo limite):

```bash
npm run test:backend
npm run test:frontend
```

Os relatórios visuais de cobertura ficam em `apps/backend/coverage/lcov-report/index.html` e `apps/frontend/coverage/index.html`.

## Esteira de CI/CD (GitHub Actions)

A cada *pull request* e a cada push na `main`, o GitHub Actions roda lint, tipos, testes e builds. Na `main`, depois de aprovada, a esteira
publica as imagens no GitHub Container Registry e atualiza o servidor por SSH (ver [Deploy](Deploy)). Execuções:
<https://github.com/gustavovieiira/TCC-USAI2.0/actions>

## Análise estática

O **SonarCloud** analisa o código a cada execução do CI (projeto `gustavovieiira_TCC-USAI2.0`, <https://sonarcloud.io/project/overview?id=gustavovieiira_TCC-USAI2.0>).
Situação na última análise (02/12/2026): *quality gate* **aprovado**, cobertura de **90,5%**, **0 bugs**, **0 vulnerabilidades**, **0 *code smells*** e
**0 *security hotspots***. O gate chegou a ficar reprovado por 3 bugs de confiabilidade (regra S9383, promessas do `navigate` sem tratamento de erro,
em `AppShell.tsx`, `NotificacoesPage.tsx` e `useConversaNotifications.ts`); foram corrigidos com `void` em 3 linhas. Os avisos já corrigidos estão
registrados em [Decisões Técnicas](Decisoes-Tecnicas).

## Dependências

O CI roda `npm audit` das dependências de produção. Em 02/12/2026 ele apontou vulnerabilidades altas no Socket.IO e no `ws` (usados no chat e
nas notificações em tempo real); as dependências foram atualizadas e o `npm audit` voltou a passar sem alertas altos. O Dependabot segue abrindo
PRs semanais de atualização.

## Demonstração (Demo Day)

Para o Demo Day há contas de demonstração em produção (cabeçalho "USAI TESTE TCC" e logo atualizada pelo Admin, sem alterar o código da
plataforma). Elas são desativadas depois do evento.

## Monitoramento

Prometheus coleta as métricas do backend, do servidor (node-exporter) e dos contêineres (cAdvisor), e o Grafana mostra **4 painéis em
português**. Em produção fica em `https://monitor.usainet.com.br`, com login próprio. Detalhes em [Deploy](Deploy#observabilidade-prometheus--grafana).
