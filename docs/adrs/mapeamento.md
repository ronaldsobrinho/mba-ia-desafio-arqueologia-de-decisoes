# Mapeamento de decisões candidatas (artefato intermediário)

Rascunho da investigação, anterior às ADRs. Não é uma ADR.
Regra usada: o histórico prova o que mudou e quando; só os rastros provam o porquê. Sem rastro, fica **Needs Input**.

Siglas: ATA19 = `contexto/atas/2019-04-02-kickoff-tecnico.md`; ATA22 = `contexto/atas/2022-05-20-reuniao-tenancy.md`; DPO = `contexto/emails/2022-05-03-dpo-criptografia.md`; ARQ = `contexto/slack/arquitetura.md`; GERAL = `contexto/slack/geral.md`; DOC19 = `docs/ARQUITETURA.md`; PM = `docs/postmortems/2022-04-12-deploy-travado.md`.

## Candidatas a ADR

| Nº | Decisão | Data proposta | Commits | Porquê | Lacunas e divergências |
|---|---|---|---|---|---|
| 001 | PostgreSQL como banco | 2019-04-01 | c5c258b | Nenhum rastro. ATA19 só diz "o Rafael já deixou configurado" | **Needs Input**: motivo e alternativas |
| 002 | Monólito Laravel com telas em Blade | 2019-04-02 | c5c258b, 92b00f0 | ATA19: domínio do time, prazo de 3 meses, telas simples. Alternativa: Node + SPA React | O commit 92b00f0 ("vamos de blade puro") é da véspera da ata |
| 003 | Um schema por clínica | 2019-04-02 | 3b304c1, 7a4da6a, 797ec44, 47031f4 | ATA19 e DOC19: orientação do advogado (LGPD). Alternativa: coluna `clinica_id` | Substituída pela 013 |
| 004 | Fila no Redis com worker dedicado | 2020-02-12 | e4cf1d5, 2fb26b9, d79772d, 8142e75 | ARQ 2020-02-11 e 12: envio síncrono passou de 10 min e duplicou lembretes. Alternativas: driver database, SQS, só `withoutOverlapping` | ARQ fala em worker em container na VPS; e4cf1d5 também traz config de supervisor direto na VPS |
| 005 | Interface `CanalLembrete` para os canais | 2020-03-10 | 850b301 | ARQ 2020-03-10: preparar para WhatsApp | Alternativas à interface não foram discutidas: **Needs Input** |
| 006 | Lembretes por SMS via Twilio | 2020-03-10 | 8aad430, ecca671 | ARQ 2020-03-10: paciente não lê e-mail, faltas em 22%. Alternativa: seguir no e-mail com outro horário | Outros provedores de SMS não aparecem: **Needs Input** |
| 007 | API REST com versão na URL, no monólito | 2021-02-17 | e75f608, c1f87bc, 5d1b376, b267361 | ARQ 2021-02-17: app instalado não atualiza à força. Alternativa: versão no header | DOC19 previa GraphQL; nenhum rastro explica o abandono: **Needs Input** |
| 008 | Sanctum (token opaco) na API | 2021-02-17 | 4381c6b, e75f608 | ARQ 2021-02-17: revogar é apagar a linha; pacote oficial. Alternativa: JWT com tymon/jwt-auth | O header X-Clinica combinado em 2021-02-18 caiu em 9356b12 |
| 009 | Migração da VPS para a AWS | 2021-06-07 | 69b2887, cad4e26, d93c79b | Nenhum rastro. ARQ 2021-06-07 só registra a conclusão | **Needs Input**: motivo, alternativas e quem decidiu |
| 010 | Anexos no S3 com URL pré-assinada | 2021-08-10 | 72295a3, 1eec607, 220dd2e | ARQ 2021-08-10: com duas instâncias, o arquivo ficava no disco de uma só | Alternativas não discutidas: **Needs Input** |
| 011 | Sessões no Redis | 2021-08-10 | 4e96d46 | ARQ 2021-08-10: sessão em arquivo se perdia entre instâncias; o Redis já existia | Alternativas não discutidas: **Needs Input** |
| 012 | Criptografia de campo em CPF e notas clínicas, com hash para busca | 2022-05-04 | 1be1d22, 98ff77d, 1896d92 | DPO: criptografia em repouso não cobre acesso pela aplicação; busca por CPF precisa continuar | Condição prévia da 013 |
| 013 | Base única com `tenant_id` e escopo global | 2022-05-20 | 396964c, e75b0d0, 08fab1a, f60eb60, 827b1b7 | PM e ATA22: migration de 5h30 em 380 schemas e estado misto no deploy. Alternativas: migrations em paralelo, banco por clínica, RLS | **Divergência**: GERAL 2023-10-17 diz que foi "pra economizar no RDS"; ATA22 diz que economia "Não foi motivo da escolha". Adotar a ATA22: é da data da decisão, escrita na reunião; a mensagem é de 17 meses depois, de quem não participou |
| 014 | WhatsApp (Cloud API da Meta) como canal principal, SMS de fallback | 2023-09-12 | 174d1ba, e1dc55f, 16d93d2 | GERAL 2023-09-12: faltas de 18% para 11% no piloto. Alternativas: só SMS, BSP | O piloto foi em julho e agosto de 2023, antes do primeiro commit do canal (174d1ba): **Needs Input** |

## Relações sustentadas pelas fontes

| De | Termo | Para | Fonte |
|---|---|---|---|
| 013 | supersedes | 003 | ATA22, 827b1b7 |
| 014 | amends | 006 | GERAL 2023-09-12, 16d93d2 |
| 013 | depends on | 012 | DPO item 4, ATA22 "Condição para a migração" |
| 014 | depends on | 005 | GERAL 2023-09-12 10:05 |
| 006 | depends on | 005 | ARQ 2020-03-10 10:24 |
| 008 | depends on | 007 | ARQ 2021-02-17 |
| 007 | depends on | 002 | ARQ 2021-02-17 10:03 ("mora no mesmo monolito") |
| 003 | depends on | 001 | 7a4da6a (`search_path`) |
| 011 | depends on | 004 | ARQ 2021-08-10 11:13 ("usa a conexão que já existe") |
| 010 | relates to | 011 | ARQ 2021-08-10 ("no mesmo movimento") |
| 010 | depends on | 009 | ARQ 2021-08-10 (bucket e role na AWS) |
| 011 | depends on | 009 | ARQ 2021-08-10 11:06 ("a gente já tem no ElastiCache") |

## Candidatos descartados (regra dos 3 Es)

| Candidato | Evidência | Critério que falha |
|---|---|---|
| Busca com Scout + Meilisearch | a08461f, 0494bd3, 8629f57; reverts a9de541, 307e564, c99efbb; GERAL 2023-05-09 e 2023-06-06 | Estável: teste de prazo combinado, revertido em três semanas |
| Troca do php-cs-fixer pelo Pint | d179407, 97ab0bf; GERAL 2023-01-10 | Estrutural: só formatação de código |
| Timeout, tries e backoff dos jobs | 83763e2; ARQ 2024-03-12 | Estrutural: ajuste de parâmetros dentro da decisão 004 |
| Correção do fuso dos lembretes | 81c9949; GERAL 2022-11-08 | Estrutural: correção de bug |
| Upgrades de Laravel, PHP, Postgres e Redis | 5f57d55, 2069974, 9cae2ef, 40d1dc9, 3962b4f, c83bd4a | Estrutural: manutenção de versão, sem mudar a arquitetura |
| GraphQL e microsserviço da agenda | DOC19, "Próximos passos" | Evidente: intenção de 2019 que nunca chegou ao código |

## Candidatos em dúvida

Decisão de 2026-12-25: nenhum vira ADR. Estão entre os descartados do índice.

| Candidato | Evidência | Por que há dúvida |
|---|---|---|
| Evento de mudança de status e listeners | 8aad4ed, 9c5c3ab, 3f24942 | Muda como os módulos conversam, mas é síncrono, interno e sem nenhum rastro do porquê |
| Scheduler em contêiner próprio | d93c79b | É um container de hoje, mas parece parte da 009; sem rastro do porquê |
| Remoção do canal de e-mail | 5b4aca3 | O e-mail deixou de ser usado como canal em 16d93d2; sem rastro do porquê |
| Sentry | 2bc64ae | Integração externa que permanece, sem rastro do porquê |
