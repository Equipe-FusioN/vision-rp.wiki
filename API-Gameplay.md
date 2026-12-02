# Referência da API: Módulos de Gameplay

Os módulos da pasta `modules/` implementam todas as mecânicas de jogo (Inventário, Drops, Veículos, Garagens, Propriedades, Facções, Empregos Civis, Polícia, Sistema Médico, Lojas, Crafting, Aparência, Celular e Atividades Ilegais) de forma **100% Headless**.

---

## 1. Inventário & Drops no Chão

### `modules/inventory.inc`
* `VRP_RegisterItem(const itemName[], Float:weight = 0.1, bool:stackable = true)` — Registra a definição de um item no framework.
* `VRP_GetItemIdByName(const itemName[])` — Retorna o ID interno do item registrado.
* `Float:VRP_GetPlayerInventoryWeight(playerid)` — Calcula o peso total atual carregado pelo jogador.
* `bool:VRP_GiveItem(playerid, const itemName[], amount = 1, const metadata[] = "")` — Adiciona um item ao inventário validando peso e slots livres.
* `bool:VRP_RemoveItemFromSlot(playerid, slot, amount = 1)` — Remove quantidade de um slot específico.
* `bool:VRP_HasItem(playerid, const itemName[], minAmount = 1)` — Verifica se o jogador possui determinada quantidade de um item.
* `bool:VRP_UseInventorySlot(playerid, slot)` — Dispara o uso de um item do inventário.
* `bool:VRP_GetInventorySlotData(playerid, slot, itemName[], len = sizeof(itemName), &amount = 0, metadata[] = "", metaLen = 128)` — Obtém os dados de um slot para renderizar a UI.
* **Callbacks:**
  * `forward VRP_OnItemUsed(playerid, slot, const itemName[], const metadata[]);`
  * `forward VRP_OnInventoryUpdated(playerid);`

### `modules/drops.inc`
* `VRP_DropInventorySlot(playerid, slot, amount = 1)` — Remove o item do inventário e cria um drop no chão na posição do jogador (retorna `dropId`).
* `VRP_GetPlayerNearestDrop(playerid, Float:range = 2.0)` — Retorna o `dropId` mais próximo do jogador.
* `bool:VRP_PickupGroundDrop(playerid, dropId)` — Coleta o item do chão para o inventário do jogador.
* **Callbacks:**
  * `forward VRP_OnItemDroppedOnGround(dropId, playerid, const itemName[], amount, const metadata[], Float:x, Float:y, Float:z, vw, interior);`
  * `forward VRP_OnGroundDropPickedUp(dropId, playerid, const itemName[], amount, const metadata[]);`
  * `forward VRP_OnGroundDropRemoved(dropId);`

---

## 2. Veículos, Garagens & Pátio

### `modules/vehicles.inc`
* `VRP_GetVehicleSlotByGameID(gameVehId)` — Converte o `vehicleid` nativo do SA-MP para o slot interno `vrpVehId`.
* `Float:VRP_GetVehicleFuel(vrpVehId)` / `VRP_SetVehicleFuel(vrpVehId, Float:fuel)` — Get/Set de combustível (`0.0` a `100.0`).
* `VRP_SetVehiclePaintjob(vrpVehId, paintjobId)` / `VRP_SetVehicleColors(vrpVehId, color1, color2)` — Altera pintura e cores persistentes.
* `bool:VRP_HasVehicleKey(playerid, vrpVehId)` — Verifica se o jogador é o proprietário ou possui o item `"vehicle_key"` com metadado `"plate:PLACA"`.
* `VRP_CreateOwnedVehicle(playerid, model, const plate[], color1 = 1, color2 = 1)` — Registra um veículo comprado no banco e entrega a chave física no inventário.
* `VRP_SpawnOwnedVehicle(vehDbId, Float:x, Float:y, Float:z, Float:a)` — Spawna um veículo do banco restaurando saúde, cores, paintjob, 14 slots de tuning e porta-malas.
* `bool:VRP_SaveOwnedVehicle(vrpVehId)` — Salva estado atual (dano, tuning, combustível) no MySQL.
* `bool:VRP_DespawnOwnedVehicle(vrpVehId)` — Salva e guarda o veículo destruindo a entidade no jogo.
* `bool:VRP_ToggleVehicleLock(vrpVehId)` — Tranca/destranca as portas do veículo.
* `bool:VRP_PutItemInTrunk(vrpVehId, const itemName[], amount = 1, const metadata[] = "")` — Guarda um item no porta-malas persistente.
* **Callbacks:**
  * `forward VRP_OnVehiclePurchased(playerid, vehDbId, const plate[]);`
  * `forward VRP_OnVehicleSpawned(vrpVehId, gameVehId);`
  * `forward VRP_OnVehicleDespawned(vrpVehId);`
  * `forward VRP_OnVehicleLockChanged(vrpVehId, bool:locked);`
  * `forward VRP_OnVehicleFuelUpdated(vrpVehId, gameVehId, Float:fuel);`

### `modules/garages.inc`
* `VRP_RegisterGarage(const name[], type, Float:x, Float:y, Float:z, Float:spawnX, Float:spawnY, Float:spawnZ, Float:spawnA, factionId = 0)` — Registra uma garagem (`type`: `0` = Pública, `1` = Pátio/Impound, `2` = Facção).
* `VRP_GetPlayerNearestGarage(playerid, Float:range = 3.0)` — Retorna o ID da garagem mais próxima.
* `bool:VRP_GetGarageSpawnPos(garageId, &Float:x, &Float:y, &Float:z, &Float:a)` — Obtém as coordenadas de spawn da garagem.
* `bool:VRP_FetchPlayerGarageVehicles(playerid, garageId)` — Busca os veículos do personagem disponíveis naquela garagem ou pátio.
* `bool:VRP_GetFetchedGarageVehicle(rowIndex, &vehDbId, &model = 0, plate[] = "", plateLen = 12, &Float:fuel = 0.0, &impoundFine = 0)` — Lê os dados de cada veículo dentro de `VRP_OnGarageVehiclesFetched`.
* `VRP_ImpoundVehicle(vehDbId, officerCharId, fineAmount, const reason[] = "Traffic Violation")` — Apreende o veículo enviando-o para o pátio com multa.
* `bool:VRP_ReleaseImpoundedVehicle(playerid, vehDbId, fineAmount)` — Libera o veículo apreendido debitando a multa do banco.
* **Callbacks:**
  * `forward VRP_OnGarageVehiclesFetched(playerid, garageId, count);`
  * `forward VRP_OnVehicleImpounded(vehDbId, officerCharId, fineAmount, const reason[]);`
  * `forward VRP_OnVehicleReleasedFromImpound(playerid, vehDbId, fineAmount);`

---

## 3. Propriedades & Baús (`modules/properties.inc`)

* `VRP_LoadAllProperties()` — Carrega todas as propriedades e seus respectivos baús do MySQL.
* `VRP_GetPlayerNearestProperty(playerid, Float:range = 2.0, &bool:isExit = false)` — Detecta entrada externa ou saída interna próxima ao jogador.
* `bool:VRP_EnterProperty(playerid, propId)` / `bool:VRP_ExitProperty(playerid, propId)` — Teleporta o jogador se o imóvel estiver destrancado.
* `bool:VRP_BuyProperty(playerid, propId)` — Compra um imóvel disponível debitando do banco.
* `bool:VRP_TogglePropertyLock(playerid, propId)` — Tranca/destranca o imóvel (apenas proprietário).
* `VRP_GetPropertySafeCash(propId)` — Retorna o dinheiro guardado no cofre da propriedade.
* `bool:VRP_DepositPropertySafe(playerid, propId, amount)` / `bool:VRP_WithdrawPropertySafe(playerid, propId, amount)` — Deposita ou saca dinheiro do cofre.
* `bool:VRP_PutItemInPropertyStorage(propId, const itemName[], amount = 1, const metadata[] = "")` — Guarda um item no baú interno da propriedade.
* `bool:VRP_TakeItemFromPropertyStorage(playerid, propId, slot, amount = 1)` — Retira um item do baú da propriedade para o inventário do jogador.
* `bool:VRP_GetPropertyStorageSlot(propId, slot, itemName[], len = sizeof(itemName), &amount = 0, metadata[] = "", metaLen = 128)` — Lê o conteúdo de um slot do baú.
* **Callbacks:**
  * `forward VRP_OnPropertiesLoaded(count);`
  * `forward VRP_OnPropertyPurchased(playerid, propId);`
  * `forward VRP_OnPropertyLockChanged(propId, bool:locked);`
  * `forward VRP_OnPropertyStorageUpdated(propId);`

---

## 4. Grupos & Empregos

### `modules/factions.inc`
* `VRP_RegisterFaction(const name[], const type[] = "job")` — Registra uma facção/organização/grupo e cria seu `Group` no `y_groups`.
* `VRP_SetFactionRankSalary(factionId, rank, salary)` — Define o salário periódico de um cargo.
* `VRP_GetPlayerFaction(playerid)` / `VRP_GetPlayerFactionRank(playerid)` / `bool:VRP_IsPlayerOnDuty(playerid)` — Getters de facção, cargo e ponto de serviço.
* `bool:VRP_SetPlayerFaction(playerid, factionId, rank = 0)` — Define a facção e cargo do personagem.
* `VRP_SetPlayerDuty(playerid, bool:onDuty)` — Bate o ponto de entrada/saída de serviço.
* **Callbacks:**
  * `forward VRP_OnPlayerFactionChanged(playerid, factionId, rank);`
  * `forward VRP_OnPlayerDutyChanged(playerid, bool:onDuty);`
  * `forward VRP_OnPlayerPaycheckReceived(playerid, amount);`

### `modules/jobs.inc`
* `VRP_RegisterJob(const jobName[], basePay = 250, xpPerTask = 10, xpPerLevel = 100)` — Registra um emprego civil com sistema de progressão.
* `VRP_GetJobIdByName(const jobName[])` — Retorna o ID do emprego registrado.
* `VRP_GetPlayerJob(playerid)` / `bool:VRP_IsPlayerWorking(playerid)` / `VRP_GetPlayerJobStep(playerid)` — Getters do emprego e etapa atual.
* `VRP_GetPlayerJobLevel(playerid, jobId)` / `VRP_GetPlayerJobXP(playerid, jobId)` — Retorna o nível e XP acumulados do personagem naquela profissão.
* `bool:VRP_SetPlayerJob(playerid, jobId)` — Define a profissão civil atual do personagem.
* `bool:VRP_StartJobShift(playerid, totalSteps = 1)` — Inicia o expediente e a contagem de etapas da rota.
* `bool:VRP_AdvanceJobStep(playerid)` — Avança para a próxima etapa da rota (concluindo a tarefa automaticamente ao fechar o ciclo).
* `bool:VRP_CompleteJobTask(playerid, customBonus = 0)` — Finaliza a entrega, paga o salário com bônus de nível e entrega XP.
* `bool:VRP_EndJobShift(playerid)` — Encerra o turno de trabalho.
* **Callbacks:**
  * `forward VRP_OnPlayerJobChanged(playerid, newJobId, oldJobId);`
  * `forward VRP_OnJobShiftStarted(playerid, jobId);`
  * `forward VRP_OnJobShiftEnded(playerid, jobId, totalDeliveries);`
  * `forward VRP_OnJobStepUpdated(playerid, jobId, currentStep, totalSteps);`
  * `forward VRP_OnJobTaskCompleted(playerid, jobId, payout, xpGained, bool:leveledUp);`

---

## 5. Polícia & Sistema Médico

### `modules/police.inc`
* `bool:VRP_IsPlayerCuffed(playerid)` / `bool:VRP_SetPlayerCuffed(playerid, bool:cuffed, officerid = INVALID_PLAYER_ID)` — Algema ou desalgema o jogador.
* `bool:VRP_SetPlayerEscort(playerid, officerid)` — Faz o jogador algemado seguir o policial automaticamente (`INVALID_PLAYER_ID` para soltar).
* `VRP_GetPlayerJailTime(playerid)` / `bool:VRP_JailPlayer(playerid, seconds, officerid = INVALID_PLAYER_ID, const reason[] = "Crime")` — Prende o jogador na penitenciária com timer persistente no banco.
* `VRP_ReducePlayerJailTime(playerid, reduceSeconds)` — Reduz o tempo restante de pena.
* `VRP_AddCriminalRecord(targetCharId, officerCharId, const offense[], fineAmount = 0, jailSeconds = 0)` — Registra passagem na ficha criminal (MDT).
* **Callbacks:**
  * `forward VRP_OnPlayerCuffChanged(playerid, officerid, bool:cuffed);`
  * `forward VRP_OnPlayerJailed(playerid, officerid, seconds, const reason[]);`
  * `forward VRP_OnPlayerReleasedFromJail(playerid);`
  * `forward VRP_OnCriminalRecordAdded(targetCharId, officerCharId, const offense[], fineAmount, jailSeconds);`

### `modules/medical.inc`
* `bool:VRP_IsPlayerDowned(playerid)` — Verifica se o jogador está ferido/desacordado no chão.
* `VRP_GetPlayerBleedoutTime(playerid)` — Retorna os segundos restantes antes do sangramento total.
* `bool:VRP_SetPlayerDowned(playerid, killerid = INVALID_PLAYER_ID, weaponid = 0)` — Coloca o jogador em estado ferido no local atual.
* `bool:VRP_RevivePlayer(playerid, medicid = INVALID_PLAYER_ID, Float:health = 50.0)` — Reanima um jogador ferido.
* `bool:VRP_ForceBleedout(playerid)` — Encerra a contagem e dispara o evento de morte/hospital.
* **Callbacks:**
  * `forward VRP_OnPlayerDowned(playerid, killerid, weaponid, Float:x, Float:y, Float:z);`
  * `forward VRP_OnPlayerBleedoutTick(playerid, secondsRemaining);`
  * `forward VRP_OnPlayerBleedout(playerid);`
  * `forward VRP_OnPlayerRevived(playerid, medicid);`

---

## 6. Lojas, Crafting & Aparência

### `modules/shops.inc`
* `VRP_RegisterShop(const shopName[], factionId = 0)` — Registra uma loja (`factionId = 0` para pública).
* `bool:VRP_AddShopItem(shopId, const itemName[], price)` — Adiciona um item ao catálogo da loja.
* `VRP_GetShopItemCount(shopId)` — Retorna quantos itens estão à venda na loja.
* `bool:VRP_GetShopItemData(shopId, slot, itemName[], len = sizeof(itemName), &price = 0)` — Obtém nome e preço de um item da loja.
* `VRP_BuyShopItem(playerid, shopId, slot, amount = 1, bool:useBank = false)` — Processa a compra (Retorna `1` = Sucesso, `-1` = Sem saldo, `-2` = Inventário cheio, `-3` = Sem permissão de facção).
* **Callback:**
  * `forward VRP_OnShopItemPurchased(playerid, shopId, const itemName[], amount, totalPrice);`

### `modules/crafting.inc`
* `VRP_RegisterRecipe(const recipeName[], const resultItem[], resultAmount = 1, craftTimeMs = 5000)` — Registra uma receita de fabricação.
* `bool:VRP_AddRecipeIngredient(recipeId, const itemName[], amount = 1)` — Adiciona um ingrediente exigido pela receita.
* `bool:VRP_CanPlayerCraft(playerid, recipeId)` — Verifica se o jogador possui todos os materiais no inventário.
* `bool:VRP_StartCrafting(playerid, recipeId)` — Consome os materiais e inicia o timer de fabricação.
* **Callbacks:**
  * `forward VRP_OnCraftStarted(playerid, recipeId, const resultItem[], durationMs);`
  * `forward VRP_OnCraftCompleted(playerid, recipeId, const resultItem[], amount);`
  * `forward VRP_OnCraftCancelled(playerid, recipeId);`

### `modules/appearance.inc`
* `bool:VRP_SetCharacterSkin(playerid, skinId)` — Altera e salva a skin do personagem no MySQL.
* `bool:VRP_SetCharacterAccessory(playerid, slot, modelId, boneId, Float:fOffsetX = 0.0, Float:fOffsetY = 0.0, Float:fOffsetZ = 0.0, Float:fRotX = 0.0, Float:fRotY = 0.0, Float:fRotZ = 0.0, Float:fScaleX = 1.0, Float:fScaleY = 1.0, Float:fScaleZ = 1.0)` — Equipa e salva um objeto anexado ao corpo (`slot` `0` a `9`).
* `bool:VRP_RemoveCharacterAccessory(playerid, slot)` — Remove e deleta o acessório do banco.
* `VRP_ReapplyCharacterAccessories(playerid)` — Reaplica todos os acessórios salvos no personagem.
* **Callbacks:**
  * `forward VRP_OnSkinChanged(playerid, newSkin);`
  * `forward VRP_OnAccessoryUpdated(playerid, slot, bool:equipped);`

---

## 7. Celular & Atividades Ilegais

### `modules/phone.inc`
* `VRP_GetPlayerPhoneNumber(playerid, dest[], len = sizeof(dest))` — Obtém o número telefônico do personagem (ex: `"555-0001"`).
* `VRP_GetPlayerByPhoneNumber(const number[])` — Retorna o `playerid` online dono daquele número (ou `INVALID_PLAYER_ID`).
* `VRP_AddPhoneContact(playerid, const contactName[], const contactNumber[])` — Salva um contato na agenda do personagem.
* `bool:VRP_SendPhoneSMS(playerid, const targetNumber[], const message[])` — Salva a mensagem no histórico e notifica o destinatário se estiver online.
* `bool:VRP_StartPhoneCall(playerid, const targetNumber[])` — Inicia uma ligação para outro jogador online.
* `bool:VRP_AnswerPhoneCall(playerid)` — Atende uma chamada recebida.
* `bool:VRP_HangupPhoneCall(playerid)` — Encerra a chamada ativa.
* **Callbacks:**
  * `forward VRP_OnPhoneSMSReceived(playerid, const senderNumber[], const message[]);`
  * `forward VRP_OnPhoneIncomingCall(targetPlayer, callerPlayer, const callerNumber[]);`
  * `forward VRP_OnPhoneCallAnswered(playerid, otherPlayer);`
  * `forward VRP_OnPhoneCallEnded(playerid, otherPlayer);`

### `modules/crime.inc`
* `VRP_RegisterRobberyPoint(const name[], Float:x, Float:y, Float:z, cooldownSec = 900)` — Registra um ponto de roubo com tempo de recarga global.
* `bool:VRP_StartRobbery(playerid, robberyId, durationMs = 30000)` — Inicia o assalto caso não esteja em cooldown.
* `bool:VRP_StartVehicleChop(playerid, gameVehId, durationMs = 20000)` — Inicia o desmanche de um veículo.
* **Callbacks:**
  * `forward VRP_OnRobberyStarted(playerid, robberyId, const name[], Float:x, Float:y, Float:z);`
  * `forward VRP_OnRobberyCompleted(playerid, robberyId, const name[]);`
  * `forward VRP_OnVehicleChopCompleted(playerid, gameVehId, model);`
