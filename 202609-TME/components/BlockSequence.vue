<script setup lang="ts">
import { computed } from 'vue'
import BlockFrame from './BlockFrame.vue'

const props = withDefaults(defineProps<{
  step: number
  priorityFees?: number[][]
  detailedBlocks?: number
  singleBlock?: boolean
}>(), { detailedBlocks: 2, singleBlock: false })
const roundWidth = 292
const axisStart = computed(() => props.singleBlock ? 26 - roundWidth : 12)
const arrivalOffsets = [58, 145, 232]
const blocks = computed(() => (props.singleBlock ? ['Block'] : ['Block 1', 'Block 2', 'Block 3']).map((label, index) => {
  const transactions = Array.from({ length: 3 }, (_, t) => ({
    label: `txn ${index * 3 + t + 1}`,
    fee: props.priorityFees?.[index]?.[t],
  }))
  return {
    label,
    transactions,
    ordered: props.priorityFees
      ? [...transactions].sort((a, b) => (b.fee ?? 0) - (a.fee ?? 0))
      : transactions,
  }
}))
// Detailed rounds take four clicks; later rounds appear in one click each.
const phase = computed(() => {
  const step = Math.max(0, props.step)
  const detailedSteps = props.detailedBlocks * 4
  return Math.min(blocks.value.length * 4, step <= detailedSteps
    ? step
    : detailedSteps + (step - detailedSteps) * 4)
})
// Internal phases track three arrivals followed by block creation in each round.
const arrived = (index: number, transaction: number) => phase.value >= index * 4 + transaction + 1
const shown = (index: number) => phase.value >= (index + 1) * 4
const progressX = computed(() => {
  const completed = Math.floor(phase.value / 4)
  const arrivals = phase.value % 4
  return arrivals ? completed * roundWidth + arrivalOffsets[arrivals - 1] : 12 + completed * roundWidth
})
const description = computed(() => {
  const completed = Math.floor(phase.value / 4)
  const arrivals = completed * 3 + phase.value % 4
  return `Transactions arrived: ${arrivals}. Ordered blocks created: ${completed} of ${blocks.value.length}. Small blue dots mark arrivals; amber bars mark block-creation times.${props.priorityFees ? ' Each block lists transactions from highest to lowest priority fee.' : ''}${props.singleBlock ? ' Faint empty blocks to the left represent earlier blocks.' : ''}`
})
</script>

<template>
  <svg class="block-sequence" viewBox="0 86 900 264" role="img" :aria-label="description">
    <g v-if="phase >= 1">
      <g :transform="singleBlock ? 'translate(292 0)' : undefined">
      <path :d="singleBlock ? `M${axisStart} 151 H319 M312 146 L319 151 L312 156` : 'M12 151 H899 M892 146 L899 151 L892 156'" fill="none" stroke="#94a3b8" stroke-width="1.5" />
      <rect :x="axisStart" y="150" height="2" class="sequence-progress" :style="{ width: `${progressX - axisStart}px` }" fill="#2563eb" />
      <line :x1="axisStart" y1="145" :x2="axisStart" y2="157" stroke="#94a3b8" stroke-width="1.5" />
      <g v-for="(block, index) in blocks" :key="block.label" :transform="`translate(${index * roundWidth} 0)`">
        <line x1="304" y1="139" x2="304" y2="179" stroke="#b45309" stroke-width="3" />
        <rect v-if="shown(index)" x="300.5" y="147.5" width="7" height="7" fill="#b45309" class="sequence-created-marker" />
        <g v-for="(transaction, t) in block.transactions" :key="transaction.label">
          <Transition name="sequence-arrival">
            <g v-if="arrived(index, t)" class="sequence-arrival-point">
              <circle :cx="arrivalOffsets[t]" cy="151" r="3" fill="#2563eb" />
              <text v-if="transaction.fee !== undefined" :x="arrivalOffsets[t]" y="136" text-anchor="middle" class="sequence-arrival-fee">PF ${{ transaction.fee }}</text>
              <text :x="arrivalOffsets[t]" y="171" text-anchor="middle" class="sequence-arrival-label">{{ transaction.label }}</text>
            </g>
          </Transition>
        </g>

        <g v-if="!shown(index)">
          <rect x="25" y="212" width="266" height="99" rx="4" fill="white" stroke="#cbd5e1" stroke-width="1.5" stroke-dasharray="4 4" />
        </g>
        <Transition name="sequence-form">
          <g v-if="shown(index)" class="sequence-block">
            <path d="M24 180 V188 H292 V180 M158 188 V204 M153 197 L158 204 L163 197" fill="none" stroke="#2563eb" stroke-width="1.5" />
            <BlockFrame :x="25" :y="212" :label="block.label">
              <g v-for="(transaction, t) in block.ordered" :key="transaction.label">
                <text x="18" :y="51 + t * 20" class="sequence-transaction">{{ transaction.label }}</text>
                <text v-if="transaction.fee !== undefined" x="248" :y="51 + t * 20" text-anchor="end" class="sequence-block-fee">PF ${{ transaction.fee }}</text>
              </g>
            </BlockFrame>
          </g>
        </Transition>
        <path v-if="index < blocks.length - 1 && shown(index + 1)" d="M292 263 H316 M309 257 L316 263 L309 269" fill="none" stroke="#475569" stroke-width="1.6" />
      </g>
      </g>
      <g v-if="singleBlock" class="sequence-history" aria-hidden="true">
        <g fill="#f8fafc" stroke="#cbd5e1" stroke-width="1.5">
          <rect x="26" y="241" width="112" height="42" rx="4" opacity="0.55" />
          <rect x="174" y="241" width="112" height="42" rx="4" opacity="0.85" />
        </g>
        <g fill="none" stroke="#cbd5e1" stroke-width="1.5" stroke-linejoin="round">
          <path d="M144 262 H168 M161 256 L168 262 L161 268" />
          <path d="M292 262 H311 M304 256 L311 262 L304 268" />
        </g>
      </g>
    </g>
  </svg>
</template>

<style scoped>
.block-sequence { display: block; width: 100%; height: 260px; margin-top: 12px; overflow: visible; font-family: inherit; color: #334155; }
.block-sequence text { fill: #334155; }
.sequence-arrival-label { font-size: 13px; fill: #64748b !important; }
.sequence-arrival-fee { font-size: 14px; font-weight: 600; fill: #2563eb !important; }
.sequence-block-fee { font-size: 16px; font-weight: 600; fill: #b45309 !important; }
.sequence-transaction { font-size: 16px; }
.sequence-progress { transition: width 260ms ease; }
.sequence-arrival-enter-active { transition: opacity 200ms ease, transform 200ms ease; }
.sequence-form-enter-active { transition: opacity 320ms ease, transform 320ms ease; }
.sequence-arrival-enter-from { opacity: 0; transform: translateY(-4px); }
.sequence-form-enter-from { opacity: 0; transform: translateY(-7px); }
@media (prefers-reduced-motion: reduce) {
  .sequence-progress, .sequence-arrival-enter-active, .sequence-form-enter-active { transition: none; }
}
</style>
