<script setup>
import { ref, onUnmounted } from 'vue';

const timeLeft = ref(300); // 預設 5 分鐘
const isRunning = ref(false);
let timerInterval = null;

const formatTime = (seconds) => {
  const m = Math.floor(seconds / 60);
  const s = seconds % 60;
  return `${m}:${s.toString().padStart(2, '0')}`;
};

const toggleTimer = () => {
  if (isRunning.value) {
    clearInterval(timerInterval);
  } else {
    timerInterval = setInterval(() => {
      if (timeLeft.value > 0) timeLeft.value--;
      else stopTimer();
    }, 1000);
  }
  isRunning.value = !isRunning.value;
};

const stopTimer = () => {
  clearInterval(timerInterval);
  isRunning.value = false;
};

const setTime = (sec) => {
  stopTimer();
  timeLeft.value = sec;
};

onUnmounted(() => stopTimer());
</script>

<template>
  <div class="flex flex-col items-center justify-center py-10">
    <div class="flex space-x-4 mb-12">
      <button v-for="t in [180, 300, 600]" :key="t" @click="setTime(t)" 
        class="px-14 py-7 bg-[#FAF3ED] border-8 border-rose-100 rounded-[3rem] font-black text-4xl text-rose-500 hover:bg-rose-50 transition-all shadow-2xl btn-paw">
        🐰 {{ t / 60 }} min
      </button>
    </div>

    <div class="relative flex items-center justify-center mb-24 scale-125">
      <div :class="['text-[260px] font-black leading-none tracking-tighter tabular-nums transition-all drop-shadow-[0_20px_20px_rgba(244,63,94,0.3)]', timeLeft < 60 ? 'text-rose-600 animate-pulse' : 'text-rose-500']">
        {{ formatTime(timeLeft) }}
      </div>
      <div class="absolute w-[40rem] h-[40rem] border-[50px] border-rose-100 rounded-full -z-10 shadow-inner bg-white/30"></div>
      <div class="absolute -bottom-16 text-8xl">🐰 💨</div>
    </div>

    <div class="flex space-x-4">
      <button @click="toggleTimer" :class="['w-[40rem] py-12 rounded-[4rem] text-6xl font-black shadow-[0_25px_50px_-12px_rgba(244,63,94,0.5)] transition-all active:scale-90 text-white border-b-[16px] btn-paw', 
        isRunning ? 'bg-rose-500 hover:bg-rose-600 border-rose-800' : 'bg-rose-600 hover:bg-rose-700 border-rose-900']">
        {{ isRunning ? '暫停計時 🛑' : '開始跑跑 🥕' }}
      </button>
    </div>
  </div>
</template>