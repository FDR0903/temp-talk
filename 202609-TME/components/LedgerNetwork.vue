<script setup lang="ts">
import { computed } from 'vue'

type NetworkMode = 'ledger' | 'network' | 'communicate'

const props = withDefaults(defineProps<{
  mode?: NetworkMode
  compact?: boolean
  blockchain?: boolean
  emptyLedger?: boolean
  hideLedgerHeading?: boolean
  showTransfer?: boolean
  transferApplied?: boolean
  accounts?: Array<{ name: string; balance: number }>
}>(), {
  mode: 'network',
  compact: false,
  blockchain: false,
  emptyLedger: false,
  hideLedgerHeading: false,
  showTransfer: false,
  transferApplied: false,
})

// Every mode uses the same positions, so a reveal changes the explanation,
// rather than making the audience learn a new picture.
const nodes = [
  { x: 100, y: 74, account: 'Alice' },
  { x: 248, y: 49, account: 'Carol' },
  { x: 426, y: 55 },
  { x: 563, y: 104, account: 'Bob' },
  { x: 594, y: 225, account: 'Dave' },
  { x: 523, y: 315 },
  { x: 347, y: 317, account: 'Eve' },
  { x: 176, y: 310 },
  { x: 62, y: 257, account: 'Frank' },
  { x: 53, y: 153 },
]

// Peer-to-peer links deliberately do not radiate from the ledger: the table
// represents shared state, not a central machine that operates the network.
const links = [
  [0, 1], [1, 2], [2, 3], [3, 4], [4, 5],
  [5, 6], [6, 7], [7, 8], [8, 9], [9, 0],
  [0, 2], [1, 3], [2, 4], [4, 6], [6, 8], [0, 8],
].map(([from, to], index) => {
  const start = nodes[from]
  const end = nodes[to]
  const angle = Math.atan2(end.y - start.y, end.x - start.x)
  const x = (start.x + end.x) / 2
  const y = (start.y + end.y) / 2
  return {
    from, to, index,
    x1: start.x, y1: start.y, x2: end.x, y2: end.y,
    arrow: `${x + 8 * Math.cos(angle)},${y + 8 * Math.sin(angle)} ${x - 6 * Math.cos(angle) + 5 * Math.sin(angle)},${y - 6 * Math.sin(angle) - 5 * Math.cos(angle)} ${x - 6 * Math.cos(angle) - 5 * Math.sin(angle)},${y - 6 * Math.sin(angle) + 5 * Math.cos(angle)}`,
  }
})

const communicating = computed(() => props.mode === 'communicate')
const applied = computed(() => props.showTransfer && props.transferApplied)
const ledgerAccounts = computed(() => props.accounts ?? [
  { name: 'Alice', balance: applied.value ? 90 : 100 },
  { name: 'Bob', balance: applied.value ? 110 : 100 },
])
const manyAccounts = computed(() => ledgerAccounts.value.length > 2)
const accountNames = computed(() => new Set(ledgerAccounts.value.map(account => account.name)))
const nodeColor = (name?: string) => name === 'Alice' ? '#2563eb' : name === 'Bob' ? '#b45309' : '#64748b'
const balanceLabel = (balance: number) => {
  if (applied.value) return `$100 → $${balance}`
  return props.showTransfer || props.accounts ? `$${balance}` : `${balance}`
}

const description = computed(() => props.blockchain
  ? props.mode === 'ledger'
    ? 'Three small linked blocks represent the shared blockchain history.'
    : 'A network of peer computers maintains the shared blockchain, represented by three small linked blocks.'
  : props.emptyLedger
  ? 'A network of anonymous peer computers maintains a ledger, represented by an empty table.'
  : props.accounts
  ? `A network connects the accounts of ${ledgerAccounts.value.map(account => account.name).join(', ')}. Shared balances: ${ledgerAccounts.value.map(account => `${account.name} ${account.balance} dollars`).join(', ')}.`
  : props.showTransfer
  ? `Alice sends 10 dollars to Bob. ${applied.value ? 'The shared ledger updates Alice from 100 to 90 dollars and Bob from 100 to 110 dollars.' : 'The transfer awaits agreement; Alice and Bob each still have 100 dollars.'}`
  : ({
  ledger: 'A single ledger records account balances: Alice has 100, and Bob has 100.',
  network: 'Computers communicate as peers and maintain copies of one shared ledger. Participants can read the accounts and submit signed transactions.',
  communicate: 'Agreement requires messages to travel between peer computers as well as validation work. Blue arrows show communication across the network.',
})[props.mode])
</script>

<template>
  <svg
    class="ledger-network"
    :class="{ 'ledger-network--compact': compact }"
    viewBox="0 0 660 370"
    role="img"
    :aria-label="description"
    xmlns="http://www.w3.org/2000/svg"
  >
    <title>{{ description }}</title>

    <g v-if="mode !== 'ledger'" aria-hidden="true">
      <g v-for="link in links" :key="link.index">
        <line
          :x1="link.x1" :y1="link.y1" :x2="link.x2" :y2="link.y2"
          :style="{
            stroke: communicating ? '#2563eb' : '#94a3b8',
            strokeWidth: communicating ? 2.5 : 1.8,
            opacity: communicating ? 0.8 : 0.85,
          }"
        />
        <polygon
          v-if="communicating"
          :points="link.arrow"
          fill="#2563eb"
        />
      </g>
    </g>

    <g v-if="blockchain" class="ledger-blockchain">
      <g fill="#eef2f6" stroke="#475569" stroke-width="1.5">
        <rect x="202" y="165" width="64" height="40" rx="3" />
        <rect x="298" y="165" width="64" height="40" rx="3" />
        <rect x="394" y="165" width="64" height="40" rx="3" />
      </g>
      <g fill="none" stroke="#64748b" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="M272 185 H292 M286 180 L292 185 L286 190" />
        <path d="M368 185 H388 M382 180 L388 185 L382 190" />
      </g>
    </g>

    <!-- This is one logical ledger; its position does not denote a server. -->
    <g v-else class="ledger-table">
      <rect x="174" :y="manyAccounts ? 104 : 122" width="312" :height="manyAccounts ? 174 : 145" rx="12" fill="#fff" />
      <g v-if="!hideLedgerHeading">
        <text x="330" :y="manyAccounts ? 128 : 151" text-anchor="middle" class="ledger-title">One shared ledger</text>
        <text v-if="!manyAccounts" x="330" y="175" text-anchor="middle" class="ledger-detail">
          {{ applied ? 'after Alice sends $10 to Bob' : mode === 'ledger' ? 'A record of who owns what' : 'replicated across the network' }}
        </text>
        <line x1="198" :y1="manyAccounts ? 140 : 190" x2="462" :y2="manyAccounts ? 140 : 190" stroke="#94a3b8" stroke-width="1.5" />
      </g>
      <g v-if="hideLedgerHeading" class="ledger-register" fill="none" stroke="#94a3b8" stroke-width="1.5">
        <rect x="198" y="145" width="264" height="100" rx="4" />
        <line x1="198" y1="195" x2="462" y2="195" />
      </g>
      <g v-if="emptyLedger" class="ledger-empty-rows" stroke="#cbd5e1" stroke-width="3" stroke-linecap="round">
        <path d="M216 170 H298 M365 170 H444 M216 220 H298 M365 220 H444" />
      </g>
      <g v-else>
        <g v-for="(account, index) in ledgerAccounts" :key="account.name" :class="{ 'ledger-many-row': manyAccounts }">
          <text x="214" :y="manyAccounts ? 161 + index * 20 : hideLedgerHeading ? 178 + index * 50 : 217 + index * 36" class="ledger-account">{{ account.name }}</text>
          <text x="446" :y="manyAccounts ? 161 + index * 20 : hideLedgerHeading ? 178 + index * 50 : 217 + index * 36" text-anchor="end" class="ledger-balance">{{ balanceLabel(account.balance) }}</text>
        </g>
      </g>
    </g>

    <g v-if="mode !== 'ledger'" aria-hidden="true">
      <g
        v-for="(node, index) in nodes"
        :key="index"
        :transform="`translate(${node.x} ${node.y})`"
        :color="blockchain || emptyLedger ? '#64748b' : nodeColor(node.account)"
      >
        <circle
          r="25"
          fill="#fff"
          stroke="currentColor"
          stroke-width="2.1"
        />
        <!-- Computer icon, drawn directly so this remains an editable SVG. -->
        <rect x="-15" y="-12" width="30" height="21" rx="1" fill="none" stroke="currentColor" stroke-width="2" />
        <path d="M 0 9 V 16 M -9 16 H 9" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
        <path d="M -9 -6 H 8 M -9 -1 H 5 M -9 4 H 8" fill="none" stroke="currentColor" stroke-width="1.2" style="opacity: 0.55" />

        <g v-if="!blockchain && !emptyLedger && node.account && accountNames.has(node.account)">
          <rect :x="-(node.account.length * 10 + 14) / 2" y="28" :width="node.account.length * 10 + 14" height="24" rx="4" fill="#fff" />
          <text x="0" y="46" text-anchor="middle" class="ledger-node-name" fill="currentColor">{{ node.account }}</text>
        </g>
      </g>
    </g>

  </svg>
</template>

<style scoped>
.ledger-network {
  display: block;
  width: 100%;
  max-height: 300px;
  margin-inline: auto;
  overflow: visible;
  color: #334155;
  font-family: inherit;
}
.ledger-network--compact { max-height: 255px; }
.ledger-title { fill: #334155; font-size: 22px; font-weight: 650; }
.ledger-detail { fill: #64748b; font-size: 17px; }
.ledger-account, .ledger-balance { fill: #334155; font-size: 20px; }
.ledger-balance { font-variant-numeric: tabular-nums; font-weight: 600; }
.ledger-many-row text { font-size: 20px; }
.ledger-node-name { font-size: 19px; font-weight: 600; }
</style>
