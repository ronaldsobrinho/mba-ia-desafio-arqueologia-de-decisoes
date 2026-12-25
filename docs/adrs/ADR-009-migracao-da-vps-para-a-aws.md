# ADR-009: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07

## Contexto

Desde 2019, a produção rodava "numa única VPS: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor". Em 2021-05-11, um commit prepara a aplicação para rodar atrás de um load balancer (69b2887). Em 2021-06-07, Rafael avisa no Slack, "pra registrar aqui", que a migração para a AWS tinha terminado na sexta anterior. A data desta ADR é a desse aviso, o primeiro rastro que nomeia a mudança.

**Needs Input:** por que o sistema saiu da VPS. As fontes registram a mudança só depois de pronta. Há sinais de aperto na VPS em 2020 (disco em 85%, banco "apertado"), mas nenhuma fonte os liga à migração.

## Opções consideradas

- AWS com serviços gerenciados (escolhida).
- **Needs Input:** outras opções. Nenhuma fonte diz se outro provedor, ou uma VPS maior, foi avaliado.

## Decisão

Levar a produção para a AWS: "RDS, ElastiCache, aplicação e worker rodando lá". A VPS seria desligada no dia 30 de junho de 2021, e o script de deploy dela saiu do repositório em cad4e26.

## Consequências

### Positivas

- Banco e Redis passaram a ser serviços gerenciados.
- Passou a ser possível rodar uma segunda instância da aplicação atrás do balanceador (2021-08-09).

### Negativas

- A segunda instância expôs o estado guardado no disco local: anexos que davam 404 e sessões perdidas. A correção exigiu as ADRs 010 e 011.

## Evidências

- Commits 69b2887 (2021-05-11) e cad4e26 (2021-06-08).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` (só no histórico).
- Rastros: `contexto/slack/arquitetura.md` (2020-05-06, 2021-06-07 e 2021-08-10), `docs/ARQUITETURA.md` (Infraestrutura), `docs/postmortems/2022-04-12-deploy-travado.md` (Contexto da infraestrutura).
