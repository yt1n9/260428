<script setup>
import { ref } from 'vue';

const isActive = ref(false);
const question = ref('大家對於剛才的觀念理解程度如何？');
const options = ref([
  { text: '完全明白', count: 12 },
  { text: '還需要練習', count: 8 },
  { text: '不太清楚', count: 3 }
]);

const totalVotes = ref(23);

const startSession = () => {
  isActive.value = true;
};

const resetSession = () => {
  isActive.value = false;
  options.value.forEach(o => o.count = 0);
  totalVotes.value = 0;
};

// 模擬即時投票增加
const mockVote = (index) => {
  options.value[index].count++;
  totalVotes.value++;
};
</script>

<template>
  <div class="max-w-2xl mx-auto text-center">
    <div v-if="!isActive" class="p-14 bg-[#FAF3ED] border-4 border-dashed border-rose-200 rounded-[3rem]">
      <div class="mb-6">
        <label class="block text-xl font-black text-rose-300 mb-4 uppercase tracking-[0.2em]">發起即時問答</label>
        <input v-model="question" class="w-full text-4xl font-black text-center bg-transparent border-b-8 border-rose-200 focus:border-rose-400 outline-none pb-6 text-slate-700 transition-colors">
      </div>
      
      <div class="space-y-6 mb-12 text-left">
        <div v-for="(opt, i) in options" :key="i" class="flex items-center space-x-3">
          <span class="w-10 h-10 flex items-center justify-center bg-rose-400 text-white rounded-full text-lg font-black shadow-sm">{{ i+1 }}</span>
          <input v-model="opt.text" class="flex-1 p-5 bg-white/50 border-2 border-rose-100 rounded-2xl focus:ring-8 focus:ring-rose-50 outline-none font-black text-2xl shadow-sm">
        </div>
      </div>

      <button @click="startSession" class="px-16 py-7 bg-rose-400 text-white rounded-3xl text-3xl font-black shadow-2xl shadow-rose-100 hover:scale-110 transition-transform active:scale-95 btn-paw">
        開始即時投票
      </button>
    </div>

    <div v-else class="space-y-8 animate-in slide-in-from-bottom-4 duration-500">
      <div class="bg-rose-400 p-8 rounded-3xl text-white shadow-2xl shadow-rose-100">
        <h2 class="text-3xl font-black mb-2">{{ question }}</h2>
        <p class="text-rose-100 font-medium">即時反饋中... 當前總票數：{{ totalVotes }}</p>
      </div>

      <div class="space-y-6">
        <div v-for="(opt, i) in options" :key="i" @click="mockVote(i)" class="group cursor-pointer">
          <div class="flex justify-between items-end mb-2 px-2">
            <span class="text-xl font-black text-slate-700">{{ opt.text }}</span>
            <span class="text-2xl font-black text-rose-500">{{ Math.round((opt.count / (totalVotes || 1)) * 100) }}%</span>
          </div>
          <div class="h-6 bg-rose-50 rounded-full overflow-hidden border border-rose-100 shadow-inner">
            <div class="h-full bg-rose-300 transition-all duration-1000 ease-out" 
                 :style="{ width: (opt.count / (totalVotes || 1)) * 100 + '%' }"></div>
          </div>
          <p class="text-right text-sm text-slate-400 mt-1 font-black">{{ opt.count }} 票</p>
        </div>
      </div>

      <div class="pt-6 flex justify-center space-x-4">
        <button @click="resetSession" class="px-6 py-2 text-slate-400 font-bold hover:text-rose-500">結束並清除</button>
        <div class="px-6 py-2 bg-rose-50 text-rose-400 rounded-full text-sm font-black animate-pulse">正在接收學生答案...</div>
      </div>
    </div>

    <div class="mt-12 p-6 bg-amber-50 rounded-2xl border border-amber-100 flex items-start space-x-4 text-left">
      <span class="text-2xl">💡</span>
      <div>
        <h4 class="font-bold text-amber-800">教學提示</h4>
        <p class="text-sm text-amber-700/80">在講解完複雜觀念後發起即時投票，可以迅速掌握全班的學習進度。點擊進度條可手動模擬投票結果。</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.animate-in {
  animation: fadeIn 0.5s ease-out;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>