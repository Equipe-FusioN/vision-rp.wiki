# Referência da API: Módulos Core

Os módulos da pasta `core/` formam a fundação obrigatória do **Vision RP**. Eles gerenciam banco de dados, logs, mensagens, contas, administração, multi-personagem, metadados, economia, status e pontos de interação por proximidade.

---

## 1. Database & Logs

### `core/database.inc`
* `MySQL:VRP_GetDatabase()` — Retorna o handle ativo da conexão MySQL estabelecida via `mysql_connect_file()`.

### `core/logs.inc`
* `VRP_Log(const category[], const message[], const webhookUrl[] = "")` — Salva um registro na tabela `vrp_logs` e, se `webhookUrl` for informada, envia via HTTP POST para o Discord.
* **Callback:**
  * `forward VRP_OnLogCreated(const category[], const message[]);`

---

## 2. Mensagens & Notificações (`core/messages.inc`)

Constantes padrão de tipo: `VRP_NOTIFY_INFO`, `VRP_NOTIFY_SUCCESS`, `VRP_NOTIFY_WARNING`, `VRP_NOTIFY_ERROR`.

* `VRP_Notify(playerid, const type[], durationMs = 4000, const fmat[], va_args<>)` — Dispara uma notificação headless formatada. Se `VRP_OnPlayerNotify` retornar `0` (ou não for implementada), exibe automaticamente no chat com cor correspondente ao tipo.
* `VRP_SendMessage(playerid, color, const fmat[], va_args<>)` — Envia mensagem formatada para um jogador.
* `VRP_SendGlobalMessage(color, const fmat[], va_args<>)` — Envia mensagem formatada para todos os jogadores online.
* `VRP_SendProximityMessage(playerid, Float:range, color, const fmat[], va_args<>)` — Envia mensagem formatada apenas para personagens carregados dentro do raio, mesmo Interior e Virtual World (ideal para `/me`, `/do` e chat local).
* `VRP_SendFactionMessage(factionId, color, const fmat[], va_args<>)` — Envia mensagem formatada apenas para membros online de uma facção.
* `VRP_SendAdminMessage(minAdminLevel = 1, color = 0xFF6347FF, const fmat[], va_args<>)` — Envia mensagem formatada para administradores online.
* **Callback:**
  * `forward VRP_OnPlayerNotify(playerid, const type[], const message[], durationMs);` *(Retorne `1` se desenhar uma TextDraw customizada para evitar o fallback no chat).*

---

## 3. Contas & Administração

### `core/account.inc`
* `bool:VRP_IsAccountLogged(playerid)` — Verifica se o jogador já autenticou na conta master.
* `VRP_GetAccountID(playerid)` — Retorna o ID da conta no banco.
* `VRP_GetAccountAdminLevel(playerid)` — Retorna o nível administrativo da conta.
* `VRP_SetAccountAdminLevel(playerid, level)` — Altera e salva o nível administrativo (atualiza automaticamente o grupo `VRP_Admins` do `y_groups`).
* `VRP_CheckAccount(playerid, const username[])` — Consulta assíncrona se o usuário já existe no banco.
* `VRP_RegisterAccount(playerid, const username[], const password[], const email[] = "")` — Cria nova conta com hash BCrypt.
* `VRP_LoginAccount(playerid, const username[], const password[])` — Autentica a conta verificando banimento e senha BCrypt.
* **Callbacks:**
  * `forward VRP_OnAccountChecked(playerid, bool:exists);`
  * `forward VRP_OnAccountRegistered(playerid, accountId);`
  * `forward VRP_OnAccountLogged(playerid, accountId);`
  * `forward VRP_OnAccountLoginFailed(playerid, reason);` *(1 = Senha incorreta, 2 = Banido, 3 = Conta não existe)*

### `core/admin.inc`
* `bool:VRP_IsPlayerAdminDuty(playerid)` — Verifica se o staff está em modo trabalho administrativo.
* `bool:VRP_SetPlayerAdminDuty(playerid, bool:onDuty)` — Alterna o modo Admin Duty.
* `VRP_BanAccount(targetAccountId, adminAccountId, const reason[], durationSec = 0)` — Bane a conta (`durationSec = 0` para permanente).
* `VRP_UnbanAccount(targetAccountId)` — Remove o banimento da conta.
* `VRP_AddAccountWarn(targetAccountId, adminAccountId, const reason[])` — Registra uma advertência no histórico da conta.
* `bool:VRP_SetPlayerAdminJail(playerid, seconds, const reason[] = "Rule Violation")` — Aplica prisão administrativa com contagem regressiva persistente.
* `VRP_GetPlayerAdminJailTime(playerid)` — Retorna segundos restantes de Admin Jail.
* `VRP_CreateReport(playerid, const reason[])` — Abre um novo chamado de ajuda (retorna `reportId`).
* `bool:VRP_ClaimReport(reportId, adminId)` — Marca um report como assumido por um administrador.
* `bool:VRP_CloseReport(reportId, adminId = INVALID_PLAYER_ID)` — Encerra um report ativo.
* **Callbacks:**
  * `forward VRP_OnAdminDutyChanged(playerid, bool:onDuty);`
  * `forward VRP_OnAccountBanned(targetAccountId, adminAccountId, const reason[], expiresAt);`
  * `forward VRP_OnAdminJailStarted(playerid, seconds, const reason[]);`
  * `forward VRP_OnAdminJailEnded(playerid);`
  * `forward VRP_OnReportCreated(reportId, senderId, const reason[]);`
  * `forward VRP_OnReportClaimed(reportId, adminId);`
  * `forward VRP_OnReportClosed(reportId, adminId);`

---

## 4. Personagens & Metadados

### `core/character.inc`
* `bool:VRP_IsCharacterLoaded(playerid)` — Verifica se um personagem já foi carregado e está jogando.
* `VRP_GetCharacterID(playerid)` — Retorna o ID do personagem ativo no banco.
* `VRP_GetCharacterName(playerid, name[], len = sizeof(name))` — Obtém o nome do personagem ativo.
* `VRP_GetCharacterLastPos(playerid, &Float:x, &Float:y, &Float:z, &Float:a, &interior, &vw)` — Obtém a última posição salva no banco.
* `VRP_FetchAccountCharacters(playerid)` — Busca a lista de personagens vinculados à conta logada.
* `VRP_GetFetchedCharacterInfo(rowIndex, &charId, name[], len = sizeof(name), &skin = 0)` — Lê os dados de cada linha dentro de `VRP_OnCharacterListFetched`.
* `VRP_CreateCharacter(playerid, const name[], skin, Float:x, Float:y, Float:z, Float:a = 0.0)` — Cria um novo personagem no MySQL.
* `VRP_LoadCharacter(playerid, characterId)` — Carrega todos os dados do personagem selecionado.
* `VRP_SaveCharacter(playerid)` — Salva posição, interior, VW, vida, colete e skin no banco.
* **Callbacks:**
  * `forward VRP_OnCharacterListFetched(playerid, count);`
  * `forward VRP_OnCharacterCreated(playerid, characterId);`
  * `forward VRP_OnCharacterLoaded(playerid, characterId);`
  * `forward VRP_OnCharacterSaved(playerid, characterId);`

### `core/metadata.inc`
* `bool:VRP_SetMetadata(playerid, const key[], const value[])` — Salva um metadado dinâmico (string) persistente no personagem.
* `bool:VRP_GetMetadata(playerid, const key[], dest[], len = sizeof(dest))` — Lê um metadado dinâmico.
* `bool:VRP_SetMetadataInt(playerid, const key[], value)` — Salva um metadado numérico inteiro.
* `VRP_GetMetadataInt(playerid, const key[], defaultValue = 0)` — Lê um metadado numérico inteiro.

---

## 5. Economia, Banco & Faturas (`core/economy.inc`)

* `VRP_GetCash(playerid)` / `VRP_GetBank(playerid)` / `VRP_GetDirtyMoney(playerid)` — Getters de carteira, banco e dinheiro sujo.
* `bool:VRP_GiveCash(playerid, amount, const reason[] = "System")` — Adiciona dinheiro em mãos.
* `bool:VRP_TakeCash(playerid, amount, const reason[] = "System")` — Remove dinheiro em mãos (retorna `false` se saldo insuficiente).
* `bool:VRP_GiveBank(playerid, amount, const reason[] = "Bank Deposit")` — Adiciona saldo bancário e registra no extrato.
* `bool:VRP_TakeBank(playerid, amount, const reason[] = "Bank Withdraw")` — Debita saldo bancário e registra no extrato.
* `bool:VRP_TransferBank(fromPlayer, toPlayer, amount, const reason[] = "Transfer")` — Transfere saldo entre dois jogadores online.
* `bool:VRP_GiveDirtyMoney(playerid, amount, const reason[] = "Illegal Activity")` — Adiciona dinheiro sujo.
* `bool:VRP_TakeDirtyMoney(playerid, amount, const reason[] = "System")` — Remove dinheiro sujo.
* `bool:VRP_LaunderMoney(playerid, dirtyAmount, Float:feePercent = 20.0, bool:toBank = false)` — Converte dinheiro sujo em dinheiro limpo descontando a porcentagem de taxa.
* `VRP_ApplyBankTax(playerid, Float:taxPercent, const taxReason[] = "Government Tax")` — Cobra imposto percentual sobre o saldo bancário e retorna o valor cobrado.
* `bool:VRP_FetchBankStatement(playerid, limit = 15)` — Consulta as últimas transações bancárias do personagem.
* `bool:VRP_GetFetchedTransaction(rowIndex, type[], typeLen = 12, &amount = 0, description[] = "", descLen = 64, dateStr[] = "", dateLen = 24)` — Lê cada transação dentro de `VRP_OnBankStatementFetched`.
* `VRP_CreateInvoice(targetCharId, senderCharId, amount, const title[])` — Emite uma fatura/multa pendente para um personagem.
* `VRP_PayInvoice(playerid, invoiceId)` — Paga uma fatura pendente debitando do banco.
* **Callbacks:**
  * `forward VRP_OnMoneyChanged(playerid, newCash, oldCash, const reason[]);`
  * `forward VRP_OnBankChanged(playerid, newBank, oldBank, const reason[]);`
  * `forward VRP_OnDirtyMoneyChanged(playerid, newDirty, oldDirty, const reason[]);`
  * `forward VRP_OnMoneyLaundered(playerid, dirtyAmount, cleanReceived, feeAmount);`
  * `forward VRP_OnBankStatementFetched(playerid, count);`
  * `forward VRP_OnInvoiceCreated(targetCharId, invoiceId, amount, const title[]);`
  * `forward VRP_OnInvoicePaid(playerid, invoiceId, amount);`

---

## 6. Status & Interação

### `core/status.inc`
* `Float:VRP_GetHunger(playerid)` / `Float:VRP_GetThirst(playerid)` / `Float:VRP_GetStress(playerid)` — Getters de estado (`0.0` a `100.0`).
* `VRP_SetHunger(playerid, Float:value)` / `VRP_SetThirst(playerid, Float:value)` / `VRP_SetStress(playerid, Float:value)` — Setters com clamp automático entre `0.0` e `100.0`.
* **Callbacks:**
  * `forward VRP_OnStatusUpdated(playerid, Float:hunger, Float:thirst, Float:stress);`
  * `forward VRP_OnStatusCritical(playerid, const statusType[]);` *(`"hunger"`, `"thirst"` ou `"stress"`)*

### `core/interact.inc`
* `VRP_CreateInteractPoint(const tag[], Float:x, Float:y, Float:z, Float:range = 2.0, vw = -1, interior = -1, extraId = 0)` — Registra um ponto interativo detectado via `IsPlayerInRangeOfPoint` ao pressionar a tecla **`F`** (`KEY_SECONDARY_ATTACK`).
* `bool:VRP_DestroyInteractPoint(pointId)` — Remove um ponto interativo.
* `VRP_GetPlayerNearestInteract(playerid)` — Retorna o ID do ponto interativo mais próximo do jogador (ou `-1`).
* **Callback:**
  * `forward VRP_OnPlayerInteract(playerid, pointId, const tag[], extraId);`
