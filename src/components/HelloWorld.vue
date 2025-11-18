<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  props: {
    msg: {
      type: String,
      required: true
    }
  },
  data() {
    return {
      timerId:-1  as number,
     currentTextIndex: 0,
      text: '' as string,
      greetingTexts: [
        'Добро пожаловать!',
        'Проходите!',
        'Только вас и ждем!',
        'Рады вас видеть!'
      ] as string[]
    }
  },
  mounted() {
  this.text = this.greetingTexts[0] ?? '';
this.timerId = setTimeout(this.changeText, 2000);
},
  unmounted() {
    clearTimeout(this.timerId);
  },
  methods: {
    changeText() {
      clearTimeout(this.timerId);
      this.currentTextIndex++;
      if (this.currentTextIndex == this.greetingTexts.length) this.currentTextIndex = 0;
      const nextGreeting = this.greetingTexts[this.currentTextIndex] ?? '';
      this.text = nextGreeting;
      this.timerId = setTimeout(this.changeText, 2000);
      }
    }
  })

</script>


<template>
  <div class="greetings">
    <h1 class="green" @click="changeText">{{ msg }}</h1>
    <h3>
      {{ timerId }}
      {{ text }}
    </h3>
  </div>
</template>

<style scoped>
h1 {
  font-weight: 500;
  font-size: 2.6rem;
  position: relative;
  top: -10px;
}

h3 {
  font-size: 1.2rem;
}

.greetings h1,
.greetings h3 {
  text-align: center;
}

@media (min-width: 1024px) {
  .greetings h1,
  .greetings h3 {
    text-align: left;
  }
}
</style>
