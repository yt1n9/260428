<script setup>
import { ref, computed } from 'vue';

const groups = ref([
  { id: 1, name: '🐻 熊熊組', score: 0 },
  { id: 2, name: '🐰 兔兔組', score: 0 },
  { id: 3, name: '🦊 狐狸組', score: 0 },
]);

const sortedGroups = computed(() => [...groups.value].sort((a, b) => b.score - a.score));

const addGroup = () => {
  groups.value.push({ id: Date.now(), name: `新小組 ${groups.value.length + 1}`, score: 0 });
};

const adjust = (group, amount) => group.score += amount;
</script>

<template>
  <div>
    <div class="flex justify-between items-center mb-8">
      <h2 class="text-7xl font-black text-rose-500 tracking-tighter drop-shadow-sm">🏆 森林榜</h2>
      <button @click="addGroup" class="px-12 py-7 bg-pink-500 text-white rounded-[2.5rem] font-black text-4xl shadow-2xl shadow-pink-200 hover:bg-pink-600 active:scale-95 transition-all border-b-[10px] border-pink-700 btn-paw">+ 新增組別</button>
    </div>

    <div class="space-y-10">
      <TransitionGroup name="list">
        <div v-for="(group, index) in sortedGroups" :key="group.id" 
          class="flex items-center justify-between p-12 bg-[#FAF3ED] border-[10px] rounded-[4rem] transition-all duration-700 shadow-2xl"
          :class="index === 0 ? 'border-amber-400 bg-amber-50 scale-[1.03] z-10' : 'border-white'">
          
          <div class="flex items-center space-x-6">
            <div class="w-24 h-24 flex items-center justify-center rounded-[2rem] font-black text-6xl shadow-lg"
                 :class="index === 0 ? 'bg-amber-400 text-white animate-bounce' : 'bg-rose-200 text-rose-500'">
              {{ index + 1 }}
            </div>
            <input v-model="group.name" class="bg-transparent font-black text-5xl text-slate-700 focus:outline-none w-[500px] border-b-8 border-transparent focus:border-rose-500 transition-all">
          </div>

          <div class="flex items-center space-x-14">
            <div class="text-[10rem] font-black text-rose-600 w-48 text-right drop-shadow-md tabular-nums">{{ group.score }}</div>
            <div class="flex flex-col space-y-3">
              <button @click="adjust(group, 5)" class="w-24 h-24 rounded-[2rem] bg-rose-500 text-white font-black text-5xl hover:bg-rose-600 shadow-xl btn-paw">+5</button>
              <div class="flex space-x-3">
                <button @click="adjust(group, -1)" class="w-12 h-12 rounded-2xl border-4 border-rose-200 text-rose-400 font-black text-2xl btn-paw">-1</button>
                <button @click="adjust(group, 1)" class="w-12 h-12 rounded-2xl bg-rose-100 text-rose-600 font-black text-2xl btn-paw">+1</button>
              </div>
            </div>
          </div>
        </div>
      </TransitionGroup>
    </div>
  </div>
</template>

<style scoped>
.list-move, .list-enter-active, .list-leave-active { transition: all 0.6s cubic-bezier(0.5, 0, 0.5, 1); }
.list-enter-from, .list-leave-to { opacity: 0; transform: translateX(30px); }
/* 確保排序時的平滑移動 */
.list-leave-active { position: absolute; }
</style>