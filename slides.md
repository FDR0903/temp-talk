---
theme: frankfurt
colorSchema: light
layout: cover
class: text-center paper-talk
title: Equilibrium liquidity and risk offsetting
titleTemplate: '%s'
author: Fayçal Drissi
fonts:
  local: Montserrat, Roboto Mono, Roboto Slab
themeConfig:
  paginationX: disabled
  paginationY: disabled
  paginationPagesDisabled: [1]
infoLine: true
date: '04/12/2026'
drawings:
  enabled: false
mdc: true
defaults:
  class: discussion paper-talk
---

# <small>Equilibrium Liquidity and Risk Offsetting<br>in Decentralised Markets</small>

<br>

### Fayçal Drissi · Sebastian Jaimungal · Xuchen Wu

University of Oxford · University of Toronto

<br>

<!--
Duration: 20 seconds.
Speaking schedule: 0:00–0:20. Cumulative: 0:20.
Source: OR Revision 1/paper_revised.tex, title and authors, lines 23–32.
The main slides are timed for 40 minutes, leaving 5 minutes for discussion.
The model and results come from the revised paper. The notes identify the sources.
-->

---
section: Introduction
class: discussion paper-talk amm-motivation-slide
---

# Some news

- Decentralised exchanges (DEXs) supply the liquidity needed to trade **tokenised assets** on-chain.


- **SEC oder: Innovation Exemption (17 September 2026).**  exempts venues trading tokenised securities through (permissioned) DEX pools from the definition of “exchange”, and eligible liquidity providers from the definition of “dealer”


<figure>
  <img src="./images/tokenizationsize.png" alt="Stacked area chart showing growth in the value of tokenised assets from 2024 to 2026 across stocks, Treasury debt, commodities and other categories." />
  <figcaption>Value of tokenised assets by category · RWA.xyz</figcaption>
</figure>

<!--
Duration: 40 seconds.
Speaking schedule: 0:20–1:00. Cumulative: 1:00.
Source: RWA.xyz, tokenised asset value by category.
Source: [SEC Release No. 34-106402](https://www.sec.gov/files/rules/exorders/2026/34-106402.pdf), sections I, IV and V.
The chart measures asset value. As more assets are tokenised, a separate question
is how investors can trade them. The SEC order covers tokenised National Market
System (NMS) stocks and limits dealer relief to qualifying firms supplying liquidity
with their own capital. What determines how much liquidity AMM pools attract,
and how do those providers manage their inventory risk?
-->

---
class: discussion paper-talk participants-slide
---

# Decentralised Exchange

- A DEX operates as a pool of reserves for a reference asset $X$ and a risky asset $Y$

- Two types of agent

<div class="columns participant-roles">
<div>

### Liquidity providers (LPs)

- deposit reserves $(X_0,Y_0)$ into a pool
- held passively over $[0, T]$
- reserves act as counterparty to trades.

</div>

<svg class="dex-connector" viewBox="0 0 192 80" role="img" aria-label="Liquidity providers supply the DEX. Liquidity takers buy from and sell to the DEX.">
  <g fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
    <path d="M2 40 H54 M46 34 L54 40 L46 46" />
    <path d="M138 40 H190 M146 34 L138 40 L146 46 M182 34 L190 40 L182 46" />
    <circle cx="96" cy="40" r="35" fill="white" />
  </g>
  <text x="96" y="40" fill="currentColor" text-anchor="middle" dominant-baseline="central">DEX</text>
</svg>

<div>

### Liquidity takers (LTs)

- Buy or sell the risky asset against the pool

- Each trade changes the composition of reserves

</div>
</div>

<br>

<v-click :at="1">

The trading function determines feasible reserves:

$$
f(X_0,Y_0) = \kappa^2 =  f(X_t,Y_t), \qquad t\in[0,T]
$$

</v-click>

<!--
Duration: 65 seconds.
Speaking schedule: 1:00–2:05. Cumulative: 2:05.
Source: OR Revision 1/paper_revised.tex, trading_condi, eq:levelfunc,
lines 160–201 and 490–500.
CFM means constant function market. Start with the two types of participants:
LPs deposit reserves, and LTs exchange assets against those reserves according
to the trading rule. The rule determines the payment for a given trade size.
Movements along a level set change reserve composition while preserving depth.
The function varphi expresses reference-asset reserves as a function of risky
reserves at the given depth. Keep this introduction general: no CPM assumption.
-->

---
class: discussion paper-talk execution-prices-slide
---

# Execution prices and marginal price

<div class="columns">
<div>

**Level function** $f(X_t,Y_t)=\kappa^2 \implies X_t=\varphi(Y_t,\kappa).$

<br>

<img class="execution-diagram" src="./images/diagramOR.png" alt="CFM level curves: buying Delta y removes risky reserves and requires a reference-asset payment; selling adds risky reserves and receives a reference-asset payment" />

<br>

$$
\begin{aligned}
p_t^{\mathrm{buy}}(\Delta y)
&=\frac{\varphi(Y_t-\Delta y,\kappa)-\varphi(Y_t,\kappa)}{\Delta y},\\[0.6em]
p_t^{\mathrm{sell}}(\Delta y)
&=\frac{\varphi(Y_t,\kappa)-\varphi(Y_t+\Delta y,\kappa)}{\Delta y}.
\end{aligned}
$$

<br>

<ul class="execution-prices-points">
<li v-click="1">

LTs also pay a proportional fee $\pi\in(0,1)$ to LPs.

</li>
</ul>
</div>
<ul class="execution-prices-points">
<li v-click="2">

Marginal price

$$
\lim_{\Delta y\downarrow0}p_t^{\mathrm{buy}}(\Delta y)
=\lim_{\Delta y\downarrow0}p_t^{\mathrm{sell}}(\Delta y)
=-\partial_1\varphi(Y_t,\kappa).
$$

<br>

</li>
<li v-click="3">

Assume that the fundamental price follows

$$
\mathrm dF_t=\sigma F_t\,\mathrm dW_t,\qquad F_0>0.
$$

<br>

</li>
<li v-click="3">


No arbitrage equates the two prices.

$$
F_t=-\partial_1\varphi(Y_t,\kappa)
\quad\Longleftrightarrow\quad Y_t=h(F_t,\kappa).
$$

</li>
</ul>
</div>

<!--
Duration: 130 seconds.
Speaking schedule: 2:05–4:15. Cumulative: 4:15.
Source: paper/paper_revised.tex, eq:levelfunc, fig:iso, eq:askprice, eq:bidprice,
eq: dyn F and eq:arbCEXDEX.
Use the left plot for a purchase, when the LT removes Delta y units of Y
and pays Delta x units of X. Use the right plot for a sale, when the LT adds
Delta y units of Y and receives Delta x units of X.
On the first click, introduce the fee below the two quoted prices.
On the second click, both execution prices converge to the marginal price as
the traded quantity tends to zero. Convexity puts finite buy prices above
that benchmark and finite sell prices below it.
On the third click, introduce the fundamental price. The paper assumes arbitrageurs
align the marginal and fundamental prices. The inverse map h determines risky
reserves from the fundamental price and depth.
-->

---

# LP wealth without hedging

## Dynamics of LP wealth

$$
\begin{aligned}
\underbrace{\Pi_t \, dt}_\text{fee revenue} + \underbrace{\mathrm d(X_t+Y_tF_t)}_\text{value of reserves}
={}\underbrace{\Pi_t \, dt}_\text{fee revenue} +\underbrace{Y_t\,\mathrm dF_t}_{\text{inventory exposure}}-\underbrace{\tfrac12
\partial_{11}\varphi(h(F_t,\kappa),\kappa)
\big(\partial_1h(F_t,\kappa)\big)^2\,\mathrm d[F]_t}_{\text{convexity cost}}.
\end{aligned}
$$

<div class="prop-box">

**Literature**: 
- profitability assessed assuming the risk of DEX positions can be replicated without friction
- Liquidity is exogenous

</div>

<br>

<v-click :at="1">

<div class="prop-box">

**Contribution**:
- Endogenous liquidity and costly hedging
- hedging not frictionless $\implies$ LPs anticipate  costs $\implies$ **liquidity supply becomes the main risk management instrument**

</div>

</v-click>

<!--
Duration: 65 seconds.
Speaking schedule: 4:15–5:20. Cumulative: 5:20.
Source: OR Revision 1/paper_revised.tex, eq:PL, eq:wealth DEX,
lines 66, 336–344 and 424–432.
The displayed equation is the paper's exact reserve-value dynamics before fees
and without a CEX hedge. The inventory term is exposure to fundamental price
movements. The second term is the predictable adverse-selection loss as
arbitrageurs adjust the pool's reserves along the convex trading curve.
Fee income is added separately. This avoids identifying the expected fee rate
with the realised stochastic fee arrivals introduced later in the model.
The literature's frictionless-replication assumption concerns inventory risk;
hedging inventory exposure does not remove LVR. This motivates the next slide.
-->

---
section: Model
---

# Model: a three-stage game in a CFM

<div class="stage-flow">
<div><strong>Stage one</strong><br>N LPs commit liquidity over [0,T]<br><br><span>Depth κ</span></div>
<span>→</span>
<div><strong>Stage two</strong><br>LPs set a hedging strategy in CEX<br><br><span>Strategy ν</span></div>
<span>→</span>
<div><strong>Stage three</strong><br>Price-sensitive liquidity taking <br><br><span>Trade size δ</span></div>
</div>

<!--
Duration: 45 seconds.
Speaking schedule: 5:20–6:05. Cumulative: 6:05.
Source: paper/paper_revised_1.tex, sec:DEXs.
The model is introduced for a general CFM. In stage one, the number of entrants
determines aggregate depth.
The three stages describe strategic dependence, rather than consecutive
calendar intervals. We introduce their problems in order and then solve them
in reverse order. CEX liquidity and fundamentals are taken as given.
-->

---

# Stage one: competition and free entry

- $N$ identical LPs compete to supply liquidity, each with fixed initial wealth $x_0$.
- Entry is free
- Outside investment option earns a risk-free net return $R$ over $[0,T]$.
- Each LP's return depends on how many LPs participate.
- Let $\mathcal V[N]/x_0$ be each LP's utility, per dollar, when $N$ LPs compete

<v-click :at="1">

<div class="prop-box">

**Free-entry condition**

$$
\frac{\mathcal V[N^\star]}{x_0}\ge R >
\frac{\mathcal V[N^\star+1]}{x_0}
$$

</div>


</v-click>

<!--
Duration: 40 seconds.
Speaking schedule: 6:05–6:45. Cumulative: 6:45.
Source: paper/paper_revised_1.tex, sec:model-stage-one and eq:CFM:entry:individual.
Each entrant deposits the same reserves. The number of entrants sets aggregate
depth, and the combined CEX trades affect per-LP hedging costs. At N-star each
LP earns at least the outside return. With one more entrant, the per-LP return
falls below R.
-->

---
class: discussion paper-talk stage-one-slide
---

# Stage two: costly trading in the CEX

- For a general CFM, the trading function determines reserves:

$$
f(X_t,Y_t)=\kappa^2,\qquad
X_t=\varphi(Y_t,\kappa),\qquad Y_t=h(F_t,\kappa).
$$

<v-click :at="1">

- For each LP $i\in\{1,\dots,N\}$, the reserves are

$$
y_t=\frac{h(F_t,\kappa)}{N}\qquad
x_t=\frac{\varphi(Y_t,\kappa)}{N}.
$$

</v-click>

<v-click :at="2">

- LP $i$ trades at speed $\nu$ in the CEX

$$
q_t^\nu=q_0+\int_0^t\nu_s\,\mathrm ds,
\qquad q_0=-y_0.
$$

</v-click>

<v-click :at="3">

- For LP $i$, let $u_t$ be the combined trading rate of the other LPs. LPs trade simultaneously $\implies$ execution price for LP $i$

$$F_t+\eta(u_t+\nu_t)$$

</v-click>

<v-click :at="4">

- CEX cash evolves as

$$
\mathrm d\widetilde x_t^\nu=-\bigl(F_t+\eta(u_t+\nu_t)\bigr)\nu_t\,\mathrm dt,
\qquad\widetilde x_0=0.
$$

</v-click>


<!--
Duration: 65 seconds.
Speaking schedule: 6:45–7:50. Cumulative: 7:50.
Source: paper/paper_revised_1.tex, trading_condi, eq:levelfunc, eq:arbCEXDEX,
eq:LP:reserves and eqn:valuefn no transient (K).
The level function gives reference-asset reserves. The inverse marginal-price
map h gives risky-asset reserves. Each LP holds 1/N of the resulting reserves.
The initial combined wealth is x_0 because q_0 offsets y_0 and initial CEX
cash is zero. Lowercase q denotes the focal LP's CEX inventory, written Q in
the paper. Pi(F_t,kappa) is the pool's expected fee rate, of which each LP
earns 1/N. In symmetric equilibrium the other LPs trade at (N-1) times nu-star,
so the total trading rate entering the execution price is N times nu-star.
The two penalties account for residual inventory risk after hedging.
-->

---

# Stage two: costly trading in the CEX

- Residual net inventory exposure: $q_t^\nu+y_t$.
- LP $i$ maximises expected risk-adjusted PnL given the other LPs' trading rate $u$.

$$
\begin{aligned}
\mathcal V[N;u]=\sup_{\nu\in\mathcal A_2}\mathbb E\Bigg[{}&
\underbrace{\frac1N\int_0^T\Pi(F_t,\kappa)\,\mathrm dt
+x_T+y_TF_T}_{\text{DEX wealth and fee share}}
+\underbrace{q_T^\nu F_T
-\int_0^T\bigl(F_t+\eta(u_t+\nu_t)\bigr)\nu_t\,\mathrm dt}_{\text{CEX wealth}}-\underbrace{x_0}_{\text{initial wealth}}\\
&-\underbrace{\frac\phi2\int_0^T(q_t^\nu+y_t)^2\,\mathrm dt}_{\text{running penalty}}
-\underbrace{\frac\alpha2(q_T^\nu+y_T)^2}_{\text{terminal penalty}}\Bigg].
\end{aligned}
$$

- $\phi>0$ and $\alpha\ge0$ govern running and terminal inventory aversion.  Perfect replication requires $q_t^\nu=-y_t$.
- Risk aversion encourages replication, execution costs discourage replication



---
class: discussion paper-talk numerical-slide
---

# Stage two: weak and strong hedging


<figure>
<img class="wide-chart" src="./images/CFM_paths.png" alt="For one LP, the hedge follows the same reserve path more closely in the right panel with stronger running risk aversion." />
</figure>

Left: $\phi=0.5$ ($\psi=5$). Right: $\phi=200$. For one LP, $\psi=\sqrt{\phi/(2\eta)}$.

<br>

Higher $\phi$ makes the CEX hedge track changes in DEX reserves more closely.



<!--
Duration: 45 seconds.
Speaking schedule: 9:05–9:50. Cumulative: 9:50.
Source: paper/paper_revised_1.tex, fig:paths.
At N=1 the marginal cost coefficient is 2 eta. The left panel uses phi=0.5
and psi=5. The right panel uses phi=200 and psi=100. Normalising by initial
reserves removes the scale of the pool. Both panels have F_0=T=1, sigma=0.2,
gamma=0.05, eta=0.01, alpha=1 and R=0.02.
-->
---

# Stage three: price-sensitive liquidity takers

- Execution prices for an order of size $\delta>0$, including the fee $\pi F_t$ per unit.

<div class="stage-three-prices">

**Buy price**

$$
\frac{\varphi(Y_t-\delta,\kappa)-\varphi(Y_t,\kappa)+\pi\delta F_t}{\delta}
$$

<div v-click="1">

$$
\approx F_t+\pi F_t+\tfrac12\delta\,\partial_{11}\varphi(Y_t,\kappa)
$$

</div>

**Sell price**

$$
\frac{\varphi(Y_t,\kappa)-\varphi(Y_t+\delta,\kappa)-\pi\delta F_t}{\delta}
$$

<div v-click="1">

$$
\approx F_t-\pi F_t-\tfrac12\delta\,\partial_{11}\varphi(Y_t,\kappa)
$$

</div>
</div>

<v-click :at="2">

- Higher liquidity depth reduces convexity and execution costs.

</v-click>

<!--
Duration: 40 seconds.
Speaking schedule: 9:50–10:30. Cumulative: 10:30.
Source: paper/paper_revised_1.tex, eq:askprice with fee, eq:askpricefee,
and eq:bidpricefee.
Start stage three with the prices faced by a liquidity taker. The exact
buy price adds the fee to the reserve payment, and the exact sell price deducts
the fee from the reserve proceeds. Both are per unit.
On the first click, expand the reserve payments to second order in delta and
divide by delta. Arbitrage makes the first-order reserve term equal to F_t per
unit. Use the second click to highlight how deeper liquidity reduces the
curvature term and the resulting execution cost.
-->

---
class: discussion paper-talk math-dense
---

# Stage three: price-sensitive liquidity takers

- Noise LTs arrive according to a Poisson process $N_t$ with intensity $\lambda$
- Private utility per unit: $F_t(1+V)$
- Liquidity need $V$: unrelated to fundamentals, independent and symmetric
- $v=\mathbb E[|V|]$

<v-click :at="1">

- Given the CFM's execution costs, an LT chooses the trade size $\delta$

$$
\max_{\delta\ge0}
\left\{\underbrace{\delta(|V|-\pi)F_t}_{\text{utility net of fee}}
-\underbrace{\tfrac12\delta^2\partial_{11}\varphi(Y_t,\kappa)}_{\text{execution cost}}\right\}.
$$

- The pool's expected fee rate is $\Pi(F_t,\kappa)$.

$$
\mathbb E[\Pi_T]
=\mathbb E\!\left[\int_0^T\pi\delta_t^\star F_t\,\mathrm dN_t\right]
=\mathbb E\!\left[\int_0^T\Pi(F_t,\kappa)\,\mathrm dt\right].
$$

Deeper liquidity raises pool fee revenue. Each LP receives $\Pi_T/N$.

</v-click>

<!--
Duration: 95 seconds.
Speaking schedule: 10:30–12:05. Cumulative: 12:05.
Source: paper/paper_revised_1.tex, eqn:criterionLT and eq:Pi.
The displayed objective uses the curvature of the general CFM level function.
Pi_T is cumulative pool fee revenue. Pi(F_t,kappa) is the conditional expected
fee rate, obtained by compensating Poisson arrivals.
V is a liquidity need unrelated to fundamentals, not the LP's private-information
signal. Its symmetry implies equal expected numbers of buyers and sellers.
The lower bound on |V| makes the optimal trade size nonnegative.
The model uses the expected fee share when evaluating the return in stage one.
-->

---
section: Solution
---

# Solution: constant-product markets

The paper derives the hedging and entry results for general CFMs. Here we specialise to constant-product markets (CPMs).

$$
\begin{aligned}
f(X,Y)&=XY, &\varphi(Y,\kappa)&=\frac{\kappa^2}{Y},\\[2em]
F_t=-\partial_1\varphi(Y_t,\kappa)
&=\frac{\kappa^2}{Y_t^2}, &
\partial_{11}\varphi(Y_t,\kappa)
&=\frac{2\kappa^2}{Y_t^3}=\frac{2F_t^{3/2}}{\kappa}.
\end{aligned}
$$

<br>

$$
Y_t=\frac{\kappa}{\sqrt{F_t}},\qquad
X_t=\kappa\sqrt{F_t},\qquad
\kappa=\frac{Nx_0}{\sqrt{F_0}}.
$$

<!--
Duration: 35 seconds.
Speaking schedule: 12:05–12:40. Cumulative: 12:40.
Source: paper/paper_revised_1.tex, sec:modelsolution, sec:cpms and eq:uniswap2.
The general model uses the level function and the inverse marginal price.
The constant-product formulas make the trading volumes and entry condition
explicit. At time zero aggregate reference reserves are Nx_0.
-->

---

# Stage three: trading volumes and fee revenue

- With CPM curvature, the LT's optimal trade size and the pool's expected fee rate are

$$
\delta_t^\star=\frac{\kappa(|V|-\pi)}{2\sqrt{F_t}},\qquad
\Pi(F_t,\kappa)=\gamma\kappa\sqrt{F_t},\qquad
\gamma=\frac{\lambda\pi(v-\pi)}{2}.
$$

- Deeper liquidity raises trade size and pool fee revenue.
- The expected fee rate per LP

$$
\frac{\Pi(F_t,\kappa)}{N}=\gamma x_0\sqrt{\frac{F_t}{F_0}}.
$$


<!--
Duration: 55 seconds.
Speaking schedule: 12:40–13:35. Cumulative: 13:35.
Source: paper/paper_revised_1.tex, eqn:criterionLT, eq:deltastar, eq:Pi CPM
and eq:gamma def.
Substitute the CPM curvature into the LT's first-order condition. Compensating
the Poisson arrivals gives the pool's fee rate. With fixed wealth per LP, the
increase in pool fees as N rises offsets the smaller share of fees each LP receives.
-->

---
class: discussion paper-talk objective-slide
---

# Stage two: the LP's control problem

- Step 1: LP $i$ chooses $\nu$ as a best response to the other LPs' trading rate $u$.

$$
\begin{aligned}
\sup_{\nu\in\mathcal A_2}\;\mathbb E\Bigg[
&\underbrace{q_T^\nu F_T
-\int_0^T\bigl(F_t+\eta(u_t+\nu_t)\bigr)\nu_t\,\mathrm dt}_{\text{terminal CEX wealth}}\\[0.3em]
&-\underbrace{\frac\phi2\int_0^T(q_t^\nu+y_t)^2\,\mathrm dt}_{\text{running inventory penalty}}
-\underbrace{\frac\alpha2(q_T^\nu+y_T)^2}_{\text{terminal inventory penalty}}
\Bigg].
\end{aligned}
$$

<br>

$\nu\in\mathcal A_2$: progressively measurable, $\mathbb E\int_0^T|\nu_t|^2\,\mathrm dt<\infty$

<br>

- Step 2: We look for a symmetric equilibrium
$$
u_t = (N-1)\nu_t^\star
$$

<!--
Duration: 110 seconds.
Speaking schedule: 13:35–15:25. Cumulative: 15:25.
Source: paper/paper_revised_1.tex, eqn:criterion and eqn:criterion2 (P).
For fixed N, depth and the DEX fee share are independent of LP i's CEX
control. The best-response problem keeps u fixed. Symmetry is imposed after
the best response, when each of the other N-1 LPs also uses the equilibrium
strategy. The penalties measure deviations from a fully offset inventory.
-->


---

# Stage two: best response to other LPs

- For fixed $u$, set $r_t=\nu_t^u+\tfrac12 u_t$ and $y_t=h(F_t,\kappa)/N$.

$$
\left\{
\begin{aligned}
\mathrm dq_t^u&=\bigl(r_t-\tfrac12u_t\bigr)\,\mathrm dt,
&q_0^u&=-y_0,\\[0.4em]
\mathrm dr_t&=\frac{\phi}{2\eta}(q_t^u+y_t)\,\mathrm dt+\mathrm dM_t,
&r_T&=-\frac{\alpha}{2\eta}(q_T^u+y_T).
\end{aligned}
\right.
$$

$M$ is a square-integrable martingale.

<v-click :at="1">

- The affine ansatz $r_t=P(t)q_t^u+\ell_t$ gives a Riccati equation and a linear BSDE.

$$
\begin{aligned}
\mathrm dP(t)&=\left(\frac{\phi}{2\eta}-P(t)^2\right)\mathrm dt,
&P(T)&=-\frac{\alpha}{2\eta},\\[0.4em]
\mathrm d\ell_t&=\left[-P(t)\ell_t+\frac{\phi}{2\eta}y_t
+\tfrac12P(t)u_t\right]\mathrm dt+\mathrm dM_t,
&\ell_T&=-\frac{\alpha}{2\eta}y_T.
\end{aligned}
$$

</v-click>

<!--
Duration: 75 seconds.
Speaking schedule: 15:25–16:40. Cumulative: 16:40.
Source: paper/paper_revised_1.tex, eqn:criterion2 (P), eq:FBSDE no transient,
eqn:dp and eqn:dell, adapted to a fixed rate u of the other LPs.
The backward process r is the marginal execution cost divided by 2 eta.
The FBSDE uses its semimartingale representative and applies when u is
progressively measurable and square-integrable. The variation holds u fixed.
On the click, matching coefficients in the affine ansatz gives the Riccati
equation and the linear BSDE. The best-response rate is r minus u/2. The next
slide imposes symmetry, which changes the coefficient in the common Riccati equation.
-->

---

# Stage two: symmetric risk offsetting

- In symmetric equilibrium each LP trades at the same rate $\nu_t^\star$.

$$
u_t=(N-1)\nu_t^\star,\qquad
u_t+\nu_t^\star=N\nu_t^\star,\qquad
\eta(2\nu_t^\star+u_t)=\underbrace{(N+1)\eta}_{b_N}\nu_t^\star.
$$

<v-click :at="1">

**Common hedging strategy**

$$
\nu_t^\star=P(t)q_t^\star
-\frac{1}{b_N}\mathbb E\!\left[
\phi\int_t^T\widetilde P(t,s)y_s\,\mathrm ds
+\alpha\widetilde P(t,T)y_T\,\middle|\,\mathcal F_t
\right],
\qquad y_s=\frac{\kappa}{N\sqrt{F_s}}.
$$

$$
\begin{gathered}
P(t)=\frac{g'(t)}{g(t)},\qquad
\widetilde P(t,s)=\frac{g(s)}{g(t)},\qquad
\psi=\sqrt{\frac{\phi}{b_N}},\\[0.4em]
g(t)=\cosh\!\big(\psi(T-t)\big)
+\frac{\alpha}{b_N\psi}\sinh\!\big(\psi(T-t)\big).
\end{gathered}
$$

</v-click>

<!--
Duration: 80 seconds.
Speaking schedule: 16:40–18:00. Cumulative: 18:00.
Source: paper/paper_revised_1.tex, prop:notrasient, eq:nugeneral2, eq:solP no transient
and proposition strict concavity no transient.
Impose the common rate after taking LP i's best response with u fixed.
The total rate determines the execution price, and the marginal rate term in
the first-order condition becomes (N+1) eta times the common rate. With b_N
in that equation, the affine ansatz yields the Riccati equation P' = phi/b_N
minus P squared, with P(T) = -alpha/b_N. The expectation term makes the
strategy forward-looking. The paper proves uniqueness for fixed N.
-->

---
class: discussion paper-talk math-dense
---

# Stage one: equilibrium entry

- Per-LP risk-adjusted return:

$$
\frac{\mathcal V[N]}{x_0}
=\underbrace{\left(\gamma-\frac{\sigma^2}{4}\right)\frac{M(\sigma)}{\sqrt{F_0}}}_{\text{fees less losses to arbitrage}}
-\underbrace{\frac{x_0}{F_0}a(N)}_{\text{CEX costs and inventory penalties}}.
$$

where

$$
\begin{gathered}
M(\sigma)=\int_0^T\mathbb E[\sqrt{F_t}]\,\mathrm dt,\qquad
C_t^\nu=\frac{N}{\kappa}\nu_t^\star,\qquad
E_t=\frac{N}{\kappa}(q_t^\star+y_t),\\[0.4em]
a(N)=\mathbb E\!\left[\int_0^T\left(N\eta(C_t^\nu)^2
+\frac{\phi}{2}E_t^2\right)\,\mathrm dt+\frac{\alpha}{2}E_T^2\right].
\end{gathered}
$$


<v-click :at="1">

<div class="prop-box">

- The return strictly decreases with $N$. Free entry pins down the number of LPs and the resulting depth.

$$
\frac{\mathcal V[N^\star]}{x_0}\ge R >
\frac{\mathcal V[N^\star+1]}{x_0},\qquad
\kappa^\star=\frac{N^\star x_0}{\sqrt{F_0}}.
$$

</div>

</v-click>

<!--
Duration: 110 seconds.
Speaking schedule: 19:25–21:15. Cumulative: 21:15.
Source: paper/paper_revised_1.tex, prop:liq no hedge, eq:CPM:individual-return
eq:CPM:comparative-coefficients and eq:CPM:entry-zero-signal.
The fee and arbitrage-loss terms per LP do not depend on N, because each LP's
initial reserves are fixed. On the first click, normalise by the depth per LP.
The factor in front of a(N) is (kappa/N)^2 divided by x_0, equal to x_0/F_0.
In a CPM the scaled exposure E_t equals F_t to the power -1/2 minus F_0 to the
power -1/2 plus the integral of C^nu up to t. The cost coefficient a(N) strictly
rises toward the cost of keeping the initial hedge fixed. On the second click,
give the entry condition. A finite positive equilibrium exists precisely when
the first LP clears R and the limiting return is below R, and the crossing is
unique.
-->

---
class: discussion paper-talk numerical-slide
---

# Comparative statics: volatility and liquidity demand

<figure>
<img class="pair-chart" src="./images/CFM_liquidity_demand.png" alt="Earlier continuous-depth model plots for volatility and profitability of liquidity demand." />
<figcaption>Earlier continuous-depth illustration</figcaption>
</figure>

- $N^\star$ and $\kappa^\star$ are nonincreasing in volatility $\sigma$.
- $N^\star$ and $\kappa^\star$ are nondecreasing in profitability of liquidity demand $\gamma$.

<!--
Duration: 90 seconds.
Speaking schedule: 21:15–22:45. Cumulative: 22:45.
Source for the results: paper/paper_revised_1.tex, prop:CPM:breakeven.
The figure illustrates the earlier continuous-depth model. The bullets give
the directions of the competition results on the finite positive equilibrium
domain. The integer number of LPs can stay flat as a parameter changes.
-->

---
class: discussion paper-talk numerical-slide
---

# Liquidity: risk aversion and CEX trading costs

<figure>
<img class="pair-chart" src="./images/CFM_liquidity_risk.png" alt="Earlier continuous-depth model plots for running risk aversion and CEX trading costs." />
<figcaption>Earlier continuous-depth illustration</figcaption>
</figure>

- $N^\star$ and $\kappa^\star$ are nonincreasing in the terminal penalty $\alpha$ and the CEX trading cost $\eta$.
- A higher running penalty $\phi$ can also reduce entry and depth.

<!--
Duration: 90 seconds.
Speaking schedule: 22:45–24:15. Cumulative: 24:15.
Source for the results: paper/paper_revised_1.tex, prop:CPM:risk-costs.
The terminal-penalty and trading-cost directions hold on the finite positive
equilibrium domain. The paper proves the nonincreasing direction for the
running penalty when alpha is zero. The left plot is from the earlier
continuous-depth model with alpha=1.
-->

---
section: Concentrated liquidity
---

# Concentrated liquidity

- An LP chooses depth $\tilde\kappa$, active in a price range $(F^\ell,F^u]$.

<img src="./images/diagramCL.png" style="display: block; height: 190px; margin: 0 auto;" />

$$
\left(x_t+\tilde\kappa\sqrt{F^\ell}\right)
\left(y_t+\frac{\tilde\kappa}{\sqrt{F^u}}\right)=\tilde\kappa^2,
\qquad F^\ell<F_t\leq F^u.
$$


- Concentrating raises depth and share of fees
- Concentrating increases the probability of liquidity becoming inactive



<!--
Duration: 60 seconds.
Speaking schedule: 24:15–25:15. Cumulative: 25:15.
Source: OR Revision 1/paper_revised.tex:855–888; eq:CL-shifted-invariant; fig:CL:mechanics (915–919).
Concentrated liquidity markets, such as Uniswap v3, allow LPs to distribute liquidity over chosen price ranges. The boundaries take values in a discrete set of prices called ticks. Each tick interval has its own depth, which determines execution costs for trades within that interval.
In the interior of the range, the position holds both assets. Below the lower boundary the LP holds asset Y, and above the upper boundary the LP holds asset X.
Transaction fees are distributed among LPs in proportion to their contribution to the depth in the active interval. After the price leaves the range, fee generation from the position ceases. The paper refers to this exposure as concentration risk.
-->

---
class: discussion paper-talk numerical-slide
---

# Concentration increases payoff curvature

- Effect of concentration

<div class="payoff-comparison">
<figure>
<h3>Liquidity concentration</h3>
<svg viewBox="800 0 630 493" role="img" aria-label="Liquidity concentration diagram from the preceding slide, showing greater depth around the current price">
<image href="./images/diagramCL.png" x="0" y="0" width="1430" height="493" />
</svg>
</figure>
<figure>
<h3>Terminal payoff</h3>
<img src="./images/CL_terminal_payoffs.png" alt="Qualitative terminal reserve payoffs: a more concentrated position has sharper concavity near the initial price and approaches cash plus a short put" />
</figure>
</div>


<!--
Duration: 60 seconds.
Speaking schedule: 25:15–26:15. Cumulative: 26:15.
Source: OR Revision 1/paper_revised.tex, eq:CL-single-position,
eq:CL:reserves, lines 873–901; the two numerical range profiles at 1315–1320.
New illustration derived from the paper's reserve formulas:
talks/numerics/concentrated_payoff.py and talks/images/CL_terminal_payoffs.png.
The left panel reuses the liquidity-profile schematic from the preceding slide,
cropping the original diagram through an SVG viewBox. The right panel compares
the two range-position payoffs over terminal prices up to 2. Numerical values
are retained in this note and the computation; figure labels are qualitative.
For each range (exp(-w),exp(w)] with w=1 or w=0.1, depth is
1/(1-exp(-w/2)). Both positions start with x_0=y_0=1 at F_0=1.
Write W_w(F)=x_w(F)+f y_w(F). The plotted quantity is W_w(F)/2.
The initial DEX wealth used to normalise this payoff is 2, while initial
combined DEX and CEX wealth in the model remains X_0=1 after the initial hedge.
Inside the active range, W_w'(F)=y_w(F) and W_w''(F)=-depth/(2f^(3/2));
outside the range curvature is zero. W_w and its first derivative are
continuous at the boundaries. The concentrated position has greater negative
curvature near F_0; this comparison is local, since it is linear outside its range.
As w tends to zero, W_w(F)/2 tends to min(f,1)=1-(1-f)^+.
This is the payoff shape of cash plus a short put, rather than a long put.
It describes terminal reserves, without path-dependent fee income or CEX trading.
-->

---
class: discussion paper-talk math-dense
---

# Liquidity profile 

- Liquidity depends on the range

<div class="liquidity-profile-layout">
<figure>
<svg viewBox="800 0 630 493" role="img" aria-label="Liquidity profile with greater depth around the current price, repeated from the preceding slides">
<image href="./images/diagramCL.png" x="0" y="0" width="1430" height="493" />
</svg>
</figure>
<div>

$$
\kappa(F)=\sum_{j=1}^{J}\tilde\kappa_j
\mathbf{1}_{\{F_j^\ell<F\leq F_j^u\}},\qquad f>0.
$$

<v-click :at="1">

- Active depth is $\kappa(F_t)$; the reserve maps use the entire profile:

$$
\begin{aligned}
X_t=X_\kappa(F_t)&=\int_0^{F_t}\frac{\kappa(u)}{2\sqrt{u}}\,du,\\
Y_t=Y_\kappa(F_t)&=\int_{F_t}^{\infty}\frac{\kappa(u)}{2u^{3/2}}\,du.
\end{aligned}
$$





</v-click>

</div>
</div>

<!--
Duration: 55 seconds.
Speaking schedule: 26:15–27:10. Cumulative: 27:10.
Source: OR Revision 1/paper_revised.tex:886–901; eq:CL-step-profile; eq:CL:reserves; backward-induction sequence at 962–966.
The left panel repeats the liquidity-profile schematic from fig:CL:mechanics
(915–919); the right panel defines its depth and reserve maps.
The depth of a tick interval is the sum of the depths of all positions covering that interval. A liquidity taking order that crosses several ticks is executed in successive portions, each using the depth of the corresponding interval.
For a constant profile kappa(F) = kappa, the reserve representation becomes X_t = kappa sqrt(F_t) and Y_t = kappa / sqrt(F_t), as in the CPM.
The model considers a deterministic, bounded, measurable profile held fixed over [0,T] (924).
-->

---
class: discussion paper-talk math-dense
---

# Stage two & three


- Stage three: fee revenue depends on active depth $\kappa(F_t)$ at the current price

<div class="liquidity-profile-layout">
<figure>
<svg viewBox="800 0 630 493" role="img" aria-label="Liquidity concentration diagram with the current price marking the active depth that determines trading volume and fee revenue">
<image href="./images/diagramCL.png" x="0" y="0" width="1430" height="493" />
</svg>
</figure>
<div>

$$
\begin{aligned}
\delta_t^\star&=\frac{\kappa(F_t)}{2\sqrt{F_t}}\big(|V|-\pi\big),\\[0.8em]
\Pi_t&=\Pi(F_t,\kappa(F_t))=\gamma\kappa(F_t)\sqrt{F_t}.
\end{aligned}
$$


- Liquidity profile determines where fee revenue is earned.

</div>
</div>

- Stage two (hedging): same objective, with $Y_t=Y_\kappa(F_t)$

<!--
Duration: 60 seconds.
Speaking schedule: 27:10–28:10. Cumulative: 28:10.
Source: OR Revision 1/paper_revised.tex:926–927; lem:CL:curvature (968–976), eq:CL:curvature; prop:CL:fees (984–995), eq:CL:fees; 1001.
The diagram repeats fig:CL:mechanics (915–919). Read active depth kappa(F_t)
at the marked current price; it determines the trade size and fee rate on the right.
The stage three optimisation problem remains eqn:criterionLT, with execution costs determined by the local level function in the active interval. The same local execution cost approximation is used.
The LT balances private utility against the proportional fee and the execution cost generated by local convexity. Substituting local curvature gives the same quadratic optimisation problem as in the CPM.
At tick boundaries, the identities use derivatives from the chosen active interval. For general profiles the corresponding identities hold almost everywhere at positive active depth.
At prices with zero active depth, local noise trading volume and fee revenue are set equal to zero.
Expected cumulative fee revenue is gamma E[integral_0^T kappa(F_t) sqrt(F_t) dt].


class: discussion paper-talk math-dense

# Stage two: hedging

- Same objective, with $Y_t=Y_\kappa(F_t)$

<br>

<div class="prop-box">

### Proposition

- For each admissible profile, the objective has a unique maximiser:

<br>

$$
\nu_t^{\star,\kappa}=P_\alpha(t)Q_t^{\star,\kappa}+\ell_t[\kappa],
$$
<br><br>

$$
\ell_t[\kappa]=-\frac{1}{2\eta}\mathbb E\!\left[
\phi\int_t^T\widetilde P_\alpha(t,s)Y_\kappa(F_s)\,ds
+\alpha\widetilde P_\alpha(t,T)Y_\kappa(F_T)
\;\middle|\;\mathcal F_t\right].
$$

</div>

-->

<!--
Duration: 80 seconds.
Speaking schedule: 28:10–29:30. Cumulative: 29:30.
Source: OR Revision 1/paper_revised.tex:929–941; eq:CL:criterion; prop:CL:hedging (1006–1032); eq:CL:kernel; eq:CL:control; eq:CL:ell; 1037–1039.
For the supplied profile, the CEX strategy maximises
$$
\mathbb E\!\left[
Q_T^\nu F_T-\int_0^T(F_t+\eta\nu_t)\nu_t\,dt
-\frac{\phi}{2}\int_0^T\big(Q_t^\nu+Y_\kappa(F_t)\big)^2\,dt
-\frac{\alpha}{2}\big(Q_T^\nu+Y_\kappa(F_T)\big)^2
\right].
$$
The running penalty governs exposure throughout the investment, and the terminal penalty governs exposure when liquidity is withdrawn.
Let psi = sqrt(phi/(2 eta)). The coefficients are defined by
$$
g_\alpha(t)=\cosh(\psi(T-t))
+\frac{\alpha}{2\eta\psi}\sinh(\psi(T-t)),\qquad
P_\alpha(t)=\frac{g_\alpha'(t)}{g_\alpha(t)},\qquad
\widetilde P_\alpha(s,t)=\frac{g_\alpha(t)}{g_\alpha(s)}.
$$
The resulting inventory is
$$
Q_t^{\star,\kappa}=-Y_\kappa(F_0)\widetilde P_\alpha(0,t)
+\int_0^t\widetilde P_\alpha(s,t)\ell_s[\kappa]\,ds.
$$
The terminal trading rate satisfies nu_T = -alpha (Q_T + Y_kappa(F_T))/(2 eta).
The replication component targets terminal reserves through the last term in ell. The ratios psi and alpha/(2 eta) govern responses to running and terminal exposure. Setting alpha = 0 recovers the model with a running deviation penalty.
-->

---
class: discussion paper-talk math-dense
---

# Stage one: equilibrium

- **Objective**: study how concentration is also a tool for risk management

<div class="profile-mixture-layout">
<figure>
<svg viewBox="0 0 850 660" role="img" aria-label="The paper's two liquidity profiles: a spread out profile kappa one and a concentrated profile kappa two">
<image href="./images/CL_numerical_profiles.png" x="0" y="0" width="1760" height="660" />
</svg>
</figure>
<div>

- Fix two profiles with same initial LPs wealth

$$
X_0>0.
$$

- Compute equilibrium distribution of capital between the two profiles $\theta$:

$$
\begin{gathered}
\kappa_\theta(F)=(1-\theta)\kappa_1(F)+\theta\kappa_2(F),\\[0.3em]
\theta\in[0,1].
\end{gathered}
$$

<v-click :at="1">

- **Free entry** determines concentration at this fixed initial wealth:

$$
\frac{\mathcal V[\kappa({\theta^\star})]}{X_0}=R.
$$



</v-click>

</div>
</div>

<!--
Duration: 90 seconds.
Speaking schedule: 29:30–31:00. Cumulative: 31:00.
Source: OR Revision 1/paper_revised.tex:943–959; eq:CL:mixture; eq:CL:entry; def:CL:equilibrium; 1110.
The left panel repeats the two profiles from fig:CL:numerical-profiles
(1315–1332), cropping the left panel of CL_numerical_profiles.png.
In stage one, competitive liquidity provision is characterised by a free entry return condition within a prescribed family of profiles.
Linearity of the reserve representation gives X_{kappa_theta}(F_0) = X_0. Under the initial hedge, the initial combined DEX and CEX wealth equals X_0 for every weight.
All profiles are compared under the same horizon, price dynamics, fees, CEX trading costs, and risk penalties.
V[kappa] is the expected PnL from supplying the profile and implementing the optimal stage two strategy. This condition determines the equilibrium composition of liquidity within the mixture family.
For profiles symmetric in log price around F_0, F_0 Y_{kappa_i}(F_0) = X_0. Every mixture then has the same initial DEX reserves and initial CEX hedge. The DEX deposit has value 2 X_0, and the combined initial DEX and CEX wealth used in the return condition equals X_0.
Stage one is the free entry return condition within the prescribed family, rather than maximisation of the mixture weight.
-->

<!-----
class: discussion paper-talk math-dense

# Stage one: equilibrium

<div class="prop-box">

- Optimal replication strategy:

$$
\begin{aligned}
Q_t^{\star,\kappa_\theta}&=(1-\theta)Q_t^{\star,1}+\theta Q_t^{\star,2}\qquad\qquad
\nu_t^{\star,\kappa_\theta}&=(1-\theta)\nu_t^{\star,1}+\theta\nu_t^{\star,2}.
\end{aligned}
$$

<br>

<v-click :at="1">


- Expected PnL with optimal risk offsetting:

$$
\mathcal V[\kappa]=\mathbb E\!\left[\int_0^T
\left\{\left(\gamma-\frac{\sigma^2}{4}\right)\kappa(F_t)\sqrt{F_t}
-\eta\big(\nu_t^{\star,\kappa}\big)^2\right\}\,dt\right].
$$

</v-click>

<br>


<v-click :at="2">

- Competitive entry determines $\theta^\star$:

$$
(1-\theta^\star)\mathcal V_1+\theta^\star\mathcal V_2
+H\theta^\star(1-\theta^\star)=RX_0.
$$

<br>



</v-click>
</div>

Duration: 80 seconds.
Speaking schedule: 31:00–32:20. Cumulative: 32:20.
Source: OR Revision 1/paper_revised.tex:1041–1082; prop:CL:value; eq:CL:value; eq:CL:H; eq:CL:mixture-controls; eq:CL:mixture-value.
Write V_i = V[kappa_i], Q^{star,i} = Q^{star,kappa_i}, and nu^{star,i} = nu^{star,kappa_i}.
The first term in the value expression is fee revenue net of adverse selection costs. Both components depend on depth at the prevailing price. The second term is the cost of executing the optimal strategy in the CEX.
The running and terminal penalties affect this return through the optimal CEX strategy; they are not deducted as cash costs from this PnL.
The tradeoffs are the same as in CPMs, with exposure determined by the entire liquidity profile and fee revenue determined by active depth.
The reserve maps and initial hedge are linear in kappa. Consequently, the replication component and optimal CEX strategy are linear in the liquidity profile.
The term H theta(1-theta) measures the gain from combining the two profiles. Convex execution costs generate the additional return because the trading rate for the mixture is the weighted average of the endpoint trading rates.
When H > 0, expected PnL is strictly concave in theta.
-->

---

# Equilibrium concentration

- Two profiles with identical initial reserves
  - $\theta=0$: spread out profile $\kappa_1$
  - $\theta=1$: concentrated profile $\kappa_2$.


<div class="profile-mixture-layout">
<figure>
<svg viewBox="0 0 650 660" role="img" aria-label="The paper's two liquidity profiles: a spread out profile kappa one and a concentrated profile kappa two">
<image href="./images/CL_numerical_profiles.png" x="0" y="0" width="1760" height="660" />
</svg>
</figure>
</div>




<!--
Duration: 45 seconds.
Speaking schedule: 33:30–34:15. Cumulative: 34:15.
Source: OR Revision 1/paper_revised.tex:1315–1332; fig:CL:numerical-profiles.
Only the left panel with the two liquidity profiles is shown; the return-versus-weight panel is cropped out.
Set F_0 = X_0 = T = 1. The broad profile and concentrated profile are
$$
\kappa_i(F)=\frac{\mathbf 1_{\{e^{-w_i}<f\leq e^{w_i}\}}}
{1-e^{-w_i/2}},\qquad w_1=1,\quad w_2=0.1.
$$
Both profiles have initial reserves X = Y = 1 and initial CEX hedge Q_0 = -1. Initial combined DEX and CEX wealth is 1. Changes in theta change concentration and preserve initial capital and holdings.
Default parameters are sigma = 0.2, gamma = 0.05, phi = 100, eta = 0.01, alpha = 1, and R = 0.02.
Concentration increases depth near the initial price and exposes liquidity provision to larger reserve adjustments within the active range.
The required return lies strictly between the endpoint returns. Concavity and this strict endpoint ordering give a unique equilibrium weight, approximately 0.57.
-->

---

# Equilibrium concentration 

<img src="./images/CL_numerical_comparative_statics.png" style="display: block; height: 235px; margin: 0 auto;" />

<v-click :at="1">




</v-click>

<!--
Duration: 40 seconds.
Speaking schedule: 34:15–34:55. Cumulative: 34:55.
Source: OR Revision 1/paper_revised.tex:1334–1344; fig:CL:numerical-statics.
Each panel varies one primitive and holds the other parameters at the defaults. The marked point corresponds to the default parameters. Each displayed parameter value gives a unique interior equilibrium.
The optimal CEX strategy is recomputed as volatility, risk aversion, and CEX trading costs vary.
Higher risk aversion induces closer replication of inventory exposure and increases the associated execution costs. Higher CEX trading costs also reduce returns from concentrated liquidity over the displayed range.
These examples show how the cost of offsetting inventory risk shapes the distribution of liquidity across prices.
The numerical calculations use a deterministic approximation of the optimal CEX strategy in log price and the exact expected active depth under geometric Brownian motion. The paper uses 8,192 time steps and 1,601 log price nodes, with Richardson extrapolation in time.
All admissible roots of the quadratic return condition are evaluated. At each displayed parameter value, the concentrated profile earns less than R and the spread out profile earns more than R. Refinements change equilibrium weights by less than 0.0002 at the default and the endpoints of each displayed range.
-->

---
section: Private information
---

# Price information

## Stage two: hedging

- LPs can use a private signal about the drift of fundamentals:

$$
\mathrm dF_t=A_tF_t\,\mathrm dt+\sigma F_t\,\mathrm dW_t.
$$

- FBSDE:

$$
\begin{cases}
\mathrm dQ_t=\nu_t^\star\,\mathrm dt,\qquad Q_0=-Y_0,\\[0.4em]
2\eta\,\mathrm d\nu_t^\star=\big(-A_tF_t+\phi(Y_t+Q_t)\big)\,\mathrm dt+\mathrm dM_t,\\[0.4em]
\nu_T^\star=-\dfrac{\alpha}{2\eta}(Y_T+Q_T).
\end{cases}
$$

<!--
Source: OR Revision 1/paper_revised.tex, eq:FBSDE no transient,
lines 1962–1975. The signal adds -A_t F_t to the backward drift;
inventory dynamics and the terminal condition are unchanged.
M is a martingale with square-integrable terminal value, as in the
public-information FBSDE already introduced.
-->

---

# Price information

## Stage two: hedging


- With private information, the optimal trading speed is:

$$
\begin{aligned}
\nu_t^\star={}&\underbrace{P(t)Q_t
-\frac1{2\eta}\mathbb E\!\left[
\phi\int_t^T\widetilde P(t,s)Y_s\,\mathrm ds
+\alpha\widetilde P(t,T)Y_T\,\middle|\,\mathcal F_t\right]}_{\text{replication component}}\\[0.7em]
&+\underbrace{\frac1{2\eta}\mathbb E\!\left[
\int_t^T\widetilde P(t,s)A_sF_s\,\mathrm ds
\,\middle|\,\mathcal F_t\right]}_{\text{speculative component}}.
\end{aligned}
$$


- Replication anticipates future DEX reserves


<!--
Duration: 65 seconds.
Speaking schedule: 35:35–36:40. Cumulative: 36:40.
Source: OR Revision 1/paper_revised.tex, eq:signal:CFM-hedging,
eq:signal:CL-ell, lines 1363–1373, 1405–1412 and 1440–1445.
The kernel and inventory feedback coefficient remain those already defined.
Both channels depend on information: the additional conditional expectation
exploits drift, and expected future reserves in the replication term also change
with the signal. The same strategy applies to a supplied CL profile after
substituting its integral reserve map. The full CL adaptation is given in the paper.
-->

---
class: discussion paper-talk private-entry-slide
---

# Stage one: equilibrium

## Stage one: equilibrium

- Expected PnL, with $\Pi_t=\gamma\kappa\sqrt{F_t}$:

$$
\mathcal V[\kappa]=\mathbb E\!\left[\int_0^T\left\{
\Pi_t-\frac{\sigma^2}{4}\kappa\sqrt{F_t}
+A_tF_t(Y_t+Q_t^\star)-\eta(\nu_t^\star)^2
\right\}\,\mathrm dt\right].
$$

- Free entry equates the expected return to $R$:

$$
\frac{\mathcal V[\kappa^\star]}{\kappa^\star\sqrt{F_0}}=R.
$$



<!--
Duration: 65 seconds.
Speaking schedule: 36:40–37:45. Cumulative: 37:45.
Source: OR Revision 1/paper_revised.tex, eq:signal:CPM-processes,
eq:signal:CPM-entry, eq:signal:CL-value, lines 1375–1402, 1426–1435
and 1437–1446; proof:prop:liq no hedge, lines 2154–2227.
Here Y_t=kappa/sqrt(F_t). The displayed PnL is the constant-profile
specialisation of the paper's signal-case CL value formula and is equivalent
to its implicit CPM entry equation in the paper. C describes the
replication strategy per unit of depth; D describes speculation.
With information, C_t^nu is computed from signal-adjusted expected future
reserves. D_t^nu is the speculative trading rate, including inventory feedback.
Neither coefficient depends on depth. The additional inventory coefficient
used in the paper's derivation is not needed for this main-slide PnL formula.
Existence still requires the endpoint returns to bracket R. The paper proves
that return is strictly decreasing in depth even with the signal, giving
uniqueness when an admissible equilibrium exists.
The signal affects expected future reserves as well as directional profits.
For CL profiles, the mixture representation and entry characterisation remain
valid with the signal-adjusted PnL; the full expressions are given in the paper.
-->

---
class: discussion paper-talk private-signal-figure
---

# Comparative statics

<img class="signal-comparison-chart" src="./images/CFM_signal_liquidity_comparison.png" alt="Equilibrium liquidity against the constant signal: the paper's default CEX cost produces an increasing curve; higher CEX costs produce a hump and then a decline over the same signal range" />

- Speculative gains can support greater liquidity
- Anticipated reserve adjustments raise risk-offsetting costs and can reduce liquidity

<!--
Duration: 70 seconds.
Speaking schedule: 37:45–38:55. Cumulative: 38:55.
Source: OR Revision 1/paper_revised.tex, eq:signal:CPM-entry,
eq:signal:CFM-hedging, lines 1384–1402, 1437–1446, 1463–1466 and
1541–1542. New numerical computation: talks/numerics/private_information.py
and talks/numerics/private_information_results.json.
The left panel uses the paper's default parameters and signal range. The right
panel changes only eta to 0.5, holding phi and alpha fixed. This changes both
risk-to-cost ratios and illustrates the two channels in the same revised model.
Each point recomputes the optimal CEX strategy and solves the free-entry return
condition. These are newly computed curves, not an unchanged paper figure.
In the higher-cost case, kappa is about 0.889 at A=0 and 0.723 at A=0.5;
it first rises to approximately 0.967 near A=0.133. All displayed equilibria
are unique and inside [0.1,100]. Panels have separate vertical scales.
At the high-cost zero-signal depth kappa=0.888914 held fixed, increasing A
from 0 to 0.5 raises expected execution costs from 0.017690 to 0.030384.
Fee income rises from 0.044335 to 0.050364, and speculative signal gains
also rise, but the fixed-depth financial return falls from 2% to 1.3012%.
The saved numerical results give the full fees, LVR, signal and cost decomposition.
Interpret the downturn over the displayed range, rather than as an eventual
collapse for arbitrarily large positive signals. Speculative gains remain in
the financial PnL and can dominate again outside the displayed range.
-->


---
layout: end
---

## Conclusions

<br>

Liquidity supply is a risk management tool:

Greater inventory exposure implies higher expected replication costs $\implies$ liquidity supply controls the scale of inventory exposure

<br><br>

Liquidity concentration is a risk management tool:

Greater concentration $\implies$ greater inventory exposure $\implies$ higher expected replication costs $\implies$ 


<br><br>

Private information affects speculative gains and anticipated risk-offsetting costs


<!--
Duration: 30 seconds.
Speaking schedule: 38:55–39:25. Cumulative: 39:25.
Source: OR Revision 1/paper_revised.tex, lines 120, 344, 619,
1262, 1341–1344 and 1437–1446.
Return to the central contribution. In the CFM the combined initial capital
adjusts with depth. In the concentrated-liquidity exercise capital is fixed and
the equilibrium mixture changes concentration. Both are obtained after solving
liquidity taking and costly dynamic risk offsetting by backward induction.
End of the talk.
-->
