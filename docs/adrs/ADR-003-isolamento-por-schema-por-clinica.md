# ADR-003: Isolamento das clínicas com um schema por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Superseded by:** [ADR-013](ADR-013-base-unica-com-tenant-id-e-escopo-global.md)
- **Depends on:** [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)

## Contexto

O sistema guarda dados de saúde de pacientes, que a LGPD trata como sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra".

## Opções consideradas

- **Um schema por clínica no mesmo banco** (escolhida).
- **Banco único com uma coluna `clinica_id` em cada tabela.** Descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica".

## Decisão

Cada clínica ganha um schema próprio, `clinica_<slug>`, com as mesmas tabelas. A aplicação identifica a clínica pelo usuário logado e troca o `search_path` da conexão a cada requisição.

## Consequências

### Positivas

- "Com schemas separados, uma consulta esquecida não enxerga outra clínica."

### Negativas

- Foi preciso criar e manter um comando para migrar todos os schemas (797ec44) e outro para criar clínicas (47031f4).
- O tempo de migration crescia com o número de clínicas. Em 2022-04-12, uma migration levou cerca de 5h30 em 380 schemas, com erro 500 nas clínicas ainda não migradas. O incidente levou à revisão do modelo e à ADR-013.

## Evidências

- Commits 3b304c1 (2019-05-06), 7a4da6a (2019-05-08), 797ec44 (2019-05-10) e 47031f4 (2019-05-17). O código foi removido em 827b1b7 (2022-06-28).
- Arquivos, hoje só no histórico: `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `docs/ARQUITETURA.md` (Banco de dados e clínicas), `docs/postmortems/2022-04-12-deploy-travado.md`.
