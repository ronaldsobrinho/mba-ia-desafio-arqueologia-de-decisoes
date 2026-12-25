# ADR-014: WhatsApp como canal principal dos lembretes, com SMS de fallback

- **Status:** Accepted
- **Data:** 2023-09-12
- **Amends:** [ADR-006](ADR-006-lembretes-por-sms-via-twilio.md)
- **Depends on:** [ADR-005](ADR-005-interface-unica-para-canais-de-lembrete.md)

## Contexto

As clínicas pediam WhatsApp desde 2020, quando foi adiado por ser burocrático (ADR-006). Um piloto com 40 clínicas em julho e agosto de 2023 mostrou queda de faltas: "faltas caíram de 18% pra 11%".

**Needs Input:** como o piloto rodou. O primeiro commit do canal é de 2023-09-05 (174d1ba), depois do período informado, e nenhuma fonte explica qual código ou ferramenta o piloto usou.

## Opções consideradas

- **WhatsApp direto na Cloud API da Meta, com SMS de fallback** (escolhida).
- **Continuar só no SMS.** Descartada: "é caro por mensagem e paciente lê muito menos que whatsapp".
- **WhatsApp por um BSP (intermediário).** O time olhou dois. Descartada: "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente".

## Decisão

"a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback". O WhatsApp só vai para paciente com `aceita_whatsapp` marcado. Sem o aceite, ou se o envio falhar, sai SMS. A ADR-006 continua valendo, com o SMS em novo papel.

## Consequências

### Positivas

- Menos faltas nas clínicas do piloto, de 18% para 11%.
- Integração simples: "template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete".

### Negativas

- O envio depende do aceite do paciente, que no lançamento só podia ser marcado no painel: "no app entra na próxima versão".
- O template precisa ser aprovado pela Meta.

## Evidências

- Commits 174d1ba (2023-09-05), e1dc55f (2023-09-06) e 16d93d2 (2023-09-12).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
