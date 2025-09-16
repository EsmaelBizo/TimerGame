<script>

export default {
    props: ['result'],

    data() {
        return {
            rank: null,
        }
    },

mounted() {
if (typeof this.result === 'string') {
    this.rank = 'Cheater!!'
} else if (this.result < 200) {
    this.rank = 'Lightning Reflex'
} else if (this.result < 300) {
    this.rank = 'Ninja Touch'
} else if (this.result < 400) {
    this.rank = 'Rapid Reflex'
} else if (this.result < 500) {
    this.rank = 'Average Human'
} else if (this.result < 700) {
    this.rank = 'Slowpoke'
} else if (this.result < 1000) {
    this.rank = 'Grandpa Hands'
} else {
    this.rank = 'Snail Speed'
}
},
}
</script>



<template>
    <p class="rnk">{{this.rank}}</p>
    <p>The Result Is: {{ result }}</p>
</template>



<style scoped>
    p {
        margin: 0;
        font-size: 1.4em;
    }

    .rnk {
        color: crimson;
        font-weight: bold;
    }
</style>