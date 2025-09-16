<script>
import Block from './components/Block.vue'
import Result from './components/Result.vue'

export default {
  name: 'app',

  components: {
    Block,
    Result,
  },

  data() {
    return {
      delay: null,
      isPlaying: false,
      isFirstPlay: true,
      result: null,
      showResult: false,
      bestScore: localStorage.getItem('bestScore') || 'N/A',
    }
  },

  methods: {
    start() {
      this.delay = 2000 + Math.random() * 5000;
      this.isPlaying = true;
      this.showResult = false;
    },
    
    endGame(time) {
      this.isPlaying = false;
      this.result = time;
      this.showResult = true;
      this.updateBestScore(time);
      this.isFirstPlay = false;
    },

    updateBestScore(newScore) {
      if (this.bestScore === 'N/A' || newScore < this.bestScore) {
        this.bestScore = newScore;
        localStorage.setItem('bestScore', newScore);
      }
    }
  }
}
</script>

<template>
  <div>
    <h1>Reaction Timer Game</h1>
    <Block v-if="isPlaying" :delay="delay" @stopped="endGame"/>
    <Result v-if="showResult" :result="result"/>
    <p class="bstScr">High Score: <span>{{ this.bestScore }}</span></p>
    <button v-if="isFirstPlay" @click="start" :disabled="isPlaying">Play</button>
    <button v-else @click="start" :disabled="isPlaying">Play Again</button>
  </div>
</template>

<style scoped>
  div {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 40px;
  }

  button {
    cursor: pointer;
    font-size: large;
    background-color: crimson;
    color: white;
    padding: 5px 10px;
    border-radius: 10px;
    border: none;
  }

  button[disabled] {
    opacity: 0.2;
    cursor: not-allowed;
  }

  h1 {
    padding: 0;
    margin: 0;
  }

  .bstScr {
    position: fixed;
    left: 10px;
    top: 10px;
    margin: 0;
    font-size: 1.4em;
  }

  .bstScr span {
    font-weight: bold;
    color: rgb(0, 167, 69);
  }
</style>