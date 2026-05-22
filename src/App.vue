
<template>
  <div class="game">

    <!-- START SCREEN -->
    <div v-if="!started" class="start-screen">
      <h1>🚗 Car Racing Game</h1>
      <button @click="startGame">Start Game</button>
    </div>

    <!-- GAME -->
    <template v-else>

      <!-- ROAD LINES -->
      <div
        class="road-line"
        v-for="(line, index) in lines"
        :key="index"
        :style="{ top: line + 'px' }"
      ></div>

      <!-- PLAYER CAR -->
      <div
        class="car"
        :style="{ left: playerLeft + 'px' }"
      ></div>

      <!-- ENEMY CAR -->
      <div
        class="enemy"
        :style="{
          top: enemyTop + 'px',
          left: enemyLeft + 'px'
        }"
      ></div>

      <!-- SCORE -->
      <h1 class="score">Score: {{ score }}</h1>

      <!-- GAME OVER -->
      <div class="game-over" v-if="gameOver">
        <h1>💥 GAME OVER</h1>
        <button @click="restartGame">Restart</button>
      </div>

    </template>

  </div>
</template>

<script setup>

import { ref, onMounted, onUnmounted } from 'vue'

/* =========================
   GAME STATE
========================= */

const started = ref(false)

const playerLeft = ref(175)

const enemyTop = ref(-100)
const enemyLeft = ref(100)

const score = ref(0)

const gameOver = ref(false)

const lines = ref([-120, 150, 420])

/* =========================
   ONLINE SOUNDS
========================= */

const engine = new Audio(
  'https://www.soundjay.com/transportation/car-start-1.mp3'
)

const crash = new Audio(
  'https://www.soundjay.com/mechanical/car-crash-1.mp3'
)

const music = new Audio(
  'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3'
)

engine.loop = true
music.loop = true

engine.volume = 0.3
music.volume = 0.2
crash.volume = 1

/* =========================
   START GAME
========================= */

function startGame(){

  started.value = true

  engine.play()
  music.play()

  gameLoop()
}

/* =========================
   MOVE PLAYER
========================= */

function moveCar(event){

  if(gameOver.value) return

  // MOVE LEFT
  if(event.key === 'ArrowLeft' && playerLeft.value > 0){
    playerLeft.value -= 25
  }

  // MOVE RIGHT
  if(event.key === 'ArrowRight' && playerLeft.value < 350){
    playerLeft.value += 25
  }
}

/* =========================
   MOVE ROAD LINES
========================= */

function moveLines(){

  lines.value = lines.value.map(line => {

    line += 5

    if(line > window.innerHeight){
      line = -120
    }

    return line
  })
}

/* =========================
   CRASH DETECTION
========================= */

function detectCrash(){

  const playerRight = playerLeft.value + 50
  const playerBottom = window.innerHeight - 20
  const playerTop = playerBottom - 100

  const enemyRight = enemyLeft.value + 50
  const enemyBottom = enemyTop.value + 100

  if(
    playerLeft.value < enemyRight &&
    playerRight > enemyLeft.value &&
    playerTop < enemyBottom &&
    playerBottom > enemyTop.value
  ){

    // PLAY CRASH SOUND
    crash.currentTime = 0
    crash.play()

    // STOP OTHER SOUNDS
    engine.pause()
    music.pause()

    gameOver.value = true
  }
}

/* =========================
   GAME LOOP
========================= */

function gameLoop(){

  if(gameOver.value) return

  enemyTop.value += 5

  moveLines()

  // RESET ENEMY
  if(enemyTop.value > window.innerHeight){

    enemyTop.value = -100

    enemyLeft.value = Math.floor(Math.random() * 300)

    score.value++
  }

  detectCrash()

  requestAnimationFrame(gameLoop)
}

/* =========================
   RESTART GAME
========================= */

function restartGame(){

  playerLeft.value = 175

  enemyTop.value = -100
  enemyLeft.value = 100

  score.value = 0

  gameOver.value = false

  // RESTART SOUNDS
  engine.currentTime = 0
  music.currentTime = 0

  engine.play()
  music.play()

  gameLoop()
}

/* =========================
   LIFECYCLE
========================= */

onMounted(() => {

  window.addEventListener('keydown', moveCar)
})

onUnmounted(() => {

  window.removeEventListener('keydown', moveCar)

  engine.pause()
  music.pause()
})

</script>

<style>

body{
  margin:0;
  overflow:hidden;
  background:black;
}

/* GAME AREA */

.game{
  width:400px;
  height:100vh;
  background:#444;
  margin:auto;
  position:relative;
  overflow:hidden;
  border-left:5px solid yellow;
  border-right:5px solid yellow;
}

/* START SCREEN */

.start-screen{
  position:absolute;
  width:100%;
  height:100%;
  background:black;
  color:white;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  z-index:10;
}

/* ROAD LINES */

.road-line{
  width:10px;
  height:100px;
  background:white;
  position:absolute;
  left:195px;
}

/* PLAYER CAR */

.car{
  width:50px;
  height:100px;
  background:red;
  position:absolute;
  bottom:20px;
  border-radius:10px;
  transition:0.1s;
}

/* ENEMY CAR */

.enemy{
  width:50px;
  height:100px;
  background:orange;
  position:absolute;
  border-radius:10px;
}

/* SCORE */

.score{
  color:white;
  position:absolute;
  top:10px;
  left:10px;
  font-size:28px;
}

/* GAME OVER */

.game-over{
  position:absolute;
  top:40%;
  left:50%;
  transform:translate(-50%, -50%);
  color:white;
  text-align:center;
}

/* BUTTON */

button{
  padding:10px 20px;
  font-size:18px;
  cursor:pointer;
  border:none;
  border-radius:10px;
}

button:hover{
  background:yellow;
}

</style>