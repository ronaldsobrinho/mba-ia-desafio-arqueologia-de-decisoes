# ADR-004: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12

## Contexto

Em fevereiro de 2020, pacientes recebiam o mesmo lembrete duas ou três vezes. O comando `lembretes:enviar` rodava pelo cron a cada 10 minutos e enviava os e-mails de forma síncrona. Em 2020-02-10 ele levou 14 minutos, então "a próxima execução começa antes da anterior acabar e as duas pegam os mesmos agendamentos".

## Opções consideradas

- **Fila no Redis com worker dedicado** (escolhida).
- **Só `withoutOverlapping` no agendamento.** Insuficiente: "resolve a duplicação, não o tempo". Entrou como complemento.
- **Fila no banco (driver database).** Descartada por Rafael: o polling e o lock na tabela de jobs, "isso pesaria no Postgres", e havia dúvida sobre em qual schema a tabela ficaria.
- **SQS.** Descartada porque a empresa não estava na AWS: "não vou abrir conta na aws só pra ter fila".

## Decisão

"fechado: redis + worker dedicado". O comando vira `lembretes:enfileirar`, que só seleciona os lembretes e despacha um job por lembrete na fila `notificacoes`. Um lock no cache impede despachar o mesmo lembrete duas vezes.

## Consequências

### Positivas

- O comando passou a rodar em 3 segundos (2020-02-17), e no dia seguinte não havia "nenhuma reclamação de duplicado desde ontem".
- No incidente de 2022-04-12, "Os jobs de lembrete ficaram no Redis e puderam ser reprocessados".

### Negativas

- Dois processos a mais para operar, o Redis e o worker.
- A configuração de tempo entre job e worker virou ponto de falha: em 2024-03, "o worker matava o job antes, ele voltava pra fila, e às vezes o SMS já tinha saído". Os parâmetros foram ajustados em 83763e2.

### Divergência sobre a implantação

O Slack descreve o worker em produção num container ("worker rodando no container `worker`, com supervisor reiniciando se cair"). O commit e4cf1d5 traz uma configuração de supervisor que roda o worker direto na VPS. A divergência é sobre a operação da época, não sobre o motivo. Esta ADR adota só o que as duas fontes sustentam: um worker dedicado, reiniciado pelo supervisor.

## Evidências

- Commits e4cf1d5 (2020-02-12), 2fb26b9 (2020-02-13), d79772d (2020-02-17) e 8142e75 (2020-02-27).
- Arquivos: `docker-compose.yml`, `config/queue.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `scripts/supervisor/horalis-worker.conf` (só no histórico).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18 e 2024-03-12), `docs/postmortems/2022-04-12-deploy-travado.md`.
