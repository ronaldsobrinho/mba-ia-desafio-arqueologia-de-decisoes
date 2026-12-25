# ADR-005: Interface única para os canais de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10

## Contexto

Os lembretes saíam só por e-mail, e o time decidiu em 2020-03-10 passar a enviar SMS (ADR-006). Na mesma conversa, Helena Duarte avisou que outro canal viria depois: "e um dia vai ter WhatsApp, deixa preparado".

## Opções consideradas

- **Uma interface `CanalLembrete`, com uma implementação por canal** (escolhida).
- **Chamar o Twilio direto no job.** Descartada por Rafael: "então o job não chama o Twilio direto".
- **Needs Input:** outras formas de abstração. Nenhuma fonte diz se algo além da interface própria foi avaliado, como o sistema de notificações do Laravel.

## Decisão

O job de lembrete passa a depender da interface `CanalLembrete`, e cada canal é uma implementação dela: "quando vier whatsapp é só mais uma". O canal era único para todas as clínicas, configurado no ambiente.

## Consequências

### Positivas

- Em 2023, o WhatsApp entrou "como mais uma implementação do `CanalLembrete`", e o time registrou: "quase não mexemos no job".

### Negativas

- A clínica não escolhia o canal: "um canal pra todo mundo, configurado no .env".
- **Needs Input:** outros custos da interface. As fontes não registram nenhum.

## Evidências

- Commit 850b301 (2020-03-10).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/Canais/EmailCanal.php` (só no histórico).
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12).
