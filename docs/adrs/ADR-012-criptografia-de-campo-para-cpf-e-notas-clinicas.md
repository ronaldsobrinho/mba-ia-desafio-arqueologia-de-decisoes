# ADR-012: Criptografia de campo para CPF e notas clínicas

- **Status:** Accepted
- **Data:** 2022-05-04

## Contexto

O time avaliava juntar os dados de todas as clínicas numa base única (ADR-013). Consultada, a DPO Paula Mendes respondeu em 2022-05-03 que isso não era proibido pela LGPD, mas mudava o nível de proteção que a separação por schema dava "de graça". Ela pediu proteção adicional para CPF e notas clínicas, e que a recepção continuasse conseguindo buscar paciente por CPF.

## Opções consideradas

- **Criptografia campo a campo na aplicação, com um hash do CPF para a busca** (escolhida).
- **Contar só com a criptografia em repouso do banco gerenciado.** Descartada pela DPO: "Não protege contra acesso pela aplicação nem contra consultas".
- **Unificar primeiro e criptografar depois.** Descartada pela DPO: "Não recomendo fazer as duas coisas ao mesmo tempo".

## Decisão

Gravar `cpf` e `notas_clinicas` criptografados pela aplicação e guardar ao lado um `cpf_hash`, calculado com chave própria (HMAC-SHA256), para a busca. Rafael aceitou a orientação em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação".

## Consequências

### Positivas

- "quem olhar diretamente a tabela vê apenas um texto embaralhado, e só a aplicação, com a chave, consegue ler".
- A busca por CPF continua funcionando, pela comparação do hash.
- Cumpriu a condição para a unificação da base (ADR-013).

### Negativas

- O CPF criptografado "não pode ser pesquisado diretamente", daí a coluna extra de hash.
- Há uma chave a mais para guardar, separada do banco.
- Os dados existentes precisaram ser convertidos em todos os schemas (1896d92).

## Evidências

- Commits 1be1d22 (2022-05-10), 98ff77d (2022-05-12) e 1896d92 (2022-05-17).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md` (Condição para a migração).
