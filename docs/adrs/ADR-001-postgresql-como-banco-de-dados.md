# ADR-001: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01

## Contexto

O Horalis nasceu em abril de 2019 e precisava de um banco para agenda, pacientes e usuários. O primeiro commit do repositório (c5c258b, 2019-04-01) já traz o PostgreSQL no `docker-compose.yml` e como conexão padrão em `config/database.php`. No dia seguinte, a ata do kickoff registra a escolha como fato consumado: "o Rafael já deixou configurado".

**Needs Input:** por que o PostgreSQL foi escolhido. Nenhuma fonte traz o motivo. Falta saber de Rafael Lima se houve um critério ou se foi preferência pessoal.

## Opções consideradas

- PostgreSQL (escolhida).
- **Needs Input:** outras opções. Nenhuma fonte diz se outro banco foi avaliado.

## Decisão

Usar o PostgreSQL como banco relacional do sistema, desde o primeiro commit.

## Consequências

### Positivas

- O isolamento por schema da ADR-003 foi construído sobre o `search_path` do PostgreSQL (7a4da6a).

### Negativas

- Em 2020, o banco dividia a VPS com o resto do sistema e, segundo Rafael, "já fica apertado na VPS de tarde". Isso pesou na escolha da fila (ADR-004).
- Em 2022, já no RDS, "o limite de conexões do RDS já é uma preocupação hoje" (ata de 2022-05-20).

## Evidências

- Commit c5c258b (2019-04-01): projeto inicial, com PostgreSQL 11.
- Arquivos: `docker-compose.yml`, `config/database.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `contexto/slack/arquitetura.md` (2020-02-12), `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção b).
