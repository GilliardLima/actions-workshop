# NoahWorld 💎 — Caça às Esmeraldas

Um joguinho de movimento estilo **Kinect** para o Noah (e outras crianças!) usar a
**webcam do notebook** para se mexer, gastar energia e se divertir. Ele estica as
mãozinhas para pegar esmeraldas grudadas nas paredes da caverna enquanto o carrinho
anda cada vez mais rápido. 🚗💨

Inspirado naquele episódio interativo da Netflix. Feito 100% em um único arquivo
(`public/noahworld.html`), sem instalar nada além do que o projeto já tem.

---

## 🎮 Como jogar

1. Abra o jogo no navegador (veja abaixo como iniciar).
2. Clique em **"Ligar a câmera"** e permita o acesso à webcam. 📷
3. Fique de pé, alguns passos longe do notebook, de forma que **o corpo inteiro
   apareça** na câmera (ombros, braços e um pouco das pernas).
4. **Escolha o tempo** de brincadeira passando a mãozinha sobre um dos cartões e
   **segurando** até a barrinha encher (1, 2 ou 3 minutos).
5. Passe a mão sobre **"Começar!"** e segure para iniciar.
6. Durante a contagem `3… 2… 1…` fique **paradinho e em pé** — é quando o jogo
   aprende a sua altura (para saber quando você agacha ou pula).
7. **Estique as mãos para os lados** e toque nas esmeraldas antes de elas passarem!
   - Cada esmeralda = **+1 ponto** 💎
   - Se deixar passar **4 esmeraldas**, o carrinho **freia** e volta a andar devagar.
   - De vez em quando aparece um obstáculo: **ABAIXA! 🦆** (agache) ou **PULA! 🦘**.
8. No fim, aparece a **galeria de fotos** tiradas durante a brincadeira. 📸

> 💡 A seleção por gesto (segurar a mão sobre um botão) também funciona com o
> **mouse/toque** — útil para um adulto ajudar.

---

## ▶️ Como iniciar o jogo

A webcam só funciona em um "contexto seguro" (localhost ou HTTPS), então **abrir o
arquivo direto (file://) não funciona** na maioria dos navegadores. Use um servidor
local. Como o projeto já usa Vite, o mais fácil é:

```bash
npm install     # (só na primeira vez)
npm run dev
```

Depois abra no navegador:

```
http://localhost:4000/noahworld.html
```

> Qualquer servidor estático também serve. Ex.: `npx serve public` e abrir
> `http://localhost:3000/noahworld.html`.

### Dica: tela cheia
Aperte **F11** (Windows/Linux) para deixar em tela cheia — fica bem mais imersivo. 🕹️

---

## 🎬 Modo demonstração (sem webcam)

Quer ver como é antes de chamar o Noah, ou testar em um computador sem câmera?
Adicione `?demo=1` no fim do endereço:

```
http://localhost:4000/noahworld.html?demo=1
```

Nesse modo os movimentos são automáticos (um "boneco" varre a tela sozinho), então
dá para ver o menu, o jogo e a galeria funcionando sem precisar da câmera.

---

## 📷 Dicas para funcionar bem

- **Boa luz** no ambiente, de preferência com a luz na frente da criança (não atrás).
- Deixe **espaço livre** para ela mexer os braços e agachar/pular com segurança.
- Fique a uns **1,5 a 2 metros** do notebook, com o corpo inteiro na imagem.
- Na **primeira vez** o jogo baixa o modelo de rastreamento (precisa de internet).
  Depois disso carrega bem rápido.
- Roupas com cor diferente da parede ajudam a câmera a "enxergar" melhor.

---

## 🛠️ Detalhes técnicos (para quem tiver curiosidade)

- **Rastreamento corporal:** [MediaPipe Pose Landmarker](https://developers.google.com/mediapipe)
  (modelo *lite*, roda no navegador via WebAssembly/GPU).
- **Renderização:** Canvas 2D puro (caverna, esmeraldas, carrinho, partículas, HUD).
- **Áudio:** Web Audio API (efeitos sonoros gerados na hora, sem arquivos).
- **Sem dependências novas:** é um único HTML autocontido em `public/noahworld.html`.
- **Privacidade:** tudo roda **localmente no navegador**. Nenhuma imagem ou vídeo é
  enviado para a internet — as fotos ficam só no seu computador.

### Ajustes rápidos
No início do `<script>` do arquivo há um objeto `CFG` com valores fáceis de mexer:
`missLimit` (quantas esmeraldas até frear), `baseSpeed`/`speedGain`/`maxSpeed`
(velocidades), `collectRadius` (tamanho da "mãozinha" que pega), `dwellTime` (tempo
para selecionar segurando o gesto), `photoCount` (quantas fotos tirar), etc.

Divirtam-se! 💚
