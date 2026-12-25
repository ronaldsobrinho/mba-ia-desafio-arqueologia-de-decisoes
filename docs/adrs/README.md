# Decisões arquiteturais da Horalis

Reconstrução das decisões tomadas entre 2019 e 2025, a partir do código, do histórico do git e dos rastros em `contexto/` e `docs/`. O que as fontes não respondem está marcado como **Needs Input** em cada ADR.

## Linha do tempo

| Nº | Título | Status | Data |
|---|---|---|---|
| 001 | [PostgreSQL como banco de dados](ADR-001-postgresql-como-banco-de-dados.md) | Accepted | 2019-04-01 |
| 002 | [Monólito Laravel com telas em Blade](ADR-002-monolito-laravel-com-telas-em-blade.md) | Accepted | 2019-04-02 |
| 003 | [Isolamento das clínicas com um schema por clínica](ADR-003-isolamento-por-schema-por-clinica.md) | Superseded | 2019-04-02 |
| 004 | [Fila no Redis com worker dedicado para os lembretes](ADR-004-fila-no-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 |
| 005 | [Interface única para os canais de lembrete](ADR-005-interface-unica-para-canais-de-lembrete.md) | Accepted | 2020-03-10 |
| 006 | [Lembretes por SMS via Twilio](ADR-006-lembretes-por-sms-via-twilio.md) | Accepted | 2020-03-10 |
| 007 | [API REST com versão na URL, dentro do monólito](ADR-007-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 |
| 008 | [Sanctum com token por dispositivo na API](ADR-008-sanctum-para-autenticacao-da-api.md) | Accepted | 2021-02-17 |
| 009 | [Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md) | Accepted | 2021-06-07 |
| 010 | [Anexos no S3 com download por URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 |
| 011 | [Sessões do painel no Redis](ADR-011-sessoes-no-redis.md) | Accepted | 2021-08-10 |
| 012 | [Criptografia de campo para CPF e notas clínicas](ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md) | Accepted | 2022-05-04 |
| 013 | [Base única com tenant_id e escopo global na aplicação](ADR-013-base-unica-com-tenant-id-e-escopo-global.md) | Accepted | 2022-05-20 |
| 014 | [WhatsApp como canal principal dos lembretes, com SMS de fallback](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md) | Accepted | 2023-09-12 |

As fontes não mostram nenhuma decisão arquitetural nova entre 2023-09-12 e o fim de 2025. O que houve nesse período está nos candidatos descartados.

## Relações entre as ADRs

A seta sai da ADR que declara a relação. Substituição e emenda aparecem nos metadados das duas ADRs e têm uma seta só no diagrama.

```mermaid
flowchart LR
    A001["ADR-001<br/>PostgreSQL como banco de dados"]
    A002["ADR-002<br/>Monólito Laravel com telas em Blade"]
    A003["ADR-003<br/>Isolamento das clínicas com um schema por clínica"]:::superseded
    A004["ADR-004<br/>Fila no Redis com worker dedicado para os lembretes"]
    A005["ADR-005<br/>Interface única para os canais de lembrete"]
    A006["ADR-006<br/>Lembretes por SMS via Twilio"]
    A007["ADR-007<br/>API REST com versão na URL, dentro do monólito"]
    A008["ADR-008<br/>Sanctum com token por dispositivo na API"]
    A009["ADR-009<br/>Migração da VPS para a AWS"]
    A010["ADR-010<br/>Anexos no S3 com download por URL pré-assinada"]
    A011["ADR-011<br/>Sessões do painel no Redis"]
    A012["ADR-012<br/>Criptografia de campo para CPF e notas clínicas"]
    A013["ADR-013<br/>Base única com tenant_id e escopo global na aplicação"]
    A014["ADR-014<br/>WhatsApp como canal principal dos lembretes, com SMS de fallback"]

    A003 -->|depends on| A001
    A006 -->|depends on| A005
    A007 -->|depends on| A002
    A008 -->|depends on| A007
    A010 -->|depends on| A009
    A010 -->|relates to| A011
    A011 -->|depends on| A004
    A011 -->|depends on| A009
    A013 -->|supersedes| A003
    A013 -->|depends on| A012
    A014 -->|amends| A006
    A014 -->|depends on| A005

    classDef superseded stroke-dasharray: 5 5
```

## Candidatos avaliados que não viraram ADR

Pela regra dos 3 Es, uma decisão pede ADR quando é **estrutural** (muda a forma do sistema), **evidente** (dá para ver no código ou na operação) e **estável** (veio para ficar). Cada item abaixo falha em pelo menos um deles.

| Candidato | Evidência | Por que ficou de fora |
|---|---|---|
| Busca de pacientes com Scout e Meilisearch | a08461f, 0494bd3, 8629f57; reverts a9de541, 307e564, c99efbb; `contexto/slack/geral.md` (2023-05-09 e 2023-06-06) | **Não é estável.** Era um teste com prazo combinado, revertido em três semanas: "não compensou". Nada dele está no código de hoje. |
| Troca do php-cs-fixer pelo Pint | d179407, 97ab0bf; `contexto/slack/geral.md` (2023-01-10) | **Não é estrutural.** Muda só a formatação do código. |
| Ajuste de timeout, tentativas e backoff dos jobs | 83763e2; `contexto/slack/arquitetura.md` (2024-03-12) | **Não é estrutural.** Ajusta parâmetros da fila decidida na ADR-004. |
| Correção do fuso dos lembretes | 81c9949; `contexto/slack/geral.md` (2022-11-08) | **Não é estrutural.** É a correção de um bug. |
| Upgrades de Laravel, PHP, PostgreSQL e Redis | 5f57d55, 2069974, 9cae2ef, 40d1dc9, 3962b4f, c83bd4a | **Não é estrutural.** É manutenção de versão das mesmas tecnologias. |
| GraphQL para o app e microsserviço da agenda | `docs/ARQUITETURA.md` (Próximos passos) | **Não é evidente.** Foi um plano de 2019 que nunca chegou ao código. |
| Evento de mudança de status do agendamento | 8aad4ed, 9c5c3ab, 3f24942 | **Não é estrutural.** Organiza código dentro do mesmo processo, com listeners síncronos, sem criar componente nem contrato externo. |
| Scheduler em contêiner próprio | d93c79b | **Não é estrutural por si só.** O agendamento já existia no cron da VPS e mudou de lugar logo depois da migração da ADR-009. O container aparece no HLD. |
| Remoção do canal de e-mail dos lembretes | 5b4aca3 | **Não é estrutural.** Apaga código sem uso desde 16d93d2, quando os canais passaram a ser só WhatsApp e SMS. |
| Sentry para erros | 2bc64ae | **Não é estrutural.** É uma ferramenta de apoio, que não muda como os componentes se organizam. A integração aparece no HLD. |

## Rascunho

[mapeamento.md](mapeamento.md) é o levantamento feito antes das ADRs. Fica aqui como registro do processo.
