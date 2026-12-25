# ADR-002: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto

O MVP tinha três meses de prazo, com três clínicas parceiras usando em produção no começo de julho de 2019. O time técnico eram duas pessoas, Rafael Lima e Juliana Prado, que já tinham entregado projetos em PHP e Laravel. As telas eram "formulários e listagens, sem necessidade de interface muito dinâmica".

## Opções consideradas

- **Monólito em Laravel com telas renderizadas no servidor em Blade** (escolhida).
- **Back-end em Node com uma SPA em React.** Descartada "porque ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado".

## Decisão

Construir um monólito em PHP com Laravel e telas em Blade, "Sem front-end separado". A ata do kickoff de 2019-04-02 registra a decisão. O código começou na véspera: c5c258b cria o projeto em Laravel e 92b00f0 remove o front-end do esqueleto, com a mensagem "vamos de blade puro".

## Consequências

### Positivas

- O time não precisou "aprender stack nova nem para manter dois projetos (API + front)".
- O MVP entrou no ar para as três parceiras em 2019-07-01, dentro do prazo.

### Negativas

- Em 2021, o app do paciente não tinha API para consumir: "hoje tudo é Blade, né?". Ela precisou ser criada (ADR-007).

## Evidências

- Commits c5c258b e 92b00f0 (2019-04-01).
- Arquivos: `composer.json`, `resources/views/layouts/painel.blade.php`, `routes/web.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2), `docs/ARQUITETURA.md` (Visão geral), `contexto/slack/arquitetura.md` (2019-07-01 e 2021-02-17).
