# Memory Orbit

Jogo da memória 3D de ficção científica, estilo anime. A tripulação está na mesa de uma nave a caminho da Lua e cada carta tem um tema de **inteligência artificial, astronomia, planetas e tecnologia**. Dez fases levam a missão da órbita da Terra até o pouso lunar.

Roda direto no navegador, no computador e no celular. Não tem build, backend nem dependências para instalar.

![Menu inicial do Memory Orbit](docs/01-hero.webp)

## Como jogar

1. Ao começar a fase, todas as cartas aparecem viradas para cima por alguns segundos. Memorize o lugar de cada uma.
2. Clique (ou toque) em duas cartas para virá-las. Se forem iguais, o par fica na mesa.
3. Ache todos os pares antes que o tempo acabe.
4. Acertos seguidos criam combos e valem mais pontos.
5. Travou? O **Scanner do Orbit** mostra um par por um instante (2 usos por fase), mas custa a 3ª estrela.

Atalhos: `P` ou `Esc` pausam, `S` usa o Scanner.

![Partida em andamento](docs/02-partida.webp)

## O que tem no jogo

- **Tabuleiro 3D de verdade** (Three.js): cartas que voam em onda, viram em arco, brilham ao passar o mouse, soltam partículas ao acertar e fazem a câmera tremer ao errar. A câmera acompanha o mouse com leve parallax.
- **10 fases** com mais cartas, menos tempo e regras novas a cada etapa (tabela abaixo).
- **Mapa "Rota da missão"** da Terra até a Lua, com fases bloqueadas, estrelas por fase e foguete de progresso no HUD.
- **Orbit**, o robô assistente: dá dicas, comenta cada par achado com uma curiosidade sobre a carta e avisa das anomalias.
- **Conquistas** com aviso na tela ao desbloquear.
- **Música ambiente** em loop e **efeitos sonoros gerados no código** (Web Audio), sem arquivos de som extras.
- **Qualidade gráfica** Auto, Full HD ou 4K Ultra (padrão). Se o aparelho cair de uns 27 quadros por segundo, o jogo baixa a qualidade sozinho.
- **Progresso salvo** no navegador (`localStorage`): fases liberadas, estrelas, conquistas e ajustes.
- **Responsivo**: no celular em pé a mesa gira (por exemplo, 4×3 vira 3×4) para as cartas ficarem maiores.

![Rota da missão](docs/03-mapa.webp)

### Fases

| Fase | Nome | Cartas | Tempo | Regras |
|---|---|---|---|---|
| 1 | Órbita Terrestre | 12 | 1:00 | Aquecimento |
| 2 | Cinturão de Satélites | 16 | 1:15 | |
| 3 | Estação Orbital | 20 | 1:30 | |
| 4 | Campo de Detritos | 24 | 1:45 | Erro custa 2 s |
| 5 | Ponto de Lagrange | 24 | 1:32 | Erro custa 3 s |
| 6 | Zona de Radiação | 28 | 2:00 | Erro custa 3 s |
| 7 | Tempestade Solar | 30 | 2:05 | Erro custa 3 s, anomalia a cada 20 s |
| 8 | Sombra Lunar | 28 | 1:45 | Erro custa 4 s, anomalia a cada 15 s |
| 9 | Aproximação Final | 30 | 1:55 | Erro custa 4 s, anomalia a cada 12 s |
| 10 | Pouso na Lua | 32 | 2:05 | Erro custa 4 s, anomalia a cada 11 s |

**Anomalia gravitacional:** o jogo avisa e, logo depois, duas cartas viradas para baixo trocam de lugar.

### Pontuação e estrelas

- Cada par vale 100 pontos × multiplicador de combo (+0,5 por acerto seguido, até ×5).
- Ao vencer: +10 pontos por segundo restante e +250 por estrela.
- 3 estrelas: até 2× o número de pares em jogadas, sem usar o Scanner. 2 estrelas: até 3,2×. Senão, 1 estrela.

### Conquistas

| Conquista | Como ganhar |
|---|---|
| Primeira Vitória | Complete a fase 1 |
| Mente Espacial | Acerte 5 pares seguidos |
| Explorador Lunar | Complete 5 fases |
| Memória de Aço | Complete uma fase sem errar |
| Hiperdobra | Termine com mais da metade do tempo sobrando |
| Constelação | Junte 15 estrelas |
| Instinto Puro | Vença a fase 5 ou além sem usar o Scanner |
| Pé na Lua | Complete as 10 fases |

![Fase concluída](docs/04-vitoria.webp)

## Como rodar

### Opção 1: arquivo único (mais fácil)

Abra `standalone/Memory-Orbit.html` com dois cliques. Imagens, cards, música e Three.js estão embutidos no arquivo (cerca de 10 MB).

### Opção 2: servidor local (versão do repositório)

O `index.html` carrega as imagens da pasta `assets/` e usa elas como textura WebGL. Por segurança, navegadores bloqueiam isso quando a página é aberta como arquivo (`file://`), então use um servidor local:

```bash
# Python
python3 -m http.server 8080

# ou Node
npx serve .
```

Depois abra `http://localhost:8080`. No VS Code, a extensão Live Server também funciona.

## Como publicar

É um site estático. Não precisa de build.

- **GitHub Pages:** em *Settings → Pages*, escolha a branch `main` e a pasta `/ (root)`. O jogo abre em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.
- **Vercel:** *Add New → Project*, importe o repositório, deixe o *Framework Preset* em **Other** e publique. Sem comando de build.
- **Netlify:** arraste a pasta do projeto ou conecte o repositório. Sem comando de build.

Subir para o GitHub:

```bash
git init
git add .
git commit -m "Memory Orbit"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/memory-orbit.git
git push -u origin main
```

## Estrutura

```
.
├── index.html              # o jogo inteiro: HTML, CSS e JavaScript
├── assets/
│   ├── three.min.js        # Three.js r128 (cópia local, usada se o CDN falhar)
│   ├── hero.webp           # arte da tela inicial (3840 px)
│   ├── plate.webp          # cenário da nave, sem HUD, para a partida (3840 px)
│   ├── ambient.mp3         # música ambiente em loop
│   └── cards/c00..c47.webp # 48 ícones dos cards (512 px)
├── standalone/
│   └── Memory-Orbit.html   # versão em arquivo único
└── docs/                   # prints usados neste README
```

Dentro do `index.html`, o script está dividido em blocos comentados: dados (`LEVELS`, `CARDS`, `ACH`), áudio, interface, cena Three.js (texturas, tabuleiro, câmera, partículas), lógica do jogo, mapa, eventos e inicialização.

## Tecnologias

- JavaScript puro, sem framework e sem build
- [Three.js](https://threejs.org/) r128 para o tabuleiro 3D (carregado do cdnjs, com cópia local de reserva)
- Canvas 2D para gerar as texturas das cartas, do tabuleiro e dos efeitos
- Web Audio API para os efeitos sonoros e `<audio>` para a música
- Fontes Orbitron e Rajdhani (Google Fonts). Sem internet, o jogo usa fontes do sistema.

## Personalizando

- **Fases:** edite o array `LEVELS` no `index.html` (`cols`, `rows`, `time`, `preview`, `penalty`, `anomaly`). O número de cartas (`cols × rows`) precisa ser par.
- **Cards:** os arquivos `assets/cards/cNN.webp` (512×478) são ligados aos nomes e curiosidades no objeto `CARDS`. A ordem de preferência para sortear cartas está em `PRIORITY`.
- **Música:** troque `assets/ambient.mp3`. Use MP3 e, de preferência, um trecho que emende bem no loop.
- **Conquistas:** edite o array `ACH` e as chamadas `unlockAch(...)` em `onWin()` e `resolvePair()`.
- **Cenário e hero:** `plate.webp` é uma imagem 16:9 e o tabuleiro 3D é encaixado sobre a mesa pela função `boardRect()`. Se trocar a arte, ajuste essas coordenadas.
- **Progresso salvo:** chaves `memoryorbit:save` e `memoryorbit:settings2` no `localStorage`. O botão "Apagar progresso" nos Ajustes limpa o salvo.
- **Modo de teste:** abra com `?debug` na URL para expor o objeto `window.__MO` no console (estado, tabuleiro, atalhos para resolver a fase).

## Compatibilidade

Navegadores atuais com WebGL (Chrome, Edge, Firefox, Safari). A música só começa depois do primeiro clique ou toque, por regra dos navegadores. A qualidade 4K Ultra pede uma GPU razoável; em aparelhos mais fracos use Full HD ou Auto.

![Versão para celular](docs/05-mobile.webp)

## Créditos

- Ideia, direção de arte e conteúdo visual: Gabriel
- Código do jogo: desenvolvido com Antigravity
- As imagens (hero, cenário, cards) e a música são os materiais fornecidos pelo autor. Os cards e o cenário foram ampliados por super-resolução. Confira os direitos da trilha antes de publicar em produção.
