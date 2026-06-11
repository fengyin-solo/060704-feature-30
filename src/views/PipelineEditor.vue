<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useDiary } from '@/composables/useDiary'
import { pluginLoader } from '@/engine/PluginLoader'
import { renderPipeline } from '@/engine/RenderPipeline'
import type { DecayMethod, PipelineStep } from '@/types'

const route = useRoute()
const router = useRouter()
const diaryId = computed(() => route.params.id as string)

const {
  currentDiary,
  renderToCanvas,
  reorderPipeline,
  updateMethodParams,
  toggleMethod,
  addMethodToPipeline,
  removeMethodFromPipeline
} = useDiary(diaryId.value)

const canvasRef = ref<HTMLCanvasElement | null>(null)
const beforeCanvasRef = ref<HTMLCanvasElement | null>(null)
const previewDecayLevel = ref(0.5)
const draggedItem = ref<string | null>(null)
const selectedMethodId = ref<string | null>(null)
const selectedMethodOriginalParams = ref<Record<string, number> | null>(null)
const compareMode = ref(false)

const allMethods = computed(() => pluginLoader.getDecayMethods())

const pipelineMethods = computed(() => {
  if (!currentDiary.value) return []
  return [...currentDiary.value.pipeline]
    .sort((a, b) => a.order - b.order)
    .map(step => ({
      ...step,
      method: allMethods.value.get(step.methodId)
    }))
    .filter(step => step.method) as (PipelineStep & { method: DecayMethod })[]
})

const availableMethods = computed(() => {
  const pipelineIds = new Set(currentDiary.value?.pipeline.map(s => s.methodId) || [])
  return Array.from(allMethods.value.entries())
    .filter(([id]) => !pipelineIds.has(id))
    .map(([id, method]) => ({ id, method }))
})

const selectedMethod = computed(() => {
  if (!selectedMethodId.value) return null
  return currentDiary.value?.pipeline.find(s => s.methodId === selectedMethodId.value)
})

const selectedMethodInfo = computed(() => {
  if (!selectedMethodId.value) return null
  return allMethods.value.get(selectedMethodId.value)
})

const selectedParamDiffs = computed(() => {
  if (!selectedMethod.value || !selectedMethodOriginalParams.value || !selectedMethodInfo.value) return {}
  
  const diffs: Record<string, { before: number; after: number; changed: boolean; delta: number }> = {}
  
  for (const [paramName, def] of Object.entries(selectedMethodInfo.value.params)) {
    const before = selectedMethodOriginalParams.value[paramName] ?? def.default
    const after = selectedMethod.value.params[paramName] ?? def.default
    diffs[paramName] = {
      before,
      after,
      changed: before !== after,
      delta: after - before
    }
  }
  
  return diffs
})

const hasParamChanges = computed(() => {
  return Object.values(selectedParamDiffs.value).some(d => d.changed)
})

function render() {
  if (!currentDiary.value) return
  
  if (compareMode.value && selectedMethodOriginalParams.value && selectedMethodId.value && beforeCanvasRef.value) {
    const beforeCtx = beforeCanvasRef.value.getContext('2d')
    if (beforeCtx) {
      const overrides = new Map<string, Record<string, number>>()
      overrides.set(selectedMethodId.value, selectedMethodOriginalParams.value)
      renderPipeline.renderPreviewWithOverrides(
        currentDiary.value.content,
        currentDiary.value.pipeline,
        previewDecayLevel.value,
        beforeCtx,
        overrides
      )
    }
  }
  
  if (!canvasRef.value) return
  const ctx = canvasRef.value.getContext('2d')
  if (!ctx) return
  
  renderPipeline.renderPreview(
    currentDiary.value.content,
    currentDiary.value.pipeline,
    previewDecayLevel.value,
    ctx
  )
}

let renderInterval: number | null = null

onMounted(() => {
  render()
  renderInterval = window.setInterval(render, 100)
})

watch(() => currentDiary.value?.pipeline, () => {
  render()
}, { deep: true })

watch(previewDecayLevel, () => {
  render()
})

function handleDragStart(methodId: string) {
  draggedItem.value = methodId
}

function handleDragOver(e: DragEvent) {
  e.preventDefault()
}

function handleDrop(targetMethodId: string) {
  if (!draggedItem.value || draggedItem.value === targetMethodId || !currentDiary.value) {
    draggedItem.value = null
    return
  }
  
  const currentOrder = pipelineMethods.value.map(s => s.methodId)
  const draggedIndex = currentOrder.indexOf(draggedItem.value)
  const targetIndex = currentOrder.indexOf(targetMethodId)
  
  if (draggedIndex === -1 || targetIndex === -1) {
    draggedItem.value = null
    return
  }
  
  const newOrder = [...currentOrder]
  newOrder.splice(draggedIndex, 1)
  newOrder.splice(targetIndex, 0, draggedItem.value)
  
  reorderPipeline(newOrder)
  draggedItem.value = null
}

function handleAddMethod(methodId: string) {
  addMethodToPipeline(methodId)
}

function handleRemoveMethod(methodId: string) {
  removeMethodFromPipeline(methodId)
  if (selectedMethodId.value === methodId) {
    selectedMethodId.value = null
  }
}

function handleToggleMethod(methodId: string) {
  toggleMethod(methodId)
}

function handleSelectMethod(methodId: string) {
  if (selectedMethodId.value !== methodId) {
    selectedMethodId.value = methodId
    const step = currentDiary.value?.pipeline.find(s => s.methodId === methodId)
    if (step) {
      selectedMethodOriginalParams.value = { ...step.params }
    }
    if (!compareMode.value) {
      compareMode.value = true
    }
  }
}

function handleResetToOriginal() {
  if (!selectedMethodId.value || !selectedMethodOriginalParams.value) return
  updateMethodParams(selectedMethodId.value, selectedMethodOriginalParams.value)
}

function handleParamChange(methodId: string, paramName: string, value: number) {
  updateMethodParams(methodId, { [paramName]: value })
}

function toggleCompareMode() {
  compareMode.value = !compareMode.value
}

function goBack() {
  router.back()
}
</script>

<template>
  <div class="space-y-6" v-if="currentDiary">
    <div class="flex items-center justify-between">
      <button
        class="btn-pixel text-gray-400 border-gray-600 text-sm"
        @click="goBack"
      >
        ← 返回
      </button>
      <h1 class="font-vt323 text-2xl text-diary-fresh glow-text">
        ⚙️ 渲染管线编辑器 - {{ currentDiary.title }}
      </h1>
      <div class="w-20"></div>
    </div>
    
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <div class="space-y-4">
        <div class="bg-gray-900/80 rounded-lg p-4 border border-gray-800">
          <div class="flex items-center justify-between mb-3">
            <h3 class="font-vt323 text-lg text-diary-fresh">
              📺 {{ compareMode ? '对比预览' : '实时预览' }}
            </h3>
            <button
              v-if="selectedMethodId"
              class="btn-pixel text-xs px-3 py-1 border transition-all"
              :class="compareMode 
                ? 'border-diary-fresh bg-diary-fresh/20 text-diary-fresh' 
                : 'border-gray-600 text-gray-400 hover:border-diary-fresh hover:text-diary-fresh'"
              @click="toggleCompareMode"
            >
              {{ compareMode ? '� 对比中' : '🔍 开启对比' }}
            </button>
          </div>
          
          <div v-if="compareMode && selectedMethodOriginalParams" class="grid grid-cols-2 gap-3">
            <div>
              <div class="text-center font-vt323 text-sm text-gray-500 mb-1">
                修改前
              </div>
              <div class="crt-container rounded overflow-hidden border border-gray-700">
                <canvas
                  ref="beforeCanvasRef"
                  width="500"
                  height="350"
                  class="w-full h-auto block"
                ></canvas>
              </div>
            </div>
            <div>
              <div class="text-center font-vt323 text-sm text-diary-fresh mb-1">
                修改后
              </div>
              <div class="crt-container rounded overflow-hidden border border-diary-fresh/50">
                <canvas
                  ref="canvasRef"
                  width="500"
                  height="350"
                  class="w-full h-auto block"
                ></canvas>
              </div>
            </div>
          </div>
          
          <div v-else class="crt-container rounded overflow-hidden border border-gray-700">
            <canvas
              ref="canvasRef"
              width="500"
              height="350"
              class="w-full h-auto block"
            ></canvas>
          </div>
          
          <div class="mt-3">
            <label class="block font-vt323 text-gray-400 mb-1 text-sm">
              衰变等级预览: {{ Math.floor(previewDecayLevel * 100) }}%
            </label>
            <input
              type="range"
              min="0"
              max="1"
              step="0.01"
              v-model.number="previewDecayLevel"
              class="w-full accent-diary-fresh"
            />
          </div>
        </div>
        
        <div class="bg-gray-900/80 rounded-lg p-4 border border-gray-800">
          <h3 class="font-vt323 text-lg text-diary-fresh mb-3">
            ➕ 可用烂法
          </h3>
          
          <div v-if="availableMethods.length === 0" class="text-gray-500 text-sm font-vt323 py-4 text-center">
            所有烂法都已添加到管线中
          </div>
          
          <div v-else class="grid grid-cols-2 gap-2">
            <button
              v-for="{ id, method } in availableMethods"
              :key="id"
              class="p-3 rounded border-2 border-gray-700 bg-gray-800/50 hover:border-diary-fresh hover:bg-diary-fresh/10 transition-all text-left"
              @click="handleAddMethod(id)"
            >
              <div class="font-vt323 text-sm">{{ method.name }}</div>
              <div class="text-xs text-gray-500 mt-1">{{ method.description }}</div>
            </button>
          </div>
        </div>
      </div>
      
      <div class="space-y-4">
        <div class="bg-gray-900/80 rounded-lg p-4 border border-gray-800">
          <h3 class="font-vt323 text-lg text-diary-fresh mb-3">
            🔗 当前管线 (拖拽排序)
          </h3>
          
          <div v-if="pipelineMethods.length === 0" class="text-gray-500 text-sm font-vt323 py-8 text-center">
            管线为空，添加一些烂法吧
          </div>
          
          <div v-else class="space-y-2">
            <div
              v-for="(step, index) in pipelineMethods"
              :key="step.methodId"
              class="pipeline-node flex items-center gap-3"
              :class="{ 
                'dragging': draggedItem === step.methodId,
                'enabled': step.enabled
              }"
              draggable="true"
              @dragstart="handleDragStart(step.methodId)"
              @dragover="handleDragOver"
              @drop="handleDrop(step.methodId)"
              @click="handleSelectMethod(step.methodId)"
            >
              <div class="cursor-grab text-gray-500 text-lg">
                ⋮⋮
              </div>
              <div class="w-6 h-6 rounded-full bg-gray-700 flex items-center justify-center text-xs font-vt323">
                {{ index + 1 }}
              </div>
              <div class="flex-1">
                <div class="font-vt323">{{ step.method.name }}</div>
                <div class="text-xs text-gray-500">{{ step.method.description }}</div>
              </div>
              <div class="flex items-center gap-2">
                <button
                  class="w-8 h-8 rounded flex items-center justify-center transition-all"
                  :class="step.enabled ? 'bg-diary-fresh/20 text-diary-fresh' : 'bg-gray-700 text-gray-500'"
                  @click.stop="handleToggleMethod(step.methodId)"
                  title="启用/禁用"
                >
                  {{ step.enabled ? '✓' : '✕' }}
                </button>
                <button
                  class="w-8 h-8 rounded bg-red-900/50 text-red-400 hover:bg-red-900 flex items-center justify-center transition-all"
                  @click.stop="handleRemoveMethod(step.methodId)"
                  title="移除"
                >
                  🗑️
                </button>
              </div>
            </div>
          </div>
          
          <p class="text-xs text-gray-500 mt-3 font-vt323">
            提示: 拖拽调整渲染顺序，点击编辑参数
          </p>
        </div>
        
        <div 
          v-if="selectedMethod && selectedMethodInfo"
          class="bg-gray-900/80 rounded-lg p-4 border border-diary-fresh"
        >
          <div class="flex items-center justify-between mb-3">
            <h3 class="font-vt323 text-lg text-diary-fresh">
              🎛️ 参数调节 - {{ selectedMethodInfo.name }}
            </h3>
            <button
              v-if="hasParamChanges"
              class="btn-pixel text-xs px-3 py-1 border border-yellow-500/50 bg-yellow-500/10 text-yellow-400 hover:bg-yellow-500/20 transition-all"
              @click="handleResetToOriginal"
            >
              ↩️ 重置
            </button>
          </div>
          
          <div class="space-y-5">
            <div v-for="(def, paramName) in selectedMethodInfo.params" :key="paramName">
              <div class="flex justify-between items-baseline mb-1">
                <label class="font-vt323 text-sm text-gray-300">
                  {{ paramName }}
                </label>
                <div class="flex items-center gap-2">
                  <span 
                    v-if="selectedParamDiffs[paramName]?.changed"
                    class="font-vt323 text-xs text-gray-500 line-through"
                  >
                    {{ selectedParamDiffs[paramName].before.toFixed(2) }}
                  </span>
                  <span 
                    class="font-vt323 text-sm"
                    :class="selectedParamDiffs[paramName]?.changed ? 'text-yellow-400' : 'text-diary-fresh'"
                  >
                    {{ selectedMethod.params[paramName] ?? def.default }}
                  </span>
                  <span 
                    v-if="selectedParamDiffs[paramName]?.changed"
                    class="font-vt323 text-xs px-1 rounded"
                    :class="selectedParamDiffs[paramName].delta > 0 
                      ? 'bg-green-500/20 text-green-400' 
                      : 'bg-red-500/20 text-red-400'"
                  >
                    {{ selectedParamDiffs[paramName].delta > 0 ? '↑' : '↓' }}{{ Math.abs(selectedParamDiffs[paramName].delta).toFixed(2) }}
                  </span>
                </div>
              </div>
              <input
                type="range"
                :min="def.min"
                :max="def.max"
                :step="(def.max - def.min) / 100"
                :value="selectedMethod.params[paramName] ?? def.default"
                class="w-full accent-diary-fresh"
                :class="{ 'accent-yellow-400': selectedParamDiffs[paramName]?.changed }"
                @input="handleParamChange(selectedMethod.methodId, paramName, Number(($event.target as HTMLInputElement).value))"
              />
              <div 
                class="flex justify-between text-xs font-vt323 mt-1 transition-colors"
                :class="selectedParamDiffs[paramName]?.changed ? 'text-yellow-500/70' : 'text-gray-600'"
              >
                <span>{{ def.min }}</span>
                <span>默认: {{ def.default }}</span>
                <span>{{ def.max }}</span>
              </div>
              <div 
                v-if="selectedParamDiffs[paramName]?.changed"
                class="mt-2 p-2 rounded bg-gray-800/50 border border-yellow-500/20"
              >
                <div class="flex items-center justify-between text-xs font-vt323">
                  <span class="text-gray-500">
                    修改前: <span class="text-gray-400">{{ selectedParamDiffs[paramName].before.toFixed(2) }}</span>
                  </span>
                  <span class="text-gray-500">
                    修改后: <span class="text-yellow-400">{{ selectedParamDiffs[paramName].after.toFixed(2) }}</span>
                  </span>
                  <span class="text-gray-500">
                    变化量: <span 
                      :class="selectedParamDiffs[paramName].delta > 0 ? 'text-green-400' : 'text-red-400'"
                    >
                      {{ selectedParamDiffs[paramName].delta > 0 ? '+' : '' }}{{ selectedParamDiffs[paramName].delta.toFixed(2) }}
                    </span>
                  </span>
                </div>
              </div>
            </div>
          </div>
          
          <div v-if="hasParamChanges" class="mt-4 pt-3 border-t border-gray-700">
            <div class="flex items-center gap-2 text-xs font-vt323 text-yellow-500/70">
              <span>💡</span>
              <span>有 {{ Object.values(selectedParamDiffs).filter(d => d.changed).length }} 个参数已修改，可对比预览查看效果差异</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
