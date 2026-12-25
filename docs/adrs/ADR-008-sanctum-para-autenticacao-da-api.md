# ADR-008: Sanctum com token por dispositivo na API

- **Status:** Accepted
- **Data:** 2021-02-17
- **Depends on:** [ADR-007](ADR-007-api-rest-versionada-na-url.md)

## Contexto

O app do paciente precisava se autenticar na API. A clínica também precisava poder derrubar um acesso: "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?".

## Opções consideradas

- **Laravel Sanctum, com token opaco guardado no banco** (escolhida).
- **JWT com `tymon/jwt-auth`.** Proposta inicial de Beatriz Nogueira. Descartada porque "jwt stateless é chato de revogar". As saídas citadas, blacklist no cache ou token curto com refresh, levariam a reinventar "sessão em cima de jwt".

## Decisão

Usar o Sanctum, "com um token por dispositivo". O token fica no banco, e "revogar é apagar a linha".

## Consequências

### Positivas

- Revogação simples, apagando o registro do token.
- Pacote oficial do Laravel, "menos uma dependência de terceiro".

### Negativas

- Com um schema por clínica (ADR-003), a tabela de tokens ficou no schema da clínica, e o app precisou mandar o slug da clínica no login e no header `X-Clinica`. O header deixou de ser usado em 9356b12 (2022-07-12), quando a clínica passou a ser identificada pelo dono do token.

## Evidências

- Commits 4381c6b (2021-03-02), e75f608 (2021-03-04) e 9356b12 (2022-07-12).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
