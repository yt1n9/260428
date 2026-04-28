<script setup>
import { ref, shallowRef, defineAsyncComponent } from 'vue';

// 使用 shallowRef 優化組件切換效能
const currentTab = ref('RandomDrawer');

// 組件清單配置
const tools = [
  { id: 'RandomDrawer', name: '動物抽籤', icon: '🐱', component: defineAsyncComponent(() => import('./RandomDrawer.vue')) },
  { id: 'ScoreBoard', name: '森林競賽', icon: '🐻', component: defineAsyncComponent(() => import('./ScoreBoard.vue')) },
  { id: 'ClassroomTimer', name: '小兔計時', icon: '🐰', component: defineAsyncComponent(() => import('./ClassroomTimer.vue')) },
  { id: 'ExamSystem', name: '智慧貓頭鷹', icon: '🦉', component: defineAsyncComponent(() => import('./ExamSystem.vue')) },
  { id: 'RealTimeQA', name: '蜜蜂問答', icon: '🐝', component: defineAsyncComponent(() => import('./RealTimeQA.vue')) },
];

const activeComponent = shallowRef(tools[0].component);

const switchTab = (tool) => {
  currentTab.value = tool.id;
  activeComponent.value = tool.component;
};
</script>

<template>
  <div class="min-h-screen bg-[#FFC1CC] p-4 md:p-12 font-sans text-slate-700 selection:bg-rose-200">
    <!-- 櫻花飄落背景層 -->
    <div class="fixed inset-0 pointer-events-none overflow-hidden z-0">
      <div v-for="n in 12" :key="n" class="cherry-petal"></div>
    </div>

    <header class="max-w-5xl mx-auto mb-6 text-center">
      <h1 class="text-7xl font-black text-rose-500 tracking-tighter mb-12 drop-shadow-lg">🌸 🐾 萌寵互動教室 🐾 🌸</h1>
      <nav class="inline-flex bg-[#FAF3ED]/95 backdrop-blur-md p-4 rounded-[2.5rem] shadow-2xl border-4 border-rose-300">
        <button
          v-for="tool in tools"
          :key="tool.id"
          @click="switchTab(tool)"
          :class="[
            'px-12 py-6 rounded-[2rem] transition-all duration-300 flex items-center font-black text-4xl btn-paw',
            currentTab === tool.id ? 'bg-rose-500 text-white shadow-lg shadow-rose-200 scale-110 z-10' : 'text-rose-500 hover:bg-rose-100'
          ]"
        >
          <span class="mr-3 text-5xl">{{ tool.icon }}</span> {{ tool.name }}
        </button>
      </nav>
    </header>

    <main class="max-w-7xl mx-auto bg-[#F3E5D8]/95 backdrop-blur-md rounded-[5rem] shadow-2xl shadow-rose-300/30 p-12 md:p-20 min-h-[700px] border-[16px] border-white">
      <Transition mode="out-in">
        <component :is="activeComponent" />
      </Transition>
    </main>
  </div>
</template>

<style>
.v-enter-active, .v-leave-active { transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); }
.v-enter-from { opacity: 0; transform: translateY(10px); }
.v-leave-to { opacity: 0; transform: translateY(-10px); }

/* 櫻花花瓣樣式與動畫 */
.cherry-petal {
  position: absolute;
  top: -10%;
  width: 25px;
  height: 30px;
  background: linear-gradient(to bottom right, #fff5f6, #ffb7c5);
  border-radius: 150% 0 150% 0; /* 櫻花花瓣形狀 */
  opacity: 0.8;
  filter: drop-shadow(0 2px 5px rgba(255, 183, 197, 0.5));
  animation: fall linear infinite, sway ease-in-out infinite alternate;
}

@keyframes fall {
  0% { transform: translateY(-10vh) rotate(0deg); }
  100% { transform: translateY(110vh) rotate(360deg); }
}

@keyframes sway {
  0% { margin-left: 0px; }
  100% { margin-left: 100px; }
}

/* 為每一片花瓣設定隨機的起始位置、速度與延遲 */
.cherry-petal:nth-child(1) { left: 10%; animation-duration: 12s, 3s; animation-delay: 0s, 0s; }
.cherry-petal:nth-child(2) { left: 25%; width: 20px; height: 25px; animation-duration: 15s, 4s; animation-delay: -2s, -1s; }
.cherry-petal:nth-child(3) { left: 40%; animation-duration: 18s, 3.5s; animation-delay: -5s, 0s; }
.cherry-petal:nth-child(4) { left: 55%; width: 15px; height: 20px; animation-duration: 10s, 2.5s; animation-delay: -1s, -2s; }
.cherry-petal:nth-child(5) { left: 70%; animation-duration: 14s, 4.5s; animation-delay: -7s, -3s; }
.cherry-petal:nth-child(6) { left: 85%; width: 22px; height: 28px; animation-duration: 16s, 3s; animation-delay: -3s, -1s; }
.cherry-petal:nth-child(7) { left: 15%; animation-duration: 13s, 3.2s; animation-delay: -8s, 0s; }
.cherry-petal:nth-child(8) { left: 45%; width: 18px; height: 24px; animation-duration: 17s, 4s; animation-delay: -4s, -2s; }
.cherry-petal:nth-child(9) { left: 65%; animation-duration: 11s, 2.8s; animation-delay: -10s, -1s; }
.cherry-petal:nth-child(10) { left: 95%; width: 20px; height: 26px; animation-duration: 19s, 5s; animation-delay: -6s, 0s; }
.cherry-petal:nth-child(11) { left: 30%; animation-duration: 15s, 3.8s; animation-delay: -12s, -2s; }
.cherry-petal:nth-child(12) { left: 80%; width: 16px; height: 22px; animation-duration: 14s, 3s; animation-delay: -15s, -1s; }

/* 確保主內容在花瓣之上 */
header, main {
  position: relative;
  z-index: 10;
}

/* 可愛貓爪跳動動畫 */
.btn-paw {
  position: relative;
}
.btn-paw::after {
  content: '🐾';
  position: absolute;
  top: -20px;
  right: 10px;
  font-size: 3rem;
  opacity: 0;
  transition: all 0.3s ease;
  pointer-events: none;
}
.btn-paw:hover::after {
  opacity: 1;
  animation: paw-jump 0.5s infinite alternate ease-in-out;
}
@keyframes paw-jump {
  from { transform: translateY(0) rotate(-10deg); }
  to { transform: translateY(-15px) rotate(10deg); }
}
</style>