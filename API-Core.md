# Referência da API: Módulos Core

Os módulos da pasta `core/` formam a fundação do **Vision RP**. Eles fornecem os recursos centrais do framework: conexão com o banco de dados, logs, notificações, contas, administração, personagens, metadados, economia, status e pontos de interação.

O Vision RP segue o modelo **single-character**: cada conta está associada a um único personagem. O framework disponibiliza as APIs e os callbacks necessários, mas não impõe telas, diálogos ou o fluxo de autenticação. Essas partes são responsabilidade do gamemode consumidor.

---

## 1. Database & Logs

### `core/database.inc`

- `MySQL:VRP_GetDatabase()` — Retorna o handle ativo da conexão MySQL estabelecida via `mysql_connect_file()`.

### `core/logs.inc`

- `VRP_Log(const category[], const message[], const webhookUrl[] = "")` — Salva um registro na tabela `vrp_logs` e, se `webhookUrl` for informada, envia os dados via HTTP POST para o Discord.

**Callback:**

```pawn
forward VRP_OnLogCreated(const category[], const message[]);
```

---

## 2. Mensagens & Notificações (`core/messages.inc`)

Constantes padrão de tipo:

- `VRP_NOTIFY_INFO`
- `VRP_NOTIFY_SUCCESS`
- `VRP_NOTIFY_WARNING`
- `VRP_NOTIFY_ERROR`

Funções disponíveis:

- `VRP_Notify(playerid, const type[], durationMs = 4000, const fmat[], va_args<>)` — Dispara uma notificação formatada. Se `VRP_OnPlayerNotify` retornar `0` ou não estiver implementada, o framework utiliza automaticamente o chat como fallback, com a cor correspondente ao tipo.
- `VRP_SendMessage(playerid, color, const fmat[], va_args<>)` — Envia uma mensagem formatada para um jogador.
- `VRP_SendGlobalMessage(color, const fmat[], va_args<>)` — Envia uma mensagem formatada para todos os jogadores online.
- `VRP_SendProximityMessage(playerid, Float:range, color, const fmat[], va_args<>)` — Envia uma mensagem para personagens carregados dentro do raio especificado e no mesmo interior e Virtual World. Pode ser utilizado em ações como `/me`, `/do` e chat local.
- `VRP_SendFactionMessage(factionId, color, const fmat[], va_args<>)` — Envia uma mensagem para membros online de uma facção.
- `VRP_SendAdminMessage(minAdminLevel = 1, color = 0xFF6347FF, const fmat[], va_args<>)` — Envia uma mensagem para administradores online a partir do nível informado.

**Callback:**

```pawn
forward VRP_OnPlayerNotify(playerid, const type[], const message[], durationMs);
```

Retorne `1` quando o gamemode tratar a notificação — por exemplo, exibindo uma TextDraw própria — para impedir o fallback automático no chat. Retorne `0` para permitir o fallback.

---

## 3. Contas & Administração

### `core/account.inc`

- `bool:VRP_IsAccountLogged(playerid)` — Verifica se o jogador autenticou em uma conta.
- `VRP_GetAccountID(playerid)` — Retorna o ID da conta no banco de dados.
- `VRP_GetAccountAdminLevel(playerid)` — Retorna o nível administrativo da conta.
- `VRP_SetAccountAdminLevel(playerid, level)` — Altera e salva o nível administrativo. Também atualiza o grupo `VRP_Admins` do `y_groups`.
- `VRP_CheckAccount(playerid, const username[])` — Consulta assincronamente se uma conta com o nome informado já existe.
- `VRP_RegisterAccount(playerid, const username[], const password[], const email[] = "")` — Registra uma conta utilizando hash BCrypt.
- `VRP_LoginAccount(playerid, const username[], const password[])` — Autentica a conta, verificando a senha BCrypt e as condições de banimento.

**Callbacks:**

```pawn
forward VRP_OnAccountChecked(playerid, bool:exists);
forward VRP_OnAccountRegistered(playerid, accountId);
forward VRP_OnAccountLogged(playerid, accountId);
forward VRP_OnAccountLoginFailed(playerid, reason);
```

Códigos documentados para `reason`:

- `1` — Senha incorreta.
- `2` — Conta banida.
- `3` — Conta inexistente.

### `core/admin.inc`

- `bool:VRP_IsPlayerAdminDuty(playerid)` — Verifica se o administrador está em serviço.
- `bool:VRP_SetPlayerAdminDuty(playerid, bool:onDuty)` — Alterna o modo Admin Duty.
- `VRP_BanAccount(targetAccountId, adminAccountId, const reason[], durationSec = 0)` — Bane uma conta. `durationSec = 0` representa banimento permanente.
- `VRP_UnbanAccount(targetAccountId)` — Remove o banimento de uma conta.
- `VRP_AddAccountWarn(targetAccountId, adminAccountId, const reason[])` — Registra uma advertência no histórico da conta.
- `bool:VRP_SetPlayerAdminJail(playerid, seconds, const reason[] = "Rule Violation")` — Aplica prisão administrativa com contagem regressiva persistente.
- `VRP_GetPlayerAdminJailTime(playerid)` — Retorna os segundos restantes de Admin Jail.
- `VRP_CreateReport(playerid, const reason[])` — Cria um chamado de ajuda e retorna o `reportId`.
- `bool:VRP_ClaimReport(reportId, adminId)` — Marca um report como assumido por um administrador.
- `bool:VRP_CloseReport(reportId, adminId = INVALID_PLAYER_ID)` — Encerra um report ativo.

**Callbacks:**

```pawn
forward VRP_OnAdminDutyChanged(playerid, bool:onDuty);
forward VRP_OnAccountBanned(targetAccountId, adminAccountId, const reason[], expiresAt);
forward VRP_OnAdminJailStarted(playerid, seconds, const reason[]);
forward VRP_OnAdminJailEnded(playerid);
forward VRP_OnReportCreated(reportId, senderId, const reason[]);
forward VRP_OnReportClaimed(reportId, adminId);
forward VRP_OnReportClosed(reportId, adminId);
```

---

## 4. Personagens & Metadados

### `core/character.inc`

O framework utiliza o modelo **single-character**: cada conta possui um único personagem associado. Não existe fluxo de seleção entre vários personagens da mesma conta.

- `bool:VRP_IsCharacterLoaded(playerid)` — Verifica se o personagem da conta já foi carregado.
- `VRP_GetCharacterID(playerid)` — Retorna o ID interno do personagem ativo no banco de dados.
- `VRP_GetCharacterName(playerid, name[], len = sizeof(name))` — Obtém o nome do personagem ativo.
- `VRP_GetCharacterLastPos(playerid, &Float:x, &Float:y, &Float:z, &Float:a, &interior, &vw)` — Obtém a última posição salva no banco.
- `VRP_CreateCharacter(playerid, const name[], skin, Float:x, Float:y, Float:z, Float:a = 0.0)` — Cria o personagem associado à conta.
- `VRP_LoadCharacter(playerid, characterId)` — Carrega os dados do personagem identificado pelo ID interno.
- `VRP_SaveCharacter(playerid)` — Solicita o salvamento da posição, interior, Virtual World, vida, colete e skin no banco.

**Callbacks:**

```pawn
forward VRP_OnCharacterCreated(playerid, characterId);
forward VRP_OnCharacterLoaded(playerid, characterId);
forward VRP_OnCharacterSaved(playerid, characterId);
```

> **Nota:** O nome de usuário da conta também identifica o personagem. O `characterId` continua existindo como identificador interno no banco de dados.

### `core/metadata.inc`

- `bool:VRP_SetMetadata(playerid, const key[], const value[])` — Salva um metadado dinâmico do tipo string no personagem.
- `bool:VRP_GetMetadata(playerid, const key[], dest[], len = sizeof(dest))` — Lê um metadado dinâmico.
- `bool:VRP_SetMetadataInt(playerid, const key[], value)` — Salva um metadado numérico inteiro.
- `VRP_GetMetadataInt(playerid, const key[], defaultValue = 0)` — Lê um metadado numérico inteiro. Retorna `defaultValue` quando não houver valor disponível para a chave.

---

## 5. Economia, Banco & Faturas (`core/economy.inc`)

- `VRP_GetCash(playerid)` / `VRP_GetBank(playerid)` / `VRP_GetDirtyMoney(playerid)` — Retornam os valores de dinheiro em mãos, saldo bancário e dinheiro sujo.
- `bool:VRP_GiveCash(playerid, amount, const reason[] = "System")` — Adiciona dinheiro em mãos.
- `bool:VRP_TakeCash(playerid, amount, const reason[] = "System")` — Remove dinheiro em mãos. Retorna `false` se o saldo for insuficiente.
- `bool:VRP_GiveBank(playerid, amount, const reason[] = "Bank Deposit")` — Adiciona saldo bancário e registra a transação.
- `bool:VRP_TakeBank(playerid, amount, const reason[] = "Bank Withdraw")` — Debita o saldo bancário e registra a transação.
- `bool:VRP_TransferBank(fromPlayer, toPlayer, amount, const reason[] = "Transfer")` — Transfere saldo entre dois jogadores online.
- `bool:VRP_GiveDirtyMoney(playerid, amount, const reason[] = "Illegal Activity")` — Adiciona dinheiro sujo.
- `bool:VRP_TakeDirtyMoney(playerid, amount, const reason[] = "System")` — Remove dinheiro sujo.
- `bool:VRP_LaunderMoney(playerid, dirtyAmount, Float:feePercent = 20.0, bool:toBank = false)` — Converte dinheiro sujo em dinheiro limpo, descontando a taxa percentual.
- `VRP_ApplyBankTax(playerid, Float:taxPercent, const taxReason[] = "Government Tax")` — Cobra um imposto percentual sobre o saldo bancário e retorna o valor cobrado.
- `bool:VRP_FetchBankStatement(playerid, limit = 15)` — Consulta as últimas transações bancárias do personagem.
- `bool:VRP_GetFetchedTransaction(rowIndex, type[], typeLen = 12, &amount = 0, description[] = "", descLen = 64, dateStr[] = "", dateLen = 24)` — Lê uma transação retornada pela consulta, durante `VRP_OnBankStatementFetched`.
- `VRP_CreateInvoice(targetCharId, senderCharId, amount, const title[])` — Emite uma fatura ou multa pendente para um personagem.
- `VRP_PayInvoice(playerid, invoiceId)` — Paga uma fatura pendente debitando o valor do banco.

**Callbacks:**

```pawn
forward VRP_OnMoneyChanged(playerid, newCash, oldCash, const reason[]);
forward VRP_OnBankChanged(playerid, newBank, oldBank, const reason[]);
forward VRP_OnDirtyMoneyChanged(playerid, newDirty, oldDirty, const reason[]);
forward VRP_OnMoneyLaundered(playerid, dirtyAmount, cleanReceived, feeAmount);
forward VRP_OnBankStatementFetched(playerid, count);
forward VRP_OnInvoiceCreated(targetCharId, invoiceId, amount, const title[]);
forward VRP_OnInvoicePaid(playerid, invoiceId, amount);
```

---

## 6. Status & Interação

### `core/status.inc`

- `Float:VRP_GetHunger(playerid)` / `Float:VRP_GetThirst(playerid)` / `Float:VRP_GetStress(playerid)` — Retornam os valores de fome, sede e estresse, na faixa de `0.0` a `100.0`.
- `VRP_SetHunger(playerid, Float:value)` / `VRP_SetThirst(playerid, Float:value)` / `VRP_SetStress(playerid, Float:value)` — Atualizam os status, limitando automaticamente os valores à faixa de `0.0` a `100.0`.

**Callbacks:**

```pawn
forward VRP_OnStatusUpdated(playerid, Float:hunger, Float:thirst, Float:stress);
forward VRP_OnStatusCritical(playerid, const statusType[]);
```

Os valores possíveis de `statusType` documentados são `"hunger"`, `"thirst"` e `"stress"`.

### `core/interact.inc`

- `VRP_CreateInteractPoint(const tag[], Float:x, Float:y, Float:z, Float:range = 2.0, vw = -1, interior = -1, extraId = 0)` — Registra um ponto de interação por proximidade.
- `bool:VRP_DestroyInteractPoint(pointId)` — Remove um ponto de interação.
- `VRP_GetPlayerNearestInteract(playerid)` — Retorna o ID do ponto de interação mais próximo do jogador ou `-1` quando não houver um ponto válido.

**Callback:**

```pawn
forward VRP_OnPlayerInteract(playerid, pointId, const tag[], extraId);
```

A detecção de interação é associada à tecla `F` (`KEY_SECONDARY_ATTACK`), conforme a implementação descrita para o módulo.
