<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Robô Negando com Pausa</title>
<style>
body {
  background: #f0f8ff;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}

/* Cabeça do robô */
.robo {
  width: 60vw;
  height: 70vh;
  background: #cc0000;
  border-radius: 200px;
  position: relative;
  box-shadow: 0 8px 25px rgba(0,0,0,0.3);
  transform-origin: center top;
  transition: transform 0.2s;
}

/* Olhos */
.olho {
  width: 22vh;
  height: 22vh;
  background: #ff9999;
  border-radius: 50%;
  position: absolute;
  top: 23%;
  transition: height 0.2s, transform 0.2s;
}

.olho.esq { left: 17%; }
.olho.dir { right: 17%; }

/* Boca triste */
.boca {
  width: 160px;
  height: 80px;
  position: absolute;
  bottom: 18%;
  left: 50%;
  transform: translateX(-50%);
}

.boca::after {
  content: '';
  display: block;
  width: 100%;
  height: 100%;
  border-top: 8px solid #ff9999;
  border-radius: 120px 120px 0 0;
}
</style>
</head>
<body>
<div class="robo" id="robo">
  <div class="olho esq" id="olhoEsq"></div>
  <div class="olho dir" id="olhoDir"></div>
  <div class="boca"></div>
</div>

<script>
const robo = document.getElementById('robo');
const olhoEsq = document.getElementById('olhoEsq');
const olhoDir = document.getElementById('olhoDir');

let esquerda = true;
const duracaoMovimento = 150; // rápido
const pausa = 600; // pausa entre os ciclos

function negarComPausa() {
  // Fecha olhos e olha pra baixo
  olhoEsq.style.height = '5px';
  olhoDir.style.height = '5px';
  olhoEsq.style.transform = 'translateY(10px)';
  olhoDir.style.transform = 'translateY(10px)';

  // Movimento rápido da cabeça
  robo.style.transform = esquerda ? 'rotate(-20deg)' : 'rotate(20deg)';
  esquerda = !esquerda;

  // Reabre os olhos no meio do movimento
  setTimeout(() => {
    olhoEsq.style.height = '22vh';
    olhoDir.style.height = '22vh';
    olhoEsq.style.transform = 'translateY(0)';
    olhoDir.style.transform = 'translateY(0)';
  }, duracaoMovimento / 2);

  // Volta à posição neutra
  setTimeout(() => {
    robo.style.transform = 'rotate(0deg)';
  }, duracaoMovimento);

  // Pausa antes do próximo ciclo
  setTimeout(negarComPausa, duracaoMovimento + pausa);
}

// Inicia após 1s
setTimeout(negarComPausa, 1000);
</script>
</body>
</html>
