<!DOCTYPE html><html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ucapan untuk Kamu 🌸</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: linear-gradient(135deg, #fce4ec, #f8bbd0);
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      overflow: hidden;
    }.envelope {
  width: 300px;
  height: 200px;
  background: #fff;
  position: relative;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(0,0,0,0.2);
  border-radius: 8px;
  overflow: hidden;
  transition: transform 0.3s ease;
}

.envelope:hover {
  transform: scale(1.05);
}

.flap {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: #f48fb1;
  clip-path: polygon(0 0, 50% 50%, 100% 0);
  transition: transform 0.6s ease;
  transform-origin: top;
}

.letter {
  position: absolute;
  top: 100%;
  left: 0;
  width: 100%;
  height: 100%;
  background: #fffafc;
  padding: 20px;
  box-sizing: border-box;
  text-align: center;
  font-size: 14px;
  line-height: 1.6;
  color: #444;
  transition: top 0.6s ease;
}

.envelope.open .flap {
  transform: rotateX(180deg);
}

.envelope.open .letter {
  top: 0;
}

.flowers {
  position: absolute;
  font-size: 28px;
  animation: float 3s ease-in-out infinite;
}

.flowers:nth-child(1) { top: 10%; left: 20%; animation-delay: 0s; }
.flowers:nth-child(2) { top: 20%; right: 25%; animation-delay: 1s; }
.flowers:nth-child(3) { bottom: 15%; left: 15%; animation-delay: 2s; }
.flowers:nth-child(4) { bottom: 20%; right: 20%; animation-delay: 1.5s; }

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-15px); }
}

  </style>
</head>
<body>
  <div class="flowers">🌸</div>
  <div class="flowers">🌹</div>
  <div class="flowers">🌼</div>
  <div class="flowers">🌺</div>  <div class="envelope" onclick="this.classList.toggle('open')">
    <div class="flap"></div>
    <div class="letter">
      <p>haloo sayangg wkwkwk lebayyy bangett yaa pakaii web segalaa wkwkwk,<br>
      tapi aku mauu ngomong ini 💌</p>
      <p>sudah lamaa kitaa kenal, udahh lebii dari setahun kitaa kenal<br>
      udahh banyak waktu kitaa habisin bareng 🫶</p>
      <p>aku pun ngga bisaa bohong soal perasaan aku ke kamu,<br>
      jujur aku sekarang senenggg, bersyukur bangett bisa sama kamu,<br>
      bisaa nemenin kamu 🌷</p>
      <p>dan satu hal lagi, terimakasih kasi kesempatan buatt akuu,<br>
      aku ngga akan ngecewain kamu ❤️</p>
    </div>
  </div>
</body>
</html>
