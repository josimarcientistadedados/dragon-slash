# Dragon Slash

Jogo mobile vertical 8 bits. Corte o segmento do dragão pelo lado certo antes que o tempo acabe.

## Como jogar
- Toque na **metade esquerda** ou **direita** da tela (ou use ← → / A D no teclado).
- Corte o lado para onde o segmento de baixo está deslocado.
- Cada acerto: +1 ponto e recupera tempo. Lado errado ou tempo zerado = Game Over.
- A barra de tempo esvazia mais rápido conforme a pontuação cresce.

## Rodar
Abra `index.html` no navegador (ou sirva a pasta: `python3 -m http.server`). Não usa bibliotecas nem build.

## Módulos (js/)
| Arquivo | Função |
|---|---|
| main.js | Carrega assets, troca de telas, botões |
| game.js | Loop e estado da partida |
| dragon.js | Descida, corte e fragmentação do dragão |
| ninja.js | Posição e poses do ninja |
| combat.js | Verifica o lado correto |
| timer.js | Contagem e recuperação de tempo |
| score.js | Pontuação |
| records.js | Top 5 salvo em localStorage |
| music.js | Trilha 8-bit sintetizada, acelera com a pontuação |
| effects.js | Rastros, impacto, partículas e sons sintetizados |

## Controles
- **Computador (mouse):** botão ESQUERDO do mouse corta pela esquerda, botão DIREITO corta pela direita. Teclado: ← → ou A / D; ESPAÇO ou ENTER inicia/reinicia.
- **Celular:** abre em "TAP TO PLAY" (toque em qualquer lugar do menu para jogar); durante o jogo, toque na metade esquerda ou direita da tela.
- O jogo detecta sozinho se é mouse ou toque. Para rodar no PC: abra `index.html` (ou `python3 -m http.server`).

## Novidades
- Dragão em linha reta: só as patinhas (esquerda/direita) machucam o ninja. Ele fica do lado tocado.
- Formas de bônus a cada 60 pontos: 1 amarela (raios), 2 vermelha (fogo), 3 azul levitando (raios fortes), 4 azul girando (fogo e raios). Cada forma dá mais tempo por corte.
- Tempo inicial 31 s (máx. 35 s). Música em `js/music.js` (andamento em `bpm()`).
- 3 vidas (corações sobre a cabeça do ninja). Tocar do lado da patinha tira 1 coração, empurra o ninja para o lado seguro e dá ~1,2 s de invulnerabilidade. Cada transformação recupera 1 coração. Sem corações ou sem tempo = fim de jogo.
- Forma 4: cabelo e aura verdes.
- Taxa de patinhas em `mk()` de `js/dragon.js` (fator `.73+...`).

## Ajustes rápidos
- Tempo: `js/timer.js` (`start`, `max`, `bonus`, `rate`).
- Distância lateral dos segmentos: `SHIFT` em `js/dragon.js`.
- Sons: gerados por código; para usar arquivos, coloque-os em `assets/sounds/` e troque `Effects.sfx`.
- Obs.: `ninja_finish_right.png` é a finalização virada para a esquerda (espelho de `ninja_finish.png`).
