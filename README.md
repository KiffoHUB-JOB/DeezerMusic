# Music Quiz 🎵

Um jogo de quiz musical em HTML, CSS e JavaScript puro, com visual moderno e integração com prévias de músicas da Deezer.

O usuário escolhe o modo de jogo, o gênero musical e a dificuldade, escuta um trecho da música e tenta adivinhar a resposta correta antes do tempo acabar.

## Funcionalidades

- Interface moderna e responsiva
- Quiz com 4 modos de jogo:
  - **Artista**: descobrir quem canta a música
  - **Título**: descobrir o nome da música
  - **Década**: descobrir em que década a música foi lançada
  - **Gênero**: descobrir o estilo musical
- Seleção de gênero musical
- Seleção de dificuldade:
  - Fácil: 30 segundos
  - Médio: 15 segundos
  - Difícil: 7 segundos
- Reprodução de prévias de áudio
- Sistema de pontuação por velocidade
- Barra de progresso da música
- Temporizador por rodada
- Tela final com resumo de acertos, erros e sequência máxima
- Fallback offline com músicas pré-definidas caso a Deezer não responda

## Tecnologias usadas

- **HTML5**
- **CSS3**
- **JavaScript Vanilla**
- **API pública da Deezer via JSONP**
- **Google Fonts**
  - Syne
  - DM Sans

## Estrutura do projeto

O projeto está em um único arquivo HTML contendo:

- **HTML**: estrutura da aplicação
- **CSS**: layout, responsividade, animações e tema visual
- **JavaScript**: lógica do jogo, carregamento de músicas, áudio, timer, pontuação e navegação entre telas

## Como funciona

### 1. Tela inicial
O jogador escolhe:

- modo de jogo
- gênero musical
- dificuldade

Depois clica em **"Começar o jogo"**.

### 2. Carregamento das músicas
O jogo tenta buscar músicas nesta ordem:

1. chart do gênero na Deezer
2. chart global da Deezer
3. busca por termo relacionado ao gênero
4. fallback local com músicas fixas

### 3. Rodada
Cada pergunta mostra:

- capa do álbum
- trecho da música
- opções de resposta
- contador de tempo
- barra de progresso do áudio

### 4. Resposta
Quando o jogador responde:

- se acertar, recebe pontos com base no tempo restante
- se errar, a resposta correta é exibida
- o progresso do jogo é atualizado

### 5. Resultado final
Ao final, o sistema mostra:

- total de pontos
- quantidade de acertos
- quantidade de erros
- maior sequência de acertos
- lista das músicas que apareceram

## Sistema de pontuação

A pontuação depende do tempo restante no momento da resposta correta.

Regra usada no código:

```js
var pts = Math.max(100, Math.round(gs.timerLeft * 10));
