<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Liara</title>

<style>
* {
  box-sizing: border-box;
  font-family: 'Georgia', serif;
  margin: 0;
  padding: 0;
}

body, html {
  height: 100%;
  background: black;
  color: #f5f5f5;
  overflow: hidden;
}

.section {
  display: none;
  height: 100vh;
  width: 100%;
  position: relative;
  text-align: center;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  display: flex;
  animation: fade 1s ease;
}

.section.active {
  display: flex;
}

h1 {
  font-size: 28px;
  margin-bottom: 20px;
}

p {
  font-size: 18px;
  line-height: 1.7;
}

button {
  margin-top: 30px;
  padding: 15px 34px;
  background: transparent;
  border: 2px solid #d4af37;
  color: #d4af37;
  font-size: 18px;
  border-radius: 30px;
  cursor: pointer;
}

button:hover {
  background: #d4af37;
  color: black;
}

.photo-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  filter: blur(4px);
  z-index: -1;
}

.text-overlay {
  background: rgba(0,0,0,0.55);
  padding: 25px;
  border-radius: 20px;
  max-width: 90%;
  margin: auto;
  opacity: 0;
  animation: fadein 1.2s forwards;
}

@keyframes fade {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes fadein {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes blink {
  0% { opacity: 0; transform: scale(0.8);}
  50% { opacity: 1; transform: scale(1.1);}
  100% { opacity: 0; transform: scale(0.8);}
}

.heart {
  font-size: 60px;
  margin-bottom: 20px;
  animation: blink 0.8s infinite;
}
</style>
</head>

<body>

<audio id="music" loop>
  <source src="musica.mp3" type="audio/mpeg">
</audio>

<!-- 1 -->
<div class="section active">
  <h1>Liara…</h1>
  <div class="text-overlay">
    <p>
      Eu pensei muito em como começar isso.<br><br>
      Porque algumas coisas<br>
      não cabem numa conversa qualquer.
    </p>
  </div>
  <button onclick="next()">Entrar</button>
</div>

<!-- 2 -->
<div class="section">
  <div class="text-overlay">
    <p>
      A gente se conheceu em 2019.<br><br>
      Não foi barulhento.<br>
      Não foi exagerado.<br><br>
      Mas foi suficiente<br>
      pra deixar marca.
    </p>
  </div>
  <button onclick="next()">Continuar</button>
</div>

<!-- 3 -->
<div class="section">
  <div class="text-overlay">
    <p>
      O tempo passou.<br>
      A vida seguiu.<br><br>
      E em 2025,<br>
      a gente se reencontrou.<br><br>
      Não foi como recomeçar.<br>
      Foi como continuar algo<br>
      que nunca tinha terminado de verdade.
    </p>
  </div>
  <button onclick="next()">Continuar</button>
</div>

<!-- 4 -->
<div class="section">
  <div class="text-overlay">
    <p>
      Desde então,<br>
      tudo flui.<br><br>
      A gente se entende.<br>
      Combina.<br>
      Tem a mesma vibe.<br><br>
      Parece que você encaixa em mim<br>
      de um jeito que ninguém nunca encaixou.
    </p>
  </div>
  <button onclick="next()">Continuar</button>
</div>

<!-- 5 FOTO CINEMATOGRÁFICA -->
<div class="section">
  <div class="photo-bg" style="background-image:url('foto.jpg')"></div>
  <div class="text-overlay">
    <p>
      Quando eu olho pra gente,<br>
      eu vejo isso aqui.<br><br>
      Um sentimento calmo.<br>
      Verdadeiro.<br>
      Cheio de intenção.
    </p>
  </div>
  <button onclick="next()">Continuar</button>
</div>

<!-- 6 -->
<div class="section">
  <div class="text-overlay">
    <p>
      E foi aí que eu entendi<br>
      que não era só carinho.<br>
      Nem só vontade.<br><br>
      Era escolha.<br>
      Era cuidado.<br>
      Era futuro.
    </p>
  </div>
  <button onclick="next()">Continuar</button>
</div>

<!-- 7 -->
<div class="section">
  <div class="text-overlay">
    <h1>Liara…</h1>
    <p>
      Eu quero dividir a vida com você.<br>
      Os dias simples.<br>
      Os dias difíceis.<br>
      Os planos e os improvisos.<br><br>
      Quero continuar essa história<br>
      do jeito mais bonito que eu sei.
    </p>
  </div>
  <button onclick="next()">Continuar</button>
</div>

<!-- 8 PEDIDO -->
<div class="section">
  <div class="text-overlay">
    <p>Então, do fundo do meu coração,</p>
    <h1>Ocê aceita se casar comigo?</h1>
  </div>
  <button onclick="yes()">❤️ SIM</button>
</div>

<!-- 9 RESPOSTA PÓS-SIM -->
<div class="section">
  <div class="text-overlay">
    <h1>💖</h1>
    <p>
      Eu já sabia que você responderia SIM,<br>
      até porque foi a única opção que eu deixei<br>
      e a única que você tem (brincadeira kkkkk).<br><br>
      Mas pode ter certeza que é o que eu mais quero<br>
      e o que eu mais tenho pensado nos últimos dias.<br><br>
      Eu te amo e quero ser tudo que você precisa.
    </p>
  </div>
</div>

<script>
let current = 0;
const sections = document.querySelectorAll('.section');

function next() {
  if (current === 0) {
    document.getElementById('music').play();
  }
  sections[current].classList.remove('active');
  current++;
  sections[current].classList.add('active');
}

function yes() {
  // Adiciona animação de corações piscando antes de mostrar a mensagem
  const heart = document.createElement('div');
  heart.classList.add('heart');
  heart.innerText = '💖💖💖';
  sections[current].appendChild(heart);

  setTimeout(() => {
    sections[current].classList.remove('active');
    current++;
    sections[current].classList.add('active');
  }, 1200);
}
</script>

</body>
</html>
