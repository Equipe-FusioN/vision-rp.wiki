# Instalação e Configuração

O **Vision RP (VRP)** foi projetado para ser instalado e atualizado automaticamente através do **[sampctl](https://github.com)**, garantindo que todas as dependências (YSI 5.x, MySQL R41-4, sscanf2 e samp-bcrypt) sejam baixadas nas versões exatas testadas com o framework.

---

## Passo 1: Instalação via `sampctl`

1. Abra o terminal na pasta raiz do repositório do seu servidor SA-MP.
2. Caso ainda não tenha um manifesto `pawn.json`, inicialize o projeto:
   ```bash
   sampctl package init
   ```
3. Instale o **Vision RP** como dependência (substitua `SeuUsuarioGitHub` pelo dono do repositório):
   ```bash
   sampctl package install SeuUsuarioGitHub/vision-rp
   ```
4. Baixe e verifique todos os pacotes e plugins:
   ```bash
   sampctl package ensure
   ```

---

## Passo 2: Configuração do Banco de Dados (MySQL)

O VRP utiliza a função nativa `mysql_connect_file()` do plugin BlueG MySQL R41+, que lê as credenciais de um arquivo `.ini` localizado na **pasta raiz do servidor** (ao lado do executável `samp-server.exe`).

1. Importe o arquivo `schema.sql` (disponível na raiz do repositório `vision-rp`) no seu servidor MySQL/MariaDB.
2. Crie o arquivo `mysql.ini` na raiz do seu servidor:

```ini
hostname = 127.0.0.1
username = root
password = 
database = vision_rp
server_port = 3306
auto_reconnect = true
pool_size = 2
```

> **Aviso de Segurança:** Nunca envie o arquivo `mysql.ini` para o Git. Adicione `*.ini` ao seu `.gitignore`.

---

## Passo 3: Configurações Globais (`#define`)

Como o VRP é um framework **Headless**, você pode personalizar limites, intervalos de timers e valores iniciais sobrescrevendo as macros **antes** de incluir `<vrp>` no seu gamemode principal:

```pawn
// Arquivo de conexão MySQL na raiz do servidor
#define VRP_MYSQL_FILE              "mysql.ini"

// Contas e Personagens
#define VRP_MAX_CHARACTERS          (3)
#define VRP_AUTOSAVE_INTERVAL       (300000) // 5 minutos em ms
#define VRP_MAX_METADATA_KEYS       (32)
#define VRP_MAX_REPORTS             (64)

// Economia Inicial
#define VRP_STARTING_CASH           (500)
#define VRP_STARTING_BANK           (2500)

// Status e Interação
#define VRP_STATUS_TICK_INTERVAL    (60000)  // 1 minuto em ms
#define VRP_MAX_INTERACT_POINTS     (512)

// Inventário e Drops
#define VRP_MAX_REGISTERED_ITEMS    (256)
#define VRP_DEFAULT_INV_SLOTS       (25)
#define VRP_DEFAULT_INV_WEIGHT      (30.0)
#define VRP_MAX_GROUND_DROPS        (256)

// Veículos e Garagens
#define VRP_MAX_OWNED_VEHICLES      (500)
#define VRP_VEHICLE_TRUNK_SLOTS     (15)
#define VRP_FUEL_TICK_INTERVAL      (15000)  // 15 segundos em ms
#define VRP_MAX_GARAGES             (64)

// Propriedades
#define VRP_MAX_PROPERTIES          (300)
#define VRP_PROPERTY_STORAGE_SLOTS  (30)

// Facções, Jobs e Sistema Médico
#define VRP_MAX_FACTIONS            (32)
#define VRP_MAX_FACTION_RANKS       (10)
#define VRP_PAYCHECK_INTERVAL       (1800000) // 30 minutos em ms
#define VRP_MAX_JOBS                (32)
#define VRP_BLEEDOUT_TIME_SEC       (300)     // 5 minutos em segundos

// Lojas, Crafting e Atividades Ilegais
#define VRP_MAX_SHOPS               (64)
#define VRP_MAX_SHOP_ITEMS          (32)
#define VRP_MAX_CRAFT_RECIPES       (128)
#define VRP_MAX_RECIPE_INGREDIENTS  (6)
#define VRP_MAX_ROBBERY_POINTS      (64)

// Incluir o Vision RP
#include <vrp>
```

---

## Como Atualizar o Framework

Sempre que uma nova versão do **Vision RP** for lançada no GitHub, atualize a dependência no seu servidor rodando:

```bash
sampctl package ensure --update
sampctl package build
```
