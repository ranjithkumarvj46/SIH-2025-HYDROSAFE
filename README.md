<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MindEase - MVP</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: #f0f8ff;
      padding: 20px;
    }
    h1 {
      color: #2c3e50;
    }
    .emoji-btn {
      font-size: 2rem;
      margin: 10px;
      cursor: pointer;
      border: none;
      background: none;
    }
    .circle {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      background: #6bcdfd;
      margin: 20px auto;
      animation: breathe 6s infinite;
    }
    @keyframes breathe {
      0% { transform: scale(1); }
      25% { transform: scale(1.3); }
      50% { transform: scale(1.5); }
      75% { transform: scale(1.3); }
      100% { transform: scale(1); }
    }
    .tip, .timer, .final-msg {
      margin-top: 20px;
      font-size: 1.2rem;
      color: #34495e;
    }
    button.start-btn {
      background: #3498db;
      color: #fff;
      padding: 10px 20px;
      font-size: 1rem;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    .hidden {
      display: none;
    }
  </style>
</head>
<body>
  <h1>MindEase</h1>
  <p>Micro Stress Relief App</p>  <!-- Step 1: Mood Check-In -->  <div id="step1">
    <h2>Step 1: Mood Check-In</h2>
    <button class="emoji-btn" onclick="goToStep2()">😀</button>
    <button class="emoji-btn" onclick="goToStep2()">🙂</button>
    <button class="emoji-btn" onclick="goToStep2()">😐</button>
    <button class="emoji-btn" onclick="goToStep2()">🙁</button>
    <button class="emoji-btn" onclick="goToStep2()">😢</button>
  </div>  <!-- Step 2: Breathing Guide -->  <div id="step2" class="hidden">
    <h2>Step 2: 60-sec Breathing</h2>
    <div class="circle"></div>
    <p>Breathe In... Hold... Breathe Out</p>
    <p class="timer" id="timer">60</p>
  </div>  <!-- Step 3: Wellness Tip -->  <div id="step3" class="hidden">
    <h2>Step 3: Wellness Tip</h2>
    <p class="tip" id="tip"></p>
    <button class="start-btn" onclick="goToStep4()">Continue</button>
  </div>  <!-- Final Step: Closing Message -->  <div id="step4" class="hidden">
    <h2 class="final-msg">✨ Have a great day! ✨</h2>
    <p>You’re recharged and energized 💪</p>
  </div>  <script>
    const tips = [
      "Drink a glass of water",
      "Take a 1-min stretch",
      "Close your eyes and relax",
      "Walk for 2 minutes",
      "Try the 4-7-8 breathing"
    ];

    function goToStep2() {
      document.getElementById('step1').classList.add('hidden');
      document.getElementById('step2').classList.remove('hidden');
      startTimer();
    }

    function startTimer() {
      let timeLeft = 60;
      const timerDisplay = document.getElementById('timer');
      const countdown = setInterval(() => {
        timeLeft--;
        timerDisplay.textContent = timeLeft;
        if (timeLeft <= 0) {
          clearInterval(countdown);
          goToStep3();
        }
      }, 1000);
    }

    function goToStep3() {
      document.getElementById('step2').classList.add('hidden');
      document.getElementById('step3').classList.remove('hidden');
      const tip = tips[Math.floor(Math.random() * tips.length)];
      document.getElementById('tip').innerText = tip;
    }

    function goToStep4() {
      document.getElementById('step3').classList.add('hidden');
      document.getElementById('step4').classList.remove('hidden');
    }
  </script></body>
</html>
