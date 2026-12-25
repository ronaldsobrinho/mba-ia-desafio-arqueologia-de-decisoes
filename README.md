# Arqueologia de decisões da Horalis

A Horalis é um SaaS de agendamento para clínicas, no ar desde 2019, que nunca registrou suas decisões de arquitetura. Este repositório reconstrói essas decisões a partir do código, do histórico do git e dos rastros que sobraram, e descreve o sistema como ele está hoje. O que as fontes não respondem está marcado como **Needs Input**.

O [enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md) está no repositório base.

## Onde está cada parte

Ordem sugerida de leitura:

1. [Índice das ADRs](docs/adrs/README.md): linha do tempo, relações entre as decisões e candidatos descartados.
2. [HLD](docs/HLD.md): o sistema de hoje, com os riscos encontrados.
3. Diagramas C4, em PlantUML: [contexto](docs/c4/horalis-c1.puml), [containers](docs/c4/horalis-c2.puml) e [componentes](docs/c4/horalis-c3.puml).
4. As 14 ADRs, a partir do índice. A troca de schema por clínica ([ADR-003](docs/adrs/ADR-003-isolamento-por-schema-por-clinica.md)) por base única ([ADR-013](docs/adrs/ADR-013-base-unica-com-tenant-id-e-escopo-global.md)) é um bom começo: tem substituição e fontes que divergem.
5. [Mapeamento](docs/adrs/mapeamento.md): rascunho da investigação, para quem quiser ver como se chegou à lista de decisões.

## Ferramentas

| Ferramenta | Papel |
|---|---|
| Claude Code | Leu as fontes, montou o mapeamento, escreveu as ADRs, o índice, o HLD, os diagramas e este README, e rodou as conferências |
| Plugins `adrs-management` e `diagrams-generator`, do curso | Instalados, mas não usados. O gerador de ADRs não segue o formato pedido, e o de C4 parte de um FDD, que este repositório não tem |

Também foram usados o PlantUML, para compilar os diagramas, o Docker, para rodar a aplicação, e scripts em Python que conferem hashes, caminhos, datas, citações e relações. Os scripts ficaram fora do repositório, porque a entrega se limita à documentação.

A IA executou o trabalho. Ficaram comigo o objetivo, a escolha das ferramentas e do ambiente, a decisão sobre os candidatos em dúvida e a autorização de cada publicação.

## Como o trabalho foi organizado

1. **Rastros.** A leitura começou por `contexto/LEIA-ME.md`, que diz o que se perdeu, e seguiu pelas atas, e-mail, Slack, documento de 2019 e postmortem de 2022.
2. **Histórico do git.** Serviu para achar quando cada mudança estrutural entrou ou saiu: dependências, contêineres, configuração, migrations e rotas.
3. **Mapeamento.** Cada candidato recebeu evidências e passou pela regra dos 3 Es. Quatro ficaram em dúvida: evento de status, scheduler, remoção do e-mail e Sentry. Decidi deixá-los fora das ADRs, na lista de descartados.
4. **ADRs e índice.** Motivo, alternativa ou consequência sem fonte virou Needs Input.
5. **HLD.** Foi escrito a partir do código de hoje e conferido com a aplicação rodando no Docker.
6. **C4.** Os três níveis foram compilados logo na primeira versão e comparados com o HLD.
7. **README.**

## Prompts

Os prompts foram curtos: um para definir o objetivo e outros para corrigir o rumo e decidir. Estão como foram escritos. Só o endereço da plataforma foi trocado, porque exige login.

O primeiro pediu o plano e limitou o escopo à especificação:

```text
bom dia luna , seguindo com desafio 11 da pos graduação , mapeia a especificação aqui <link do enunciado na plataforma> cria um plano de atividades para cumprirmos o objetivo.. esqueça planejamento de datas , foco total em atender os requisitos da especificação somente.
```

O segundo respondeu às questões em aberto do plano e contestou uma delas:

```text
calude , https://github.com/ronaldsobrinho/mba-ia-desafio-arqueologia-de-decisoes , docker , por que precisa ser no wsl?
```

## Erros da IA

### 1. Um requisito que não existia

- **O que a IA disse:** o plano exigia fazer o trabalho no WSL.
- **O que denunciou:** estranhei e perguntei o motivo, no segundo prompt acima. O enunciado não fala em WSL. A IA tinha trazido a exigência de outro desafio do curso.
- **Correção:** a exigência saiu do plano, e o trabalho foi feito direto no Windows.

### 2. Data errada para o fim do canal de e-mail

- **O que a IA disse:** o mapeamento afirmava que o canal de e-mail estava sem uso desde o commit `ecca671`.
- **O que denunciou:** a conferência no histórico. `git grep EmailCanal 16d93d2~1 -- app` mostra que `AppServiceProvider` ainda criava o canal logo antes de `16d93d2`.
- **Correção:** o mapeamento e o índice passaram a citar `16d93d2`.

### 3. Uma generalização sobre o banco

- **O que a IA disse:** o rascunho do HLD afirmava que `tenant_id` aceita nulo em todas as tabelas anteriores à unificação do banco.
- **O que denunciou:** a consulta ao `information_schema` com a aplicação no ar. Em `users`, a coluna é obrigatória.
- **Correção:** o HLD agora fala só das sete tabelas que ganharam a coluna na unificação.

Os erros 2 e 3 apareceram nas conferências feitas pela própria IA contra o git e o banco, antes da publicação.

## Limites

- A cobertura das decisões foi conferida contra as fontes. A lista interna do avaliador não é divulgada.
- A infraestrutura de produção só aparece nos rastros. O HLD cita a fonte e a data dessas informações.
