# ZXhub Legacy — 1.0.9 (Build 444)

> Versao final estavel do ZX Hub. Nao recebera mais features novas, apenas correcoes de bugs.

![Status](https://img.shields.io/badge/Status-Legacy%20%2F%20Final-orange.svg)
![Build](https://img.shields.io/badge/build-444-yellow)
![Version](https://img.shields.io/badge/version-1.0.9-blue)

---

## Sobre

O **ZXhub Legacy** e a versao final do ZX Hub, lancada como **Build 444** na versao **1.0.9**. Foi projetada para ser estavel e completa, com todas as funcionalidades principais testadas.

A partir de agora, está descontinuado. A chave (key) do script permanece a mesma, caso a API do roblox mude, o script poderá não funcionar mais.

### Caracteristicas

- Codigo-fonte aberto (nao ofuscado)
- Interface construida com **redzlib**
- Sistema de notificacoes via **NotificationSystemV2**
- Multiplas abas organizadas por categoria
- Chat commands integrados (ZXAdmin)
- Hitbox Extender com 5 niveis de poder

---

## Arquivo

**Nome:** `ZXhubV6.luau`
**Tamanho:** grande (script completo)
**Tipo:** Luau

- [Ver codigo-fonte](../../blob/main/ZXhubV6.luau)

---

## Funcionalidades

### Aba: Botoes

| Botao | Descricao |
|---|---|
| Auto-Gerador | Resolve geradores automaticamente |
| Anti-Moderator | Protecao contra moderadores |
| INF Stamina | Stamina infinita (requer executor de qualidade) |

### Aba: Destruicao

| Botao | Descricao |
|---|---|
| YeetGuiHUB | Script FE de yeet GUI |

### Aba: Desbloqueadores manuais

| Botao | O que desbloqueia |
|---|---|
| Wave | Emote Wave |
| MissTheQuiet | Emote MissTheQuiet |
| Jason | Killer Jason |
| 1x1x1x1 | Killer 1x1x1x1 |
| JohnDoe | Killer JohnDoe |
| C00lkidd | Killer C00lkidd |
| Sonic Exe | Killer Sonic Exe |
| Admin killers | Killers administrativos |
| 1x4 Milestones | Milestones do 1x1x1x1 |
| 1x4 Skins | Skins do 1x1x1x1 |
| John Pork Milestones | Milestones do JohnDoe |
| John Pork Skins | Skins do JohnDoe |
| Jason Milestones | Milestones do Jason |
| Jason Skins | Skins do Jason |
| Emotes | Desbloqueia todos os emotes |

Alem dos botoes, ha **TextBoxes** para desbloquear por nome:

- Comprar Killer
- Comprar Emote
- Comprar Survivor

### Aba: Preciso

| Botao | Descricao |
|---|---|
| Fechar YEETGUI | Destroi a GUI do Yeet |
| Executor | Script de executor (zeroware) |
| ZxAdmin (Pastebin) | ZX Admin via Pastebin |
| ZxAdmin (ScriptBlox) | ZX Admin via ScriptBlox |
| Dex Explorer | Explorador de instancias |
| Infinite Yield (Modificado) | IY com suporte a Forsaken |
| AnimationSpy | Espia animacoes de jogadores |

### Aba: Musica

- Player com volume e pitch ajustaveis
- Dropdown com varias musicas
- Soundtracks in-game (LastManStanding, YouPoorThing, Lobby)
- Categorias: ZXHub Library, Musica de NOIA, Novos (Phonks, FUNKs, FNF)

### Aba: Options

| Botao | Descricao |
|---|---|
| Removedor de Gameplay paused | Remove o bloqueio de gameplay pausado |

### Aba: Teste

| Botao | Descricao |
|---|---|
| Anti-VOID | Nao morre pelo void |
| INF Stamina (test) | Versao alternativa de stamina infinita |
| Shiftlock (Test) | Forca shiftlock |
| Anti-Void (Test) | Versao alternativa |
| Adonis anti-cheat bypass | Bypass do anti-cheat Adonis |
| Instant-respawn | Respawn instantaneo |
| Forsakened | Script patched/quebrado |

> **Aviso:** Os scripts da aba **Teste** podem lagar ou quebrar seu jogo. Use com cuidado.

### Aba: Hubs

| Botao | Descricao |
|---|---|
| Bobby hub | Hub externo |
| Fartsaken | Hub externo (requer key) |

### Aba: Forsaken

| Botao | Descricao |
|---|---|
| Desativar PlayerList | Esconde a lista de jogadores |
| Ativar PlayerList | Mostra a lista de jogadores |
| MapVote Toggle | Liga/desliga votacao de mapa |
| StartVote MapVote | Inicia votacao manualmente |
| Hitbox Extender | Dropdown com 5 niveis (LV1 a LV5) |

---

## Chat Commands (ZXAdmin)

O ZXhub Legacy possui comandos integrados no chat:

| Comando | Acao |
|---|---|
| `?unlockk <nome>` | Desbloqueia um killer pelo nome |
| `?unlocks <nome>` | Desbloqueia um survivor pelo nome |

Ao executar, uma notificacao aparece confirmando o desbloqueio.

### Exemplo

?unlockk Jason
?unlocks Guest1337


Ao executar, uma notificacao aparece confirmando o desbloqueio.

---

## Hitbox Extender

O ZXhub Legacy integra o **Forsaken Hitbox Extender** de [nexeralt](https://github.com/nexeralt/ForsakenHitboxExtender).

### Niveis disponiveis

| Nivel | Tamanho |
|---|---|
| DISABLE | Desliga o extender |
| Poder LV1 | 10 unidades |
| Poder LV2 | 20 unidades |
| Poder LV3 | 30 unidades |
| Poder LV4 | 40 unidades |
| Poder LV5 | 50 unidades |

### Como usar

1. Abra a aba **Forsaken**
2. Va em **"mudar a Velha Hitbox"**
3. Escolha o nivel desejado
4. O extender aplica automaticamente

> **Dica:** Sempre selecione **DISABLE** antes de trocar de nivel.

---

## Blacklist

O script possui uma **blacklist interna** de usuarios. Se detectado, o script para imediatamente:

- `Rafael22ricado`
- `ROBLOX`
- `minecine_7`

---

## Verificacao de executor

O ZXhub Legacy detecta o executor automaticamente:

### Executores suportados
- Synapse Z
- KRNL
- Fluxus

### Executores avisados
- Xeno — sem suporte a decompiler
- Solara — sem suporte a decompiler

### Executores bloqueados
- Trigon — nao roda esse tipo de script (ERROR: 001)

---

## Loader

O script possui uma tela de carregamento com barra de progresso:

Carregando... (0%)
FrontFlip carregado! (15%)
Carregando musica... (20%)
Carregando Modules... (35%)
Esperando resposta dos modules... (55%)


Isso garante que todas as dependencias sejam carregadas antes de liberar a GUI.

---

## Problemas conhecidos

- **Ultra Instinct** — deprecated, nao funciona
- **Forsakened** — patched e quebrado
- **ESP** — nao funciona mais
- **Anti-fling** — pode falhar
- **Xeno/Solara** — sem suporte a decompiler
- **Desbloqueadores** — bloqueados em Uncopylocked avancados/recentes

---

## Avisos importantes

- **NAO funciona** no jogo original do Forsaken
- Projetado **apenas para fan-games**
- O script avisa quando detecta **Version Mismatch**
- A mensagem de "ultimo update" aparece ao carregar
- Use em **contas alternativas** por seguranca

---

## Creditos

- **redzlib / redzhub / tbao143** — UI Library
- **LuaLandy** — NotificationSystemV2
- **xHeptc** — NotificationGUI
- **nexeralt** — Forsaken Hitbox Extender
- **Gazer-Ha** — auto-generator, anti-moderator
- **lixbot85-dot** — autor do ZX Hub

---

## Links

- [Scripts](Scripts)
- [Desbloqueadores](Unlockers)
- [Music Player](Music-Player)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)
- [Voltar para Home](Home)
...
CARREGADO! (100%)