# Brand New Criminal

Jogo 2D de ação em mundo aberto, inspirado em GTA, todo em português do Brasil. O jogador controla **Caio Visser**, um ex-estagiário de contabilidade que vira criminoso na cidade fictícia de **Porto Rubro**. Funciona no navegador do celular e do computador e pode ser instalado como app (PWA).

## Arquivos

- `brand-new-criminal.html`: o jogo inteiro (HTML, CSS e JavaScript em um único arquivo, sem build e sem dependências além das fontes Bungee e Rubik do Google Fonts).
- `manifest.json`: manifesto do PWA (tela cheia, cor `#ffc21a`, ícones).
- `sw.js`: service worker. Guarda o jogo para funcionar offline. **Ao mudar o jogo, troque a constante `VERSAO` (`bnc-v1` → `bnc-v2`...)** para os aparelhos baixarem a atualização.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`: ícones do app.
- `historia.md`: resumo da história, personagens e missões.

Se o HTML for renomeado (por exemplo para `index.html`), atualize o nome em `manifest.json` (`id`, `start_url`) e em `sw.js` (lista `ARQUIVOS` e o fallback offline).

## Como o código está organizado (dentro do `<script>` final do HTML)

- **Mapa:** grade de tiles (`T=32` px). `NB=14` blocos, `N=NB*10+2` tiles por lado. Cada quarteirão tem 10 tiles, as ruas ficam nos tiles onde `i%10<2`. Tipos de tile em `map`: 0 rua, 1 calçada, 2 prédio (sólido), 3 grama, 4 água (sólida), 5 areia, 6 concreto, 7 ponte.
- `SPEC` define o tipo de cada quarteirão (`'bx,by':'tipo'`). O Povoado Boa Vista fica em `inPov(x,y)` (tiles x 120–141, y 50–91), ligado à cidade pela Ponte Velha (linhas y 60–61).
- `drawWorld(g)` desenha o mapa estático em 4 canvases de 2272 px (`CH`), por causa do limite de tamanho de canvas do iOS. `buildMini()` desenha o minimapa.
- `P` guarda as portas e os pontos importantes; `ENTER` lista os lugares onde dá para entrar; `ROOMS` define os interiores (móveis em `items`, NPCs em `npcs`).
- **Trânsito:** carros `npc` andam por um grafo de nós nos cruzamentos (`NP(i)`, `edgeOK`). A polícia usa `policeAI`. A física dos carros do jogador está em `drive` e `moveCar`.
- **Procurado:** `heat` vira `stars` pelos limites `TH`. A polícia fica mais fácil em níveis baixos (só atira com 4 estrelas ou mais).
- **Missões:** array `MISS`. Cada missão tem `at` (lugar), `who` (contato), `r` (recompensa), `intro`, `steps` e `outro`. Tipos de etapa: `go`, `car`, `lose`, `kill` (com `n`, `m`, `hp`, `sp`, `ff`), `steal`, `race` (com `route`), `buy`, `mail`. `end:1` mostra a tela final.
- **Armas:** `WPN`, inventário em `inv`, loja em `openShop`/`renderShop`. Colete em `armor`.
- **Diálogos:** `dialog(lines, callback)`. Retratos de frente em `FACES` + `portrait(nome)`.
- **Saves:** `localStorage`. Automático em `bnc-save`, espaços manuais em `bnc-slot-1..3`. `snap()` monta o que é salvo.
- **Visão oblíqua:** o mundo é desenhado com escala vertical `KY=0.78` e os prédios têm fachada.

## Convenções

- Todo texto do jogo em português do Brasil, com humor leve.
- Precisa funcionar no celular: controles de toque (joystick à esquerda, botões Carro/Falar e Atirar à direita) e teclado (WASD/setas, Espaço, E, Q, M, P).
- Manter tudo em um único arquivo HTML, sem frameworks.
- Para testar: servir a pasta com `python3 -m http.server` e abrir `http://localhost:8000/brand-new-criminal.html`. Conferir no tamanho de celular (390×844) e de computador.

## Personagens

Caio Visser (protagonista, óculos escuros, jaqueta vermelha), Teco (dono do bar), Dona Neide (agiota), Zói (racha), Bigode (desmanche), Moreira (loja de armas), Seu Jaime (velhinho do bar), Juninho (sobrinho da Dona Neide), Atendente Rosa (correio) e Weslley Ribeiro (Povoado Boa Vista; branco, de óculos; protagonista do Brand New Criminal 2).

## História e sequência

São 15 missões. A última é do Weslley: levar a carta dele ao Correio para o amigo **João Lucas**, endereço "Juninho Pedreiro, 133 – São Paulo - SP". Depois aparece "Você zerou o jogo!" e o anúncio de **Brand New Criminal 2**, que se passa na **Favela Tabajara**, uma favela baiana, com o Weslley como protagonista. Detalhes em `historia.md`.
