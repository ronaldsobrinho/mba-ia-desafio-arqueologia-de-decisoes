# ADR-006: Lembretes por SMS via Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Amended by:** [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)
- **Depends on:** [ADR-005](ADR-005-interface-unica-para-canais-de-lembrete.md)

## Contexto

Helena conversou com seis clínicas e ouviu de todas que "paciente não lê e-mail". Uma delas, a Odonto Vila Mariana, mediu 22% de faltas em fevereiro de 2020.

## Opções consideradas

- **SMS por um provedor externo, o Twilio** (escolhida).
- **Continuar só no e-mail, mudando texto e horário.** Descartada: "o paciente não abre o e-mail, não é questão de horário".
- **WhatsApp.** Pedido por muitas clínicas, mas adiado: "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido".
- **Needs Input:** outros provedores de SMS. Rafael cita só o Twilio ("API simples e tem número brasileiro"), e nenhuma fonte diz se outros foram comparados.

## Decisão

Enviar os lembretes por SMS usando a API do Twilio, no lugar do e-mail. O SMS passou a ser o canal padrão da configuração em ecca671.

## Consequências

### Positivas

- O canal foi construído rápido: decidido em 2020-03-10 e em produção nas três parceiras em 2020-03-16.

### Negativas

- Custo por mensagem. Em 2023, Rafael resume o SMS assim: "é caro por mensagem e paciente lê muito menos que whatsapp".
- Dependência de um serviço externo: em 2024-03 o Twilio ficou instável e lembretes ficaram presos ou repetidos.

## Evidências

- Commits 8aad430 (2020-03-12) e ecca671 (2020-03-16).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16 e 2024-03-12), `contexto/slack/geral.md` (2023-09-12).
