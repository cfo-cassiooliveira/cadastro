# Importação em lote de usuários

Como o Cadastro cria centenas ou milhares de acessos a partir de uma planilha CSV, sem senha em trânsito, sem perder nem duplicar
ninguém e sem dado pessoal em log. Este documento serve a quem entra no projeto e a quem quer entender as decisões de engenharia.

Detalhes de implementação e regras que não podem regredir: [reference.md](reference.md) · decisões: [ADR-0007](adr/0007-esquema-import-no-banco-do-legado.md),
[ADR-0009](adr/0009-consumidor-no-processo-da-api.md) · resumo da especificação (repositório `rabbitmq`): `docs/specs/002-uso-pelos-projetos/summary.md`.

## O problema

Um administrador recebe uma lista de pessoas (nome, e-mail, CPF, telefone) e precisa dar acesso a todas. Fazer à mão é lento e sujeito a erro;
criar uma senha para cada pessoa e enviá-la por e-mail é inseguro. A importação resolve assim:

- o admin envia o CSV, vê um **resumo antes de qualquer efeito** (válidas, inválidas, duplicadas) e só então confirma;
- cada pessoa vira **uma mensagem** na fila e o usuário é criado no Keycloak **sem senha**, com a ação obrigatória "definir senha" e um e-mail
  de ativação com link válido por **72 h**;
- o resultado de cada linha fica num relatório; falhas definitivas podem ser **reprocessadas** com um clique;
- quem já existia no Legado (mesmo e-mail) é marcado como migrado, sem nunca criar conta duplicada.

## Fluxo

```mermaid
flowchart LR
    A[Admin - Angular] -->|upload CSV| B[BFF Cadastro .NET 10]
    B -->|ClamAV e validação| B
    B -->|Lote + outbox por pessoa| D[(SQL Server do Legado - esquema import)]
    D -->|relay com confirms| Q[RabbitMQ cadastro.events]
    Q -->|1 mensagem por pessoa| F[cadastro.user-import-lines]
    F --> W[Consumidor no Cadastro]
    W -->|Admin API sem senha| K[Keycloak]
    K -->|e-mail de ativação 72 h| M[Mailpit em dev]
    W -->|resultado por linha| D
    W -->|marca migrado via API interna HTTPS + HMAC| L[API interna do Legado]
    F -.retry TTL 30s, até 5 ciclos.-> R[cadastro.user-import-lines.retry]
    R -.-> F
    F -.falha definitiva.-> DLQ[cadastro.user-import-lines.dlq]
```

| Tela (desktop) | Resumo do arquivo antes de confirmar |
|---|---|
| ![Resumo do arquivo: válidas, inválidas e duplicadas](img/user-imports-desktop-resumo.png) | O admin vê as contagens e os problemas por linha (só número da linha e código, nunca o valor). |

| Lote concluído com erros (desktop) | Lote concluído com erros (mobile) |
|---|---|
| ![Lote concluído com erros, desktop](img/user-imports-desktop-concluido-com-erros.png) | ![Lote concluído com erros, mobile](img/user-imports-mobile-concluido-com-erros.png) |

As telas acima são capturas reais da interface com dados fictícios (mocks), não um GIF.

## Decisões-chave

| Decisão | Por quê |
|---|---|
| **Uma mensagem por pessoa (1x1)** | Uma linha ruim não derruba o lote; retry e DLQ por pessoa; paralelismo controlado (prefetch 10). |
| **Transactional Outbox** | Confirmar o lote grava uma linha de outbox por pessoa **na mesma transação**; um relay publica com publisher confirms. Sem dual write: nem perda, nem mensagem fantasma. |
| **Consumidor idempotente (inbox)** | A entrega é "pelo menos uma vez". O `messageId` entra na inbox na mesma transação do efeito; repetição vira ack sem efeito. Falha transitória volta pela fila de retry (30 s, até 5 ciclos); definitiva vai à DLQ com a linha marcada com um código. |
| **Sem senha** | O usuário nasce com `UPDATE_PASSWORD` e recebe um link de ativação (sempre `?lifespan=259200`). Nenhuma senha trafega, é logada ou chega por e-mail. |
| **LGPD** | Nome, e-mail, CPF e telefone ficam cifrados no banco (AES-256-GCM) e são apagados quando a linha termina (criada ou já existente). A mensagem do broker leva só `batchId` e `lineId`. Logs só com ids e códigos. Linha com erro mantém os dados cifrados para o reprocessamento, até a retenção. |
| **Só o criador altera o lote** | Confirmar, cancelar e reprocessar exigem o mesmo `sub` que enviou o arquivo; os demais `user-importer` só leem. Regra de acesso em [Quem pode fazer o quê](#quem-pode-fazer-o-quê). |
| **Confirmação em 2 passos** | O token do resumo é um HMAC do que o admin viu (hash do arquivo, contagens, lote e `sub`): não dá para confirmar um lote diferente do exibido. |
| **Privilégio mínimo** | O broker (`cadastro-app`) só lê a fila e escreve em `cadastro.events` e `cadastro.retry`, nunca declara topologia. O client `cadastro-importer` do Keycloak só cria usuário e envia o e-mail. O banco usa dois logins (`cadastro_app` sem DDL, `cadastro_migrator` só nas migrations). |
| **Marcação no Legado nunca desfaz o Keycloak** | Só com um candidato de e-mail exatamente igual; zero é "sem candidato", vários é aviso, API fora vira `Failed` na linha. |

## Quem pode fazer o quê

Tudo em `/api/v1/user-imports` exige a role `user-importer` (sem sessão: 401; sem a role: 403). O código do autenticador entra assim:

| Chamada | Policy | Exigência além da role |
|---|---|---|
| Consultas: lista de lotes, detalhe, linhas e relatório CSV (GET) | `user-imports:read` | Sessão com segundo fator (`acr=otp`), de qualquer idade |
| Ações: enviar, confirmar, cancelar e reprocessar (POST e qualquer escrita nova) | `user-imports:manage` | Código digitado há no máximo 5 minutos (`acr=otp` e `auth_time`) |

As consultas só devolvem ids, estados, contagens, datas, números de linha e códigos de erro, **sem dado pessoal** (o relatório CSV também);
por isso dá para acompanhar um lote longo sem digitar o código a cada 5 minutos. O login comum não conta como segundo fator para o BFF
(o Keycloak emite `acr=password`): na primeira consulta da sessão a tela pede o código uma vez ("Confirmar com código"). Se um GET passar a
entregar dado pessoal, ele precisa exigir `user-imports:manage`. Todo 403 das duas policies gera o Warning `user_import_access_denied`.
Decisão registrada na [ADR-0010](adr/0010-otp-recente-so-nas-acoes-da-importacao.md).

## Como rodar do zero

Pré-requisitos: Docker, .NET 10 SDK e os repositórios irmãos `keycloak`, `rabbitmq` e `legado-cadastro-usuarios` ao lado deste. Ordem validada no E2E real:

1. **Redes**: `workspace-identity` e `workspace-data` (scripts `identity-network.sh` e `data-network.sh` do Legado); `workspace-messaging` já existe com o RabbitMQ.
2. **Legado** (`legado-cadastro-usuarios`): `./scripts/internal-credentials.sh` (CA, certificado, chaves HMAC e senhas dos logins SQL) e
   `docker compose -f docker-compose.yml -f docker-compose.identity.yml -f docker-compose.data.yml up -d --build` (o migrator cria o esquema `import` e os logins).
3. **Keycloak**: de pé e provisionado (client `cadastro-importer`, role `user-importer`, atributo `importLineId`, SMTP do Mailpit).
4. **RabbitMQ**: de pé e **provisionado** (exchanges, filas, policies e o usuário `cadastro-app`).
5. **Cadastro**, nesta pasta:
   ```bash
   ./scripts/generate-env.sh          # .env: segredos copiados do Keycloak, RabbitMQ e Legado; chaves geradas aqui
   ./scripts/identity-network.sh
   ./scripts/migrate-import-db.sh     # migrations do esquema import (login cadastro_migrator)
   docker compose -f docker-compose.yml -f docker-compose.data.yml -f docker-compose.messaging.yml -f docker-compose.import.yml up -d --build
   ```
   O ClamAV sobe junto no compose do Cadastro. O consumidor só liga com `ImportConsumer:Enabled=true`, que o `docker-compose.import.yml` já define.
6. Abra `http://localhost:4300`, entre com um usuário com a role `user-importer` (e OTP) e use **Importação em lote**.

Os testes automatizados não exigem nada disso (Testcontainers): `dotnet test --solution Cadastro.slnx`.

## Formato do CSV

Cabeçalho exato `nome,email,cpf,telefone`, UTF-8, até 5 MB e 5.000 linhas. Telefone é opcional. O CPF pode vir formatado.
O arquivo para baixar na tela de envio é `cadastro-frontend/public/exemplos/usuarios-exemplo.csv` (só linhas válidas). Para ver os erros acontecerem, use
[`examples/usuarios-com-linhas-invalidas.csv`](examples/usuarios-com-linhas-invalidas.csv): 3 linhas válidas, 3 inválidas (e-mail, CPF e nome com caractere proibido) e 1 duplicada.

```csv
nome,email,cpf,telefone
Ana Souza,ana.souza@example.com,529.982.247-25,(11) 91234-5678
Bruno Lima,bruno.lima@example.com,111.444.777-35,
Diego Rocha,email-sem-arroba,529.982.247-25,
Elisa Prado,elisa.prado@example.com,111.111.111-11,
<Fabio> Alves,fabio.alves@example.com,111.444.777-35,
```

O nome não pode ter os caracteres que o Keycloak recusa (`< > & " $ % ! # ? § ; * ~ / \ | ^ = [ ] { } ( )`): a linha vira inválida no upload
(`row.name_invalid`), antes de confirmar. O nome é dividido no primeiro espaço: o **primeiro nome aceita até 100 caracteres** e o **sobrenome (o resto) até 150**, os limites do perfil do Keycloak; acima disso a linha também é inválida no upload. Acentos, apóstrofo, hífen e ponto são aceitos.

O e-mail segue a forma que o Keycloak aceita: parte local de até 64 caracteres em átomos separados por ponto, **sem ponto no início, no fim ou duplo** (`a..b@`, `.ab@` e `ab.@` são `row.email_invalid` já no upload, porque o Keycloak os recusa com 400 só na criação) e domínio com rótulos sem hífen nas pontas e TLD de letras.

## Códigos de erro e o que fazer

**Arquivo (resposta do upload)**

| Código | Significa | O que fazer |
|---|---|---|
| `file.header_invalid` | Cabeçalho diferente de `nome,email,cpf,telefone` | Corrigir o cabeçalho. |
| `file.too_large` / `file.too_many_lines` | Mais de 5 MB ou 5.000 linhas | Dividir em arquivos menores. |
| `file.infected` | O antivírus encontrou ameaça | Não enviar; verificar a origem do arquivo. |
| `scanner.unavailable` | ClamAV fora do ar (o upload falha fechado) | Tentar de novo depois; chamar a operação se persistir. |
| `import.no_valid_lines` | Nenhuma linha válida | Ver os problemas por linha e corrigir. |
| `import.duplicate_file` | O mesmo arquivo já foi enviado (409) | Abrir o lote existente, em vez de reenviar. |
| `import.not_owner` | Só quem enviou o lote altera | Pedir a quem enviou. |

**Linha do arquivo (`row.*`, só o número da linha e o código):** `name_required`, `name_invalid`, `email_required`, `email_invalid`, `cpf_required`,
`cpf_invalid`, `phone_invalid`, `duplicate_email`, `duplicate_cpf`, `malformed`, `field_too_long`. Corrija a linha e reenvie o arquivo.

**Linha processada com erro (`failureReason` no relatório)**

| Código | Significa | O que fazer |
|---|---|---|
| `identity.rejected` | O Keycloak recusou os dados (ex.: primeiro nome com mais de 100 caracteres) | Corrigir o dado na origem e enviar de novo. |
| `identity.activation_email_rejected` | O Keycloak recusou o envio do e-mail de ativação | Conferir o e-mail e **Reprocessar**. |
| `processing.retries_exhausted` | Falha transitória por mais de 5 ciclos | Resolver a causa (Keycloak, banco) e **Reprocessar**. |
| `processing.failed` | Falha inesperada ao processar ou publicar a retry | **Reprocessar**; se repetir, chamar a operação. |
| `personal_data.unavailable` | Os dados pessoais já foram apagados ou não decifram | Reenviar a linha em novo arquivo. |
| `line.not_found`, `batch.invalid_state`, `message.invalid`, `db.concurrency_conflict` | Inconsistência interna | Chamar a operação com o id do lote. |

Falha de credencial do importador (segredo errado, role removida) **não** vira erro de linha: as mensagens esperam sem gastar tentativas até alguém corrigir (ADR-0009).

Esgotados os 5 ciclos, a mensagem só vai à DLQ **depois** de a linha ser marcada como `processing.retries_exhausted`. Se a marcação não grava (banco fora), a mensagem volta à fila de retry a cada 30 s e cada volta só tenta marcar a linha, sem reprocessar; quando o banco volta, a linha vira erro e o lote termina (ADR-0009, DEV-021).

### Linhas presas em Pendente (procedimento manual, versões anteriores à DEV-021)

Antes da DEV-021, uma mensagem podia ir à DLQ sem a linha ser marcada (banco fora no último ciclo ou conflitos seguidos). A linha
fica **Pendente**, o lote fica **em processamento** para sempre (a tela não reprocessa nem cancela) e a retenção não apaga os dados
cifrados. Sinal no Graylog: `Could not mark import line {LineId} as failed after the retries were exhausted` (só o id da linha).
Não há funcionalidade para isso; a correção é pela operação, sem `UPDATE` manual no esquema `import`:

1. **Confirmar que está presa** (consulta só de leitura): lote em processamento há mais de 1 h e linha pendente, **e** as filas
   `cadastro.user-import-lines` e `cadastro.user-import-lines.retry` sem mensagens (prontas ou sem ack), **e** nenhuma linha do lote
   na outbox sem publicar (`PublishedAtUtc IS NULL`). Mensagens nas filas indicam espera legítima (ex.: credencial recusada), não linha presa.

   ```sql
   -- Linhas pendentes de lotes em processamento há mais de 1 h (o pior caso normal são 5 ciclos de 30 s).
   SELECT b.Id AS BatchId, l.Id AS LineId, l.LineNumber, b.ConfirmedAtUtc
   FROM import.import_batches AS b
   JOIN import.import_lines AS l ON l.BatchId = b.Id
   WHERE b.Status = 'Processing' AND l.Status = 'Pending'
     AND b.ConfirmedAtUtc < DATEADD(HOUR, -1, SYSDATETIMEOFFSET());
   ```

2. **Com a DEV-021 ou posterior no ar e o banco saudável**, pegar o corpo de cada mensagem no `Payload` da outbox (só ids, sem
   dado pessoal):

   ```sql
   SELECT Id, Payload FROM import.outbox_messages WHERE JSON_VALUE(Payload, '$.data.lineId') = @lineId;
   ```

   **Não procure a mensagem com *Get messages* na DLQ.** Ela é uma fila quorum sem DLX: cada leitura devolvida à fila conta como
   entrega e, ao passar do limite padrão (20), a mensagem é descartada sem aviso.
3. Para cada uma, em *Exchanges* > `cadastro.events` > *Publish message*: routing key `cadastro.user-import-line.accepted.v1`,
   header `x-retry-count` = `6`, propriedades `message_id` = o `messageId` do corpo, `content_type` = `application/json`,
   `delivery_mode` = 2, e o corpo idêntico. Com o contador 6 o consumidor **só** marca a linha como `processing.retries_exhausted`
   (não cria usuário) e devolve a mensagem à DLQ; com todas as linhas encerradas o lote vai para *Concluído com erros*.
4. Conferir com a consulta do passo 1 (zero linhas) e avisar quem enviou o lote: as linhas podem ser **Reprocessadas** pela tela; se
   não forem, a retenção de 90 dias passa a valer a partir do fim do lote. As mensagens antigas da DLQ podem então ser descartadas
   pela operação.

## Limites

5 MB e 5.000 linhas por arquivo · **10 criações por segundo** (protege a Admin API do Keycloak) · link de ativação válido por **72 h** ·
relatório por linha retido por 90 dias e auditoria por 12 meses · prefetch 10 mensagens por vez.

### Retenção (job de limpeza)

Um serviço em segundo plano da API (`ImportRetentionService`) roda a cada 6 h e apaga, em lotes de 500:

- **Lotes com o relatório vencido** (90 dias após o fim do lote). As linhas saem em cascata, inclusive os **dados cifrados das linhas que terminaram em erro** e ficaram guardadas para o reprocessamento.
- **Registros de auditoria** com mais de 12 meses.

- **Lotes esquecidos em *aguardando confirmação*** há mais de **7 dias** são cancelados automaticamente (mesmo cancelamento do administrador): os dados cifrados das linhas pendentes são apagados e a auditoria registra `batch.abandoned-cancelled` em nome de `system:retention`. O arquivo pode ser enviado de novo depois. O relatório do lote cancelado segue a regra dos 90 dias.

Lote ainda em processamento (sem prazo) nunca é apagado. Reprocessar um erro reabre o lote e zera o prazo, que recomeça quando ele termina de novo. O job é idempotente e registra só contagens no log (nunca dado pessoal).

Configuração (`ImportRetention:*`): `Enabled` (padrão `true`), `IntervalMinutes` (360), `InitialDelaySeconds` (60) e `BatchSize` (500).

## Resultado do E2E real

Stack real, sem mocks e sem Testcontainers; dados 100% fictícios. Execução de referência: 11 testes, todos passaram, 13,6 min
([relatório completo](https://github.com/cfo-cassiooliveira/rabbitmq/blob/12fb262/docs/specs/002-uso-pelos-projetos/e2e-report.md)).

| Verificação | Resultado |
|---|---|
| Lote de 5.000 linhas (4.950 válidas, 20 inválidas, 30 duplicadas) | Resumo na tela igual ao da API; nada no broker antes de confirmar |
| Processamento | 504 s, vazão de 9,94 criações/s; estado final `Completed`: 4.950 criadas, 0 erro, 0 pendentes |
| Keycloak | 4.950 usuários com `importLineId` distinto; 0 com senha; 0 sem `UPDATE_PASSWORD` |
| E-mail de ativação | 4.950 e-mails, 0 destinatário repetido, validade do link exatamente 259.200 s (72 h) |
| Reenvio do mesmo arquivo | `409 import.duplicate_file`, nenhum usuário novo |
| Idempotência | Mensagem republicada com o mesmo `messageId`: nenhum efeito novo |
| Resiliência (Keycloak parado ~36 s no meio do lote de 400) | 397 criadas, 3 com erro definitivo, sem duplicata e sem destinatário sem e-mail |
| LGPD | 0 ocorrências de e-mail, CPF ou nome em ~70 MB de logs, em 5.708 mensagens AMQP, na DLQ, no esquema `import` e no relatório CSV (com controle positivo) |
| Marcação no Legado | 2 logins de e-mail igual marcados com o id do Keycloak; o de controle não foi marcado |

Observação: esse E2E plantou `<Rejeitado>` no nome para provocar a falha definitiva. Hoje esse caractere e nomes acima de 100/150 caracteres são barrados já no upload; o cenário do E2E foi
ajustado, em duas etapas, para um gatilho que o upload não barra: primeiro um e-mail com ponto duplo, depois barrado também no upload; hoje o teste **ocupa no Keycloak o nome de usuário** que o importador usaria para 3 linhas (`imp.<24 hex>`, outro e-mail, sem `importLineId`), e a criação volta 409 sem ser da mesma linha nem do mesmo e-mail: erro definitivo `identity.rejected`, mensagem na DLQ e linha reprocessável pela tela. Em 2026-11-26 a reexecução com esse gatilho mostrou e-mails de ativação repetidos (de 1 a 7 por rodada, mesmo com o realm esvaziado): 10 linhas esgotavam as 10 tentativas de gravar o resultado na linha do lote (concorrência otimista, prefetch 10), voltavam à retry com a linha ainda pendente e reenviavam o e-mail. A gravação do término da linha passou a somar os contadores com um `UPDATE` atômico no lote (`SaveLineOutcomeAsync`, mesma transação da linha e da inbox, mesma regra de `ImportBatch.RecordLineOutcome`, com teste de equivalência): **E2E 11/11, e-mails de ativação exatos (4.950 para 4.950) e 0 conflitos no log** (antes, 889). A falha definitiva também é
coberta pelo teste de integração `Consumer_WhenKeycloakRejectsTheUser_DeadLettersAtOnceAndTheBatchStillCompletes`.

## Riscos conhecidos

- **Consultas com sessão OTP antiga**: quem tiver a sessão de um `user-importer` que já digitou o código lê os lotes (sem dado pessoal) até a
  sessão acabar (30 min de inatividade; o Keycloak mantém `acr=otp` no refresh por até 10 h). A cada renovação do access token (10 min) o BFF
  atualiza as roles: quem perde `user-importer` perde o acesso na renovação seguinte, e um token renovado sem `acr=otp` volta a pedir o código.
  As ações continuam pedindo o código recente ([ADR-0010](adr/0010-otp-recente-so-nas-acoes-da-importacao.md)).
- **Código pedido no envio**: confirmar o código recarrega a tela; o arquivo precisa ser escolhido de novo (a tela avisa).
- **Banco compartilhado** com o Legado (exceção ao Art. III.4, ADR-0007), com plano de saída; a rede `workspace-data` é compartilhada.
- **E-mail na query da Admin API** (`GET users?email=`): conferir/mascarar o access log do Keycloak e de qualquer proxy antes de produção.
- **E-mail repetido** possível na retomada de uma linha (mensagem nova para a mesma linha) enquanto a pessoa não ativou.
- **Não verificado na stack real**: os 5 ciclos de retry esgotados, `AlreadyExists`, ambiguidade e indisponibilidade do Legado (cobertos por testes de integração), Graylog.
- Pendências de produção: painel/alerta de DLQ (O1), TLS validado no SQL Server.
- **Fora deste repositório**: o card do projeto no site principal ainda precisa ser atualizado.
