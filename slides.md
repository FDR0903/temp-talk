---
layout: cover
class: text-center pos-cover
title: The Macroeconomics of Proof-of-Stake blockchains
titleTemplate: '%s'
favicon: ./images/defiicon.png
author: Fayçal Drissi
theme: frankfurt
themeConfig:
  paginationX: disabled
  paginationY: disabled
  paginationPagesDisabled: [1]
fonts:
  local: Montserrat, Roboto Mono, Roboto Slab
infoLine: true
date: '05/12/2026'
mdc: true
---

# The Macroeconomics of <br> Proof-of-Stake blockchains

## Fayçal Drissi

<br>

Based on work with

Alvaro Cartea, Nan Chen, Zach Feinstein, Basil Williams, Mingyue Zhong

---
section: Proof of stake
class: pos-deck
---

# A blockchain is a shared ledger

Transactions are recorded in blocks. Each new block contains a link to the previous block.

<figure class="pos-chain" aria-label="Three linked blocks. Each arrow points back to the previous block.">
  <div><strong>Block 1</strong><span>Transactions</span></div>
  <span aria-hidden="true">←</span>
  <div><strong>Block 2</strong><span>Transactions</span></div>
  <span aria-hidden="true">←</span>
  <div><strong>Block 3</strong><span>Transactions</span></div>
</figure>

A **consensus protocol** lets participants agree on which blocks belong to the shared ledger.

<style>
.pos-chain {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin: 2.5rem auto;
  color: #111;
}
.pos-chain > div {
  width: 10rem;
  padding: 1.1rem 0.75rem;
  border: 2px solid #111;
  background: #fff;
  text-align: center;
}
.pos-chain > div > span { display: block; margin-top: 0.25rem; }
.pos-chain > span { font-size: 1.65rem; }
</style>

<!-- Source: LST talk 2, slide 2 (shared ledger and consensus); block illustration added for the course. -->

---
class: chain-intro ledger-intro
---

# Decentralisation

### Traditionally
- Intermediaries (banks, brokers) extract rents, and central authorities (government, regulators) concentrate decision-making power
- Decentralisation: no single central authority, rent is shared 

<div class="ledger-split">
<div class="ledger-explanation">

<h3 v-click="1">Technological solution: blockchain</h3>

<ul>
  <li v-click="2"><b>Digital ledger:</b> records accounts, balances, and transactions</li> 
  <li v-click="3"><b>Network of participants</b> maintains and secures this record using cryptography</li>
</ul>
</div>

<div v-click="2" class="ledger-visual">
<LedgerNetwork :mode="$clicks < 3 ? 'ledger' : 'network'" blockchain />
</div>
</div>

<script setup>
import LedgerNetwork from './202609-TME/components/LedgerNetwork.vue'
</script>

<!--
Introduce decentralisation as the distribution of authority over a shared record.
At click 2, reveal a small chain of three unlabelled blocks. At click 3, reveal the network of anonymous computers around it, keeping the chain at the same size and position.
The chain represents the common transaction history maintained by participants. The following slide introduces a concrete transfer; slide 4 explains how transactions are grouped into blocks.
Source: [Technical introduction to Ethereum](https://ethereum.org/developers/docs/intro-to-ethereum/).
-->

---
class: chain-intro ledger-intro
---

# Consensus 
### Trust = **consensus**

<v-click at="1">

- update the ledger through **communication and validation**

</v-click>

<div class="ledger-split" style="min-height:0; margin-bottom:-16px;">
<div class="ledger-explanation">
<p v-click="2"><b>Example: Alice sends $10 to Bob</b></p>
<ul>
<li v-click="3"><b>Propagate:</b> Alice signs and broadcasts the transfer</li>
<li v-click="4"><b>Verify:</b> blockchain participants <b>validate</b></li>
<li v-click="5"><b>Agree:</b> blockchain participants <b>vote</b> and record the transaction across the network</li>
</ul>
</div>
<div v-click="1" class="ledger-visual">
<LedgerNetwork :mode="$clicks < 3 ? 'network' : 'communicate'" hide-ledger-heading :empty-ledger="$clicks < 2" :show-transfer="$clicks >= 2" :transfer-applied="$clicks >= 5" />
</div>
</div>

<v-click at="6">
⇒ Decentralisation takes time<br>
</v-click>

<script setup>
import LedgerNetwork from './202609-TME/components/LedgerNetwork.vue'
</script>

<!--
during talk: one or two sentences on how this is very different from sending a bank virement 
-->

---
class: chain-intro ledger-intro
clicks: 6
---

# Blocks

- **Solution**: economy of scale: batching to reduce coordination costs
<v-click at="1">

- Transactions are sent continuously, but the market clears periodically (12 seconds on Ethereum)
</v-click>
<BlockSequence :step="$clicks" :detailed-blocks="1" />

<script setup>
import BlockSequence from './202609-TME/components/BlockSequence.vue'
</script>

<!--
Start with the cost, not the definition: “Every ledger update requires the network to communicate, check and agree. Repeating this coordination separately for every incoming transaction is costly.”
Clicks 1–3: txn 1, txn 2 and txn 3 arrive one at a time; the blue time line advances to each small dot. “A block shares that coordination across a batch and gives the network time to coordinate.” At click 4, time reaches the first amber marker and the first block forms.
Click 5 reveals txn 4–6 and block 2 together. Click 6 reveals txn 7–9 and block 3 together. Each bracket gathers three arrivals into the ordered block below it. The dots are arrivals, not individual ledger updates; the tall amber bars mark the block-creation times.
The arrows between blocks represent the common history; each block refers to its predecessor. The illustrative transaction numbering and arrival ordering do not imply a protocol guarantee of FIFO execution.
This explains the batching design and its latency/coordination trade-off, not a theorem that decentralized systems must use this exact architecture. Per-transaction computation still has to be performed. Transactions execute sequentially within each block; they are not all cleared at one uniform price.
The timeline is schematic: no claim that every transaction is included at the next boundary or that block inclusion is full finality. Block assembly, propagation and verification can overlap across rounds.
Source: [Ethereum blocks: Why blocks?](https://ethereum.org/developers/docs/blocks/#why-blocks).
-->



---
layout: section
class: pos-deck pos-staking
---

# Proof of stake (POS) blockchains

## Staking


- Lock assets on the blockchain to participate in the consensus protocol
- The blockchain pays for security through **issuance**
  - newly created native tokens are distributed to stakers

![POS](./images/POS.jpg){style="display: block; margin: 0 auto; width: 690px; max-width: 100%"}

<!-- Source: LST talk 1, slide 3; added Staking heading. -->

---
class: pos-deck
---

# Proposing and voting on a block

The protocol uses stake to select block proposers and weigh validators’ votes.

<figure class="pos-consensus" aria-label="A selected validator takes pending transactions and proposes a block. Other validators verify the proposed block and vote. The protocol uses the votes to agree on the chain.">
  <div class="pos-consensus-step">
    <strong>Pending<br>transactions</strong>
  </div>
  <span class="pos-consensus-arrow" aria-hidden="true">→</span>
  <div class="pos-consensus-step">
    <strong>Selected validator</strong>
    <span>Proposes a block</span>
  </div>
  <span class="pos-consensus-arrow" aria-hidden="true">→</span>
  <div class="pos-consensus-step">
    <strong>Other validators</strong>
    <span>Verify and vote</span>
    <span class="pos-consensus-votes" aria-hidden="true"><i>✓</i><i>✓</i><i>✓</i></span>
  </div>
  <span class="pos-consensus-arrow" aria-hidden="true">→</span>
  <div class="pos-consensus-step">
    <strong>Agreed chain</strong>
    <span class="pos-consensus-chain" aria-hidden="true"><i></i>←<i></i>←<i></i></span>
  </div>
</figure>

The protocol uses the votes to decide which block joins the chain.

<style>
.pos-consensus {
  display: grid;
  grid-template-columns: 1fr auto 1.15fr auto 1.15fr auto 1fr;
  align-items: center;
  gap: 0.6rem;
  margin: 2.5rem auto;
  color: #111;
  text-align: center;
}
.pos-consensus-step {
  display: grid;
  align-content: center;
  justify-items: center;
  gap: 0.35rem;
  min-height: 8rem;
  padding: 0.45rem 0.3rem;
  border: 2px solid #111;
  background: #fff;
  line-height: 1.25;
}
.pos-consensus-arrow { font-size: 1.5rem; }
.pos-consensus-votes, .pos-consensus-chain {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.25rem;
  margin-top: 0.25rem;
}
.pos-consensus-votes > i, .pos-consensus-chain > i {
  display: inline-grid;
  place-items: center;
  width: 1.25rem;
  height: 1.25rem;
  border: 1px solid #111;
  font-style: normal;
}
.pos-consensus-chain > i:last-child { background: #111; }
</style>

<!-- Source: SlidesL7.pdf, PDF pages 11 and 17 (pending transactions, proposal and verification). The diagram illustrates a round in which a new block joins the chain. -->

---
class: pos-deck pos-security
---

# Proof of stake (POS) blockchains

### Slashing
- The blockchain incentivises correct consensus behaviour through **slashing**

<center>

```mermaid {scale: 0.7}
flowchart LR
  V["Consensus<br/>work"]
  
  R["Issuance<br/>Reward"]
  S["Slashing"]

  V -->|good behaviour| R
  V -->|bad behaviour| S
```

</center> <v-click>

### Economic security
- A high dollar value of total stake, incentivised by issuance, makes a $51\%$ attack expensive
- Diversity in the staking pool: decentralised staking reduces the risk of coordination attacks

</v-click>

<!-- Source: LST talk 1, slide 4. -->

---
class: pos-deck
---

# Limit of BTC

Recall that BTC is designed mainly as a medium of exchange, or a payment system, a ledger.

It limits the usage of BTC.

Whether BTC has value is based on the common belief on whether it can store value and be used for exchange.

<!-- Source: Yanwei Jia, SlidesL8.pdf, slide 5. -->

---
class: pos-deck
---

# Ethereum

Ethereum (ETH) is a Blockchain network that introduced a built-in Turing-complete programming language that can be used for creating various decentralized applications (Dapps).

In contrast to BTC, where the distributed nodes serve as databases, in ETH, the distributed nodes really serve as computing devices that conduct calculations specified by certain “program”. In other worlds, ETH is a decentralized or world computer, where you cannot tamper the code nor the data.

Ethereum’s groundbreaking innovation is to combine the general-purpose computing architecture of a stored-program computer with a decentralized blockchain.

<!-- Source: Yanwei Jia, SlidesL8.pdf, slide 6. -->

---
class: pos-deck
---

# Toy Example

- Suppose you download a calculator app from Google play store on you Android phone or from App store on you iPhone.
  - once you input “1 + 1” on your device, the code gets executed on your device, and you get “2” as output.
- Suppose you download a Wolfram app that allows you to do cloud computation.
  - once you input “1 + 1” on your device, the input is sent to Wolfram and the code gets executed on Wolfram machine, and returns “2” as output, the output is sent to you.
- Suppose you download a calculator Dapp on ETH.
  - once you input “1 + 1” on your device, the input is sent to everyone in the network, the code gets executed on selected nodes, and returns “2” as output, the output is sent to you and everyone in the network.

<!-- Source: Yanwei Jia, SlidesL8.pdf, slide 7. -->

---
class: pos-deck
---

# Smart Contracts

Because ETH is programmable, it can facilitate a “programmed transfer/payment”, known as a “smart contract”.

E.g., in BTC, transactions only in the form of “A pays B 10 BTC” can be allowed, however, in ETH, a contract in the form of “A pays B 10 BTC after 1st-May-2024, if A’s balance exceeds 10 BTC” can be allowed.

A contract can be thought of as a special app (a few lines of code), so it will be executed on the network in the distributed way. – you do not need to worry about whether the contract is tampered or will be enforced.

<!-- Source: Yanwei Jia, SlidesL8.pdf, slide 8. -->

---
class: pos-deck
---

# Features of Smart Contracts

- Deployed, stored, executed on ETH blockchain.
- Automated execution.
- Verifiable transaction.
- Public transaction records.
- Anonymous identities.
- **Extremely, extremely, slow in computational speed**. Even slower than a calculator produced in 1990.<sup>1</sup>

<small><sup>1</sup> cf. <a href="https://www.newsbtc.com/news/ethereum/ethereum-slower-than-a-90s-calculator-can-2-0-save-the-world-computer/">NewsBTC</a></small>

<!-- Source: Yanwei Jia, SlidesL8.pdf, slide 9. -->

---
class: pos-deck
---

# Brief History

- Ethereum was first described in Vitalik Buterin’s white paper in 2013 with the goal of developing decentralized applications.
- In 2014, Ethereum Virtual Machine (EVM) was specified in a paper by Gavin Wood, and the formal development of the software also began.
- In 2015, Ethereum created its genesis block marking the official launch of the platform.
- In 2018, Ethereum took second place in Bitcoin in terms of market capitalization.
- In 2022, Ethereum has shifted from PoW to PoS consensus mechanism.

<!-- Source: Yanwei Jia, SlidesL8.pdf, slide 10. -->

---
class: pos-deck
---

# Ether

- Ether is the cryptocurrency used in the Ethereum network just like a bitcoin is used in a blockchain network.
- It can be exchanged to dollars or other traditional currencies through Cryptoexchanges.
- The smallest unit is called “wei”, $1\,\mathrm{ETH}=10^{18}\,\mathrm{wei}$.
- It is the only currency that can be used to pay transaction costs, which go to miners as well.
- Ether is often used to purchase gas (**explained next**), which is used to pay for the computation of any transaction on the Ethereum network.

<!-- Source: Yanwei Jia, SlidesL8.pdf, slide 11. -->

---
class: pos-deck
---

# Gas

- Gas is an internal currency of the Ethereum network.
- The execution and resource utilization cost is predetermined in Ethereum in terms of Gas units, called “gwei”. $1\,\mathrm{ETH}=10^9\,\mathrm{gwei}$.
- To complete every transaction on the Ethereum network, a consumer must first make a payment—send out ethers—and the intermediate monetary value is known as gas.
- Gas is a unit of measurement on the Ethereum network for the computing power used to execute a smart contract or a transaction.

<!-- Source: Yanwei Jia, SlidesL8.pdf, slide 12. -->

---
class: pos-deck
---

# Financial services in CeFi and DeFi

| Financial service | CeFi provider | DeFi alternative |
| :--- | :--- | :--- |
| Trading | Centralised exchanges | Automated market makers (AMMs) |
| Lending and borrowing | Banks and securities lending agents | Collateralised lending pools |
| Derivatives | Exchanges and dealers | On-chain perpetuals and options |
| Asset management | Fund managers | Investment vaults |
| Payments and settlement | Banks and payment networks | Stablecoin transfers |

<style>
table {
  width: 100%;
  table-layout: fixed;
  font-size: 1.25rem;
  line-height: 1.35;
}
th, td {
  padding: 0.7rem 0.85rem;
  vertical-align: top;
}
th { background: #eef2f6; font-weight: 600; }
th:first-child { width: 25%; }
td:first-child { font-weight: 600; }
</style>

---
section: Security
class: pos-deck pos-uses
---

# Two uses of blockchain capital

<div class="uses-columns">
<div>

### DeFi: productive capital

Users lock capital in financial applications. Outside users pay for these services, generating fees and economic value

</div>
<div>

### Staking: security capital

Stakers lock capital in the protocol. They secure transactions and the financial services built on the blockchain.

</div>
</div>

![DeFi users generate productive activity and stakers provide security; outside users pay service fees that enter the blockchain economy.](./images/blockchain-uses.svg){class="uses-diagram"}

<style>
.uses-columns { display: grid; grid-template-columns: 1fr 1fr; gap: 2.5rem; }
.uses-columns h3 { font-size: 1.35rem; margin: 0 0 0.4rem; }
.uses-columns p { margin: 0; line-height: 1.4; }
.uses-diagram { display: block; width: 100%; margin: 0.3rem auto 0; }
</style>

<!-- DeFi and staking are two uses of capital: an investor may allocate to both. External demand generates service fees, while staking secures the protocol that supports the financial services. -->

---
class: pos-deck pos-issuance
---

# Issuance / slashing in USD

* Price of ETH $P=\$1$. 
* Supply of ETH $Q=2\, \footnotesize\text{ETH}$ 
* Stakers hold $1$ ETH, DeFi users hold $1$ ETH

$\implies$ market cap of ETH = $Q\times P = \$\,2.$
<v-click>

* Protocol issues $1$ ETH to stakers $\implies$ new supply $Q = 3 \, \footnotesize\text{ETH}$ 
<v-click>

* Market Cap in USD does not change $\implies$ price adjusts to $P = \$\,2/3$
<v-click>

$\implies$  stakers hold 2 ETH worth $\$\,4/3$,  DeFi users 1 ETH worth $\$\,2/3$

<v-click>

**$\implies$ Issuance redistributes USD wealth from ETH holders to stakers, it does not create or destroy USD**
$$
\boxed{\text{ETH Issuance policy } dI^e_t/I^e_t \equiv \text{USD tax policy } dI^\$_t/I^\$_t \text{ on DeFi users}}
$$

<v-click>

### Slashing
* Slashing burns ETH of stakers and transfers value to non‑stakers via price adjustment

</v-click>
</v-click>
</v-click>
</v-click>
</v-click>

<!-- Source: LST talk 2, slide 9. -->

---
class: pos-deck
---

# Issuance as a tax for security

<section class="tax-analogy">
  <h2>Government</h2>
  <div class="tax-analogy-flow">
    <div><strong>Productive people</strong><span>Pay taxes</span></div>
    <span aria-hidden="true">→</span>
    <div><strong>Government</strong><span>Uses tax revenue to pay companies</span></div>
    <span aria-hidden="true">→</span>
    <div><strong>Companies</strong><span>Build infrastructure</span></div>
    <span aria-hidden="true">→</span>
    <div><strong>Public infrastructure</strong></div>
  </div>
</section>

<section class="tax-analogy">
  <h2>Proof-of-stake blockchain</h2>
  <div class="tax-analogy-flow">
    <div><strong>Productive users</strong><span>Bear the cost of dilution</span></div>
    <span aria-hidden="true">→</span>
    <div><strong>Protocol</strong><span>Issues new tokens to stakers</span></div>
    <span aria-hidden="true">→</span>
    <div><strong>Stakers</strong><span>Propose and verify blocks</span></div>
    <span aria-hidden="true">→</span>
    <div><strong>Blockchain security</strong></div>
  </div>
</section>

<style>
.tax-analogy + .tax-analogy { margin-top: 2rem; }
.tax-analogy h2 { margin: 0 0 0.65rem; }
.tax-analogy-flow {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr) auto) minmax(0, 1fr);
  align-items: center;
  gap: 0.75rem;
  color: #111;
  text-align: center;
}
.tax-analogy-flow > div {
  display: grid;
  align-content: center;
  align-self: stretch;
  min-height: 6.5rem;
  padding: 0.65rem;
  border: 2px solid currentColor;
  background: #fff;
  line-height: 1.3;
}
.tax-analogy-flow > div > span { margin-top: 0.35rem; }
.tax-analogy-flow > span { font-size: 1.5rem; }
</style>

---
class: pos-deck pos-economy
---

# Blockchain economy and users

* Small open economy with continuum of homogeneous users (mass one).
* Consumption good normalized to $1$ USD.

<v-click>

* Blockchain users choose a consumption stream $\{c_t\}_{t=0}^\infty$ that maximises expected log utility
$$E_0\int_0^{\infty} e^{-\beta\,t}\,\log(c_t)\,dt$$

<v-click>

- Users allocate wealth across:
  1. Consumption (USD)
  2. DeFi  (with native ETH)
  3. Staking

<v-click>

* Each infinitesimal user take as given
  - $P_t$: price of ETH
  - $S_t$: dollar value of staked ETH
  - $D_t$: dollar value of ETH locked in DeFi protocols
  - $Q_t$: supply of ETH in the blockchain

</v-click>
</v-click>
</v-click>

<style>
li { line-height: 1.6; }
</style>

<!-- Source: LST talk 1, slide 9. -->

---
class: pos-deck pos-staking-return
---

# Returns to staking (no slashing)

* Issuance is a proportional rate $dI_t/I_t$, applied to staked ETH, as currently implemented in Ethereum. <br> The number of ETH issued at time $t$ is
$$
\underbrace{\frac{S_t}{P_t}}_{\text{staked ETH}}
\times
\underbrace{\frac{dI_t}{I_t}}_{\text{issuance policy}}\,
$$
<v-click>

- The dollar value of wealth distributed to stakers at time $t$ is
$$
\underbrace{\frac{S_t}{P_t}\,\frac{dI_t}{I_t}}_{\text{ETH issued}}\times\underbrace{P_t}_{\text{ETH price}}\,
$$
<v-click>

- The return to staking, per dollar locked in staking, is therefore
$$
\frac{d\nu_{S,t}}{\nu_{S,t}} = \underbrace{\frac{S_t}{P_t}\,\frac{dI_t}{I_t}}_{\text{ETH issued}}
\times
\underbrace{P_t}_{\text{ETH price}}
\times
\underbrace{\frac{1}{S_t}}_{\text{normalized by total stake}}
=
\frac{dI_t}{I_t}\,
$$

</v-click>
</v-click>

<style>
:deep(.katex-display) { margin: 0.6rem 0; }
</style>

<!-- Source: LST talk 1, slide 11. -->

---
class: pos-deck
---

# Returns to DeFi

### Returns to DeFi have two components
1. productivity 
2. issuance tax

<br>

<v-click>

### Productivity
* The return from DeFi due to **productivity** is stochastic:
  $$
  \mu_{D}\,dt+\sigma_{D}\,dW_{D,t}\,
  $$
  - $\mu_{D}$: growth of the blockchain economy driven by wealth locked in DeFi protocols and adoption
  - $W_{D,t}$: productivity shocks (exogenous demand shocks, hacks, theft, and political risk)
  - $\sigma_{D}$: scales the magnitude of these shocks

</v-click>

<!-- Source: LST talk 1, slide 12. -->

---
class: pos-deck
---

# Returns to DeFi


### Issuance tax
- Issuance does not create or destroy dollar wealth in the blockchain economy $\implies$ issuance enters as a negative component of returns to productive ETH
$$
- \underbrace{S_t\,\frac{dI_t}{I_t}}_{\text{dollars distributed to stakers}}
\times
\underbrace{\frac{1}{D_t}}_{\scriptsize \begin{array}{c}\text{normalized by dollar}\\\text{value of productive ETH}\end{array}}
$$

<v-click>

### Returns to DeFi
- Combining this issuance tax with stochastic productivity yields the return to DeFi:
$$
\frac{d\nu_{D,t}}{\nu_{D,t}}
= \underbrace{\mu_{D}\,dt+\sigma_{D}\,dW_{D,t}}_{\text{productivity}}
-
\underbrace{\frac{S_t}{D_t}\,\frac{dI_t}{I_t}}_{\text{tax on productive capital}}
$$
</v-click>

<!-- Source: LST talk 1, slide 13. -->

---
class: pos-deck pos-user
---

# Blockchain user problem

- Let $x_t^i$ denote the dollar net worth of user $i\in[0,1]$
- Each user allocates a fraction $\theta_t^i$ of wealth to DeFi, with the remaining share $1-\theta_t^i$ in staking
$$
\frac{dx_t^i}{x_t^i}
=\theta_t^i\,\frac{d\nu_{D,t}}{\nu_{D,t}}
+\left(1-\theta_t^i\right)\frac{d\nu_{S,t}}{\nu_{S,t}}
-\frac{c_t^i}{x_t^i}\,dt,
$$


<br>

<v-click>

### In the more general model:

#### Dollar return to DeFi: $\small \ \qquad \qquad \qquad \qquad \underbrace{\mu_D\,dt+\sigma_D\,dW_{L,t}}_{\text{productivity rate}}-\underbrace{\frac{S_{t}}{D_t}\frac{dI_{t}}{I_{t}}}_{\text{issuance tax}}+\underbrace{\gamma\frac{S_{t}}{D_t+S_t}dN_{t}}_{\text{deflation}}$

#### $\footnotesize \qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\quad\swarrow\qquad\qquad\qquad \nearrow$

#### Dollar return to staking: $\small  \qquad \qquad \qquad \qquad \qquad \qquad  \underbrace{\frac{dI_{t}}{I_{t}}}_{\text{issuance}}-\underbrace{\gamma\frac{D_{t}}{D_t+S_t}dN_{t}}_{\text{slashing}}$


</v-click>

<!-- Source: LST talk 1, slide 14. -->

---
class: pos-deck pos-allocation
---

# Blockchain user problem

- We consider a class of issuance policies that respond to shocks (yielding a unique equilibrium)
$$
\frac{dI_t}{I_t}
=
\frac{D_t}{P_t Q_t}\,\left(\mu_{I,t}\,dt+\sigma_{I,t}\,dW_{D,t}\right)
$$

<v-click>

- Optimal allocation
$$
\theta_{t}^{i\,\star}
=
\frac{\mu_{D}-\mu_{I,t}}{\left(\sigma_{D}-\sigma_{I,t}\right)^{2}}
-
\frac{D_t}{S_t+D_t}\,\frac{\sigma_{I,t}}{\sigma_{D}-\sigma_{I,t}}
$$

$\implies$ Higher issuance reduces the allocation to productive DeFi

<v-click>

- Zero allocation to DeFi if $\qquad \quad\mu_{I,t}\ge \mu_{D}-\frac{D_t}{S_t+D_t}\,\sigma_{I,t}\left(\sigma_{D}-\sigma_{I,t}\right)$

- No staking if  $\qquad \quad\mu_{I,t}\le \mu_{D}-\left(\sigma_{D}-\frac{S_t}{S_t+D_t}\,\sigma_{I,t}\right)\left(\sigma_{D}-\sigma_{I,t}\right)$

</v-click>
</v-click>

<!-- Source: LST talk 1, slide 15. -->

---
class: pos-deck pos-clearing
---

# Clearing 

- Aggregate user wealth equals the market capitalization of ETH:
$$
x_t \equiv \int_0^1 x_t^i\,di = P_t Q_t,
$$

- Portfolio choices clear the DeFi and staking markets:
$$
D_t = \theta_t\,x_t
\qquad\text{and}\qquad
S_t = (1-\theta_t)\,x_t
\qquad \implies \qquad
P_t\,Q_t = S_t+D_t
$$

<v-click>

- Only DeFi and consumption creates or destroys wealth

$$
\frac{d(P_t Q_t)}{P_t Q_t}
=
\theta_t^\star\big(\mu_D\,dt+\sigma_D\,dW_{D,t}\big)
-\beta\,dt.
$$

</v-click>

<v-click>

- Staker holdings change due to issuance

$$
dQ_{t}=\frac{S_{t}}{P_{t}}\,\frac{dI_{t}}{I_{t}}
$$

</v-click>

<!-- Sources: LST talk 1, slide 16 (clearing only), slide 17 (market cap), slide 19 (aggregate supply); LST talk 2, slide 11 (wealth and holdings). -->

---
class: pos-deck pos-equilibrium
---

# Equilibrium

### Equilibrium allocation

- All users choose the same portfolio share:
  - $\theta_t^{\star}=0$ if $\mu_{I,t}\ge \mu_D$
  - $\theta_t^{\star}=1$ if $\mu_{I,t}\le \mu_D-\sigma_D\left(\sigma_D-\sigma_{I,t}\right)$
  - Otherwise,
  $$
  \theta_t^{\star}
  =
  \frac{\mu_D-\mu_{I,t}}{\sigma_D\left(\sigma_D-\sigma_{I,t}\right)}
  $$

<v-click>

### Equilibrium staking return

$$
\frac{\mu_D-\mu_{I,t}}{\sigma_D\left(\sigma_D-\sigma_{I,t}\right)}\,\mu_I
$$

</v-click>

<v-click>

### Equilibrium productivity of the blockchain

$$
\mu_D\,\left(1-\frac{\mu_D-\mu_{I,t}}{\sigma_D\left(\sigma_D-\sigma_{I,t}\right)}\right)\,\mu_I
$$

</v-click>

<style>
li { line-height: 1.5; }
:deep(.katex-display) { margin: 0.4rem 0; }
</style>

<!-- Sources: LST talk 1, slide 16 (symmetric allocation) and slide 18 (staking return and productivity). Equations reproduced as written in the source. -->

---
class: pos-deck pos-laffer
---

# Laffer curve: dangers of too much issuance

$$
\boxed{\ \text{staking return}\ =\ \text{productive base}\ \times\ \text{issuance tax rate}\ }
$$

![laffer](./images/laffer.png){style="display: block; margin: 0 auto; width: 620px; max-height: 220px; object-fit: contain"}


- Higher issuance raises the tax applied to productive output
<v-click>

- It simultaneously reduces the equilibrium amount of productive ETH
<v-click>

- Beyond a certain point, the contraction of the tax base dominates the increase in the tax rate
<v-click>

- **In practice**: with an outside investment option, when staking returns fall below the risk-free rate, users leave the blockchain

</v-click>
</v-click>
</v-click>

<!-- Sources: LST talk 1, slide 18 (plot and explanation); LST talk 2, slide 13 (staking return = productive base × issuance tax rate). -->

---
class: pos-deck pos-policy
---

# Issuance (and slashing) are useful

### Issuance policy is effective because it influences dollar incentives

$$\footnotesize
\text{allocation } = \theta({\color{red} \mu_{\iota}}, {\color{red} \sigma_{\iota}}) \qquad \qquad \qquad \text{ETH prices: } \begin{cases}
\text{drift}  & = \mu_P({\color{red} \mu_{\iota}},{\color{red} \sigma_{\iota}})\\
\\\text{productivity shocks}  & = \sigma_P({\color{red} \mu_{\iota}},{\color{red} \sigma_{\iota}}) \\
\\\text{slashing shocks} & =\gamma_P({\color{red} \mu_{\iota}}, {\color{red} \sigma_{\iota}})
\end{cases}
$$

<br>

<v-click>

### Slashing is effective because it influences dollar incentives

<br>



<v-click>

### Policy objectives can be attained

- Reduce eth volatility
- Target staking share
- Long-term economic security (incentivise productivity and then increase security)

</v-click>
</v-click>

<!-- Source: LST talk 1, slide 20. -->

---
class: pos-deck pos-prices
---

# ETH prices

### Equilibrium and clearing conditions

- Assume  $dP_t / P_t = \mu_{P,t} \, dt + \sigma dW_{D,t}$
$$
\begin{aligned}
\mu_{P,t}&=
\underbrace{\theta_t^{\star}\,\mu_D
-\beta}_\text{discounted productivity}
-\underbrace{\left(1-\theta_t^{\star}\right)\,\mu_{I,t}^e}_\text{inflation from issuance}
\\[5pt]
&-\underbrace{\theta_t^{\star}\left(1-\theta_t^{\star}\right)\sigma_{I,t}^e\,\sigma_D}_\text{inflation/deflation: productivity shocks}
+\underbrace{\left(1-\theta_t^{\star}\right)^2\sigma_{I,t}^{e\,2}}_\text{issuance risk}\\
\\
\sigma_{P,t}&=
\underbrace{\theta_t^{\star}\,\sigma_D}_{\text{productivity risk}}
-\underbrace{\left(1-\theta_t^{\star}\right)\,\sigma_{I,t}^e}_{\text{issuance risk}}\,.
\end{aligned}
$$


 $-\theta_t^{\star}\,(1-\theta_t^{\star})\,\sigma_{I,t}^e\,\sigma_D$: issuance that expands ETH supply in response to positive shocks generates an inflationary effect


 $(1-\theta_t^{\star})^2\,\sigma_{I,t}^{e,2}$: higher issuance volatility increases the riskiness of staking $\implies$  users reallocate toward productive ETH

<!-- Source: LST talk 1, slide 19, with the supply dynamics removed and the price equation wrapped across lines. -->

---
section: Liquid staking
---

# What is liquid staking?



### Consensus (validation) has frictions
- Hardware, IT/software expertise, a $32$ ETH minimum
- **opportunity cost:** staked ETH cannot be used

$\implies$ frictions shrink the staking base

<v-click>

### Liquid staking addresses these frictions

<div class="flex flex-col items-center mt-2" style="font-size:0.95rem;">
<div class="px-5 py-1.5 rounded-md text-white font-semibold" style="background:#3838a0;">Liquid staking</div>
<div class="grid grid-cols-2 w-full text-2xl leading-none mt-1 mb-1" style="max-width:980px; color:#3838a0;"><div class="text-center">↓</div><div class="text-center">↓</div></div>
<div class="grid grid-cols-2 gap-10 w-full" style="max-width:980px;">
<div class="rounded-lg px-5 py-3 text-left" style="background:#ECECFF; border:1.5px solid #3838a0;"><div class="text-center font-semibold pb-1 mb-2" style="color:#3838a0; border-bottom:1px solid #b5b4e6;">(delegated) Staking</div><ul class="list-disc pl-5 space-y-1"><li>Validation is delegated: users lock native tokens in a pool</li><li>Earn staking rewards</li><li>Examples: Lido, Rocket pool, Ankr, Marinade Finance (Solana)</li></ul></div>
<div class="rounded-lg px-5 py-3 text-left" style="background:#ECECFF; border:1.5px solid #3838a0;"><div class="text-center font-semibold pb-1 mb-2" style="color:#3838a0; border-bottom:1px solid #b5b4e6;">Liquid</div><ul class="list-disc pl-5 space-y-1"><li>Receive a derivative token that represents the staked assets</li><li>The token is tradable in DeFi</li></ul></div>
</div>
</div>

</v-click>

<!--<v-click>

### Benefits: 
  - No opportunity costs: assets remain accessible for DeFi use
  - Better economic security

</v-click>-->

---

# Liquid staking today

### Liquid staking has reshaped how ETH is held and used
- Easier than solo staking, and reduces reward risk

<v-click>

- Total staked ETH (June 2026): $\approx 40$ million ETH (32 $\%$ of total ETH)
- Total ETH in liquid staking $\approx 40\%$

![stakinghistory](<./LST talk 2/images/solostakers.png>){style="transform: translate(75%, 0%); width: 350px"}

<v-click>

- Derivative tokens (stETH, rETH) are productive in DeFi — collateral on Aave, traded on Uniswap

</v-click>
</v-click>

---

# Motivation

<p style="text-align: center;"><h3> <u>Question</u> <br>

What are the effects of liquid staking on the macroeconomics of blockchains?

</h3>
</p>

<v-click>

<div class="text-center text-2xl mt-12">

### <u>Answers</u>

Tension between productive ETH and staked ETH is what secures the blockchain: issuance and slashing are effective

</div>

</v-click>

<v-click>

<div class="text-center text-2xl mt-6">

LSTs eliminate this tension $\implies$ issuance and slashing lose their effects

</div>

</v-click>

<v-click>

<div class="text-center text-2xl mt-6">

Natural forces drive the system toward LSTs

</div>

</v-click>



---
layout: two-cols-header
---

# Blockchain economy with only liquid staking tokens

::left::

<br>
<br>
<br>
<br>

### Users allocate wealth across:
  * Consumption (USD)
  * DeFi <u>**with LSTs**</u>
  * Staking

<br>



::right::

<v-click>

## Dollar returns:
- Staking: $\qquad\qquad\quad\qquad\qquad\quad$ <u>**zero**</u>
- DeFi: $\qquad\qquad\quad\qquad\qquad\underbrace{\mu^{\$}\,dt+\sigma^{\$}\,dZ_{t}}_{\text{productivity rate}}$

<v-click>

### Why ? 

* Price of ETH $P=\$1$. $\quad$ Supply of ETH $Q=2\, \footnotesize\text{ETH}$.
* Stakers hold $1$ ETH, DeFi users (with LSTs) hold $1$ ETH.
* Protocol issues $1$ ETH. DeFi users holding LSTs are also stakers $\implies$ issuance spreads across all staked ETH
* Stakers hold 1.5 ETH worth $\$\,1$, DeFi users (through LSTs) hold 1.5 ETH worth $\$\,1$

**$\implies$ Issuance has no dollar effect, there is no tax**



</v-click>
</v-click>

---

# Consequences
- **ETH issuance** no longer pays for security and does not affect incentives

<br>

- **Slashing** no longer affects USD wealth


<br>

- **Solo staking** or **passive LST** is not viable

<br>

<v-click>

- **Centralisation**: total stake in the hands of liquid staking protocols

<br>

<v-click>

- **Centralisation**:
  * Issuance is a temporary transfer of wealth from stakers in the pool that wins the block, to other stakers
  * Aggregating in one liquid staking pool minimizes wealth variance $\implies$ one surviving pool is the dominant strategy when (symmetric) liquid staking pools compete.


</v-click>
</v-click>


---

# PoS blockchains today

* Users can be productive with both LSTs and ETH
<br>
<br>

<v-click>

* Users allocate wealth across:
  * Consumption (USD)
  * DeFi (with LSTs)
  * DeFi (with ETH)
  * Staking (with LSTs)

<v-click>
<br>

* <u>**Productivity rates**</u> of both tokens are positively correlated



</v-click>

</v-click>

---

# Dollar returns

- DeFi with LSTs $\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad \underbrace{\mu^{\$}\,dt+{\color{red}\sigma^{\$}\,dZ_{t}}}_{\text{LST productivity rate}}+\text{issuance}$

$$
\qquad\qquad\qquad\qquad\qquad\qquad\qquad\quad\uparrow
$$
- DeFi with native tokens $\qquad\qquad\qquad\qquad\qquad\qquad \underbrace{\mu^{\$}\,dt+{\color{blue}\sigma^{\$}\,dW_{t}}}_{\text{ETH productivity rate}}-\text{issuance tax}$
$$
\qquad\qquad\qquad\qquad\qquad\swarrow
$$
- Staking with LSTs $\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\quad \text{issuance}$

<v-click>

- Correlation: accessibility to DeFi with LSTs
$$
\qquad\qquad\qquad\qquad\langle {\color{blue}W},{\color{red}Z}\rangle = \rho > 0
$$

</v-click>

---
layout: two-cols-header
---

# Issuance/correlation favour LSTs

::left::

###  $\qquad$ Issuance
![issuance](<./LST talk 2/images/issuance_nocost.png>){style="transform: translate(0%, 0%); width: 450px"}

::right::

<v-click>

###  $\qquad$ Correlation
![correl](<./LST talk 2/images/correl_nocost.png>){style="transform: translate(0%, 0%); width: 450px"}

</v-click>

---

# Doable issuance shrinks with correlation

![correleffect3](<./LST talk 2/images/correleffect3.jpg>){style="display:block; margin: 0.5rem auto 0; width: 490px"}

---

# Strategic complementarity

- DeFi with LSTs $\qquad\qquad\qquad\qquad\qquad\quad \underbrace{\mu^{\$}\,dt+{\color{red}\sigma^{\$}\,dZ_{t}}}_{\text{LST productivity rate}}-\underbrace{c\left(\text{LST}_t\right) dt}_{\text{endog liq cost stETH}}+\text{issuance}$

$$
\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\quad\uparrow
$$
- DeFi with native tokens $\qquad\qquad\qquad\qquad \underbrace{\mu^{\$}\,dt+{\color{blue}\sigma^{\$}\,dW_{t}}}_{\text{ETH productivity rate}}-\underbrace{c\left(D_t\right)dt}_{\text{endog liq cost ETH}}-\text{issuance tax}$
$$
\qquad\qquad\qquad\qquad\qquad\qquad\qquad\swarrow
$$
- Staking with LSTs $\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad \text{issuance}$

---
layout: two-cols-header
---

# Liquidity costs  $c\left(x\right) = a - b\,x$

::left::

###  $\qquad$ Without strategic complementarity
![issuance](<./LST talk 2/images/issuance_nocost.png>){style="transform: translate(0%, 0%); width: 450px"}

::right::

###  $\qquad$ With strategic complementarity
![correl](<./LST talk 2/images/issuance_cost.png>){style="transform: translate(0%, 0%); width: 450px"}

---
layout: two-cols-header
---

# Liquidity costs  $c\left(x\right) = a - b\,x$

::left::

###  $\qquad$ Without strategic complementarity
![issuance](<./LST talk 2/images/correl_nocost.png>){style="transform: translate(0%, 0%); width: 450px"}

::right::

###  $\qquad$ With strategic complementarity
![correl](<./LST talk 2/images/correl_cost.png>){style="transform: translate(0%, 0%); width: 450px"}



---
section: Layer 2
class: pos-deck l2-slide l2-intro
---

# Layer 2 blockchains

<div class="l2-intro-grid">
<div>

- Layer 1 blockchains (L1s) are slow because of consensus $\implies$ throughput is limited.

- **A layer 2 (L2) is a separate blockchain that extends Ethereum and inherits the security guarantees of Ethereum.**

- The main goal of L2s and scalability is to increase transaction speed (faster finality) and transaction throughput (high transactions per second), without sacrificing decentralization or security.

- Capital can flow between L1 and L2s.

</div>

![Capital flows between Ethereum, L2s, and other blockchains.](./images/L2_1.png){class="l2-network-image"}

</div>

<!-- Layer 2 introduction; wording and illustration supplied by the presenter. -->

---
class: pos-deck l2-slide l2-image-slide
---

# L2s are cheap

![Average cost per L2 user operation, with calldata, blob, compute, and overhead components.](./images/L2_3.png){class="l2-cost-image"}

<!-- Supplied L2_3.png; retain the complete screenshot and its original values. -->

---
class: pos-deck l2-slide l2-image-slide l2-productivity
---

# L2s are more productive

![Transaction throughput across L2s and Ethereum.](./images/L2_2.png){class="l2-throughput-image"}

<div v-click class="l2-blob-payment">

**L2s pay blob fees to L1 stakers.**

</div>

<!-- Supplied L2_2.png. As in the model in the source deck, blob fees represent payments supporting L1 staking. The source distinguishes this modeling treatment from Ethereum's burning of blob base fees. -->

---
class: pos-deck l2-slide l2-capital
---

# Capital taxation and security

<div class="l2-capital-grid">
<div>
<h3>Ethereum (L1)</h3>
<table>
<thead><tr><th>Asset</th><th>Value</th><th>Share</th></tr></thead>
<tbody>
<tr class="l2-native-row"><td>Ether — ETH</td><td>&#36;246.5B</td><td>60.0%</td></tr>
<tr><td>Tether — USDT</td><td>&#36;66.7B</td><td>16.2%</td></tr>
<tr><td>USD Coin — USDC</td><td>&#36;42.1B</td><td>10.2%</td></tr>
<tr><td>Chainlink — LINK</td><td>&#36;7.8B</td><td>1.9%</td></tr>
<tr><td>Sky Dollar — USDS</td><td>&#36;5.3B</td><td>1.3%</td></tr>
</tbody>
</table>
</div>
<div>
<h3>Arbitrum (L2)</h3>
<table>
<thead><tr><th>Asset</th><th>Value</th><th>Share</th></tr></thead>
<tbody>
<tr class="l2-native-row"><td>ETH &amp; derivatives</td><td>&#36;3.64B</td><td>21.3%</td></tr>
<tr><td>Stablecoins</td><td>&#36;9.03B</td><td>52.9%</td></tr>
<tr><td>BTC &amp; derivatives</td><td>&#36;917.34M</td><td>5.37%</td></tr>
<tr><td>Other</td><td>&#36;3.38B</td><td>19.8%</td></tr>
<tr><td>Public RWAs</td><td>&#36;95.49M</td><td>0.55%</td></tr>
</tbody>
</table>
</div>
</div>

<div v-click class="l2-capital-takeaway">

**Productive, non-staked ETH pays for security!**

One dollar on L1 does not pay the same issuance tax as one dollar on L2.

</div>

<!-- Tables transcribed from the presenter's two attached images. Ethereum covers selected token values; Arbitrum reports TVS categories, with its original 16 January 2026 date. -->

---
class: pos-deck l2-slide l2-payment
---

# Security payment

L2 operators pay stakers a fee $b$ per dollar of L2 capital and pass it on to investors.

<div class="l2-payment-table">

$$
\def\arraystretch{1.65}
\begin{array}{lcc}
\hline
&\textbf{One dollar on L1}&\textbf{One dollar on L2}\\[4pt]
\hline
\text{Payment per dollar}&\iota&
\underbrace{\chi\iota}_{\text{issuance tax}}+
\underbrace{b}_{\text{blob fee}}\\[18pt]
\hline
\end{array}
$$

</div>

- $\iota$: issuance tax per dollar of non-staked L1 capital.
- $\chi\in[0,1]$: native-token demand per dollar on L2.

<br>

$\implies$ Investment on both layers finances L1 staking rewards.

<!-- Source: L2 talk, frame 6. -->

---
class: pos-deck l2-slide l2-impact
---

# L2 trade-off

<div class="l2-two-columns">
<div>

### More capital

Higher productivity attracts investors

</div>
<div>

### Less tax

Each dollar pays less issuance tax

</div>
</div>

<div class="l2-claim l2-question">

How much must L2s pay to preserve L1-only security?

</div>

<!-- Source: L2 talk, frame 7. -->

---
class: pos-deck l2-slide l2-security
---

# Security and productivity

- Security is measured by $S$, the **dollar value staked on L1**.

- Productivity returns per dollar

$$
\begin{aligned}
R_1(S)&=\mu_1-\kappa_1J_1(S),\\[10pt]
R_2(S)&=\mu_2-\kappa_1J_1(S)-\kappa_2J_2.
\end{aligned}
$$

- $J_1(S)\sim\operatorname{Poisson}(p_1(S))$ and $J_2\sim\operatorname{Poisson}(p_2)$ are independent.

- $p_1(S)$ strictly decreases in $S$.

<!-- Source: L2 talk, frame 10; independent Poisson counts and decreasing L1 attack intensity retained. -->

---
class: pos-deck l2-slide l2-timeline
---

# Model

Investors and stakers form two continua of infinitesimal agents.

<div class="l2-stages">
<div class="l2-stage">
<div class="l2-stage-time">

$t=0$

<span>Policy</span>
</div>
<div class="l2-stage-content">

Issuance $\iota$ and blob fee $b$ are fixed.

</div>
</div>
<div class="l2-stage">
<div class="l2-stage-time">

$t=1$

<span>Stake commitment</span>
</div>
<div class="l2-stage-content">

Stakers commit their stake, which determines security of the blockchain economy.

</div>
</div>
<div class="l2-stage">
<div class="l2-stage-time">

$t=1$

<span>Entry and allocation</span>
</div>
<div class="l2-stage-content">

Investors decide whether to enter.<br>Entrants allocate $W_E$ between L1 ($W_{E,1}$) and L2 ($W_{E,2}$).

</div>
</div>
<div class="l2-stage">
<div class="l2-stage-time">

$t=2$

<span>Realization</span>
</div>
<div class="l2-stage-content">

Productivity output and attacks are realized
</div>
</div>
</div>

<!-- Source: L2 talk, frame 9; timing diagram redrawn in editable HTML/CSS. -->

---
class: pos-deck l2-slide l2-dense l2-investors
---

# Investors' problem ($t=1$)

- Continuum of investors have mean–variance preferences, initial wealth $W_I$, and risk aversion $\rho_I$. They observe aggregate $S$.

- For portfolio shares on L1 and L2, define the net return

$$
R_P(S)=\omega_{I,1}(R_1-\iota)+\omega_{I,2}(R_2-\chi\iota-b).
$$

- Their optimal risk-adjusted excess return over the risk-free rate $r$ is

$$
\Lambda(S)=
\max_{\substack{\omega_{I,1},\omega_{I,2}\ge0\\\omega_{I,1}+\omega_{I,2}=1}}
\left\{\mathbb E[R_P(S)]-\frac{\rho_I}{2}\operatorname{Var}[R_P(S)]-r\right\}.
$$

<v-click>

- Investor $i\in[0,1]$ has private reservation value $\nu^i$. Enters only if

$$
\Lambda(S)\ge\nu^i,
\qquad \nu^i\sim U[0,\bar\nu],
\qquad \Lambda(S)\le\bar\nu.
$$

Productive capital: $\displaystyle W_E=\frac{\Lambda(S)}{\bar\nu}W_I$.

$\implies$ L2s more productive $=$ more capital

</v-click>

<!-- Source: L2 talk, frame 11. Optimization presented before entry. Lambda is the source maximized mean–variance objective minus r, written directly as a maximized excess return; subtracting r does not change optimal portfolio weights. -->

---
class: pos-deck l2-slide l2-allocation
---

# Investors' problem ($t=1$)

- L2-L1 gap

$$
\Delta=
\underbrace{\mu_2-\mu_1-\kappa_2p_2}_{\Delta^{\mu}:\;\text{expected productivity gap}}
+\underbrace{\iota(1-\chi)-b}_{\Delta^{\iota}:\;\text{payment gap}}.
$$

- Optimal investment of infinitesimal staker in L2

$$
\omega_{I,2}^{\star}=
\begin{cases}
0, & \Delta\le0,\\[7pt]
\dfrac{\Delta}{\rho_I\kappa_2^2p_2}, & 0<\Delta<\rho_I\kappa_2^2p_2,\\[7pt]
1, & \Delta\ge\rho_I\kappa_2^2p_2,
\end{cases}
\qquad
\omega_{I,1}^{\star}=1-\omega_{I,2}^{\star}.
$$




<!-- Source: L2 talk, frame 12. -->

---
class: pos-deck l2-slide l2-dense l2-stakers
---

# Stakers' problem ($t=1$)

- Continuum of stakers with mean–variance preferences
- Initial aggregate wealth $W_S$ and risk aversion $\rho_S$.
- Each infinitesimal staker takes the aggregate stake $S$ as given and the reward rate $\tau$ per dollar staked (funded by issuance and blob fees).

<v-click>

- Staker $j\in[0,1]$ chooses the wealth share $\omega_S^j\ge0$ to stake and solves

$$
\max_{\omega_S^j\ge0}\;
\begin{aligned}
&\mathbb E\!\left[(1-\omega_S^j)(1+r)
+\omega_S^j\big(1+\tau-\kappa_1J_1(S)\big)\right]\\[8pt]
&\quad-\frac{\rho_S}{2}\operatorname{Var}\!\left[(1-\omega_S^j)(1+r)
+\omega_S^j\big(1+\tau-\kappa_1J_1(S)\big)\right].
\end{aligned}
$$

</v-click>

<!-- Source: L2 talk, frame 13; original nonnegativity constraint retained. -->

---
class: pos-deck l2-slide l2-stake
---

# Equilibrium conditions (t=1)

### Staking market clearing

$$\text{Aggregate stake: }S^\star=\int_i \omega_S^i W_S^i di$$

### Security payment clearing

$$
\underbrace{\tau^{\star}S^{\star}}_{\substack{\text{Required staking}\\\text{compensation}}}
=
\underbrace{\iota W_{E,1}^{\star}+(\chi\iota+b)W_{E,2}^{\star}}_{\text{Issuance and blob-fee payments}}.
$$

<v-click>

- Result: there is a unique positive equilibrium stake $S^{\star}$.

</v-click>


<!-- Source: L2 talk, frame 14. -->

---
class: pos-deck l2-slide l2-benchmark
---

# The benchmark: L1-only

- The **L1-only economy** at the same issuance rate $\iota$. 
- If blob fees are too high $\implies$ no L2 holdings

$$
b\ge b_{\mathrm{deter}}
:=\Delta^{\mu}+\iota(1-\chi)
\quad\Longrightarrow\quad
\omega_{I,2}^{\star}=0.
$$

<v-click>

<div class="l2-two-columns l2-benchmark-values">
<div>

### Equilibrium stake

$$S_{\mathrm{L1}}^{\star}(\iota)$$

</div>
<div>

### Productive capital

$$W_{\mathrm{L1}}^{\star}(\iota)$$

</div>
</div>
</v-click>


<!-- Source: L2 talk, frame 15; final sentence restates the zero-allocation condition. -->

---
class: pos-deck l2-slide l2-blob-fee
---

# Price of security

The minimum fee that preserves L1-only security satisfies

$$
b^{\star}(\chi)=\max\!\left\{
\underbrace{\iota(1-\chi)}_{\text{avoided issuance tax}}
-\underbrace{\Delta^{\iota,\star}}_{\substack{\text{benefit from}\\\text{a larger tax base}}},\;0\right\}.
$$

<div class="l2-regime-table">

| Blob fee | Equilibrium stake | Effect of L2 |
| :-- | :-- | :-- |
| $0\le b<b^{\star}$ | $S^{\star}(b)<S_{\mathrm{L1}}^{\star}$ | L2 drains security |
| $b^{\star}\le b<b_{\mathrm{deter}}$ | $S^{\star}(b)\ge S_{\mathrm{L1}}^{\star}$ | L2 funds security |

</div>

<!-- Source: L2 talk, frame 16. -->

---
class: pos-deck l2-slide l2-plot
---

# Maximizing security

- Equilibrium stake has a unique maximum at $\widehat b\in[b^{\star},b_{\mathrm{deter}})$.

![Equilibrium aggregate stake as a function of the blob fee, compared with L1-only stake.](./images/fig_security_blob.svg){class="l2-security-plot"}

<!-- Source: L2 talk, frame 17. Original fig_security_blob.pdf converted to SVG without changing the plot. -->

---
class: pos-deck l2-slide l2-dense l2-output
---

# Productive capital and expected output

- Productive capital

$$
W_E^\star(S^\star)
$$

- Expected productive output

$$
\begin{aligned}
Y^{\star}(S^\star)={}&\underbrace{\omega_{I,1}^{\star}W_E^{\star}
\left[\mu_1-\kappa_1p_1(S^{\star})\right]}_{\text{expected L1 output}}+\underbrace{\omega_{I,2}^{\star}W_E^{\star}
\left[\mu_2-\kappa_1p_1(S^{\star})-\kappa_2p_2\right]}_{\text{expected L2 output}}.
\end{aligned}
$$

<v-click>

- The blob fees that maximize productive capital and productive output exists and is unique. 

$$
\begin{aligned}
b_W^{\star}&=\operatorname*{arg\,max}_{b\ge0}W_E^{\star}(b),
& b_Y^{\star}&=\operatorname*{arg\,max}_{b\ge0}Y^{\star}(b).
\end{aligned}
$$

<v-click>

- Both fees are smaller than the blob fee that maximises security.

$$
b_W^{\star}\le\widehat b,
\qquad b_Y^{\star}\le\widehat b,
$$



</v-click>
</v-click>


<!-- Source: L2 talk, frame 18; expected-output equation wrapped without changing its terms. -->

---
class: pos-deck l2-slide l2-dense l2-policy-ranking
---

# Blob fees versus issuance

- The payment for security per dollar is

$$
\iota\,\omega_{I,1}^{\star}+(\chi\,\iota+b)\omega_{I,2}^{\star}.
$$

- **Blob fees yield higher security than issuance**.

$$
\frac{\partial_b S^{\star}}
{\partial_b\!\left[\iota\omega_{I,1}^{\star}+(\chi\iota+b)\omega_{I,2}^{\star}\right]}
>
\frac{\partial_{\iota}S^{\star}}
{\partial_{\iota}\!\left[\iota\omega_{I,1}^{\star}+(\chi\iota+b)\omega_{I,2}^{\star}\right]}.
$$

- The same holds for equilibrium productive capital onchain

<!-- Source: L2 talk, frame 20; derivative denominators retain equilibrium portfolio reallocation. -->
