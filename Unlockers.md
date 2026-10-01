# Desbloqueadores

Sistema do ZX Hub que permite desbloquear killers, skins e emotes em fan-games do Forsaken.

![Status](https://img.shields.io/badge/Status-Parcialmente%20Patchado-red.svg)
![Compatibilidade](https://img.shields.io/badge/Compatibilidade-Fan--games%20antigos-orange.svg)

---

## Aviso

Desbloqueadores sao a parte mais fragil do ZX Hub. Eles dependem do sistema interno de compras do jogo, que muda conforme o desenvolvedor atualiza o anti-cheat.

Leia esta pagina inteira antes de usar.

---

## Como funciona

O desbloqueador faz uma chamada ao RemoteFunction interno do jogo, enviando o comando "PurchaseContent" junto com o objeto do item alvo.

Onde target e o objeto do killer, skin ou emote dentro de ReplicatedStorage.Assets.

Se o servidor aceitar a chamada, o item vai para o inventario. Se o anti-cheat detectar, voce pode ser kickado ou banido.

---

## Problemas conhecidos

### 1. Facil de patchar

O sistema de compras do Forsaken e simples. Qualquer desenvolvedor pode adicionar verificacoes do lado do servidor e bloquear o desbloqueador em minutos.

### 2. Anti-cheats podem banir

Se o jogo tiver anti-cheat ativo e voce desbloquear um personagem exclusivo, ha grande chance de:

- Kick imediato
- Ban temporario
- Ban permanente

### 3. Precisa de dinheiro no jogo

Alguns itens exclusivos exigem um valor absurdo de dinheiro (ex: 9999999). O desbloqueador nao cria dinheiro — apenas tenta comprar. Se o item custa mais do que voce tem, nao funciona.

### 4. Patchado nos novos Uncopylockeds

A partir de meados de 2025, os novos Uncopylocked do Forsaken receberam patch que bloqueia esse tipo de desbloqueador.

Resultado: nao faz nada nesses jogos.

### 5. Funciona apenas em Uncopylockeds antigos

O desbloqueador foi projetado para jogos antigos que ainda usam o sistema original de compras, sem patch de anti-cheat.

---

## Historia

Os desbloqueadores foram criados no inicio de 2025, com origem no scriptblox.com para o jogo Forsaken But Trash.

Foram patchados pelo criador do Uncopylocked em meados de 2025, mas:

- O Forsaken But Trash ainda usa o sistema antigo (funciona)
- Outros jogos feitos por criadores inexperientes tambem ainda funcionam

---

## Onde funciona

| Jogo | Status |
|---|---|
| Forsaken But Trash | Funciona (sistema antigo) |
| Forsaken 2024-2025 | Depende da versao |
| Forsaken Archived | Depende da versao |
| Uncopylockeds antigos | Funciona |
| Uncopylockeds novos (2025+) | Nao funciona (patched) |
| Jogo original do Forsaken | NAO funciona |
| Jogos feitos por criadores inexperientes | Funciona |

Regra geral: se o jogo tem menos de 6 meses e usa anti-cheat moderno, provavelmente nao vai funcionar.

---

## O que da pra desbloquear

### Killers

| Botao | O que desbloqueia |
|---|---|
| Jason | Jason + skins |
| 1x1x1x1 | 1x1x1x1 + skins |
| JohnDoe | JohnDoe (John Pork) + skins |
| C00lkidd | C00lkidd + skins |
| Sonic Exe | Sonic Exe |
| Admin Killers | Killers administrativos |

### Skins

- 1x4 Milestones (25/50/75/100)
- 1x4 Skins especiais
- John Pork Milestones
- John Pork Skins
- Jason Milestones
- Jason Skins
- Guest1337 Special Skins

### Emotes

Desbloqueio em massa pelo botao "Emotes", ou individual via TextBox.

Lista inclui: GangnamStyle, Griddy, HakariDance, Skeleton, Silly, Prince, e muitos outros.

---

## Como usar (metodo manual)

1. Va para a aba Desbloqueadores
2. Procure o TextBox correspondente:
   - Comprar Killer — para killers
   - Comprar Emote — para emotes
   - Comprar Survivor — para survivors
3. Digite o nome exato da pasta em ReplicatedStorage.Assets
4. Pressione Enter

### Como descobrir o nome exato

Use o Dex Explorer (disponivel na aba Preciso):

1. Abra ReplicatedStorage
2. Va em Assets
3. Escolha Killers, Survivors ou Emotes
4. Copie o nome exato da pasta
5. Cole no TextBox do ZX Hub

---

## Chat Commands (apenas ZXhub Legacy)

No ZXhub Legacy (1.0.9), voce pode usar comandos no chat:

    ?unlockk Jason       -> desbloqueia killer Jason
    ?unlocks Guest1337   -> desbloqueia survivor Guest1337

Uma notificacao aparece confirmando o desbloqueio.

---

## Riscos

| Risco | Probabilidade |
|---|---|
| Nao funcionar | Alta (em jogos novos) |
| Kick imediato | Media |
| Ban temporario | Baixa |
| Ban permanente | Baixa (mas possivel) |
| Flag na conta Roblox | Muito baixa |

Recomendacao: use em contas alternativas sempre que possivel.

---

## Dicas

1. Teste em Forsaken But Trash primeiro — e o jogo mais compativel
2. Evite desbloquear exclusivos em jogos com anti-cheat — risco alto de ban
3. Use o Dex para descobrir nomes corretos — evita desperdicar tentativas
4. Nao abuse — desbloquear tudo de uma vez chama atencao do servidor
5. Se for kickado, nao insista — reentrar e tentar de novo aumenta o risco

---

## Limitacoes tecnicas

- Nao cria dinheiro no jogo
- Nao ignora precos de itens exclusivos
- Nao burla verificacao server-side
- Nao funciona se RemoteFunction foi removido ou renomeado
- Nao funciona se Assets foi movido de ReplicatedStorage

---

## Paginas relacionadas

- [Scripts](Scripts)
- [ZXhub Legacy](ZXhub-Legacy)
- [ZXhub Rework](ZXhub-Rework)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)
- [Voltar para Home](Home)