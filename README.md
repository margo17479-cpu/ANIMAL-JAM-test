[index.html](https://github.com/user-attachments/files/36844203/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Тест на знание вещей в Animal Jam</title>
<meta property="og:title" content="Тест на знание вещей в Animal Jam">
<meta property="og:description" content="Выбери уровень сложности и проверь, насколько хорошо ты знаешь Джамаа!">
<style>
  * { box-sizing: border-box; font-family: 'Segoe UI', Roboto, Arial, sans-serif; }
  body {
    margin: 0; min-height: 100vh;
    background: radial-gradient(circle at 50% 30%, #1d3528 0%, #101e18 65%, #09110e 100%);
    color: #f8fafc; display: flex; justify-content: center; align-items: center;
    overflow-x: hidden; position: relative;
  }
  .side-animals {
    position: fixed; top: 0; bottom: 0; width: 320px;
    display: flex; flex-direction: column; justify-content: space-around; align-items: center;
    pointer-events: none; z-index: 1;
  }
  .side-left { left: 20px; }
  .side-right { right: 20px; }
  .animal-card {
    background: none; border: none; box-shadow: none; padding: 0;
    width: 260px; height: 260px;
    display: flex; justify-content: center; align-items: center;
    animation: floatSlow 4s ease-in-out infinite alternate;
  }
  .animal-card img { mix-blend-mode: lighten; }
  .animal-card:nth-child(2) { animation-delay: 1.5s; }
  @keyframes floatSlow {
    from { transform: translateY(-6px) rotate(-2deg); }
    to   { transform: translateY(6px) rotate(2deg); }
  }
  @media (max-width: 980px) { .side-animals { display: none; } }
  .container {
    position: relative; z-index: 5; width: 92%; max-width: 680px;
    background: rgba(20, 34, 28, 0.92); border: 3px solid #eab308;
    border-radius: 26px; padding: 36px 32px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.75), inset 0 0 25px rgba(234, 179, 8, 0.12);
    text-align: center;
  }
  h1 {
    font-size: 32px; margin: 0 0 14px; color: #fde047;
    text-shadow: 0 3px 0 #713f12, 0 6px 18px rgba(0,0,0,0.6);
    line-height: 1.25;
  }
  .subtitle { color: #bbf7d0; font-size: 16px; margin-bottom: 30px; }
  .menu-buttons { display: flex; flex-direction: column; gap: 16px; max-width: 360px; margin: 0 auto; }
  .btn {
    padding: 18px 26px; font-size: 20px; font-weight: 700; border: none; border-radius: 16px;
    cursor: pointer; transition: transform 0.15s, box-shadow 0.15s;
    text-transform: uppercase; letter-spacing: 0.5px;
  }
  .btn:hover { transform: translateY(-3px) scale(1.02); }
  .btn:active { transform: translateY(1px); }
  .btn-easy {
    background: linear-gradient(180deg, #4ade80 0%, #16a34a 100%);
    color: #052e16; box-shadow: 0 6px 0 #14532d, 0 12px 24px rgba(22, 163, 74, 0.4);
  }
  .btn-hard {
    background: linear-gradient(180deg, #c084fc 0%, #7e22ce 100%);
    color: #ffffff; box-shadow: 0 6px 0 #4c1d95, 0 12px 24px rgba(126, 34, 206, 0.45);
  }
  .hidden { display: none !important; }
  .quiz-header {
    display: flex; justify-content: space-between; align-items: center;
    margin-bottom: 18px; font-size: 15px; color: #fde047; font-weight: 600;
  }
  .progress-bar {
    width: 100%; height: 10px; background: #0f1c16; border-radius: 10px;
    overflow: hidden; margin-bottom: 24px; border: 1px solid #365314;
  }
  .progress-fill { height: 100%; width: 0%; background: linear-gradient(90deg, #facc15, #4ade80); transition: width 0.3s; }
  .question-text { font-size: 21px; font-weight: 700; margin-bottom: 24px; line-height: 1.4; color: #ffffff; }
  .options { display: flex; flex-direction: column; gap: 12px; }
  .option-btn {
    background: #1a2e25; border: 2px solid #3f6212; color: #ecfccb;
    padding: 15px 20px; border-radius: 14px; font-size: 17px; font-weight: 600;
    text-align: left; cursor: pointer; transition: all 0.15s;
  }
  .option-btn:hover { background: #274437; border-color: #facc15; transform: translateX(4px); }
  .option-btn.correct { background: #15803d; border-color: #86efac; color: #fff; }
  .option-btn.wrong { background: #991b1b; border-color: #fca5a5; color: #fff; }
  #santa-kitten {
    position: fixed; right: 18px; bottom: -250px; width: 175px; height: 185px;
    z-index: 40; cursor: pointer; transition: bottom 0.65s cubic-bezier(0.34, 1.56, 0.64, 1);
    filter: drop-shadow(0 10px 20px rgba(0,0,0,0.8));
  }
  #santa-kitten.show { bottom: 10px; }
  #santa-kitten:hover { transform: scale(1.07) rotate(-3deg); }
  #screamer-overlay {
    position: fixed; inset: 0; background: #000000; z-index: 9999;
    display: flex; justify-content: center; align-items: center;
    animation: shakeScreen 0.08s infinite;
  }
  #screamer-overlay img { width: 100vw; height: 100vh; object-fit: cover; }
  @keyframes shakeScreen {
    0%   { transform: translate(0, 0) scale(1.04); }
    25%  { transform: translate(-14px, 10px) scale(1.08); }
    50%  { transform: translate(14px, -12px) scale(1.05); }
    75%  { transform: translate(-10px, -10px) scale(1.09); }
    100% { transform: translate(12px, 14px) scale(1.04); }
  }
</style>
</head>
<body>

<div class="side-animals side-left">
  <div class="animal-card"><img src="animal1.jpg" alt="" style="width:100%;height:100%;object-fit:contain;" onerror="if(!this.dataset.t){this.dataset.t=1;this.src='animal1.png';}else{this.parentElement.style.display='none';}"></div>
  <div class="animal-card"><img src="animal2.jpg" alt="" style="width:100%;height:100%;object-fit:contain;" onerror="if(!this.dataset.t){this.dataset.t=1;this.src='animal2.png';}else{this.parentElement.style.display='none';}"></div>
</div>

<div class="side-animals side-right">
  <div class="animal-card"><img src="animal3.jpg" alt="" style="width:100%;height:100%;object-fit:contain;" onerror="if(!this.dataset.t){this.dataset.t=1;this.src='animal3.png';}else{this.parentElement.style.display='none';}"></div>
  <div class="animal-card"><img src="animal4.jpg" alt="" style="width:100%;height:100%;object-fit:contain;" onerror="if(!this.dataset.t){this.dataset.t=1;this.src='animal4.png';}else{this.parentElement.style.display='none';}"></div>
</div>

<div class="container">
  <div id="home-screen">
    <h1>Тест на знание вещей в Animal Jam</h1>
    <p class="subtitle">Выбери уровень сложности и проверь, насколько хорошо ты знаешь Джамаа!</p>
    <div class="menu-buttons">
      <button class="btn btn-easy" onclick="startQuiz('easy')">Лёгкий тест</button>
      <button class="btn btn-hard" onclick="startQuiz('hard')">Сложный тест</button>
    </div>
  </div>

  <div id="quiz-screen" class="hidden">
    <div class="quiz-header">
      <span id="mode-label">Лёгкий тест</span>
      <span id="q-counter">Вопрос 1 / 10</span>
    </div>
    <div class="progress-bar"><div class="progress-fill" id="progress-fill"></div></div>
    <div class="question-text" id="question-text"></div>
    <div class="options" id="options-box"></div>
  </div>

  <div id="result-screen" class="hidden">
    <h1 id="result-title">Результат</h1>
    <p class="subtitle" id="result-score" style="font-size: 22px; font-weight: bold; color: #fde047;"></p>
    <p class="subtitle" id="result-desc"></p>
    <div class="menu-buttons">
      <button class="btn btn-easy" onclick="goHome()">На главную</button>
    </div>
  </div>
</div>

<div id="santa-kitten" onclick="triggerScreamer()" title="Нажми на меня!">
  <img src="santa_cat.jpg" alt="" style="width:100%; height:100%; object-fit:contain;" onerror="if(!this.dataset.t){this.dataset.t=1;this.src='santa_cat.png';}">
</div>

<div id="screamer-overlay" class="hidden" onclick="closeScreamer()">
  <img id="screamer-img" src="" alt="" onerror="if(!this.dataset.t){this.dataset.t=1;this.src='screamer.png';}">
</div>
<audio id="screamer-audio" src="scream.mp3" preload="auto"></audio>

<script>
  const quizData = {
    easy: [
      { q: "1. Главная валюта?", opts: ["А) Сапфиры", "Б) Самоцветы", "В) Монеты желаний"], ans: 0 },
      { q: "2. Как зовут альфу волка?", opts: ["А) Наташа", "Б) Грилия", "В) Гилберт"], ans: 1 },
      { q: "3. Одно из божеств?", opts: ["А) Мирра", "Б) Волк", "В) Пек"], ans: 0 },
      { q: "4. Максимальное количество сапфиров?", opts: ["А) 5000", "Б) 67", "В) Бесконечно"], ans: 2 },
      { q: "5. Кто вам нравится больше?", opts: ["А) Песец", "Б) Лиса", "В) Панда"], ans: "any" },
      { q: "6. Сколько стоит подписка?", opts: ["А) 400", "Б) 350", "В) 600"], ans: 2 },
      { q: "7. Какая карта стоит под Коралловым каньоном?", opts: ["А) Пески", "Б) Чаща", "В) Джамаа"], ans: 0 },
      { q: "8. Средняя цена сапфировых зелий?", opts: ["А) 15", "Б) 69", "В) 35"], ans: 2 },
      { q: "9. Какого мифического питомца нет в игре?", opts: ["А) Единорог", "Б) Кирин", "В) Китайский дракон"], ans: 2 },
      { q: "10. У маскота компании...", opts: ["А) Один глаз", "Б) Пять глаз", "В) Два глаза"], ans: 0 }
    ],
    hard: [
      { q: "1. Как раньше официально называлась 3D-версия игры Animal Jam до глобального ребрендинга 2020 года?", opts: ["А) Animal Jam: Play Wild!", "Б) AJPW", "В) Dash Tag"], ans: 0 },
      { q: "2. Какая из этих вечеринок для одного вида животных реально существует в игре?", opts: ["А) Вечеринка только для коал", "Б) Вечеринка только для лемуров", "В) Вечеринка только для гиен"], ans: 1 },
      { q: "3. В каком году давали вещь за Ночь фантомов, которую нельзя переработать?", opts: ["А) 2017", "Б) 2020", "В) 2024"], ans: 1 },
      { q: "4. В каком году впервые стали добавлять домашних животных как игровых (кошки, собаки)?", opts: ["А) 2020", "Б) 2021", "В) 2017"], ans: 1 },
      { q: "5. Кто был в зимнем наборе 2026 года?", opts: ["А) Газель", "Б) Карибу", "В) Пикачу"], ans: 1 },
      { q: "6. В каком году была битва саблезубых тигров против лютоволков?", opts: ["А) 2018", "Б) 2017", "В) 2022"], ans: 0 },
      { q: "7. В каком году в центре Джамаа открывался «Магазин посадки», где продавались пакеты с семенами, из которых за несколько дней вырастали случайные деревья?", opts: ["А) 2018", "Б) 2020", "В) 2022"], ans: 1 },
      { q: "8. В какой мини-игре в мае 2020 года из-за бага неделю можно было выбить 100 сапфиров, мебель из брёвен, дерево семян и портал фантомов?", opts: ["А) Block Break", "Б) Gem Breaker", "В) Phantom Dodger"], ans: 1 },
      { q: "9. На кого нужно нажать в мини-игре Overflow прямо во время того, как вода течёт по каналам, чтобы получить бонусные самоцветы?", opts: ["А) На морскую звезду на замке", "Б) На краба в ведёрке", "В) На чайку в углу экрана"], ans: 1 }
    ]
  };

  let currentMode = 'easy';
  let currentIndex = 0;
  let score = 0;
  let locked = false;

  function startQuiz(mode) {
    currentMode = mode;
    currentIndex = 0;
    score = 0;
    document.getElementById('home-screen').classList.add('hidden');
    document.getElementById('result-screen').classList.add('hidden');
    document.getElementById('quiz-screen').classList.remove('hidden');
    document.getElementById('mode-label').textContent = mode === 'easy' ? 'Лёгкий тест' : 'Сложный тест';
    renderQuestion();
  }

  function renderQuestion() {
    locked = false;
    const list = quizData[currentMode];
    const item = list[currentIndex];
    document.getElementById('q-counter').textContent = `Вопрос ${currentIndex + 1} / ${list.length}`;
    document.getElementById('progress-fill').style.width = `${((currentIndex) / list.length) * 100}%`;
    document.getElementById('question-text').textContent = item.q;

    const kitten = document.getElementById('santa-kitten');
    if (currentMode === 'hard' && currentIndex === 2) {
      kitten.classList.add('show');
    } else {
      kitten.classList.remove('show');
    }

    const box = document.getElementById('options-box');
    box.innerHTML = '';
    item.opts.forEach((optText, idx) => {
      const btn = document.createElement('button');
      btn.className = 'option-btn';
      btn.textContent = optText;
      btn.onclick = () => selectAnswer(idx, btn);
      box.appendChild(btn);
    });
  }

  function selectAnswer(idx, btn) {
    if (locked) return;
    locked = true;
    const list = quizData[currentMode];
    const correctIdx = list[currentIndex].ans;
    const allBtns = document.querySelectorAll('.option-btn');

    if (correctIdx === "any" || idx === correctIdx) {
      btn.classList.add('correct');
      score++;
    } else {
      btn.classList.add('wrong');
      allBtns[correctIdx].classList.add('correct');
    }

    setTimeout(() => {
      currentIndex++;
      if (currentIndex < list.length) {
        renderQuestion();
      } else {
        showResult();
      }
    }, 950);
  }

  function showResult() {
    document.getElementById('santa-kitten').classList.remove('show');
    document.getElementById('quiz-screen').classList.add('hidden');
    document.getElementById('result-screen').classList.remove('hidden');
    const total = quizData[currentMode].length;
    document.getElementById('result-score').textContent = `Ты набрал ${score} из ${total} баллов!`;

    let desc = '';
    if (score === total) desc = 'Невероятно! Ты настоящий Олд и легенда Джамаа!';
    else if (score >= Math.ceil(total * 0.6)) desc = 'Отличный результат! Ты отлично ориентируешься в мире Animal Jam.';
    else desc = 'Неплохо для начала, но в Джамаа ещё много тайн — попробуй снова!';
    document.getElementById('result-desc').textContent = desc;
  }

  function goHome() {
    document.getElementById('santa-kitten').classList.remove('show');
    document.getElementById('result-screen').classList.add('hidden');
    document.getElementById('home-screen').classList.remove('hidden');
  }

  function triggerScreamer() {
    const img = document.getElementById('screamer-img');
    img.dataset.t = '';
    img.src = 'screamer.jpg';
    const overlay = document.getElementById('screamer-overlay');
    overlay.classList.remove('hidden');
    const audio = document.getElementById('screamer-audio');
    audio.volume = 1.0;
    audio.play().catch(() => playSynthScream());
  }

  function closeScreamer() {
    document.getElementById('screamer-overlay').classList.add('hidden');
    const audio = document.getElementById('screamer-audio');
    audio.pause();
    audio.currentTime = 0;
  }

  function playSynthScream() {
    try {
      const ctx = new (window.AudioContext || window.webkitAudioContext)();
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'sawtooth';
      osc.frequency.setValueAtTime(920, ctx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(140, ctx.currentTime + 1.2);
      gain.gain.setValueAtTime(0.8, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 1.3);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start();
      osc.stop(ctx.currentTime + 1.3);
    } catch (e) {}
  }
</script>
</body>
</html>
