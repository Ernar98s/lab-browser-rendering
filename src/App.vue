<script setup lang="ts">
import { computed, ref } from 'vue'

type StageId = 'dom' | 'style' | 'layout' | 'paint' | 'composite'

type PipelineAction = {
  id: number
  label: string
  stages: StageId[]
}

const stageLabels: Record<StageId, string> = {
  dom: 'DOM update',
  style: 'Style recalculation',
  layout: 'Layout',
  paint: 'Paint',
  composite: 'Composite'
}

const stageOrder: StageId[] = ['dom', 'style', 'layout', 'paint', 'composite']

const boxWidth = ref(160)
const boxTranslateX = ref(0)
const boxOpacity = ref(1)
const boxText = ref('Box')
const addedElements = ref<string[]>([])
const actionLog = ref<PipelineAction[]>([])
let actionId = 0

const activeStages = computed<StageId[]>(() => actionLog.value[0]?.stages ?? [])

function logAction(label: string, stages: StageId[]) {
  actionLog.value.unshift({ id: ++actionId, label, stages })
  if (actionLog.value.length > 8) {
    actionLog.value = actionLog.value.slice(0, 8)
  }
}

function changeWidth() {
  boxWidth.value = boxWidth.value === 160 ? 260 : 160
  logAction('Change width: box.style.width', ['style', 'layout', 'paint', 'composite'])
}

function changeTransform() {
  boxTranslateX.value = boxTranslateX.value === 0 ? 100 : 0
  logAction('Change transform: box.style.transform', ['composite'])
}

function changeOpacity() {
  boxOpacity.value = boxOpacity.value === 1 ? 0.5 : 1
  logAction('Change opacity: box.style.opacity', ['composite'])
}

function addElement() {
  const nextIndex = addedElements.value.length + 1
  addedElements.value.push(`Node ${nextIndex}`)
  logAction('Add element: parent.appendChild(newDiv)', ['dom', 'layout', 'paint'])
}

function changeText() {
  boxText.value = boxText.value === 'Box' ? 'Updated Box Content' : 'Box'
  logAction('Change text: box.textContent', ['dom', 'layout', 'paint'])
}
</script>

<template>
  <div class="min-h-screen bg-neutral-50 text-neutral-900 transition-colors dark:bg-neutral-950 dark:text-neutral-100">
    <div class="mx-auto max-w-7xl px-4 py-8 md:px-6">
      <h1 class="text-2xl font-semibold tracking-tight">lab-browser-rendering</h1>
      <p class="mt-2 text-sm text-neutral-600 dark:text-neutral-400">
        Demo: what triggers layout, paint and composite in the rendering pipeline.
      </p>

      <div class="mt-8 grid gap-6 lg:grid-cols-3">
        <section class="rounded-2xl border border-neutral-200 bg-white p-5 shadow-sm dark:border-neutral-800 dark:bg-neutral-900">
          <h2 class="text-sm font-semibold uppercase tracking-[0.14em] text-neutral-500 dark:text-neutral-400">
            Controls
          </h2>
          <div class="mt-4 grid gap-3">
            <button
              class="rounded-xl border border-neutral-300 px-3 py-2 text-left text-sm font-medium transition hover:border-neutral-900 hover:bg-neutral-100 dark:border-neutral-700 dark:hover:border-white dark:hover:bg-neutral-800"
              @click="changeWidth"
            >
              Change width
            </button>
            <button
              class="rounded-xl border border-neutral-300 px-3 py-2 text-left text-sm font-medium transition hover:border-neutral-900 hover:bg-neutral-100 dark:border-neutral-700 dark:hover:border-white dark:hover:bg-neutral-800"
              @click="changeTransform"
            >
              Change transform
            </button>
            <button
              class="rounded-xl border border-neutral-300 px-3 py-2 text-left text-sm font-medium transition hover:border-neutral-900 hover:bg-neutral-100 dark:border-neutral-700 dark:hover:border-white dark:hover:bg-neutral-800"
              @click="changeOpacity"
            >
              Change opacity
            </button>
            <button
              class="rounded-xl border border-neutral-300 px-3 py-2 text-left text-sm font-medium transition hover:border-neutral-900 hover:bg-neutral-100 dark:border-neutral-700 dark:hover:border-white dark:hover:bg-neutral-800"
              @click="addElement"
            >
              Add element
            </button>
            <button
              class="rounded-xl border border-neutral-300 px-3 py-2 text-left text-sm font-medium transition hover:border-neutral-900 hover:bg-neutral-100 dark:border-neutral-700 dark:hover:border-white dark:hover:bg-neutral-800"
              @click="changeText"
            >
              Change text
            </button>
          </div>
        </section>

        <section class="rounded-2xl border border-neutral-200 bg-white p-5 shadow-sm dark:border-neutral-800 dark:bg-neutral-900">
          <h2 class="text-sm font-semibold uppercase tracking-[0.14em] text-neutral-500 dark:text-neutral-400">
            DOM preview
          </h2>
          <div class="mt-4 rounded-xl border border-neutral-300 bg-neutral-50 p-4 dark:border-neutral-700 dark:bg-neutral-950">
            <div
              class="flex h-24 items-center justify-center rounded-lg border-2 border-dashed border-neutral-400 bg-white font-medium transition-all duration-300 dark:border-neutral-600 dark:bg-neutral-900"
              :style="{
                width: `${boxWidth}px`,
                transform: `translateX(${boxTranslateX}px)`,
                opacity: boxOpacity
              }"
            >
              {{ boxText }}
            </div>

            <div class="mt-4 flex flex-wrap gap-2">
              <div
                v-for="node in addedElements"
                :key="node"
                class="rounded-md border border-neutral-300 bg-white px-2 py-1 text-xs dark:border-neutral-700 dark:bg-neutral-900"
              >
                {{ node }}
              </div>
            </div>
          </div>
        </section>

        <section class="rounded-2xl border border-neutral-200 bg-white p-5 shadow-sm dark:border-neutral-800 dark:bg-neutral-900">
          <h2 class="text-sm font-semibold uppercase tracking-[0.14em] text-neutral-500 dark:text-neutral-400">
            Rendering pipeline log
          </h2>

          <ol class="mt-4 grid gap-2">
            <li
              v-for="stage in stageOrder"
              :key="stage"
              class="rounded-lg border px-3 py-2 text-sm transition"
              :class="
                activeStages.includes(stage)
                  ? 'border-emerald-500 bg-emerald-50 text-emerald-900 dark:bg-emerald-950/40 dark:text-emerald-200'
                  : 'border-neutral-200 bg-neutral-50 text-neutral-500 dark:border-neutral-800 dark:bg-neutral-950 dark:text-neutral-400'
              "
            >
              {{ stageLabels[stage] }}
            </li>
          </ol>

          <div class="mt-5">
            <p class="text-xs font-semibold uppercase tracking-[0.14em] text-neutral-500 dark:text-neutral-400">
              Actions
            </p>
            <ul class="mt-2 grid max-h-48 gap-2 overflow-auto text-xs">
              <li
                v-for="entry in actionLog"
                :key="entry.id"
                class="rounded-lg border border-neutral-200 bg-neutral-50 p-2 dark:border-neutral-800 dark:bg-neutral-950"
              >
                <div class="font-medium">{{ entry.label }}</div>
                <div class="mt-1 text-neutral-500 dark:text-neutral-400">
                  {{ entry.stages.map((stage) => stageLabels[stage]).join(' -> ') }}
                </div>
              </li>
              <li v-if="actionLog.length === 0" class="text-neutral-500 dark:text-neutral-400">
                Click any control to see triggered stages.
              </li>
            </ul>
          </div>
        </section>
      </div>
    </div>
  </div>
</template>
