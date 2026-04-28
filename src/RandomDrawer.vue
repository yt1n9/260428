<script setup>
import { ref, computed } from 'vue';

const inputNames = ref("學生A, 學生B, 學生C, 學生D, 學生E");
const studentList = computed(() => inputNames.value.split(/[,，\n]/).map(s => s.trim()).filter(s => s));
const activePool = ref([]);
const result = ref('');
const isRolling = ref(false);
const excludeWinner = ref(true);

// 初始化名單
activePool.value = [...studentList.value];

const startDraw = () => {
  if (activePool.value.length === 0) {
    activePool.value = [...studentList.value];
  }
  
  isRolling.value = true;
  let iterations = 0;
  const maxIterations = 15;
  const interval = setInterval(() => {
    result.value = activePool.value[Math.floor(Math.random() * activePool.value.length)];
    iterations++;
    if (iterations > maxIterations) {
      clearInterval(interval);
      isRolling.value = false;
      if (excludeWinner.value) {
        activePool.value = activePool.value.filter(s => s !== result.value);
      }
    }
  }, 100);
};

const resetPool = () => {
  activePool.value = [...studentList.value];
  result.value = '';
};
</script>

<template>
  <div class="w-full">
    <div class="grid grid-cols-1 lg:grid-cols-5 gap-10">
      <div class="lg:col-span-2 space-y-6">
        <label class="block text-4xl font-black text-rose-500 uppercase tracking-widest flex items-center mb-4">🐱 點名冊</label>
        <textarea 
          v-model="inputNames" 
          placeholder="請輸入姓名..."
          class="w-full h-[500px] border-4 border-rose-200 rounded-[3rem] p-10 focus:ring-8 focus:ring-rose-100 focus:border-rose-400 outline-none transition-all resize-none text-slate-600 text-4xl font-black shadow-inner bg-white/50"
        ></textarea>
        <div class="flex flex-col space-y-4">
          <label class="flex items-center cursor-pointer">
            <input type="checkbox" v-model="excludeWinner" class="w-12 h-12 rounded-xl border-rose-300 text-rose-500 focus:ring-rose-400 mr-6"> 
            <span class="text-rose-500 font-black text-4xl">中獎後排除</span>
          </label>
          <button @click="resetPool" class="text-3xl font-black text-rose-300 hover:text-rose-500 underline text-left mt-2 btn-paw">🔄 重置名單</button>
        </div>
      </div>

      <div class="lg:col-span-3 flex flex-col items-center justify-center bg-[#FAF3ED] rounded-[5rem] p-16 border-8 border-dashed border-white shadow-2xl relative overflow-hidden">
        <div class="absolute top-4 right-6 text-6xl opacity-20">🐾</div>
        <div class="text-3xl font-black text-rose-500 mb-10 bg-white px-10 py-4 rounded-full shadow-lg border-2 border-rose-200">剩餘人數: {{ activePool.length }} / {{ studentList.length }}</div>
        <div class="min-h-[400px] flex items-center justify-center">
          <h2 v-if="result" :class="['text-[14rem] font-black transition-all leading-none', isRolling ? 'scale-90 opacity-20 blur-2xl' : 'text-rose-600 scale-110 drop-shadow-2xl']">
            <span class="block text-center">{{ result }}</span>
            <span v-if="!isRolling" class="block text-5xl text-center mt-8 text-rose-300 tracking-widest">✨ 獲選者 ✨</span>
          </h2>
          <h2 v-else class="text-[8rem] font-black text-rose-200 tracking-widest animate-pulse">🐶 GO!</h2>
        </div>
        <button 
          @click="startDraw" 
          :disabled="isRolling || activePool.length === 0"
          class="mt-16 w-full max-w-xl py-12 bg-rose-500 text-white rounded-[4rem] text-6xl font-black hover:bg-rose-600 disabled:bg-slate-300 shadow-2xl shadow-rose-300 transition-all active:scale-90 border-b-[12px] border-rose-700 btn-paw"
        >
          {{ isRolling ? '🐾 搜索中...' : '🐱 點名!' }}
        </button>
      </div>
    </div>
  </div>
</template>