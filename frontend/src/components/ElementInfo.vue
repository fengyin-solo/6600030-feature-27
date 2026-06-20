<script setup lang="ts">
import { computed } from 'vue';
import { useFEAStore } from '../store/fea';

const store = useFEAStore();

const selectedEl = computed(() => {
  if (store.selectedElement === null) return null;
  return store.model.elements.find((e) => e.id === store.selectedElement) || null;
});

const selectedNode = computed(() => {
  if (store.selectedNode === null) return null;
  return store.model.nodes.find((n) => n.id === store.selectedNode) || null;
});

const hasSelection = computed(() => selectedEl.value !== null || selectedNode.value !== null);

const node1 = computed(() => {
  if (!selectedEl.value) return null;
  return store.model.nodes.find((n) => n.id === selectedEl.value!.nodeIds[0]) || null;
});

const node2 = computed(() => {
  if (!selectedEl.value) return null;
  return store.model.nodes.find((n) => n.id === selectedEl.value!.nodeIds[1]) || null;
});

const length = computed(() => {
  if (!node1.value || !node2.value) return 0;
  const dx = node2.value.x - node1.value.x;
  const dy = node2.value.y - node1.value.y;
  return Math.sqrt(dx * dx + dy * dy);
});

const angle = computed(() => {
  if (!node1.value || !node2.value) return 0;
  const dx = node2.value.x - node1.value.x;
  const dy = node2.value.y - node1.value.y;
  return (Math.atan2(dy, dx) * 180) / Math.PI;
});

const color = computed(() => {
  if (store.selectedElement === null) return '#6b7280';
  return store.elementColors.get(store.selectedElement) || '#6b7280';
});

const nodeReaction = computed(() => {
  if (!selectedNode.value) return null;
  return store.reactionForcesByNode.get(selectedNode.value.id) || null;
});

const isNodeFixed = computed(() => {
  if (!selectedNode.value) return false;
  return selectedNode.value.fixedX || selectedNode.value.fixedY;
});

const constraintType = computed(() => {
  if (!selectedNode.value) return '';
  const { fixedX, fixedY } = selectedNode.value;
  if (fixedX && fixedY) return '固定铰支（X/Y双向约束）';
  if (fixedX && !fixedY) return '可动铰支（仅X方向约束）';
  if (!fixedX && fixedY) return '可动铰支（仅Y方向约束）';
  return '自由节点';
});
</script>

<template>
  <div class="bg-slate-800 rounded-lg p-4">
    <h3 class="text-sm font-bold text-slate-200 border-b border-slate-700 pb-2 mb-3">
      详情面板
    </h3>

    <div v-if="!hasSelection" class="text-xs text-slate-500 text-center py-6">
      点击一个单元或节点查看详情
    </div>

    <!-- Element Info -->
    <div v-if="selectedEl" class="space-y-2 text-xs">
      <div class="flex items-center gap-2 mb-3">
        <div class="w-4 h-4 rounded" :style="{ backgroundColor: color }" />
        <span class="text-slate-300 font-medium">单元 #{{ selectedEl.id }}</span>
        <span class="ml-auto text-[10px] px-2 py-0.5 rounded bg-purple-900 text-purple-300">单元</span>
      </div>

      <div class="grid grid-cols-2 gap-2">
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">连接节点</div>
          <div class="text-sm font-mono text-slate-200">
            {{ selectedEl.nodeIds[0] }} → {{ selectedEl.nodeIds[1] }}
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">长度 / 角度</div>
          <div class="text-sm font-mono text-slate-200">
            {{ length.toFixed(3) }}m / {{ angle.toFixed(1) }}°
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">截面积</div>
          <div class="text-sm font-mono text-slate-200">
            {{ (selectedEl.area * 1e6).toFixed(0) }} mm²
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">弹性模量</div>
          <div class="text-sm font-mono text-slate-200">
            {{ (selectedEl.youngsModulus / 1e9).toFixed(0) }} GPa
          </div>
        </div>
      </div>

      <div class="border-t border-slate-700 pt-2 mt-2">
        <div class="text-slate-400 mb-1">计算结果</div>
        <div class="grid grid-cols-3 gap-2">
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">应力</div>
            <div class="text-sm font-bold" :style="{ color }">
              {{ (selectedEl.stress / 1e6).toFixed(2) }}
              <span class="text-[10px] text-slate-500">MPa</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">应变</div>
            <div class="text-sm font-bold text-sky-400">
              {{ (selectedEl.strain * 100).toFixed(4) }}
              <span class="text-[10px] text-slate-500">%</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">轴力</div>
            <div class="text-sm font-bold text-amber-400">
              {{ (selectedEl.force / 1000).toFixed(2) }}
              <span class="text-[10px] text-slate-500">kN</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Node Info -->
    <div v-if="selectedNode" class="space-y-2 text-xs">
      <div class="flex items-center gap-2 mb-3">
        <div
          class="w-4 h-4 rounded-full"
          :class="isNodeFixed ? 'bg-orange-500' : 'bg-sky-400'"
        />
        <span class="text-slate-300 font-medium">节点 #{{ selectedNode.id }}</span>
        <span
          class="ml-auto text-[10px] px-2 py-0.5 rounded"
          :class="isNodeFixed ? 'bg-orange-900 text-orange-300' : 'bg-sky-900 text-sky-300'"
        >
          {{ isNodeFixed ? '约束节点' : '自由节点' }}
        </span>
      </div>

      <div class="grid grid-cols-2 gap-2">
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">坐标 X</div>
          <div class="text-sm font-mono text-slate-200">
            {{ selectedNode.x.toFixed(3) }} m
          </div>
        </div>
        <div class="bg-slate-900 rounded p-2">
          <div class="text-slate-400">坐标 Y</div>
          <div class="text-sm font-mono text-slate-200">
            {{ selectedNode.y.toFixed(3) }} m
          </div>
        </div>
      </div>

      <!-- Constraint Section -->
      <div class="border-t border-slate-700 pt-2 mt-2">
        <div class="text-slate-400 mb-2">约束条件</div>
        <div class="bg-slate-900 rounded p-2 space-y-2">
          <div class="text-xs text-slate-300 font-medium">
            {{ constraintType }}
          </div>
          <div class="flex gap-3">
            <div class="flex items-center gap-1.5">
              <div
                class="w-3 h-3 rounded-sm"
                :class="selectedNode.fixedX ? 'bg-red-500' : 'bg-slate-600'"
              />
              <span :class="selectedNode.fixedX ? 'text-red-300' : 'text-slate-500'">
                X方向
              </span>
              <span :class="selectedNode.fixedX ? 'text-red-400' : 'text-slate-500'">
                {{ selectedNode.fixedX ? '锁定' : '自由' }}
              </span>
            </div>
            <div class="flex items-center gap-1.5">
              <div
                class="w-3 h-3 rounded-sm"
                :class="selectedNode.fixedY ? 'bg-green-500' : 'bg-slate-600'"
              />
              <span :class="selectedNode.fixedY ? 'text-green-300' : 'text-slate-500'">
                Y方向
              </span>
              <span :class="selectedNode.fixedY ? 'text-green-400' : 'text-slate-500'">
                {{ selectedNode.fixedY ? '锁定' : '自由' }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Toggle buttons for constraints -->
      <div class="grid grid-cols-2 gap-2">
        <button
          @click="store.toggleFixedX(selectedNode.id)"
          :class="selectedNode.fixedX ? 'bg-red-700 hover:bg-red-600 text-white' : 'bg-slate-700 hover:bg-slate-600 text-slate-400'"
          class="py-1.5 rounded text-[10px] font-medium transition"
        >
          {{ selectedNode.fixedX ? '解除X约束' : '施加X约束' }}
        </button>
        <button
          @click="store.toggleFixedY(selectedNode.id)"
          :class="selectedNode.fixedY ? 'bg-green-700 hover:bg-green-600 text-white' : 'bg-slate-700 hover:bg-slate-600 text-slate-400'"
          class="py-1.5 rounded text-[10px] font-medium transition"
        >
          {{ selectedNode.fixedY ? '解除Y约束' : '施加Y约束' }}
        </button>
      </div>

      <!-- Displacement -->
      <div class="border-t border-slate-700 pt-2 mt-2">
        <div class="text-slate-400 mb-1">节点位移</div>
        <div class="grid grid-cols-2 gap-2">
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">Ux</div>
            <div class="text-sm font-mono text-sky-400">
              {{ (selectedNode.displacementX * 1000).toFixed(4) }}
              <span class="text-[10px] text-slate-500">mm</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">Uy</div>
            <div class="text-sm font-mono text-sky-400">
              {{ (selectedNode.displacementY * 1000).toFixed(4) }}
              <span class="text-[10px] text-slate-500">mm</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Reaction Forces (only for fixed nodes) -->
      <div v-if="isNodeFixed" class="border-t border-slate-700 pt-2 mt-2">
        <div class="text-slate-400 mb-1">支座反力</div>
        <div class="grid grid-cols-2 gap-2">
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">Fx</div>
            <div class="text-sm font-mono" :class="nodeReaction ? 'text-amber-400' : 'text-slate-500'">
              {{ nodeReaction ? (nodeReaction.fx / 1000).toFixed(3) : '—' }}
              <span class="text-[10px] text-slate-500">kN</span>
            </div>
          </div>
          <div class="bg-slate-900 rounded p-2">
            <div class="text-slate-500 text-[10px]">Fy</div>
            <div class="text-sm font-mono" :class="nodeReaction ? 'text-amber-400' : 'text-slate-500'">
              {{ nodeReaction ? (nodeReaction.fy / 1000).toFixed(3) : '—' }}
              <span class="text-[10px] text-slate-500">kN</span>
            </div>
          </div>
        </div>
        <div v-if="!nodeReaction" class="text-[10px] text-slate-600 mt-1">
          点击「求解 FEA」后显示反力
        </div>
      </div>
    </div>
  </div>
</template>
