# ADR-011: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Depends on:** [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md), [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto

Com a segunda instância da aplicação no ar, usuários do painel eram deslogados sem motivo aparente. As sessões ficavam em arquivo no servidor: "trocou de instância, perdeu a sessão".

## Opções consideradas

- **Sessões no Redis** (escolhida).
- **Manter sessões em arquivo com uma única instância.** Foi só a contenção: "voltamos pra uma até resolver".
- **Needs Input:** outras opções, como sessão no banco ou afinidade de sessão no balanceador. Nenhuma fonte registra comparação.

## Decisão

Guardar as sessões "pro Redis, que a gente já tem no ElastiCache". A mudança é de configuração e "usa a conexão que já existe". O mesmo commit leva o cache para o Redis.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18 sem perda de sessão entre elas.
- Nenhum serviço novo foi necessário.

### Negativas

- **Needs Input:** custos percebidos pelo time. As fontes não registram nenhum. O que o código mostra é que fila, cache e sessão passaram a depender do mesmo Redis (`.env.example`).

## Evidências

- Commit 4e96d46 (2021-08-17).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18), `docs/postmortems/2022-04-12-deploy-travado.md` (Contexto da infraestrutura).
