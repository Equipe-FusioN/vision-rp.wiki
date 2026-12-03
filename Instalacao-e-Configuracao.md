# Instalação e Configuração

O **Vision RP (VRP)** foi projetado para ser instalado e utilizado como dependência de projetos Pawn através do **[sampctl](https://github.com/Southclaws/sampctl)**.

O framework utiliza bibliotecas e plugins externos, incluindo YSI 5.x, BlueG MySQL R41-4, sscanf2 e samp-bcrypt. As dependências são declaradas no manifesto do projeto para facilitar sua instalação e configuração.

---

## Passo 1: Instalação via `sampctl`

1. Abra o terminal na pasta raiz do projeto do seu servidor SA-MP/open.mp.
2. Caso ainda não tenha um manifesto `pawn.json`, inicialize o projeto:

   ```bash
   sampctl init
   ```

3. Instale o **Vision RP** como dependência:

   ```bash
   sampctl install Equipe-FusioN/vision-rp
   ```

4. Baixe e verifique os pacotes e plugins necessários:

   ```bash
   sampctl ensure
   ```

---

## Passo 2: Configuração do Banco de Dados (MySQL)

O VRP utiliza o plugin **BlueG MySQL R41-4** para comunicação com o banco de dados.

A conexão é configurada através da função `mysql_connect_file()`, que lê as credenciais de um arquivo `.ini`.

Esse arquivo deve ficar na **pasta raiz do servidor**, junto ao executável `samp-server.exe` ou `omp-server.exe`.

1. Crie um banco de dados MySQL/MariaDB para o servidor.
2. Importe o arquivo `schema.sql`, disponível na raiz do repositório `vision-rp`.
3. Crie o arquivo `mysql.ini` na raiz do servidor:

   ```ini
   hostname = 127.0.0.1
   username = root
   password =
   database = vision_rp
   server_port = 3306
   auto_reconnect = true
   pool_size = 2
   ```

> **Aviso de segurança:** Nunca envie o arquivo `mysql.ini` para o Git. Adicione `*.ini` ao `.gitignore` para evitar o versionamento acidental de credenciais.

---

## Passo 3: Configurações Globais (`#define`)

O VRP permite personalizar limites, intervalos de timers e valores iniciais através de macros.

Essas definições devem ser declaradas **antes** de incluir `<vrp>` no gamemode principal.

Exemplo de configuração:

```pawn
// Arquivo de conexão MySQL na raiz do servidor
#define VRP_MYSQL_FILE              "mysql.ini"

// Contas e Personagens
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

> **Importante:** O VRP utiliza o modelo **single-character**: cada conta possui exatamente um personagem, e o nome de usuário da conta também identifica esse personagem. Não é necessário configurar limites de personagens por conta.

---

## Passo 4: Integração com o Gamemode

O Vision RP é um framework **Headless**. Isso significa que ele não controla a interface ou os fluxos visuais do servidor.

O gamemode consumidor é responsável por implementar:

- Fluxo de registro e login.
- Interfaces, diálogos e mensagens.
- Apresentação dos dados do personagem.
- Spawn e posicionamento dos jogadores.
- Comandos e regras específicas do servidor.

O framework fornece as APIs e os callbacks necessários para integrar esses fluxos aos seus sistemas internos.

Consulte as páginas [Referência da API: Core](API-Core) e [Referência da API: Gameplay](API-Gameplay) para conhecer os recursos disponíveis.
