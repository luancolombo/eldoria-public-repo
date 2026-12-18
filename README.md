# Eldoria: Twilight Chronicles

**Action RPG de fantasia medieval em 3D, com câmera isométrica e foco em exploração, combate e loot.**

> Versão de testes fechada, só para amigos. O jogo está em desenvolvimento ativo: espere bugs, arte provisória em alguns pontos e saves que podem mudar entre versões.

Este repositório não tem o código do jogo. Aqui ficam apenas as versões jogáveis, nas [Releases](../../releases), e o launcher que mantém o jogo atualizado.

---

## O que é Eldoria

Eldoria é um ARPG single-player feito na Godot. Ele mistura a liberdade de exploração dos MMORPGs antigos com o combate, as builds e a caça a itens dos ARPGs clássicos.

Você joga como **Tharion**, um guerreiro de Valenbrook, uma vila na borda de uma floresta. Algo despertou nas ruínas sob a floresta. Lobos atacam o portão, uma fera domina a toca das sombras, e uma antiga fortaleza esquecida guarda um comandante que se recusa a morrer.

---

## Conteúdo da versão atual (0.1.x)

**Mundo**
- **Valenbrook:** vila com ferreiro, estalagem, mercado, baú pessoal e NPCs com missões.
- **Floresta de Valenbrook:** área aberta com rio, javalis, aranhas e lobos.
- **Shadow Den:** caverna sob a floresta, onde vive o Den Alpha.
- **The Forgotten Hollow:** masmorra de dois andares em uma fortaleza abandonada, com arenas, segredos, baús, checkpoint e monstros de elite.
- Ciclo de dia e noite, sons de ambiente, mapa-múndi e minimapa.

**Chefes**
- **Den Alpha:** o líder da matilha, que chama lobos quando fica ferido.
- **Dreadfang:** lobisomem, guardião do primeiro andar da Forgotten Hollow.
- **Varkon, o Sentinela Rúnico:** golem de pedra e runas que investe pela arena e prende o herói em cristais.
- **Malakar, o Comandante da Hollow:** chefe final, com uma segunda fase cinematográfica.

**Personagem e progressão**
- Níveis até o 100, com pontos de atributo (força, destreza, inteligência e vitalidade).
- Árvore de passivas com keystones que mudam o seu jeito de lutar.
- Cinco habilidades de combate: Sword Slash, Whirlwind, Crushing Blow, Battle Cry e Second Wind.
- Equipamento visível no personagem.

**Itens e loot**
- Mais de 150 itens, entre armas, armaduras, joias, consumíveis e materiais.
- Raridades Normal, Magic, Rare, Unique e Legendary, com afixos sorteados em tiers de T1 a T7.
- Itens únicos e lendários exclusivos de cada chefe. Os lendários têm poderes especiais.
- Filtro de loot e orbes de loot no chão: clique para pegar.

**Missões e sistemas**
- Seis missões com história, distribuídas entre a vila, a floresta e a toca.
- Comércio com NPCs, baú pessoal e inventário em grade.
- Portal para a cidade a partir de qualquer ponto do mundo.
- Save e load em vários slots, com autosave. Ao carregar um save, a masmorra recomeça como uma nova run, e você volta para Valenbrook.

---

## Controles

| Ação | Tecla |
|---|---|
| Mover | WASD ou clique no chão |
| Atacar | Clique no inimigo |
| Golpear o inimigo mais próximo | Espaço |
| Habilidades | 1 a 5 |
| Usar poção rápida | Q |
| Falar / usar / interagir | E |
| Portal para a cidade | T |
| Personagem e inventário | I |
| Árvore de passivas | P |
| Mapa-múndi | M |
| Mostrar o nome dos itens no chão | Alt |
| Salvar / carregar rápido | F5 / F9 |
| Fechar janela / menu | Esc |

---

## Requisitos

São estimativas, porque o jogo ainda não foi testado em máquinas mais fracas.

| | Mínimo (estimado) | Testado |
|---|---|---|
| Sistema | Windows 10 ou 11, 64 bits | Windows 11 |
| Placa de vídeo | Com suporte a Vulkan 1.2 (GTX 900 / RX 400 / Intel UHD 600 ou mais novas) | RTX 5060 Ti |
| Memória | 8 GB de RAM | — |
| Espaço em disco | 1,5 GB livres | — |

Se o jogo não abrir, atualize o driver da placa de vídeo. Se ainda assim não funcionar, mande uma mensagem com o modelo da sua placa.

---

## Como instalar

1. Baixe o **EldoriaLauncher.exe** na [última Release](../../releases/latest).
2. Coloque o launcher numa pasta só dele, por exemplo `Documentos\Eldoria`, e abra.
3. Na primeira vez, ele baixa o jogo (cerca de 700 MB). Depois disso, só baixa o que mudou em cada versão.
4. Clique em **Play**.

O Windows pode avisar que o launcher é de um editor desconhecido, porque ele não tem assinatura digital. Nesse caso, clique em *Mais informações* e depois em *Executar assim mesmo*.

Sem internet, o launcher abre a versão já instalada.

**Saves:** ficam em `%APPDATA%\Godot\app_userdata\Eldoria- Twilight Chronicles\saves` e continuam lá entre as atualizações.

---

## Roadmap

| Fase | O que entra | Status |
|---|---|---|
| Base | Movimento, câmera, combate, cinco habilidades, inimigos com IA | ✅ Pronto |
| Sistemas de RPG | Inventário, equipamentos, atributos, níveis, afixos e raridades | ✅ Pronto |
| Mundo vivo | NPCs, diálogos, missões, comércio | ✅ Pronto |
| Demo 0.1 | Valenbrook, floresta, Shadow Den, save e load | ✅ Pronto |
| The Forgotten Hollow | Masmorra de dois andares com Dreadfang, Varkon e Malakar | ✅ Pronto, em polimento |
| Polimento da demo | Balanceamento, trilhas sonoras dos chefes, arte final dos itens e menus | 🔨 Em andamento |
| Distribuição | Launcher com atualização automática e builds para testes | 🔨 Em andamento |
| Resoluções 1080p e 1440p | Escolher a resolução nas opções, com a interface (HUD, inventário, menus e mapa) bem ajustada em 1920×1080 e 2560×1440, em janela ou tela cheia | 📋 Próximo |
| Campanha | Três a quatro atos feitos à mão, novas regiões e novas classes | 📋 Planejado |
| Endgame | Mapas procedurais montados com salas prontas e chefes mais fortes | 📋 Planejado |
| Online | Cooperativo de até quatro jogadores e mercado entre jogadores | 💭 Em estudo |

O roadmap muda conforme os testes. O que está marcado como planejado ou em estudo ainda não tem data.

---

## Como ajudar nos testes

Ao encontrar um bug, abra uma [Issue](../../issues) ou mande uma mensagem com:
- o que você estava fazendo;
- o que aconteceu e o que deveria ter acontecido;
- a versão do jogo, que aparece no launcher;
- um print da tela, se possível.

Opiniões sobre dificuldade, loot e diversão também ajudam muito.

---

## Créditos

**Criação e direção:** Luan Colombo.

**Música do menu principal:** "Dark Lands" (versão com coro), de Alexandr Zhelanov ([OpenGameArt](https://opengameart.org/content/dark-lands)), sob licença [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/). A faixa foi convertida para Ogg Vorbis, sem outras alterações.

**Efeitos sonoros:**
- [Essencescape: Fantasy Ambient Sound Effects Pack](https://essencescape.itch.io/fantasy-ambient-sound-effects-pack-cc0) (CC0).
- Sonniss #GameAudioGDC 2026 Bundle (royalty free).

**Modelos 3D de cenário e bases de animação:** [Quaternius](https://quaternius.com/) (CC0).

**Fonte:** Cinzel (SIL Open Font License 1.1).

**Engine:** [Godot Engine](https://godotengine.org/) (MIT).

Os personagens, monstros, chefes, itens e a história de Eldoria são originais do projeto.

---

## Licença

O jogo, seus arquivos e seus assets são de uso pessoal para os testes. Não é permitido redistribuir, revender ou extrair os arquivos do jogo, como sons, modelos e músicas, nem usá-los em outros projetos. Os assets de terceiros seguem as licenças citadas em Créditos. O texto completo está em [LICENSE](LICENSE).
