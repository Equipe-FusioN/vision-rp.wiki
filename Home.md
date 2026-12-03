# Bem-vindo à Wiki do Vision RP (VRP)

O **Vision RP (VRP)** é um framework modular e **100% Headless** para servidores **SA-MP tradicional e open.mp**, construído sobre a biblioteca **YSI 5.x**.

O framework fornece uma base reutilizável para o desenvolvimento de servidores Roleplay, incluindo sistemas de contas, personagens, persistência, inventário, economia, veículos, propriedades, empregos, facções e outros recursos.

O VRP não impõe interfaces, diálogos ou fluxos de jogo. O **gamemode consumidor mantém o controle da experiência do jogador**, incluindo registro, login, apresentação do personagem, mensagens, comandos e spawn. O framework disponibiliza APIs (`VRP_...`) e callbacks (`VRP_On...`) para integrar esses recursos ao gamemode.

Esta Wiki reúne a documentação técnica necessária para instalar, configurar e desenvolver seu servidor utilizando o Vision RP.

---

## Navegação Rápida

- **[Instalação e Configuração](Instalacao-e-Configuracao):** Como instalar o framework via `sampctl`, configurar a conexão MySQL e personalizar os limites disponíveis.
- **[Referência da API: Core](API-Core):** Contas, autenticação, personagens, administração, metadados, economia, status e interação.
- **[Referência da API: Gameplay](API-Gameplay):** Inventário, drops, veículos, garagens, propriedades, facções, empregos, polícia, EMS, lojas, crafting, acessórios, celular e crime.
- **[Extensões: VoIP](VoIP):** Como habilitar comunicação por voz por proximidade e rádio utilizando SAMPVoice.

---

## Conceitos importantes

- **Headless:** o framework não fornece interfaces ou fluxos visuais obrigatórios. O gamemode é responsável pela apresentação e interação com o jogador.
- **Single-character:** cada conta possui um único personagem. O nome de usuário da conta também identifica o personagem.
- **Persistência:** os dados são armazenados no MySQL, com operações assíncronas e callbacks para informar o resultado das alterações.
- **Modularidade:** os sistemas podem ser integrados pelo gamemode conforme as necessidades do servidor.

## Responsabilidades

| Vision RP (framework) | Gamemode consumidor |
|---|---|
| APIs e sistemas reutilizáveis | Interfaces e diálogos |
| Contas e autenticação | Fluxo de registro e login |
| Associação conta-personagem | Apresentação do personagem |
| Persistência e banco de dados | Fluxo de spawn |
| Inventário, economia e veículos | Comandos e regras próprias |
| Callbacks e ciclo de vida | Mensagens e experiência do jogador |