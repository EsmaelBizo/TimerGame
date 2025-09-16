<template>
    <div class="container" @click.self="Cheat">
        <div class="block" @click="stopTimer" v-if="showBlock">
            <p>Click Me!</p>
        </div>
    </div>
</template>


<script>
export default {
    props: ['delay'],

    data() {
        return {
            showBlock: false,
            startTime: null,
            endTime: null,
            timer: null,
            timeRes: 0
        }
    },

    mounted() {
        setTimeout(() => {
            this.showBlock = true;
            this.startTimer();
        }, this.delay);
    },

    methods: {
        startTimer() {
            this.startTime = performance.now();
        },

        stopTimer() {
            this.endTime = performance.now();
            this.timer = Math.round(this.endTime - this.startTime);
            this.$emit('stopped', this.timer);
        },

        Cheat() {
            this.$emit('stopped', 'Cheaaaaaat');
        }
    }
}
</script>

<style scoped>
.block {
    width: 100%;
    height: 100%;
    background-color: crimson;
    color: white;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 2em;
    cursor: pointer;
    border-radius: 10px;
}

.container {
    background-color: transparent;
    width: 400px;
    height: 200px;
}
</style>