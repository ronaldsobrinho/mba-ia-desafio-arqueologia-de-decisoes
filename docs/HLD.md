# HLD da Horalis

Retrato do sistema como ele está no commit 683762f, o último do repositório base. Tudo foi conferido no código. O que só os rastros contam, como a infraestrutura de produção, vem com a fonte e a data, porque pode ter mudado.

## 1. Objetivo técnico

A Horalis agenda atendimentos para clínicas. O sistema precisa:

- dar à equipe da clínica um painel web para agenda, pacientes, anexos e lista de espera;
- dar ao paciente uma API para ver horários livres, marcar, reagendar e cancelar pelo app;
- lembrar o paciente da consulta com até 24 horas de antecedência;
- atender muitas clínicas na mesma instalação, sem que uma veja os dados da outra. Eram 900 clínicas ativas em 2025-02-03 (`contexto/slack/geral.md`).

## 2. Arquitetura geral

É um monólito em PHP 8.2 com Laravel 10, com telas renderizadas no servidor em Blade ([ADR-002](adrs/ADR-002-monolito-laravel-com-telas-em-blade.md)). A mesma imagem roda em três papéis: aplicação web, worker e scheduler.

```mermaid
flowchart LR
    equipe[Equipe da clínica] -->|HTTP| nginx
    appmobile[App do paciente] -->|HTTP, JSON| nginx
    equipe -->|HTTP, URL pré-assinada| s3
    nginx -->|FastCGI| app[app: PHP-FPM, Laravel]
    app -->|SQL| postgres[(PostgreSQL)]
    app -->|sessão e cache| redis[(Redis)]
    app -->|API S3| s3[(S3)]
    scheduler -->|SQL| postgres
    scheduler -->|enfileira lembretes| redis
    worker -->|consome filas| redis
    worker -->|SQL| postgres
    worker -->|HTTPS| meta[WhatsApp Cloud API]
    worker -->|HTTPS| twilio[Twilio SMS]
```

O diagrama segue o `docker-compose.yml`, onde o painel responde por HTTP na porta 8080. O Sentry recebe os erros não tratados e está na seção 9. Os diagramas C4 estão em `docs/c4/`.

**Produção, segundo os rastros.** O sistema roda na AWS ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)). Em abril de 2022 eram duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, PostgreSQL no RDS e Redis no ElastiCache (`docs/postmortems/2022-04-12-deploy-travado.md`). O repositório não tem a configuração dessa infraestrutura, então o desenho de produção de hoje não pode ser confirmado aqui.

## 3. Componentes

### Containers

| Container | Tecnologia | Papel |
|---|---|---|
| `nginx` | nginx 1.27 | Recebe as requisições HTTP, serve os arquivos estáticos e repassa o PHP ao `app` |
| `app` | PHP-FPM 8.2, Laravel 10 | Painel e API |
| `worker` | Mesma imagem, `queue:work` | Consome as filas `notificacoes` e `default` e envia os lembretes |
| `scheduler` | Mesma imagem, `schedule:work` | Roda `lembretes:enfileirar` a cada 10 minutos |
| `postgres` | PostgreSQL 16 | Banco de dados ([ADR-001](adrs/ADR-001-postgresql-como-banco-de-dados.md)) |
| `redis` | Redis 7.2 | Filas ([ADR-004](adrs/ADR-004-fila-no-redis-com-worker-dedicado.md)), sessões ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)) e cache |
| `s3` | S3 (em desenvolvimento, `adobe/s3mock`) | Anexos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) |

### Componentes da aplicação

| Componente | Onde fica | Papel |
|---|---|---|
| Controllers do painel | `app/Http/Controllers/` | Login, agenda, agendamentos, anexos, pacientes, profissionais e lista de espera |
| Controllers da API | `app/Http/Controllers/Api/V1/` | Token, horários livres e agendamentos do paciente |
| Tenancy | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Identifica a clínica e filtra as consultas por ela |
| Agenda | `app/Agenda/Disponibilidade.php` | Calcula horários livres, conflitos e dias bloqueados, para o painel e para a API |
| Lembretes | `app/Lembretes/`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php` | Seleciona, enfileira e envia lembretes |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL temporária |
| Criptografia | `app/Criptografia/HashCpf.php`, casts em `app/Models/` | Protege CPF e notas clínicas |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Na mudança de status, registra no log e marca a lista de espera. Roda no mesmo processo, sem fila |
| Relatórios | `app/Console/Commands/RelatorioFaltas.php` | Taxa de faltas por profissional, por linha de comando |

## 4. Fluxo de requisição

### Painel

1. O navegador chama o `nginx`, que repassa ao `app` por FastCGI.
2. O Laravel recupera a sessão no Redis e o middleware `auth` confere o login.
3. O middleware `tenant` lê o `tenant_id` do usuário e define a clínica da requisição. Usuário sem clínica recebe 403.
4. O controller consulta os models, já filtrados pela clínica, e devolve a página em Blade.

### Marcação pelo app

1. O app envia e-mail, senha e slug da clínica para `POST /api/v1/auth/token` e recebe um token.
2. Nas chamadas seguintes, o Sanctum identifica o paciente pelo token, e o middleware `tenant` tira a clínica do próprio paciente.
3. `GET /api/v1/horarios` devolve os horários livres do dia para um profissional e um serviço.
4. `POST /api/v1/agendamentos` abre uma transação, trava a linha do profissional e confere o conflito. Responde 409 se o horário já foi ocupado e 422 se está fora da agenda. Com `reagendar_de`, o agendamento anterior é cancelado na mesma transação.

### Lembrete

1. A cada 10 minutos, o `scheduler` roda `lembretes:enfileirar`, que percorre as clínicas e calcula o "agora" no fuso de cada uma.
2. Cada agendamento ativo das próximas 24 horas ainda sem lembrete vira um job na fila `notificacoes`. Um lock de uma hora no cache evita enfileirar duas vezes.
3. O `worker` executa o job e tenta o WhatsApp, se o paciente aceitou e tem telefone. Se não puder ou se falhar, tenta o SMS ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)).
4. Com o envio aceito pelo canal, grava `lembrete_enviado_em`. Se todos falharem, o job é repetido, até 3 tentativas.

### Anexo

1. A recepção envia um arquivo de até 10 MB, que o `app` grava no S3.
2. No download, o `app` confere o acesso e redireciona o navegador para uma URL pré-assinada do S3, válida por 10 minutos.

## 5. Modelo de dados

Um único schema para todas as clínicas. As tabelas de clínica têm `tenant_id` ([ADR-013](adrs/ADR-013-base-unica-com-tenant-id-e-escopo-global.md)).

```mermaid
erDiagram
    tenants ||--o{ users : tem
    tenants ||--o{ pacientes : tem
    tenants ||--o{ profissionais : tem
    tenants ||--o{ servicos : tem
    profissionais ||--o{ disponibilidades : atende
    profissionais |o--o{ bloqueios : "folga (vazio = clínica toda)"
    pacientes ||--o{ agendamentos : marca
    profissionais ||--o{ agendamentos : realiza
    servicos ||--o{ agendamentos : define
    agendamentos ||--o{ anexos : guarda
    pacientes ||--o{ lista_espera : aguarda
    pacientes ||--o{ personal_access_tokens : usa
```

- `tenants`: nome, slug e fuso horário da clínica.
- `users`: equipe da clínica, com papel admin, recepção ou profissional. O e-mail é único no sistema inteiro.
- `pacientes`: CPF criptografado, `cpf_hash` para a busca, senha do app e aceite de WhatsApp. O e-mail é único por clínica.
- `agendamentos`: início e fim no horário local da clínica, status, convênio, link de teleconsulta e notas clínicas criptografadas. Os status são agendado, confirmado, cancelado, faltou e realizado.
- `anexos`: só os metadados. O arquivo fica no S3, em `tenants/<id>/agendamentos/<id>/`.
- `failed_jobs`: jobs que esgotaram as tentativas.

## 6. Interfaces públicas

### API do paciente

REST com versão na URL ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)) e token do Sanctum ([ADR-008](adrs/ADR-008-sanctum-para-autenticacao-da-api.md)). Limite de 60 requisições por minuto, por paciente autenticado ou por IP.

| Método e rota | O que faz |
|---|---|
| `POST /api/v1/auth/token` | Troca e-mail, senha e clínica por um token |
| `GET /api/v1/horarios` | Horários livres por profissional, serviço e data |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, 20 por página |
| `POST /api/v1/agendamentos` | Marca ou, com `reagendar_de`, reagenda |
| `DELETE /api/v1/agendamentos/{id}` | Cancela |

### Painel

Telas em `routes/web.php`: `/login`, `/agenda`, `/agendamentos/novo`, `/pacientes`, `/profissionais` e `/lista-espera`. `GET /health` responde sem login.

### Sistemas externos

| Sistema | Uso | Protocolo |
|---|---|---|
| WhatsApp Cloud API (Meta) | Lembretes, canal principal | HTTPS, JSON |
| Twilio | Lembretes por SMS, canal de reserva ([ADR-006](adrs/ADR-006-lembretes-por-sms-via-twilio.md)) | HTTPS, formulário |
| Sentry | Erros não tratados | HTTPS |

Os dois canais de lembrete implementam a mesma interface ([ADR-005](adrs/ADR-005-interface-unica-para-canais-de-lembrete.md)).

## 7. Escalabilidade

- **Aplicação:** não guarda estado local. Sessão, cache e fila estão no Redis e os anexos no S3, então aceita mais de uma instância.
- **Worker:** o envio dos lembretes é independente das requisições. Dá para aumentar o número de workers sem mexer no painel.
- **Migrations:** rodam uma vez só, qualquer que seja o número de clínicas.
- **Scheduler:** `lembretes:enfileirar` percorre as clínicas em sequência, num processo só. O tempo cresce com o número de clínicas, e `withoutOverlapping` impede duas execuções juntas.
- **Banco:** uma única conexão configurada, sem réplica de leitura. Todas as clínicas dividem as mesmas tabelas.

## 8. Segurança

- **Isolamento entre clínicas:** a trait `BelongsToTenant` aplica um filtro global por `tenant_id`, e há testes que tentam cruzar clínicas em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Dados sensíveis:** CPF e notas clínicas são criptografados pela aplicação, e a busca por CPF usa um HMAC com chave própria ([ADR-012](adrs/ADR-012-criptografia-de-campo-para-cpf-e-notas-clinicas.md)).
- **Painel:** login por e-mail e senha, sessão no Redis e proteção contra CSRF.
- **API:** um token opaco por dispositivo, guardado no banco como hash.
- **Anexos:** o arquivo só sai por URL pré-assinada de 10 minutos. O upload aceita PDF, JPG, PNG e TXT.

## 9. Observabilidade

- **Logs:** vão para a saída de erro do contêiner (`LOG_CHANNEL=stderr`). Mudança de status e falha de canal de lembrete são registradas.
- **Erros:** o Sentry recebe as exceções não tratadas, quando o DSN está configurado. O rastreamento de desempenho vem desligado no `.env.example`.
- **Saúde:** `GET /health` diz só que a aplicação responde. Não testa banco, Redis nem S3.
- **Fila:** os jobs que falham ficam em `failed_jobs`. O repositório não tem métrica nem alerta de tamanho de fila.

## 10. Riscos

### Isolamento e segurança

1. **O filtro por clínica depende do contexto.** `TenantScope` só filtra quando há clínica definida. Fora de uma requisição autenticada, como no worker e nos comandos, a consulta traz todas as clínicas, a menos que o código filtre. A coluna `tenant_id` também aceita nulo nas sete tabelas que a ganharam na unificação.
2. **Os papéis não limitam nada.** `admin`, `recepcao` e `profissional` existem em `users`, mas nenhuma rota os confere. Qualquer usuário da clínica vê as notas clínicas na ficha do paciente.
3. **A configuração para o balanceador se perdeu.** O commit 69b2887 fez `app/Http/Middleware/TrustProxies.php` confiar no proxy, e o upgrade 40d1dc9 voltou ao padrão, que não confia em nenhum. Atrás de um balanceador, a aplicação enxerga o IP e o protocolo dele, e o limite por IP da API passa a ser dividido entre pacientes. Falta confirmar se a produção compensa isso de outra forma.
4. **Tokens do app não expiram.** `expiration` é nulo em `config/sanctum.php`, e não há rota para o paciente encerrar a sessão.
5. **O login do painel não tem limite de tentativas.**

### Agenda

6. **Corrida na marcação pelo painel.** A API trava o profissional antes de conferir o conflito, mas o painel confere e grava sem transação. Duas marcações simultâneas podem ocupar o mesmo horário.
7. **O painel não confere a disponibilidade.** Ele recusa dia bloqueado e conflito, mas aceita horário fora da agenda do profissional, que a API recusa.
8. **Feriados móveis só até 2020.** `config/feriados.php` não tem Carnaval, Sexta-feira Santa nem Corpus Christi de 2021 em diante. Nesses dias a agenda aparece aberta.

### Lembretes

9. **Risco de lembrete repetido.** O envio acontece antes de gravar `lembrete_enviado_em`. Se o processo cair entre os dois, a nova tentativa envia de novo.
10. **Falha de entrega não aciona o SMS.** O fallback só reage a erro na chamada HTTP. O repositório não recebe avisos de entrega da Meta nem do Twilio.
11. **O Redis é ponto único.** Se ele cair, param juntos sessão, cache e fila.
12. **Sem configuração, o lembrete não sai e consta como enviado.** Em `config/lembretes.php`, o driver padrão do WhatsApp e do SMS é `log`. Sem `LEMBRETES_WHATSAPP_DRIVER` e `LEMBRETES_SMS_DRIVER` no ambiente, a mensagem vai só para o log, e `lembrete_enviado_em` é gravado do mesmo jeito.

### Funcionalidades incompletas

13. **A lista de espera não avisa ninguém.** Ao cancelar um agendamento, `app/Listeners/AvisarListaEspera.php` preenche `avisado_em` e grava no log, sem enviar mensagem. A tela mostra a entrada como avisada.
14. **Cadastros sem caminho no código.** Não há rota nem comando para criar clínica, usuário, profissional, serviço, disponibilidade, bloqueio ou entrada na lista de espera. Só os seeders de desenvolvimento e os testes criam esses registros. O comando `tenants:criar` saiu em 827b1b7, e nenhuma fonte diz como isso é feito hoje.

### Documentação desatualizada

15. **`docs/ARQUITETURA.md` descreve 2019.** Schema por clínica, e-mail síncrono, anexos em disco, VPS única, app em GraphQL e microsserviço da agenda não correspondem ao sistema de hoje.
