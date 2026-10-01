# ZXhub Rework — 0.0.4 (BETA)

Versao em rework do ZX Hub, com foco em bypass de anti-cheat e novas funcionalidades.

![Status](https://img.shields.io/badge/Status-Arquivado%20%2F%20Sem%20Updates-red.svg)
![Version](https://img.shields.io/badge/version-0.0.4-blue)
![Build](https://img.shields.io/badge/build-4-yellow)

---

## Aviso de desenvolvimento

O ZXhub Rework NAO esta mais sendo desenvolvido.

O autor (lixbot85-dot) decidiu focar em outros projetos, principalmente na criacao de addons para Garry's Mod. O script permanece disponivel para uso, mas nao recebera novas funcionalidades nem correcoes.

Se voce procura uma versao estavel, use o [ZXhub Legacy](ZXhub-Legacy).

---

## Sobre

O ZXhub Rework foi uma versao experimental do ZX Hub, criada para modernizar o script e contornar os anti-cheats mais recentes. Ficou marcado como BETA ate o fim do desenvolvimento.

### Caracteristicas

- Interface construida com redzlib
- Sistema de notificacoes via NotificationSystemV2
- Bypass de anti-cheat usando CFrame (sem BodyVelocity)
- Codigo-fonte aberto (nao ofuscado)
- Compatibilidade com fan-games antigos e alguns novos

---

## Arquivo

Nome: ReworkZxhub.luau

- [Ver codigo-fonte](../../blob/main/ReworkZxhub.luau)

---

## Funcionalidades

### Aba: Botoes

| Botao | Descricao |
|---|---|
| Auto-Gerador | Resolve geradores automaticamente |
| Frontflip | Animacao de mortal para frente |
| Ultra Instinct | Nao funciona (deprecated) |
| INF Stamina | Stamina infinita |
| FLY (Bypass) | Voo indetectavel via CFrame |
| Noclip (Bypass) | Atravessa paredes |
| Speed (Bypass) | Velocidade via CFrame |
| Anti-stun | Ignora ataques de stun |
| Anti-blindness | Ignora cegueira |
| Ativa essa merda | Ativa as configuracoes de stamina |

### Controles de Stamina

TextBoxes para personalizar:

| TextBox | Padrao | Descricao |
|---|---|---|
| Max Stamina | 100 | Valor maximo de stamina |
| Stamina Gain | 20 | Ganho por segundo |
| Stamina Loss | 5 | Perda ao correr |
| Sprint Speed | 28 | Velocidade ao correr |

### Aba: Desbloqueadores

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
| Guest1337 Special Skins | Skins exclusivas do Guest1337 |
| Emotes | Desbloqueia varios emotes |

TextBoxes disponiveis:

- Comprar Killer
- Comprar Emote
- Comprar Survivor

### Aba: Preciso

| Botao | Descricao |
|---|---|
| Dex (Decompiler built in) | Explorador com decompiler |
| Dex Explorer | Explorador de instancias |
| Infinite Yield | IY padrao |
| Infinite Yield Modificado | IY com suporte a Forsaken |
| Player de musica | Adiciona botao toggle de musica |

### Aba: Musica

- Player com volume ajustavel
- Categorias: Geometry Dash, FNF, FUNKs, OMFG, Limbus Company, Die Of Death, Forsaken OST, NCORE, Sugary Spire, Audios variados

### Aba: Hubs

| Botao | Descricao |
|---|---|
| Bobby Hub | Hub externo |
| C00lsaken | Hub externo |
| Fartsaken | Hub externo (requer key) |

### Aba: Outros

| Botao | Descricao |
|---|---|
| FE SUKUNA | Script FE Sukuna |
| NPC control panel | Painel de controle de NPCs |
| FE black hole | Bring fling players |
| Undertale Status | GUI Undertale |
| Source Engine Movement | Movimento estilo Source |

### Aba: Jogos

Atalhos para fan-games do Forsaken:

- Forsaken 2024-2025
- Forsaken 2 (remake e ALT)
- Fartsaken
- Forsaken Archived (2024)
- Old Forsaken
- Forsaken (ALPHA)
- Forsaken But Deltarune
- Forsaken But Trash

Cada botao copia o link do jogo para o clipboard.

---

## Bypass de anti-cheat

O ZXhub Rework usa tecnicas diferentes das versoes antigas para tentar evitar deteccao.

Aviso importante: os bypass NAO foram testados por completo.  
Nao ha garantia de que funcionam em todos os jogos. Alguns anti-cheats podem detectar mesmo assim, e voce pode ser kickado ou banido.

### FLY (nao testado)

Tenta evitar deteccao usando CFrame em vez de BodyVelocity. O metodo:

1. Muda o estado do Humanoid para RunningNoPhysics
2. Zera a velocidade manualmente
3. Aplica CFrame baseado na direcao da camera

Status: parcialmente testado. Pode falhar em jogos com anti-cheat moderno.

### Noclip (nao testado)

Percorre todos os BaseParts do personagem e desativa CanCollide.

Status: nao testado em jogo real. Pode nao funcionar ou causar comportamento inesperado.

### Speed (nao testado)

Aplica CFrame direto, sem alterar WalkSpeed — teoricamente o servidor nao ve a mudanca.

Status: nao testado em jogo real. Pode ser detectado por anti-cheats que monitoram posicao.

### Resumo

| Bypass | Status | Confiavel? |
|---|---|---|
| FLY | Parcialmente testado | Baixa |
| Noclip | Nao testado | Muito baixa |
| Speed | Nao testado | Muito baixa |

Use por conta e risco.

---

## Controles

### FLY

- W, A, S, D — mover na direcao da camera
- Espaco — subir
- LeftControl — descer

### Frontflip

- Tecla Z (configuravel pelo StringValue FrontFlipKey)

---

## Verificacao de executor

O ZXhub Rework detecta o executor automaticamente:

### Suportados
- Synapse Z
- KRNL
- Fluxus
- Delta

### Limitados (algumas opcoes desabilitadas)
- Xeno
- Solara
- Punk X

### Bloqueados
- Trigon

---

## Aviso de Version Mismatch

Se o jogo for detectado como incompativel, o script avisa:

- Jogo nao esta com suporte oficial
- Pode ter anti-cheat ativo
- Voce pode ser banido

Voce pode continuar, mas por conta e risco.

---

## Blacklist

O script possui uma blacklist interna. Se detectado, ele para imediatamente ou executa uma acao especifica.

---

## Diferencas entre Rework e Legacy

| Caracteristica | Rework (0.0.4) | Legacy (1.0.9) |
|---|---|---|
| Status | Arquivado | Final |
| Desenvolvimento | Parado | Apenas correcoes |
| Bypass | Avancado (CFrame) | Basico |
| Hitbox Extender | Nao | Sim (LV1 a LV5) |
| Chat Commands | Nao | Sim |
| ZXAdmin | Nao | Sim |
| PlayerList Toggle | Nao | Sim |
| Aba Teste | Nao | Sim |
| Estabilidade | Baixa | Alta |

---

## Problemas conhecidos

- Ultra Instinct — deprecated, nao funciona
- FLY — nao testado completamente, pode falhar
- Noclip — nao testado, pode nao funcionar
- Speed — nao testado, pode nao funcionar
- Anti-stun — pode falhar em jogos com stun customizado
- Bypasses em geral — nao foram validados em todos os cenarios

---

## Avisos importantes

- NAO funciona no jogo original do Forsaken
- Projetado apenas para fan-games
- Versao BETA — bugs podem aparecer
- Sem suporte oficial — nao sera atualizado
- Use em contas alternativas por seguranca

---

## Creditos

- redzlib / redzhub / tbao143 — UI Library
- LuaLandy — NotificationSystemV2
- xHeptc — NotificationGUI
- PlutomasterAccount — Forsaken ESP
- lixbot85-dot — autor do ZX Hub

---

## Projetos atuais do autor

O autor esta focado atualmente em:

- Criacao de addons para Garry's Mod
- (outros projetos pessoais)

O ZX Hub nao esta abandonado, mas o desenvolvimento ativo foi pausado.

---

## Paginas relacionadas

- [Scripts](Scripts)
- [ZXhub Legacy](ZXhub-Legacy)
- [Desbloqueadores](Unlockers)
- [Music Player](Music-Player)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)
- [Voltar para Home](Home)