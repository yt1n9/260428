<script setup>
import { ref, onMounted } from 'vue';

const questions = ref([
  {
    id: 1,
    type: 'single',
    text: 'Vue.js 的作者是誰？',
    options: ['Evan You', 'Mark Zuckerberg', 'Linus Torvalds'],
    answer: 0,
    explanation: '尤雨溪 (Evan You) 是 Vue.js 的創始人。'
  },
  {
    id: 2,
    type: 'boolean',
    text: 'Vue 3 的 Composition API 必須在 setup 中使用。',
    options: ['正確', '錯誤'],
    answer: 0,
    explanation: '雖然可以不用，但 setup 是 Composition API 的核心入口。'
  },
  {
    id: 3,
    type: 'multiple',
    text: '以下哪些是 Vue 的核心功能？ (複選)',
    options: ['虛擬 DOM', '雙向綁定', '直接操作硬體', '組件化開發'],
    answer: [0, 1, 3],
    explanation: 'Vue 主要負責 UI 層級的開發，不直接操作底層硬體。'
  }
]);

const shuffledQuestions = ref([]);
const userAnswers = ref({});
const submitted = ref(false);
const score = ref(0);

// 隨機排序演算法 (Fisher-Yates)
const shuffleQuestions = () => {
  const arr = [...questions.value];
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  shuffledQuestions.value = arr;
};

// 初始化
onMounted(() => {
  shuffleQuestions();
  userAnswers.value = shuffledQuestions.value.reduce((acc, q) => {
    acc[q.id] = q.type === 'multiple' ? [] : null;
    return acc;
  }, {});
});

const submitExam = () => {
  let correctCount = 0;
  shuffledQuestions.value.forEach(q => {
    const userAns = userAnswers.value[q.id];
    if (q.type === 'multiple') {
      const isMatch = Array.isArray(userAns) && 
                      userAns.length === q.answer.length && 
                      userAns.every(v => q.answer.includes(v));
      if (isMatch) correctCount++;
    } else {
      if (userAns === q.answer) correctCount++;
    }
  });
  score.value = Math.round((correctCount / shuffledQuestions.value.length) * 100);
  submitted.value = true;
};

// 將邏輯移入 setup 以便訪問資料
const isCorrect = (q) => {
  const userAns = userAnswers.value[q.id];
  if (q.type === 'multiple') {
    return JSON.stringify(userAns?.sort()) === JSON.stringify(q.answer.sort());
  }
  return userAns === q.answer;
};

const formatAnswer = (q) => {
  if (Array.isArray(q.answer)) {
    return q.answer.map(i => q.options[i]).join(', ');
  }
  return q.options[q.answer];
};
</script>

<template>
  <div class="max-w-2xl mx-auto">
    <div v-if="!submitted" class="space-y-6">
      <div v-for="(q, index) in shuffledQuestions" :key="q.id" class="p-12 border-8 border-rose-50 rounded-[3.5rem] shadow-2xl bg-[#FAF3ED] hover:border-rose-100 transition-all relative">
        <div class="inline-block px-6 py-2 bg-rose-500 text-white text-xl font-black rounded-2xl mb-6 uppercase tracking-widest shadow-lg">
          {{ q.type === 'multiple' ? '複選題' : q.type === 'boolean' ? '是非題' : '單選題' }}
        </div>
        <p class="text-4xl font-black text-slate-800 mb-12 leading-snug">{{ index + 1 }}. {{ q.text }}</p>
        
        <!-- 單選/是非 -->
        <div v-if="q.type !== 'multiple'" class="grid grid-cols-1 gap-5">
          <label v-for="(opt, i) in q.options" :key="i" 
            :class="['flex items-center p-8 border-4 rounded-[2rem] cursor-pointer transition-all group', userAnswers[q.id] === i ? 'border-rose-400 bg-rose-50 scale-[1.02]' : 'border-rose-50 hover:bg-rose-50/30']">
            <input type="radio" :name="'q'+q.id" v-model="userAnswers[q.id]" :value="i" class="w-10 h-10 text-rose-500 border-rose-200 focus:ring-rose-400 mr-8">
            <span class="text-3xl font-black text-slate-700 group-hover:text-rose-500">{{ opt }}</span>
          </label>
        </div>

        <!-- 複選 -->
        <div v-else class="grid grid-cols-1 gap-5">
          <label v-for="(opt, i) in q.options" :key="i" 
            :class="['flex items-center p-6 border-4 rounded-3xl cursor-pointer transition-all group', userAnswers[q.id]?.includes(i) ? 'border-rose-400 bg-rose-50' : 'border-slate-50 hover:bg-rose-50/50']">
            <input type="checkbox" v-model="userAnswers[q.id]" :value="i" class="w-8 h-8 text-rose-500 border-rose-200 rounded-lg focus:ring-rose-400 mr-6">
            <span class="text-2xl font-bold text-slate-700 group-hover:text-rose-500">{{ opt }}</span>
          </label>
        </div>
      </div>
      
      <button @click="submitExam" class="w-full py-8 bg-rose-400 text-white rounded-[2rem] text-3xl font-black shadow-2xl shadow-rose-200 hover:bg-rose-500 transition-all active:scale-95 mt-10 btn-paw">完成並送出閱卷</button>
    </div>

    <!-- 結果顯示 -->
    <div v-else class="animate-in fade-in zoom-in duration-500">
      <div class="text-center mb-10">
        <div class="inline-flex items-center justify-center w-32 h-32 bg-rose-400 rounded-full text-white shadow-2xl shadow-rose-100 mb-4">
          <span class="text-5xl font-black">{{ score }}</span>
          <span class="text-sm font-bold ml-1">分</span>
      </div>
        <h2 class="text-3xl font-bold text-slate-800">測驗完成！</h2>
      </div>

      <div class="space-y-4">
        <div v-for="(q, index) in shuffledQuestions" :key="q.id" 
             class="p-6 border-l-8 rounded-2xl bg-white shadow-sm"
             :class="isCorrect(q) ? 'border-emerald-400 shadow-emerald-50' : 'border-rose-400 shadow-rose-50'">
          <div class="flex justify-between items-start mb-2">
            <p class="text-xl font-black text-slate-800">{{ index + 1 }}. {{ q.text }}</p>
            <span v-if="isCorrect(q)" class="text-emerald-500 font-black text-xl">✓ CORRECT</span>
            <span v-else class="text-rose-500 font-black text-xl">✗ WRONG</span>
          </div>
          <div class="text-lg mb-3">
            <span class="text-slate-400 mr-2 font-bold">正確答案:</span>
            <span class="font-black text-emerald-600 bg-emerald-50 px-3 py-1 rounded">{{ formatAnswer(q) }}</span>
          </div>
          <div class="text-lg text-slate-500 bg-slate-50 p-4 rounded-xl italic">
            💡 解析：{{ q.explanation }}
          </div>
        </div>
      </div>
      <button @click="submitted = false; shuffleQuestions()" 
              class="mt-10 w-full py-4 border-2 border-slate-200 text-slate-500 font-bold rounded-2xl hover:bg-slate-50 transition-all">重新測驗</button>
    </div>
  </div>
</template>