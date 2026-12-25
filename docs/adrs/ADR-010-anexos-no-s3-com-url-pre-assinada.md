# ADR-010: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Depends on:** [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)
- **Relates to:** [ADR-011](ADR-011-sessoes-no-redis.md)

## Contexto

Exames e documentos ficavam no disco local do servidor. Em 2021-08-09 a aplicação ganhou uma segunda instância, e no dia seguinte a Clínica Movimento relatou que um anexo tinha sumido. A causa: "upload caiu numa instância e o download na outra". A segunda instância foi retirada até a correção.

## Opções consideradas

- **S3, com download por URL pré-assinada** (escolhida).
- **Manter o disco local com uma única instância.** Foi só a contenção: "voltamos pra uma até resolver".
- **Needs Input:** outras opções de armazenamento compartilhado. Nenhuma fonte registra comparação.

## Decisão

"anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". O bucket tem bloqueio de acesso público e criptografia, e a aplicação usa uma role só com put e get nele. No código, a URL vale 10 minutos.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18, com upload e download testados alternando entre elas.
- O arquivo não fica público.

### Negativas

- Cerca de 41 mil arquivos precisaram ser copiados do disco local, por um comando próprio (220dd2e).
- O ambiente de desenvolvimento ganhou mais um serviço, um S3 local (72295a3).

## Evidências

- Commits 72295a3 (2021-08-10), 1eec607 (2021-08-11) e 220dd2e (2021-08-12).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
