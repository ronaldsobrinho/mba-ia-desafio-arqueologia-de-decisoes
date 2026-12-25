# ADR-007: API REST com versão na URL, dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Depends on:** [ADR-002](ADR-002-monolito-laravel-com-telas-em-blade.md)

## Contexto

A primeira versão do app do paciente precisava ver horários livres, marcar, listar e cancelar agendamentos, e o sistema só tinha telas em Blade. Um app instalado não se atualiza sob comando: "tem paciente que vai ficar meses com a versão velha instalada".

## Opções consideradas

- **REST com a versão na URL, `/api/v1`** (escolhida).
- **REST com a versão no header.** Marcos perguntou se não seria mais "correto". Descartada porque "na URL é mais fácil de enxergar no log e de rotear".
- **GraphQL.** Era o plano de 2019 em `docs/ARQUITETURA.md`: "App do paciente em React Native, consumindo uma API GraphQL". **Needs Input:** por que o plano foi abandonado. A conversa de 2021 não menciona GraphQL.

## Decisão

Criar uma API REST em `/api/v1`, no mesmo monólito: "a api mora no mesmo monolito, em routes/api.php". Mudança que quebre contrato vira `/api/v2`, com a v1 mantida até os pacientes atualizarem o app.

## Consequências

### Positivas

- O contrato aguentou a evolução do app: "o app 3.0 continua usando /api/v1, não precisou de v2" (2023-08-01).

### Negativas

- A v1 não pode ser quebrada, e uma v2 obrigaria a manter as duas no ar.
- No incidente de 2022-04-12, o erro 500 atingiu o painel e a API ao mesmo tempo, pela mesma coluna faltando.

## Evidências

- Commits e75f608 (2021-03-04), c1f87bc (2021-03-09), 5d1b376 (2021-03-11) e b267361 (2021-03-17).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24 e 2023-08-01), `docs/ARQUITETURA.md` (Próximos passos), `docs/postmortems/2022-04-12-deploy-travado.md`.
