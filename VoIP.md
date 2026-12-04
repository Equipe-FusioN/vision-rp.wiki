# Extensões e VoIP (`vrp_voice.inc`)

O **Vision RP** mantém seu núcleo livre de dependências opcionais que exijam modificações obrigatórias no cliente do jogador. Por isso, recursos de **VoIP (voz por proximidade e rádio)** são disponibilizados separadamente na pasta `extensions/` e permanecem desativados por padrão.

A extensão de voz utiliza o plugin externo **SAMPVoice** e só é compilada quando sua ativação é solicitada pelo gamemode consumidor.

---

## Extensão SAMPVoice (`extensions/vrp_voice.inc`)

A extensão integra o plugin [CyberMor/sampvoice](https://github.com/CyberMor/sampvoice) ao ciclo de vida do Vision RP.

Quando habilitada e disponível no ambiente do servidor, ela configura os seguintes recursos:

### Voz local por proximidade

- Cria um stream de voz dinâmico associado à posição do jogador.
- Utiliza um alcance de **20.0 metros**.
- A transmissão é ativada enquanto o jogador mantém pressionada a tecla `N` (`0x4E`).

### Rádio

- Suporta frequências de rádio de `1` a `99`.
- A frequência `0` representa o rádio desligado.
- Os streams globais são criados automaticamente quando uma frequência é utilizada pela primeira vez.
- Jogadores sintonizados na mesma frequência compartilham o mesmo stream.
- A transmissão é ativada enquanto o jogador mantém pressionada a tecla `B` (`0x42`).

A extensão controla a associação dos jogadores aos streams e o início e encerramento da transmissão conforme as teclas de ativação.

---

## Como ativar no seu servidor

### 1. Instalar o SAMPVoice

Baixe a include `sampvoice.inc` e os binários correspondentes ao sistema operacional do servidor no repositório oficial:

[CyberMor/sampvoice](https://github.com/CyberMor/sampvoice)

Instale os arquivos conforme as instruções do próprio plugin.

### 2. Habilitar a extensão no gamemode

Antes de incluir o Vision RP, defina a macro `VRP_USE_SAMPVOICE`:

```pawn
#define VRP_USE_SAMPVOICE

#include <vrp>
```

O `vrp.inc` identifica essa definição e inclui automaticamente:

```pawn
#include "extensions/vrp_voice.inc"
```

Caso a macro não esteja definida, a extensão não será incluída na compilação.

### 3. Ausência da include SAMPVoice

Se `VRP_USE_SAMPVOICE` estiver definido, mas o compilador não encontrar a include `<sampvoice>`, o VRP emitirá um `#warning` informativo:

```text
[VRP] VRP_USE_SAMPVOICE is defined, but <sampvoice> include was not found!
```

Esse aviso não interrompe a compilação do framework, mas a funcionalidade de voz não estará disponível.

---

## Funções disponíveis da extensão

A extensão disponibiliza duas funções públicas para gerenciamento da frequência de rádio.

| Função | Descrição |
| :--- | :--- |
| `VRP_SetPlayerRadioFrequency(playerid, frequency)` | Define a frequência de rádio do jogador. Aceita valores de `0` a `99`. |
| `VRP_GetPlayerRadioFrequency(playerid)` | Retorna a frequência atual do jogador. Retorna `0` quando o rádio está desligado. |

### `VRP_SetPlayerRadioFrequency`

```pawn
VRP_SetPlayerRadioFrequency(playerid, frequency);
```

Altera a frequência de rádio do jogador.

- Frequências de `1` a `99`: sintonizam o jogador no canal correspondente.
- Frequência `0`: remove o jogador da frequência atual e desliga o rádio.
- Valores negativos ou iguais/superiores a `100`: são rejeitados.

A função retorna:

- `1`: operação aceita.
- `0`: frequência inválida.

### `VRP_GetPlayerRadioFrequency`

```pawn
VRP_GetPlayerRadioFrequency(playerid);
```

Retorna o número da frequência de rádio atualmente selecionada pelo jogador.

Se o rádio estiver desligado, retorna `0`.

---

## Exemplo de integração no gamemode

O exemplo abaixo demonstra como criar um comando para alterar a frequência do rádio. A interface e as mensagens ficam sob responsabilidade do gamemode consumidor.

```pawn
YCMD:radio(playerid, params[], help)
{
    new freq;

    if (sscanf(params, "d", freq) || freq < 0 || freq > 99)
    {
        return VRP_Notify(playerid, VRP_NOTIFY_INFO, 3000, "Use: /radio [1-99] ou 0 para desligar.");
    }

    if (!VRP_SetPlayerRadioFrequency(playerid, freq))
    {
        return VRP_Notify(playerid, VRP_NOTIFY_WARNING, 3000, "Frequencia invalida.");
    }

    if (freq == 0)
    {
        VRP_Notify(playerid, VRP_NOTIFY_WARNING, 3000, "Voce desligou seu radio comunicador.");
    }
    else
    {
        VRP_Notify(playerid, VRP_NOTIFY_SUCCESS, 3000, "Radio sintonizado na frequencia %d.", freq);
    }

    return 1;
}
```

---

## Gerenciamento do ciclo de vida

A extensão utiliza hooks do YSI para acompanhar a conexão e desconexão dos jogadores.

**Ao conectar:**

- Verifica se o jogador possui uma conexão SAMPVoice válida.
- Cria o stream local de proximidade.
- Registra as teclas `N` e `B` quando o stream local é criado com sucesso.
- Inicializa a frequência de rádio do jogador em `0`.

**Ao desconectar:**

- Remove o jogador da frequência de rádio atual, caso esteja sintonizado.
- Exclui o stream local de proximidade, caso exista.
- Reinicializa o estado da frequência de rádio.

O gerenciamento interno dos streams e das teclas é realizado pela própria extensão. O gamemode consumidor não precisa implementar esses procedimentos manualmente.

---

## Observações importantes

- O SAMPVoice é uma dependência opcional, não obrigatória para utilizar o restante do Vision RP.
- A macro `VRP_USE_SAMPVOICE` deve ser definida antes da inclusão do framework.
- A extensão não cria comandos, diálogos ou interfaces de rádio. Essas funcionalidades pertencem ao gamemode consumidor.
- A comunicação por proximidade utiliza o alcance configurado de `20.0` metros.
- As frequências de rádio são compartilhadas entre os jogadores que estiverem sintonizados no mesmo canal.
- A implementação atual não oferece criptografia das frequências.
- O funcionamento da voz depende da instalação e execução correta do plugin SAMPVoice no servidor e do suporte correspondente no cliente.
