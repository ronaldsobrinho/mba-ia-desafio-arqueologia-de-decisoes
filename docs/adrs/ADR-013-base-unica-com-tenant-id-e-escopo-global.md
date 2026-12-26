# ADR-013: Base única com tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Supersedes:** [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
- **Depends on:** [ADR-012](ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md)

## Contexto

Em 2022-04-12, um deploy ficou cerca de 5h30 migrando 380 schemas, um por clínica. Nesse intervalo, clínicas ainda não migradas recebiam erro 500. O postmortem pediu a revisão do modelo, e a reunião de 2022-05-20 fixou os dois problemas a resolver: o tempo de migration, que cresce com o número de clínicas, e o estado misto durante o deploy.

## Opções consideradas

- **Schema único com coluna `tenant_id` e escopo global na aplicação** (escolhida).
- **Manter um schema por clínica, com migrations em paralelo.** Descartada: "Só reduz o tempo; não muda a natureza do problema".
- **Um banco por clínica.** Descartada: "Piora o problema de migração" e complica custo e conexões.
- **Schema único com Row Level Security do PostgreSQL.** Descartada porque "conflita com o pool de conexões" e "ninguém do time domina RLS".

## Decisão

Todas as tabelas de clínica passam a ter `tenant_id`. Uma trait nos models aplica um escopo global que filtra por ele, e um middleware identifica a clínica pelo usuário logado ou pelo token. O `tenants:migrate` deixa de existir. A migração dos dados só começaria depois da criptografia de campos (ADR-012).

### Divergência sobre o motivo

- **Ata de 2022-05-20:** o motivo é o deploy. Uma instância menor do RDS é citada como efeito colateral, e "Não foi motivo da escolha".
- **Slack, 2023-10-17:** Helena Duarte escreve que "a unificação do banco foi pra economizar no RDS". Thiago Fonseca responde "sim, a conta caiu bastante depois disso". O "sim" pode ser lido como concordância com o motivo, mas a frase só confirma a queda do custo.

**Fonte adotada: a ata.** Ela foi escrita na reunião que decidiu, por quem participou, e o postmortem de abril de 2022 confirma o problema do deploy. A mensagem de Helena é de 17 meses depois, e ela não consta entre os participantes da reunião. A economia fica registrada como consequência.

## Consequências

### Positivas

- "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto".
- A conta de infraestrutura "caiu bastante depois disso" (2023-10-17).

### Negativas

- "a separação física deixa de existir". O isolamento passa a depender da aplicação.
- Uma consulta que fuja do escopo global "pode trazer dados de outra clínica". A mitigação combinada foi ter testes de isolamento e revisão obrigatória desses usos.
- A reescrita do comando de lembretes na unificação trouxe um erro de fuso que adiantou lembretes em 3 horas, corrigido em 81c9949 (2022-11-08).

## Evidências

- Commits 396964c (2022-06-07), e75b0d0 (2022-06-08), 08fab1a (2022-06-09), f60eb60 (2022-06-14), f61f605 (2022-06-21) e 827b1b7 (2022-06-28).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-06-27), `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
