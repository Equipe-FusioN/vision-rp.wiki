# Extensões e VoIP (`vrp_voice.inc`)

O **Vision RP** mantém o núcleo livre de dependências pesadas ou plugins que exijam modificações obrigatórias no cliente do jogador. Por isso, recursos como **VoIP (Voz por Proximidade e Rádio)** são distribuídos na pasta `extensions/` e permanecem desativados por padrão.

---

## Extensão SAMPVoice (`extensions/vrp_voice.inc`)

Esta extensão integra o plugin **[CyberMor/sampvoice](https://github.com/CyberMor/sampvoice)** ao ciclo de vida do VRP, configurando automaticamente:

* **Voz Local por Proximidade:** Stream dinâmico anexado ao jogador com alcance de `20.0` metros.
* **Canais de Rádio Criptografados:** Até `99` frequências de rádio isoladas (`1` a `99`) com criação automática de streams globais sob demanda.
* **Teclas de Ativação:**
  * Tecla **`N`** (`0x4E`): Falar no chat de voz local (proximidade).
  * Tecla **`B`** (`0x42`): Transmitir na frequência de rádio sintonizada.

---

## Como Ativar no seu Servidor

1. Baixe a include `sampvoice.inc` e os binários do plugin (`sampvoice.dll` / `sampvoice.so`) no repositório oficial do [SAMPVoice](https://github.com/CyberMor/sampvoice) e adicione-os ao seu servidor.
2. No seu gamemode principal, defina `VRP_USE_SAMPVOICE` **antes** de incluir `<vrp>`:

```pawn
#define VRP_USE_SAMPVOICE
#include <vrp>
```

*(Caso `VRP_USE_SAMPVOICE` esteja definido mas o arquivo `<sampvoice>` não seja encontrado pelo compilador, o VRP emitirá apenas um `#warning` informativo sem quebrar a compilação do servidor).*

---

## Funções Disponíveis da Extensão

| Função | Descrição |
| :--- | :--- |
| `VRP_SetPlayerRadioFrequency(playerid, frequency)` | Sintoniza o jogador em uma frequência de rádio (`1` a `99`). Passe `0` para sair da frequência atual e desligar o rádio. |
| `VRP_GetPlayerRadioFrequency(playerid)` | Retorna o número da frequência de rádio atual do jogador (`0` se estiver desligado). |

### Exemplo de Uso (Comando de Rádio no Gamemode)

```pawn
YCMD:radio(playerid, params[], help)
{
    new freq;
    if (sscanf(params, "d", freq) || freq < 0 || freq > 99)
    {
        return VRP_Notify(playerid, VRP_NOTIFY_INFO, 3000, "Use: /radio [1-99] ou 0 para desligar.");
    }

    VRP_SetPlayerRadioFrequency(playerid, freq);

    if (freq == 0)
        VRP_Notify(playerid, VRP_NOTIFY_WARNING, 3000, "Voce desligou seu radio comunicador.");
    else
        VRP_Notify(playerid, VRP_NOTIFY_SUCCESS, 3000, "Radio sintonizado na frequencia %d MHz.", freq);

    return 1;
}
```
