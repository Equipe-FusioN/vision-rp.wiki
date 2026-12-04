# Referência da API: Módulos de Gameplay

Os módulos da pasta `modules/` implementam as mecânicas de jogo do Vision RP, incluindo Inventário, Drops, Veículos, Garagens, Propriedades, Facções, Empregos Civis, Polícia, Sistema Médico, Lojas, Crafting, Aparência, Celular e Atividades Ilegais.

Todos os módulos seguem a arquitetura **100% Headless**: o framework fornece a lógica, o estado e a persistência das funcionalidades, enquanto o gamemode consumidor controla a interface, os diálogos, as mensagens, os comandos e a interação com o jogador.

O Vision RP utiliza o modelo de **personagem único por conta**. As funções que recebem `playerid` operam sobre o personagem associado à sessão ativa do jogador. Identificadores como `characterId`, `targetCharId`, `officerCharId` e `vehDbId` são referências internas utilizadas pelo framework.

## Observações sobre operações assíncronas

Algumas operações dependem de consultas ou gravações no MySQL. Nesses casos:

- O retorno da função indica se a operação pôde ser iniciada ou aceita, conforme sua implementação.
- O resultado definitivo pode ser informado posteriormente por um callback `VRP_On...Result`.
- O gamemode deve utilizar os callbacks para atualizar sua interface e reagir ao sucesso ou à falha da persistência.
- Algumas funcionalidades possuem verificações `...Loaded` para impedir o acesso a dados que ainda não foram carregados.

---

## 1. Inventário & Drops no Chão

### `modules/inventory.inc`

**Estado e carregamento:**

- `bool:VRP_IsInventoryLoaded(playerid)` — Verifica se o inventário do personagem já foi carregado e está disponível para utilização.

**Registro e consulta de itens:**

- `VRP_RegisterItem(const itemName[], Float:weight = 0.1, bool:stackable = true)` — Registra a definição de um item no framework. Deve ser chamado pelo gamemode durante a inicialização.
- `VRP_GetItemIdByName(const itemName[])` — Retorna o ID interno de um item registrado.
- `Float:VRP_GetPlayerInventoryWeight(playerid)` — Retorna o peso total dos itens carregados pelo personagem.

**Manipulação do inventário:**

- `bool:VRP_GiveItem(playerid, const itemName[], amount = 1, const metadata[] = "")` — Solicita a adição de itens ao inventário, respeitando peso, slots e regras de empilhamento.
- `bool:VRP_GiveItemAsync(playerid, const itemName[], amount, const metadata[], requestId)` — Solicita a adição assíncrona de um item com um identificador de requisição fornecido pelo gamemode. O resultado é informado por callback.
- `bool:VRP_RemoveItemFromSlot(playerid, slot, amount = 1)` — Solicita a remoção de uma quantidade de um slot específico.
- `bool:VRP_HasItem(playerid, const itemName[], minAmount = 1)` — Verifica se o personagem possui a quantidade mínima de determinado item.
- `bool:VRP_UseInventorySlot(playerid, slot)` — Dispara o uso de um item de um slot específico.
- `bool:VRP_GetInventorySlotData(playerid, slot, itemName[], len = sizeof(itemName), &amount = 0, metadata[] = "", metaLen = 128)` — Obtém os dados de um slot para que o gamemode possa montar sua interface.

**Callbacks:**

- `forward VRP_OnItemUsed(playerid, slot, const itemName[], const metadata[]);` — Disparado quando um item é utilizado.
- `forward VRP_OnInventoryUpdated(playerid);` — Notifica que o inventário foi atualizado.
- `forward VRP_OnInventoryLoaded(playerid, characterId);` — Notifica que o inventário do personagem terminou de carregar.
- `forward VRP_OnInventoryPendingItemFail(playerid, const itemName[], amount);` — Notifica uma falha relacionada a um item pendente de concessão.
- `forward VRP_OnInvAsyncGiveResult(playerid, requestId, sessionToken, characterId, bool:success);` — Retorna o resultado de uma concessão assíncrona iniciada por `VRP_GiveItemAsync`.
- `forward VRP_OnInventoryMutationResult(playerid, characterId, slot, bool:success);` — Retorna o resultado de uma mutação persistente do inventário.

### `modules/drops.inc`

**Funções:**

- `VRP_DropInventorySlot(playerid, slot, amount = 1)` — Remove uma quantidade de um slot do inventário e cria um drop na posição do jogador. Retorna o identificador do drop ou `-1` em caso de falha.
- `VRP_GetPlayerNearestDrop(playerid, Float:range = 2.0)` — Retorna o identificador do drop mais próximo dentro do alcance informado.
- `bool:VRP_PickupGroundDrop(playerid, dropId)` — Solicita a coleta de um drop do chão para o inventário do personagem.

**Callbacks:**

- `forward VRP_OnItemDroppedOnGround(dropId, playerid, const itemName[], amount, const metadata[], Float:x, Float:y, Float:z, vw, interior);` — Disparado quando um item é colocado no chão.
- `forward VRP_OnGroundDropPickedUp(dropId, playerid, const itemName[], amount, const metadata[]);` — Disparado quando um drop é coletado.
- `forward VRP_OnGroundDropRemoved(dropId);` — Disparado quando um drop é removido.

---

## 2. Veículos, Garagens & Pátio

### `modules/vehicles.inc`

**Consulta e estado dos veículos:**

- `VRP_GetVehicleSlotByGameID(gameVehId)` — Converte o ID nativo do veículo do SA-MP para o slot interno `vrpVehId` utilizado pelo framework.
- `Float:VRP_GetVehicleFuel(vrpVehId)` — Retorna o combustível atual do veículo.
- `VRP_SetVehicleFuel(vrpVehId, Float:fuel)` — Altera o combustível do veículo.
- `VRP_SetVehiclePaintjob(vrpVehId, paintjobId)` — Altera a pintura do veículo.
- `VRP_SetVehicleColors(vrpVehId, color1, color2)` — Altera as cores do veículo.
- `bool:VRP_HasVehicleKey(playerid, vrpVehId)` — Verifica se o jogador é proprietário do veículo ou possui a chave física correspondente no inventário.
- `bool:VRP_IsVehicleTrunkLoaded(vrpVehId)` — Verifica se o porta-malas do veículo já foi carregado.
- `bool:VRP_GetVehicleTrunkSlot(vrpVehId, slot, itemName[], len = sizeof(itemName), &amount = 0, metadata[] = "", metaLen = 128)` — Obtém os dados de um slot do porta-malas.

**Criação e persistência:**

- `VRP_CreateOwnedVehicle(playerid, model, const plate[], color1 = 1, color2 = 1)` — Registra um novo veículo para o personagem no banco de dados.
- `VRP_SpawnOwnedVehicle(vehDbId, Float:x, Float:y, Float:z, Float:a)` — Cria no mundo do jogo um veículo registrado no banco de dados, restaurando seu estado persistente.
- `bool:VRP_SaveOwnedVehicle(vrpVehId)` — Solicita a persistência do estado atual do veículo, incluindo saúde, combustível, cores, pintura e tuning.
- `bool:VRP_DespawnOwnedVehicle(vrpVehId)` — Solicita o salvamento e a remoção do veículo do mundo. A entidade só é removida após a confirmação da persistência.

**Porta-malas:**

- `bool:VRP_PutItemInTrunk(vrpVehId, const itemName[], amount = 1, const metadata[] = "")` — Solicita o armazenamento de um item no porta-malas persistente.
- `bool:VRP_TakeItemFromTrunk(vrpVehId, slot, amount = 1)` — Solicita a retirada de uma quantidade de um slot do porta-malas.

**Travas:**

- `bool:VRP_ToggleVehicleLock(vrpVehId)` — Alterna o estado de travamento das portas do veículo.

**Callbacks:**

- `forward VRP_OnVehiclePurchased(playerid, vehDbId, const plate[]);` — Disparado quando a compra e o registro do veículo são concluídos.
- `forward VRP_OnVehiclePurchaseFailed(playerid);` — Notifica uma falha na compra ou criação do veículo.
- `forward VRP_OnVehicleSpawned(vrpVehId, gameVehId);` — Disparado quando um veículo persistente é criado no mundo.
- `forward VRP_OnVehicleDespawned(vrpVehId);` — Disparado quando um veículo é removido do mundo.
- `forward VRP_OnVehicleSaveResult(vrpVehId, bool:success);` — Retorna o resultado da persistência do veículo.
- `forward VRP_OnVehTrunkMutationResult(vrpVehId, slot, bool:success);` — Retorna o resultado de uma alteração no porta-malas.
- `forward VRP_OnVehicleLockChanged(vrpVehId, bool:locked);` — Disparado quando o estado da trava é alterado.
- `forward VRP_OnVehicleFuelUpdated(vrpVehId, gameVehId, Float:fuel);` — Notifica a atualização do combustível.
- `forward VRP_OnVehicleTrunkLoaded(vrpVehId, gameVehId);` — Notifica que os dados do porta-malas foram carregados.

### `modules/garages.inc`

**Funções:**

- `VRP_RegisterGarage(const name[], type, Float:x, Float:y, Float:z, Float:spawnX, Float:spawnY, Float:spawnZ, Float:spawnA, factionId = 0)` — Registra uma garagem no framework.
  - `type = 0`: Garagem pública.
  - `type = 1`: Pátio/Impound.
  - `type = 2`: Garagem de facção.
- `VRP_GetPlayerNearestGarage(playerid, Float:range = 3.0)` — Retorna o ID da garagem mais próxima do jogador.
- `bool:VRP_GetGarageSpawnPos(garageId, &Float:x, &Float:y, &Float:z, &Float:a)` — Obtém a posição de spawn configurada para uma garagem.
- `bool:VRP_FetchPlayerGarageVehicles(playerid, garageId)` — Solicita a consulta dos veículos do personagem disponíveis na garagem ou no pátio.
- `bool:VRP_GetFetchedGarageVehicle(rowIndex, &vehDbId, &model = 0, plate[] = "", plateLen = 12, &Float:fuel = 0.0, &impoundFine = 0)` — Obtém os dados de um veículo retornado pela consulta. Deve ser utilizado dentro de `VRP_OnGarageVehiclesFetched`.
- `VRP_ImpoundVehicle(vehDbId, officerCharId, fineAmount, const reason[] = "Traffic Violation")` — Solicita a apreensão de um veículo e seu envio ao pátio, registrando a multa e o motivo.
- `bool:VRP_ReleaseImpoundedVehicle(playerid, vehDbId, fineAmount)` — Solicita a liberação de um veículo apreendido mediante pagamento da multa pelo personagem.

**Callbacks:**

- `forward VRP_OnGarageVehiclesFetched(playerid, garageId, count);` — Retorna a quantidade de veículos encontrados na consulta da garagem.
- `forward VRP_OnVehicleImpounded(vehDbId, officerCharId, fineAmount, const reason[]);` — Disparado quando a apreensão é concluída.
- `forward VRP_OnVehicleImpoundResult(vehDbId, bool:success);` — Retorna o resultado da operação de apreensão.
- `forward VRP_OnVehReleasedFromImpound(playerid, vehDbId, finePaid);` — Disparado quando um veículo é liberado do pátio.
- `forward VRP_OnVehicleReleaseResult(playerid, vehDbId, bool:success);` — Retorna o resultado da tentativa de liberação.

---

## 3. Propriedades & Baús

### `modules/properties.inc`

**Estado e carregamento:**

- `bool:VRP_ArePropertiesLoaded()` — Verifica se as propriedades foram carregadas do banco de dados.
- `bool:VRP_IsPropertyStorageLoaded(propId)` — Verifica se o baú de uma propriedade já foi carregado.
- `VRP_LoadAllProperties()` — Solicita o carregamento de todas as propriedades e seus respectivos dados persistentes.

**Localização e acesso:**

- `VRP_GetPlayerNearestProperty(playerid, Float:range = 2.0, &bool:isExit = false)` — Detecta a propriedade mais próxima do jogador e informa se a posição corresponde a uma saída.
- `bool:VRP_EnterProperty(playerid, propId)` — Solicita a entrada do personagem em uma propriedade.
- `bool:VRP_ExitProperty(playerid, propId)` — Solicita a saída do personagem de uma propriedade.
- `bool:VRP_BuyProperty(playerid, propId)` — Solicita a compra de uma propriedade disponível.
- `bool:VRP_TogglePropertyLock(playerid, propId)` — Alterna o estado da fechadura da propriedade.

**Cofre financeiro:**

- `VRP_GetPropertySafeCash(propId)` — Retorna o dinheiro armazenado no cofre da propriedade.
- `bool:VRP_DepositPropertySafe(playerid, propId, amount)` — Solicita o depósito de dinheiro no cofre.
- `bool:VRP_WithdrawPropertySafe(playerid, propId, amount)` — Solicita a retirada de dinheiro do cofre.

**Baú de itens:**

- `bool:VRP_PutItemInPropertyStorage(playerid, propId, const itemName[], amount = 1, const metadata[] = "")` — Solicita o armazenamento de itens no baú da propriedade, utilizando o inventário do personagem.
- `bool:VRP_TakeItemFromPropertyStorage(playerid, propId, slot, amount = 1)` — Solicita a transferência de itens do baú para o inventário do personagem.
- `bool:VRP_GetPropertyStorageSlot(propId, slot, itemName[], len = sizeof(itemName), &amount = 0, metadata[] = "", metaLen = 128)` — Obtém os dados de um slot do baú.

A retirada de itens do baú utiliza uma operação transacional no banco de dados para manter a transferência entre o armazenamento da propriedade e o inventário consistente.

**Callbacks:**

- `forward VRP_OnPropertyStorageLoaded(propId);` — Notifica que o baú de uma propriedade foi carregado.
- `forward VRP_OnPropertiesLoaded(count);` — Notifica que o carregamento geral das propriedades terminou.
- `forward VRP_OnPropertyPurchased(playerid, propId);` — Disparado quando uma compra é concluída.
- `forward VRP_OnPropertyPurchaseResult(playerid, propId, bool:success);` — Retorna o resultado da compra.
- `forward VRP_OnPropertySafeCashChanged(playerid, propId, amount, bool:deposit, bool:success);` — Retorna o resultado de uma operação no cofre financeiro.
- `forward VRP_OnPropertyLockChanged(propId, bool:locked);` — Disparado quando o estado da fechadura é alterado.
- `forward VRP_OnPropertyStorageUpdated(propId);` — Notifica uma atualização no baú.
- `forward VRP_OnPropStorageMutationResult(propId, slot, bool:success);` — Retorna o resultado de uma alteração persistente no baú.

---

## 4. Grupos & Empregos

### `modules/factions.inc`

**Estado e carregamento:**

- `bool:VRP_IsPlayerFactionLoaded(playerid)` — Verifica se os dados de facção do personagem foram carregados.

**Registro e configuração:**

- `VRP_RegisterFaction(const name[], const type[] = "job")` — Registra uma facção, organização ou grupo no framework.
- `VRP_SetFactionRankSalary(factionId, rank, salary)` — Define o salário periódico de um cargo da facção.

**Consulta:**

- `VRP_GetPlayerFaction(playerid)` — Retorna o ID da facção do personagem.
- `VRP_GetPlayerFactionRank(playerid)` — Retorna o cargo ou rank do personagem.
- `bool:VRP_IsPlayerOnDuty(playerid)` — Verifica se o personagem está em serviço.

**Alteração de estado:**

- `bool:VRP_SetPlayerFaction(playerid, factionId, rank = 0)` — Solicita a alteração da facção e do cargo do personagem.
- `VRP_SetPlayerDuty(playerid, bool:onDuty)` — Altera o estado de serviço do personagem.

**Callbacks:**

- `forward VRP_OnPlayerFactionLoaded(playerid, characterId);` — Notifica que os dados da facção foram carregados.
- `forward VRP_OnPlayerFactionChanged(playerid, factionId, rank);` — Disparado quando a facção ou o cargo do personagem é alterado.
- `forward VRP_OnPlayerFactionChangeResult(playerid, factionId, rank, bool:success);` — Retorna o resultado da alteração de facção.
- `forward VRP_OnPlayerDutyChanged(playerid, bool:onDuty);` — Disparado quando o estado de serviço é alterado.
- `forward VRP_OnPlayerPaycheckReceived(playerid, amount);` — Notifica o recebimento de um pagamento periódico.

### `modules/jobs.inc`

**Estado e carregamento:**

- `bool:VRP_IsPlayerJobsLoaded(playerid)` — Verifica se os dados principais e as estatísticas de empregos do personagem foram carregados.

**Registro e consulta:**

- `VRP_RegisterJob(const jobName[], basePay = 250, xpPerTask = 10, xpPerLevel = 100)` — Registra um emprego civil com parâmetros de pagamento e progressão.
- `VRP_GetJobIdByName(const jobName[])` — Retorna o ID interno de um emprego registrado.
- `VRP_GetPlayerJob(playerid)` — Retorna o emprego atual do personagem.
- `bool:VRP_IsPlayerWorking(playerid)` — Verifica se o personagem está em expediente.
- `VRP_GetPlayerJobStep(playerid)` — Retorna a etapa atual da rota de trabalho.
- `VRP_GetPlayerJobLevel(playerid, jobId)` — Retorna o nível do personagem em determinado emprego.
- `VRP_GetPlayerJobXP(playerid, jobId)` — Retorna o XP acumulado pelo personagem naquele emprego.

**Controle do expediente:**

- `bool:VRP_SetPlayerJob(playerid, jobId)` — Solicita a alteração do emprego atual.
- `bool:VRP_StartJobShift(playerid, totalSteps = 1)` — Inicia um expediente e configura a quantidade de etapas da atividade.
- `bool:VRP_AdvanceJobStep(playerid)` — Avança para a próxima etapa da rota de trabalho.
- `bool:VRP_CompleteJobTask(playerid, customBonus = 0)` — Solicita a conclusão da tarefa, calculando o pagamento e a experiência.
- `bool:VRP_EndJobShift(playerid)` — Solicita o encerramento do expediente.

**Callbacks:**

- `forward VRP_OnPlayerJobsLoaded(playerid, characterId);` — Notifica que os dados de empregos do personagem foram carregados.
- `forward VRP_OnPlayerJobChanged(playerid, newJobId, oldJobId);` — Disparado quando o emprego atual é alterado.
- `forward VRP_OnPlayerJobChangeResult(playerid, newJobId, oldJobId, bool:success);` — Retorna o resultado da alteração de emprego.
- `forward VRP_OnJobShiftStarted(playerid, jobId);` — Disparado quando um expediente é iniciado.
- `forward VRP_OnJobShiftEnded(playerid, jobId, totalDeliveries);` — Disparado quando um expediente é encerrado.
- `forward VRP_OnJobStepUpdated(playerid, jobId, currentStep, totalSteps);` — Notifica a atualização da etapa de trabalho.
- `forward VRP_OnJobTaskCompleted(playerid, jobId, payout, xpGained, bool:leveledUp);` — Disparado quando a conclusão da tarefa é confirmada.
- `forward VRP_OnJobTaskResult(playerid, jobId, payout, bool:success);` — Retorna o resultado da operação de conclusão da tarefa.

---

## 5. Polícia & Sistema Médico

### `modules/police.inc`

**Estado e carregamento:**

- `bool:VRP_IsPlayerPoliceJailLoaded(playerid)` — Verifica se os dados de prisão do personagem foram carregados.

**Algemas e escolta:**

- `bool:VRP_IsPlayerCuffed(playerid)` — Verifica se o personagem está algemado.
- `bool:VRP_SetPlayerCuffed(playerid, bool:cuffed, officerid = INVALID_PLAYER_ID)` — Algema ou desalgema um personagem.
- `bool:VRP_SetPlayerEscort(playerid, officerid)` — Inicia ou encerra a escolta de um personagem algemado. Utilize `INVALID_PLAYER_ID` para interromper a escolta.

**Prisão:**

- `VRP_GetPlayerJailTime(playerid)` — Retorna o tempo restante de prisão do personagem.
- `bool:VRP_JailPlayer(playerid, seconds, officerid = INVALID_PLAYER_ID, const reason[] = "Crime")` — Solicita a prisão do personagem pelo tempo informado.
- `VRP_ReducePlayerJailTime(playerid, reduceSeconds)` — Solicita a redução do tempo restante de prisão.

**Ficha criminal:**

- `VRP_AddCriminalRecord(targetCharId, officerCharId, const offense[], fineAmount = 0, jailSeconds = 0)` — Solicita o registro de uma ocorrência na ficha criminal de um personagem.

**Callbacks:**

- `forward VRP_OnPlayerPoliceJailLoaded(playerid, characterId);` — Notifica que os dados de prisão foram carregados.
- `forward VRP_OnPlayerCuffChanged(playerid, officerid, bool:cuffed);` — Disparado quando o estado das algemas é alterado.
- `forward VRP_OnPlayerJailed(playerid, officerid, seconds, const reason[]);` — Disparado quando uma prisão é registrada.
- `forward VRP_OnPlayerReleasedFromJail(playerid);` — Disparado quando o personagem é liberado da prisão.
- `forward VRP_OnCriminalRecordAdded(targetCharId, officerCharId, const offense[], fineAmount, jailSeconds);` — Disparado quando uma ocorrência é adicionada à ficha criminal.
- `forward VRP_OnPlayerJailMutationResult(playerid, characterId, seconds, bool:success);` — Retorna o resultado de uma alteração no estado ou tempo de prisão.
- `forward VRP_OnCriminalRecordAddResult(targetCharId, bool:success);` — Retorna o resultado da inclusão de uma ocorrência criminal.

### `modules/medical.inc`

**Consulta de estado:**

- `bool:VRP_IsPlayerDowned(playerid)` — Verifica se o personagem está ferido ou desacordado.
- `VRP_GetPlayerBleedoutTime(playerid)` — Retorna o tempo restante até o sangramento total.

**Controle médico:**

- `bool:VRP_SetPlayerDowned(playerid, killerid = INVALID_PLAYER_ID, weaponid = 0)` — Coloca o personagem no estado de ferido ou desacordado.
- `bool:VRP_RevivePlayer(playerid, medicid = INVALID_PLAYER_ID, Float:health = 50.0)` — Reanima um personagem ferido e define sua vida.
- `bool:VRP_ForceBleedout(playerid)` — Força o encerramento do período de sangramento.

**Callbacks:**

- `forward VRP_OnPlayerDowned(playerid, killerid, weaponid, Float:x, Float:y, Float:z);` — Disparado quando o personagem entra no estado de ferido.
- `forward VRP_OnPlayerBleedoutTick(playerid, secondsRemaining);` — Notifica a contagem regressiva do sangramento.
- `forward VRP_OnPlayerBleedout(playerid);` — Disparado quando o tempo de sangramento termina.
- `forward VRP_OnPlayerRevived(playerid, medicid);` — Disparado quando o personagem é reanimado.

---

## 6. Lojas, Crafting & Aparência

### `modules/shops.inc`

**Registro e catálogo:**

- `VRP_RegisterShop(const shopName[], factionId = 0)` — Registra uma loja. Utilize `factionId = 0` para uma loja pública.
- `bool:VRP_AddShopItem(shopId, const itemName[], price)` — Adiciona um item ao catálogo da loja.
- `VRP_GetShopItemCount(shopId)` — Retorna a quantidade de itens cadastrados na loja.
- `bool:VRP_GetShopItemData(shopId, slot, itemName[], len = sizeof(itemName), &price = 0)` — Obtém o nome e o preço de um item do catálogo.

**Compra:**

- `VRP_BuyShopItem(playerid, shopId, slot, amount = 1, bool:useBank = false)` — Solicita a compra de um item, permitindo escolher entre o dinheiro em mãos ou o saldo bancário.

O retorno da função indica o estado inicial da solicitação:

- `1` — Operação aceita e enfileirada para processamento.
- `0` — Solicitação inválida ou operação já pendente.
- `-1` — Saldo local insuficiente.

O resultado definitivo da compra é informado pelo callback `VRP_OnShopItemPurchaseResult`.

**Callbacks:**

- `forward VRP_OnShopItemPurchased(playerid, shopId, const itemName[], amount, totalPrice);` — Disparado quando uma compra é concluída.
- `forward VRP_OnShopItemPurchaseResult(playerid, shopId, const itemName[], amount, totalPrice, bool:success);` — Retorna o resultado da operação de compra.

### `modules/crafting.inc`

**Registro de receitas:**

- `VRP_RegisterRecipe(const recipeName[], const resultItem[], resultAmount = 1, craftTimeMs = 5000)` — Registra uma receita, definindo o item produzido, a quantidade e o tempo de fabricação.
- `bool:VRP_AddRecipeIngredient(recipeId, const itemName[], amount = 1)` — Adiciona um ingrediente necessário à receita.

**Execução:**

- `bool:VRP_CanPlayerCraft(playerid, recipeId)` — Verifica se o personagem possui os materiais necessários para fabricar a receita.
- `bool:VRP_StartCrafting(playerid, recipeId)` — Inicia a fabricação, consumindo os ingredientes necessários.

**Callbacks:**

- `forward VRP_OnCraftStarted(playerid, recipeId, const resultItem[], durationMs);` — Disparado quando a fabricação começa.
- `forward VRP_OnCraftCompleted(playerid, recipeId, const resultItem[], amount);` — Disparado quando a fabricação termina.
- `forward VRP_OnCraftCancelled(playerid, recipeId);` — Disparado quando uma fabricação é cancelada.

### `modules/appearance.inc`

**Estado e carregamento:**

- `bool:VRP_AreCharAccessoriesLoaded(playerid)` — Verifica se os acessórios persistentes do personagem foram carregados.

**Skin e acessórios:**

- `bool:VRP_SetCharacterSkin(playerid, skinId)` — Altera e solicita a persistência da skin do personagem.
- `bool:VRP_SetCharacterAccessory(playerid, slot, modelId, boneId, Float:fOffsetX = 0.0, Float:fOffsetY = 0.0, Float:fOffsetZ = 0.0, Float:fRotX = 0.0, Float:fRotY = 0.0, Float:fRotZ = 0.0, Float:fScaleX = 1.0, Float:fScaleY = 1.0, Float:fScaleZ = 1.0)` — Equipa e salva um objeto anexado ao corpo do personagem.
- `bool:VRP_RemoveCharacterAccessory(playerid, slot)` — Remove um acessório equipado e solicita a remoção de seu registro persistente.
- `VRP_ReapplyCharAccessories(playerid)` — Reaplica os acessórios salvos no personagem, por exemplo, após um spawn.

**Callbacks:**

- `forward VRP_OnCharAccessoriesLoaded(playerid, characterId);` — Notifica que os acessórios do personagem foram carregados.
- `forward VRP_OnSkinChanged(playerid, newSkin);` — Disparado quando a skin do personagem é alterada.
- `forward VRP_OnAccessoryUpdated(playerid, slot, bool:equipped);` — Disparado quando um acessório é equipado ou removido.

---

## 7. Celular & Atividades Ilegais

### `modules/phone.inc`

**Número telefônico:**

- `VRP_GetPlayerPhoneNumber(playerid, dest[], len = sizeof(dest))` — Obtém o número telefônico associado ao personagem.
- `VRP_GetPlayerByPhoneNumber(const number[])` — Retorna o `playerid` online associado ao número informado ou `INVALID_PLAYER_ID` caso não esteja conectado.

**Agenda:**

- `VRP_AddPhoneContact(playerid, const contactName[], const contactNumber[])` — Solicita o armazenamento de um contato na agenda do personagem.

**Mensagens:**

- `bool:VRP_SendPhoneSMS(playerid, const targetNumber[], const message[])` — Solicita o envio e armazenamento de uma mensagem SMS, notificando o destinatário caso esteja online.

**Chamadas:**

- `bool:VRP_StartPhoneCall(playerid, const targetNumber[])` — Inicia uma chamada para outro personagem online.
- `bool:VRP_AnswerPhoneCall(playerid)` — Atende uma chamada recebida.
- `bool:VRP_HangupPhoneCall(playerid)` — Encerra a chamada ativa.

**Callbacks:**

- `forward VRP_OnPhoneSMSReceived(playerid, const senderNumber[], const message[]);` — Notifica o recebimento de uma mensagem SMS.
- `forward VRP_OnPhoneIncomingCall(targetPlayer, callerPlayer, const callerNumber[]);` — Notifica a chegada de uma chamada.
- `forward VRP_OnPhoneCallAnswered(playerid, otherPlayer);` — Disparado quando uma chamada é atendida.
- `forward VRP_OnPhoneCallEnded(playerid, otherPlayer);` — Disparado quando uma chamada é encerrada.
- `forward VRP_OnPhoneContactSaved(playerid, bool:success);` — Retorna o resultado do armazenamento de um contato.
- `forward VRP_OnPhoneSMSStored(playerid, bool:success);` — Retorna o resultado do armazenamento de um SMS.

### `modules/crime.inc`

**Pontos de roubo:**

- `VRP_RegisterRobberyPoint(const name[], Float:x, Float:y, Float:z, cooldownSec = 900)` — Registra um ponto de roubo com posição e período de recarga.
- `bool:VRP_StartRobbery(playerid, robberyId, durationMs = 30000)` — Solicita o início de um roubo, respeitando o período de recarga do ponto.

**Desmanche de veículos:**

- `bool:VRP_StartVehicleChop(playerid, gameVehId, durationMs = 20000)` — Inicia o processo de desmanche de um veículo válido.

**Callbacks:**

- `forward VRP_OnRobberyStarted(playerid, robberyId, const name[], Float:x, Float:y, Float:z);` — Disparado quando um roubo é iniciado.
- `forward VRP_OnRobberyCompleted(playerid, robberyId, const name[]);` — Disparado quando um roubo é concluído.
- `forward VRP_OnVehicleChopCompleted(playerid, gameVehId, model);` — Disparado quando o desmanche de um veículo é concluído.

---

## Observações sobre a integração com o Gamemode

- Os módulos fornecem funcionalidades, estado e persistência, mas não implementam interfaces gráficas ou diálogos próprios.
- O gamemode consumidor é responsável por criar comandos, menus, diálogos, mensagens e demais elementos de interação.
- As funções que recebem `playerid` utilizam o personagem vinculado à sessão ativa do jogador.
- Identificadores como `characterId`, `targetCharId` e `officerCharId` representam referências internas de personagens e não devem ser confundidos com `playerid`.
- Os callbacks `VRP_On...` permitem que o gamemode reaja aos eventos dos módulos e implemente seus próprios fluxos de jogo.
- Quando uma operação for assíncrona, o gamemode deve aguardar o callback de resultado antes de apresentar a operação como definitivamente concluída ao jogador.
- Funções de consulta de dados carregados devem ser utilizadas somente depois que o respectivo callback de carregamento for disparado ou que a função de verificação `...Loaded` retornar verdadeiro.