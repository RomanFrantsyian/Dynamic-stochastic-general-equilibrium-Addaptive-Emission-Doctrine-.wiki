<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="DSGE Model: A Complete Explanation for Non-Economists">DSGE Model: A Complete Explanation for Non-Economists</h1>
<blockquote>
<p><strong>Who this page is for:</strong> You don't need a PhD in economics to understand what follows. Every formula is introduced slowly, in plain language, before the math. If you've ever wondered <em>why</em> your wages didn't keep up with the economy's growth, this model exists to answer that question rigorously.</p>
</blockquote>
<hr>
<h2 data-heading="Table of Contents">Table of Contents</h2>
<ol>
<li><a href="#1-what-is-a-dsge-model" data-href="#1-what-is-a-dsge-model" class="internal-link">What is a DSGE Model?</a></li>
<li><a href="#2-the-big-picture" data-href="#2-the-big-picture" class="internal-link">The Big Picture: What This Model is Trying to Show</a></li>
<li><a href="#3-the-state-variables" data-href="#3-the-state-variables" class="internal-link">The State Variables: What the Model Tracks</a></li>
<li><a href="#4-the-parameters-the-models-settings" data-href="#4-the-parameters-the-models-settings" class="internal-link">The Parameters: The Model's Settings</a></li>
<li><a href="#5-equation-1--the-is-curve-how-people-spend" data-href="#5-equation-1--the-is-curve-how-people-spend" class="internal-link">Equation 1 — The IS Curve (How People Spend)</a></li>
<li><a href="#6-equation-2--the-nkpc-new-keynesian-phillips-curve" data-href="#6-equation-2--the-nkpc-new-keynesian-phillips-curve" class="internal-link">Equation 2 — The NKPC (How Prices Change)</a></li>
<li><a href="#7-equation-3--the-taylor-rule" data-href="#7-equation-3--the-taylor-rule" class="internal-link">Equation 3 — The Taylor Rule (How Central Banks Set Interest Rates)</a></li>
<li><a href="#8-equation-4--the-cantillon-wedge" data-href="#8-equation-4--the-cantillon-wedge" class="internal-link">Equation 4 — The Cantillon Wedge (The Hidden Tax)</a></li>
<li><a href="#9-equation-5--labour-share-dynamics" data-href="#9-equation-5--labour-share-dynamics" class="internal-link">Equation 5 — Labour Share Dynamics</a></li>
<li><a href="#10-equation-6--debt-deflation-fishers-trap" data-href="#10-equation-6--debt-deflation-fishers-trap" class="internal-link">Equation 6 — Debt-Deflation (Fisher's Trap)</a></li>
<li><a href="#11-the-shock-processes" data-href="#11-the-shock-processes" class="internal-link">The Shock Processes: Random Events in the Economy</a></li>
<li><a href="#12-the-aed-master-formula" data-href="#12-the-aed-master-formula" class="internal-link">The AED Master Formula: A New Monetary Rule</a></li>
<li><a href="#13-the-state-space-form" data-href="#13-the-state-space-form" class="internal-link">The State-Space Form: How the Machine Runs</a></li>
<li><a href="#14-impulse-response-functions" data-href="#14-impulse-response-functions" class="internal-link">Impulse Response Functions: Poking the Economy</a></li>
<li><a href="#15-variance-decomposition" data-href="#15-variance-decomposition" class="internal-link">Variance Decomposition: What Actually Causes What</a></li>
<li><a href="#16-bootstrap-confidence-bands" data-href="#16-bootstrap-confidence-bands" class="internal-link">Bootstrap Confidence Bands: Acknowledging Uncertainty</a></li>
<li><a href="#17-the-nkpc-slope-κ-the-critical-derived-parameter" data-href="#17-the-nkpc-slope-κ-the-critical-derived-parameter" class="internal-link">The NKPC Slope κ: The Critical Derived Parameter</a></li>
<li><a href="#18-aed-vs-standard-policy" data-href="#18-aed-vs-standard-policy" class="internal-link">AED vs. Standard Policy: A Side-by-Side Comparison</a></li>
<li><a href="#19-why-this-model-matters" data-href="#19-why-this-model-matters" class="internal-link">Why This Model Matters: The Intuition Behind the Math</a></li>
<li><a href="#20-calibration-where-the-numbers-come-from" data-href="#20-calibration-where-the-numbers-come-from" class="internal-link">Calibration: Where the Numbers Come From</a></li>
<li><a href="#21-glossary" data-href="#21-glossary" class="internal-link">Glossary</a></li>
</ol>
<hr>
<h2 data-heading="1. What is a DSGE Model?">1. What is a DSGE Model?</h2>
<p><strong>DSGE</strong> stands for <strong>Dynamic Stochastic General Equilibrium</strong>. Let's break that down word by word, because each word is doing real work:</p>

Word | Plain English Meaning
-- | --
Dynamic | The model moves through time — what happens today affects tomorrow
Stochastic | Random shocks (surprises) hit the economy — oil crises, pandemics, tech breakthroughs
General | The whole economy is modelled simultaneously — not just one market
Equilibrium | All markets are assumed to clear — supply meets demand at every moment


<hr>
<p><em>This wiki page documents the DSGE model in <code>dsge_aed_model.py</code>, which is based on the paper "Monetary Emission as Financial Extraction: The Adaptive Emission Doctrine." The New Keynesian core follows Smets &#x26; Wouters (2007); the AED extensions are novel contributions of that work.</em></p><!--EndFragment-->
</body>
</html># DSGE Model: A Complete Explanation for Non-Economists

> **Who this page is for:** You don't need a PhD in economics to understand what follows. Every formula is introduced slowly, in plain language, before the math. If you've ever wondered *why* your wages didn't keep up with the economy's growth, this model exists to answer that question rigorously.

---

## Table of Contents

1. [[What is a DSGE Model?](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#1-what-is-a-dsge-model)](#1-what-is-a-dsge-model)
2. [[The Big Picture: What This Model is Trying to Show](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#2-the-big-picture)](#2-the-big-picture)
3. [[The State Variables: What the Model Tracks](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#3-the-state-variables)](#3-the-state-variables)
4. [[The Parameters: The Model's Settings](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#4-the-parameters-the-models-settings)](#4-the-parameters-the-models-settings)
5. [[Equation 1 — The IS Curve (How People Spend)](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#5-equation-1--the-is-curve-how-people-spend)](#5-equation-1--the-is-curve-how-people-spend)
6. [[Equation 2 — The NKPC (How Prices Change)](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#6-equation-2--the-nkpc-new-keynesian-phillips-curve)](#6-equation-2--the-nkpc-new-keynesian-phillips-curve)
7. [[Equation 3 — The Taylor Rule (How Central Banks Set Interest Rates)](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#7-equation-3--the-taylor-rule)](#7-equation-3--the-taylor-rule)
8. [[Equation 4 — The Cantillon Wedge (The Hidden Tax)](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#8-equation-4--the-cantillon-wedge)](#8-equation-4--the-cantillon-wedge)
9. [[Equation 5 — Labour Share Dynamics](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#9-equation-5--labour-share-dynamics)](#9-equation-5--labour-share-dynamics)
10. [[Equation 6 — Debt-Deflation (Fisher's Trap)](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#10-equation-6--debt-deflation-fishers-trap)](#10-equation-6--debt-deflation-fishers-trap)
11. [[The Shock Processes: Random Events in the Economy](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#11-the-shock-processes)](#11-the-shock-processes)
12. [[The AED Master Formula: A New Monetary Rule](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#12-the-aed-master-formula)](#12-the-aed-master-formula)
13. [[The State-Space Form: How the Machine Runs](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#13-the-state-space-form)](#13-the-state-space-form)
14. [[Impulse Response Functions: Poking the Economy](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#14-impulse-response-functions)](#14-impulse-response-functions)
15. [[Variance Decomposition: What Actually Causes What](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#15-variance-decomposition)](#15-variance-decomposition)
16. [[Bootstrap Confidence Bands: Acknowledging Uncertainty](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#16-bootstrap-confidence-bands)](#16-bootstrap-confidence-bands)
17. [[The NKPC Slope κ: The Critical Derived Parameter](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#17-the-nkpc-slope-%CE%BA-the-critical-derived-parameter)](#17-the-nkpc-slope-κ-the-critical-derived-parameter)
18. [[AED vs. Standard Policy: A Side-by-Side Comparison](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#18-aed-vs-standard-policy)](#18-aed-vs-standard-policy)
19. [[Why This Model Matters: The Intuition Behind the Math](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#19-why-this-model-matters)](#19-why-this-model-matters)
20. [[Calibration: Where the Numbers Come From](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#20-calibration-where-the-numbers-come-from)](#20-calibration-where-the-numbers-come-from)
21. [[Glossary](https://github.com/RomanFrantsyian/Dynamic-stochastic-general-equilibrium-Addaptive-Emission-Doctrine-/wiki/DSGE%E2%80%90Model%E2%80%90Explained/_edit#21-glossary)](#21-glossary)

---

## 1. What is a DSGE Model?

**DSGE** stands for **Dynamic Stochastic General Equilibrium**. Let's break that down word by word, because each word is doing real work:

| Word | Plain English Meaning |
|---|---|
| **Dynamic** | The model moves through time — what happens today affects tomorrow |
| **Stochastic** | Random shocks (surprises) hit the economy — oil crises, pandemics, tech breakthroughs |
| **General** | The *whole* economy is modelled simultaneously — not just one market |
| **Equilibrium** | All markets are assumed to clear — supply meets demand at every moment |

Think of it like a detailed flight simulator for an economy. It doesn't predict the future perfectly, but it lets us run experiments: *"What happens to wages if the central bank prints 10% more money?"* or *"What happens to debt if technology makes goods 5% cheaper each year?"*

DSGE models became the standard tool at central banks (the Fed, ECB, Bank of England) after the work of Smets & Wouters (2007). The model in this codebase is a **New Keynesian DSGE** — a variant that allows for sticky prices (firms don't change prices instantly) and an active central bank, which makes it realistic for modern economies.

---

## 2. The Big Picture

The model is built to compare two monetary regimes head-to-head:

**Standard Regime:** The current system. The central bank targets ~2% inflation using a Taylor Rule (explained below). Money is created primarily through quantitative easing (QE), meaning it flows first to banks and financial markets. Because the rich own most financial assets, they benefit first — this is the **Cantillon Effect**.

**AED Regime:** The Adaptive Emission Doctrine. Money is created *only* in proportion to real economic output growth, and is distributed to the people who *created* that productivity growth. This theoretically eliminates the Cantillon Effect and allows prices to fall as technology improves.

The model tracks 9 variables simultaneously to compare how each regime handles real-world shocks like recessions and tech booms.

---

## 3. The State Variables: What the Model Tracks

At any point in time `t`, the model's "memory" is a list of 9 numbers, called the **state vector**:

```
x_t = [ ỹ_t,  π_t,  r̂_t,  â_t,  d̂_t,  m̂_t,  τ̂_t,  s_t,  D̂_t ]
        [0]   [1]   [2]   [3]   [4]   [5]   [6]   [7]   [8]
```

Here's what each one means:

| Symbol | Index | Plain English Name | What It Measures |
|---|---|---|---|
| `ỹ_t` | 0 | **Output Gap** | How far actual GDP is from its potential. Negative = recession. |
| `π_t` | 1 | **Inflation** | How fast prices are rising, relative to target. |
| `r̂_t` | 2 | **Nominal Interest Rate** | How expensive borrowing is, set by the central bank. |
| `â_t` | 3 | **TFP Shock** | A surprise jump (or drop) in technology/productivity. |
| `d̂_t` | 4 | **Demand Shock** | A surprise jump in consumer spending (or a crash). |
| `m̂_t` | 5 | **Monetary Shock** | A surprise policy move by the central bank. |
| `τ̂_t` | 6 | **Cantillon Wedge** | The hidden tax from money creation going to the wealthy first. |
| `s_t` | 7 | **Labour Share** | What fraction of the economy's income goes to workers vs. capital owners. |
| `D̂_t` | 8 | **Real Debt** | The total burden of outstanding debt, adjusted for inflation. |

The hat notation (^) means the variable is expressed as a *deviation from its steady-state value* — the model is log-linearized around a balanced-growth path.

---

## 4. The Parameters: The Model's Settings

Before running the model, every "dial" must be set to a number. These are called **calibrated parameters**, and they're chosen to match real-world data.

### Household Parameters

| Parameter | Value | What It Means |
|---|---|---|
| `β = 0.99` | **Discount Factor** | People value $1 next quarter at 99 cents today. If β were 0.50, people would be extremely impatient. The closer to 1, the more people care about the future. |
| `σ = 1.50` | **Inverse Elasticity of Intertemporal Substitution** | How willing are people to shift consumption across time? Higher σ = less willing to move spending around in time (they want smooth consumption). |
| `η = 2.00` | **Inverse Frisch Elasticity** | How responsive is labour supply to wage changes? Higher η = workers don't change their hours much even if wages rise. |
| `h = 0.70` | **Habit Formation** | Today's consumption is partly anchored to yesterday's. People don't cut their lifestyle quickly. 0.70 means 70% of last period's consumption bleeds into today's utility. |

### Firm Parameters

| Parameter | Value | What It Means |
|---|---|---|
| `θ = 0.75` | **Calvo Price Stickiness** | In any given quarter, only 25% of firms can change their price. The other 75% are stuck. This creates *price rigidity*, which is why recessions don't just instantly self-correct. |
| `ε = 6.00` | **Elasticity of Substitution** | How easily consumers switch between brands when prices differ. Higher ε = intense competition; firms have less pricing power. |
| `α = 0.33` | **Capital Share** | About one-third of output goes to capital (machines, buildings) and two-thirds to labour. This is a well-established empirical fact called Kaldor's First Stylized Fact. |

### Monetary Policy Parameters

| Parameter | Value | What It Means |
|---|---|---|
| `φ_π = 1.50` | **Taylor Inflation Coefficient** | For every 1% inflation rises above target, the central bank raises interest rates by 1.5%. This must be > 1 (the "Taylor Principle") or the economy becomes unstable. |
| `φ_y = 0.125` | **Taylor Output Coefficient** | For every 1% the output gap widens, the central bank lowers rates slightly. |
| `φ_r = 0.75` | **Interest Rate Smoothing** | Central banks don't jerk rates around every quarter — 75% of the new rate is the old rate. This reflects real Fed behaviour. |
| `π* = 0.005` | **Inflation Target** | 0.5% per quarter ≈ 2% per year — the standard modern target. |

### AED-Specific Parameters

| Parameter | Value | What It Means |
|---|---|---|
| `V = 1.80` | **Money Velocity** | How many times each dollar is spent per quarter. From Fisher's Equation: MV = PQ. |
| `κ_aed = 0.005` | **AED Inflation Buffer** | AED aims for near-zero inflation, but allows a tiny positive buffer to avoid debt-deflation risks. |
| `α_inn = 0.25` | **Innovator Share** | Innovators (those who create deflation through invention) get 25% of the emission reward via echo-royalties. |
| `α_impl = 0.75` | **Implementer Share** | Those who implement and deploy the technology get 75%. |
| `τ_can = 0.35` | **Cantillon Extraction Rate** | 35% of productivity gains are siphoned away from workers in the standard regime. Calibrated from EPI (2019): productivity +70%, compensation +12% from 1979–2018. |

---

## 5. Equation 1 — The IS Curve (How People Spend)

### The Intuition

The IS curve answers the question: *"If interest rates go up, what happens to spending and output?"*

It's called an "IS" curve from the old Keynesian framework, where I = S (investment equals savings). In the modern New Keynesian version, it's derived from **households optimizing their consumption over time** — a mathematical process called solving the Euler equation.

The core idea is simple: **if borrowing gets more expensive (higher real interest rate), people spend less today and save more**. This reduces demand, which reduces output.

### The Formula

$$\tilde{y}_t = \rho_{IS} \cdot \tilde{y}_{t-1} - \frac{1}{\sigma}(\hat{r}_t - \pi_{t+1}) + \hat{d}_t - \underbrace{0.30 \cdot \hat{\tau}_t}_{\text{Standard regime only}}$$

### Term-by-Term Explanation

| Term | Plain English |
|---|---|
| `ρ_IS · ỹ_{t-1}` | **Output persistence**: Today's economy partly reflects yesterday's (set to 0.70). Recessions and booms don't reverse overnight. |
| `-(1/σ)(r̂_t - π_{t+1})` | **The interest rate channel**: The *real* interest rate (nominal rate minus expected inflation) reduces output. If σ = 1.5, then a 1% rise in the real rate reduces output by 0.67%. |
| `+ d̂_t` | **Demand shock**: A positive demand surprise boosts output directly. |
| `- 0.30 · τ̂_t` | **Cantillon drag** (standard regime only): When newly printed money goes disproportionately to asset owners, this *depresses* the output gap because workers — the primary consumers — have less purchasing power. Under AED, this term disappears. |

> **Why (r̂_t - π_{t+1}) and not just r̂_t?**
> Because it's the *real* interest rate that matters to decision-making. If you borrow at 5% but prices rise 3%, you're only really paying 2% — so the actual cost of borrowing depends on both the nominal rate and inflation expectations.

---

## 6. Equation 2 — The NKPC (New Keynesian Phillips Curve)

### The Intuition

The NKPC is the inflation equation. It answers: *"What causes prices to rise?"*

The original Phillips Curve (1958) was a simple observation: when unemployment is low, wages and prices rise. The New Keynesian version makes this **forward-looking**: firms setting prices today think about *future* costs and demand, not just current conditions.

The key mechanism: firms can't all change prices at once (Calvo stickiness, θ). Those that can are forward-looking. This creates a relationship where **current inflation depends on expected future inflation plus current demand pressure**.

### The Formula

$$\pi_t = \beta \cdot \mathbb{E}_t[\pi_{t+1}] + \kappa \cdot \tilde{y}_t + 0.10 \cdot \hat{a}_t + \underbrace{0.15 \cdot \hat{\tau}_t}_{\text{Standard regime only}}$$

### Term-by-Term Explanation

| Term | Plain English |
|---|---|
| `β · E[π_{t+1}]` | **Inflation expectations**: If firms expect higher prices next quarter, they raise prices now. β ≈ 0.99 means expectations are almost fully passed through — this is why "anchoring expectations" is so important. |
| `κ · ỹ_t` | **Demand pressure**: When output is above potential (boom), firms face higher costs and demand — prices rise. κ is the slope of the NKPC (see Section 17). |
| `0.10 · â_t` | **Supply-side**: A positive technology shock lowers costs slightly, which is inflationary downward pressure. |
| `0.15 · τ̂_t` | **Cantillon cost-push** (standard regime only): When money creation is inequitably distributed, those with pricing power (corporations, landlords) extract more, adding upward pressure to prices even without real demand growth. Under AED this vanishes. |

> **The Expectations Trap**: The term `β · E[π_{t+1}]` explains why recessions require painful rate hikes. If everyone expects 8% inflation, firms raise prices 8% today. The central bank must raise rates enough to credibly break that expectation — which crushes output in the process.

---

## 7. Equation 3 — The Taylor Rule

### The Intuition

The Taylor Rule (John Taylor, 1993) is how central banks decide interest rates. Rather than making arbitrary decisions, they follow a systematic formula: *raise rates when inflation is high or the economy is overheating; cut rates when the opposite is true.*

This rule plays a crucial role in the model because **the AED regime uses a different rule entirely** — one that pegs emission to productivity rather than targeting inflation.

### Standard Regime Formula

$$\hat{r}_t = \phi_r \cdot \hat{r}_{t-1} + (1-\phi_r)\left[\phi_\pi \cdot \pi_t + \phi_y \cdot \tilde{y}_t\right] + \hat{m}_t$$

### Term-by-Term Explanation

| Term | Plain English |
|---|---|
| `φ_r · r̂_{t-1}` | **Interest rate smoothing**: 75% of the new rate is just last quarter's rate. Central banks avoid wild swings that would disrupt financial planning. |
| `(1-φ_r) · φ_π · π_t` | **Inflation response**: For each 1% above-target inflation, the central bank raises rates by 1.5% × (1-0.75) = 0.375% per quarter. |
| `(1-φ_r) · φ_y · ỹ_t` | **Output gap response**: Small response to recessions (φ_y = 0.125). The Fed's dual mandate in formula form. |
| `+ m̂_t` | **Monetary policy shock**: The unexplained part — Fed surprises, political pressures, etc. |

### The Taylor Principle: Why φ_π Must Be > 1

This is one of the most important results in modern monetary theory. If the central bank raises rates by *less than* the rise in inflation, the real interest rate actually *falls* when inflation rises, which stimulates more spending and more inflation — a runaway spiral. The condition `φ_π > 1` ("respond to inflation more than one-for-one") is required for the economy to remain stable. This is called the **Blanchard-Kahn condition** and is verified computationally by checking that all eigenvalues of the model's A matrix are less than 1.

### AED Regime Rule

Under AED, the interest rate rule is replaced with a productivity-anchored emission rule:

$$\hat{r}_t \approx 0.30 \cdot \hat{r}_{t-1} + 0.05 \cdot \tilde{y}_t - 0.50 \cdot \hat{a}_t$$

The crucial difference: AED *reduces* the interest rate response when a technology shock hits (the `-0.50 · â_t` term). In the standard regime, a productivity boom can trigger tightening; under AED, it triggers expansion pegged to that productivity.

---

## 8. Equation 4 — The Cantillon Wedge

### The Intuition

Richard Cantillon (1755) observed something profound about money creation: it doesn't reach everyone simultaneously. The first people to receive new money can spend it at *old* prices. By the time the money reaches ordinary workers (through wages), prices have already risen. The worker receives the same number of dollars — but they buy less.

In modern QE, this means: central bank creates money → banks receive it first → banks buy financial assets → asset prices rise → rich (who own assets) get richer → eventually, maybe, workers see slightly higher wages, but prices have already risen.

The **Cantillon Wedge** `τ̂_t` captures this distributional distortion as a formal model variable.

### The Formula

```
In standard regime:  τ̂_{t+1} = 0.80 · τ̂_t  +  ε_can,t
In AED regime:       τ̂_{t+1} = 0.10 · τ̂_t
```

### What This Means

| Regime | Persistence | Interpretation |
|---|---|---|
| **Standard** | 0.80 | The Cantillon distortion is persistent — once wealth concentration grows, it self-reinforces. A new shock each period (`ε_can`) keeps adding. |
| **AED** | 0.10 | The wedge dissipates rapidly. Because money is distributed to productivity creators simultaneously (not sequentially through banks), the advantage of proximity disappears. |

### The Empirical Calibration

`τ_can = 0.35` is calibrated to real data. From 1979 to 2018, US productivity increased by **70%** while real hourly compensation grew only **12%** (Economic Policy Institute, 2019). This 58-percentage-point gap represents the cumulative Cantillon extraction. The quarterly flow parameter of 0.35 is derived from the Bivens & Mishel (2015) decomposition of this gap.

In plain terms: if technology made workers 70% more productive, but they only got 12% richer, someone else captured the other 58%. The Cantillon wedge formalizes who and how.

---

## 9. Equation 5 — Labour Share Dynamics

### The Intuition

The **labour share** is the fraction of national income that goes to workers as wages. It's been falling in most developed economies since the 1980s. This equation models *why*.

### The Formula

**Standard Regime:**
$$s_{t+1} = 0.99 \cdot s_t + 0.05 \cdot \tilde{y}_t - 0.40 \cdot \hat{\tau}_t$$

**AED Regime:**
$$s_{t+1} = 0.99 \cdot s_t + 0.08 \cdot \tilde{y}_t + 0.10 \cdot \hat{a}_t$$

### Term-by-Term Explanation

| Term | Regime | Plain English |
|---|---|---|
| `0.99 · s_t` | Both | **Near-unit-root persistence**: Labour share changes very slowly. It has long-run trends, not quarterly jumps. |
| `0.05 · ỹ_t` | Standard | **Boom effect**: In expansions, labour has slightly more bargaining power. Small positive effect. |
| `-0.40 · τ̂_t` | Standard | **Cantillon erosion**: The bigger the Cantillon wedge, the more labour share is squeezed. This is the mechanism that explains the 1979–2018 data. |
| `0.08 · ỹ_t` | AED | **Stronger bargaining**: Under AED, expansions distribute more to labour. |
| `+0.10 · â_t` | AED | **Productivity dividends**: Technology shocks under AED *raise* labour's share because productivity gains are distributed directly to workers rather than captured as asset appreciation. |

---

## 10. Equation 6 — Debt-Deflation (Fisher's Trap)

### The Intuition

Irving Fisher (1933) identified one of the most dangerous dynamics in capitalism: when debt is high and prices fall, the *real* (inflation-adjusted) value of debt *rises* even if you're not borrowing more. This can trigger a spiral: falling prices → higher real debt → defaults → less spending → more price falls.

This is why central banks are terrified of deflation — and why they accept inflation as the price of avoiding it. But this also means that when technology makes things cheaper (good deflation!), the monetary system must inflate anyway to prevent debt crises.

### The Formula

**Standard Regime:**
$$\hat{D}_{t+1} = 0.99 \cdot \hat{D}_t + 0.30 \cdot \hat{r}_t - 0.30 \cdot \pi_t$$

**AED Regime:**
$$\hat{D}_{t+1} = 0.90 \cdot \hat{D}_t + 0.30 \cdot \hat{r}_t - 0.30 \cdot \pi_t - 0.20 \cdot \hat{a}_t$$

### Term-by-Term Explanation

| Term | Plain English |
|---|---|
| `0.99 · D̂_t` | **Persistence**: Debt is slow-moving. You can't eliminate it overnight. Standard: very slow dissipation. |
| `+ 0.30 · r̂_t` | **Interest burden**: Higher interest rates increase debt burdens. When the Fed raises rates to fight inflation, heavily indebted households and governments feel this directly. |
| `- 0.30 · π_t` | **Inflation relief**: Inflation erodes the real value of existing debts. This is why moderate inflation acts as a "debt tax" that benefits debtors (and why creditors hate inflation). |
| `- 0.20 · â_t` (AED only) | **Debt annihilation via productivity**: Under AED, genuine technological deflation (verified productivity gains) directly reduces the debt burden. This is the `D_annihilated` term in the Master Formula. |
| `0.90` coefficient (AED) | **Faster decay**: Under AED, the debt-to-GDP ratio mean-reverts more quickly because emission is calibrated to keep the denominator (GDP) growing without inflating nominal debts unnecessarily. |

---

## 11. The Shock Processes

The economy doesn't run in a vacuum. Random events ("shocks") constantly perturb it. All shocks follow **AR(1) processes** — this quarter's shock is mostly last quarter's shock plus a new random surprise:

$$\hat{a}_{t+1} = \rho_a \cdot \hat{a}_t + \sigma_a \cdot \varepsilon_t^a, \quad \varepsilon_t^a \sim \mathcal{N}(0,1)$$

| Shock | Persistence (ρ) | Std. Dev. (σ) | What it represents |
|---|---|---|---|
| TFP `â_t` | 0.90 | 0.007 (0.7%) | Technology breakthroughs, oil discoveries — persistent and large |
| Demand `d̂_t` | 0.85 | 0.005 (0.5%) | Consumer confidence swings, fiscal policy changes |
| Monetary `m̂_t` | 0.50 | 0.002 (0.2%) | Fed surprises — fade quickly |
| Cantillon `τ̂_t` | 0.80/0.10 | 0.003 (0.3%) | QE shocks, financial crises |

**Why AR(1)?** It's the simplest model of "shocks don't come and go in one period — they linger." A persistence of 0.90 means 90% of a shock survives to the next quarter: after 10 quarters, $0.90^{10} \approx 35\%$ of the original shock remains. High persistence = slow recovery.

**The Normal Distribution assumption** (`ε ~ N(0,1)`) means shocks are bell-curved around zero — most are small, large ones are rare. This is an acknowledged simplification; real recessions often have "fat tails."

---

## 12. The AED Master Formula

This is the central innovation of the paper. Every other component (the NK core, the Cantillon wedge, the debt dynamics) exists to contextualize and stress-test this formula.

### The Formula

$$\boxed{E_{AED} = \frac{P_{target} \cdot \Delta Q}{V} + D_{annihilated}}$$

### Term-by-Term Explanation

| Symbol | Plain English |
|---|---|
| `E_AED` | **Emission amount**: How many new dollars/tokens the system creates this period. |
| `P_target` | **Target price level**: The price level we want to maintain. AED keeps this near-constant or slightly declining. |
| `ΔQ` | **Change in real output**: How much more stuff was produced this period vs. last. This is the key gate — no real production growth, no emission. |
| `V` | **Money velocity**: How many times each unit of money changes hands per period. From the Quantity Theory: `MV = PQ`. Set to 1.80 (calibrated to empirical data). |
| `D_annihilated` | **Debt annihilated**: The amount of existing debt destroyed because verified technological deflation reduced the real burden. Only applies to supply-side, productivity-driven price declines — not demand crashes. |

### The Economics Behind It

The formula comes directly from the **Quantity Theory of Money**: `MV = PQ`

Taking the change: `ΔM · V = P_target · ΔQ` (holding V and P_target stable)

Solving for the required money creation: `ΔM = P_target · ΔQ / V`

This is the amount of new money needed so that prices don't change when output grows. It's the *minimal* emission required to avoid deflation from output growth — and since deflation in a debt-based economy is dangerous (Section 10), this floor prevents instability while also preventing inflation.

### Why This Eliminates the Cantillon Effect

In the standard system, new money is created by the central bank and injected through financial markets (QE) or government spending. The sequence is:
1. Bank receives new money at old prices
2. Bank buys assets
3. Asset prices rise
4. Wealth flows to asset owners
5. Eventually, maybe, workers see higher wages — at higher prices

Under AED, emission is triggered by and distributed to the people who *created* `ΔQ` — the productivity gains. There's no sequential delay. Everyone who contributed to real output growth receives their proportional share simultaneously. The "proximity to the printing press" advantage disappears by design.

### The Max(0, formula) Floor

In the code: `return np.maximum(0.0, (P_target * dQ) / V + D_annihilated)`

You cannot have *negative* emission (money destruction isn't automatic). If the economy contracts (ΔQ < 0) and there's no debt to annihilate, emission simply stops at zero. This is also how stagflation is proven impossible: if output stagnates, `ΔQ = 0`, so `E_AED = 0`, money supply doesn't grow, and by the Quantity Theory, prices can't rise.

---

## 13. The State-Space Form: How the Machine Runs

All 9 equations are combined into a single compact matrix form. This is the heart of the computational model.

### The Master Equation

$$x_{t+1} = A \cdot x_t + B \cdot \varepsilon_t$$

Where:
- `x_t` is the 9-dimensional state vector (all 9 variables at time t)
- `A` is a 9×9 matrix of coefficients (how each variable today affects each variable tomorrow)
- `B` is a 9×4 matrix (how each of the 4 shocks affects each variable)
- `ε_t` is the 4-dimensional shock vector (TFP, demand, monetary, Cantillon)

### Why Matrix Form?

It might seem like overkill to write everything as matrices, but there are major advantages:

1. **Simulation**: Run the economy forward 200 quarters in a loop: `x[:,t] = A @ x[:,t-1] + B @ eps[:,t]`
2. **Stability analysis**: The economy is stable if and only if all eigenvalues of A are less than 1 in absolute value. This is the Blanchard-Kahn condition.
3. **Impulse responses**: Start with `x_0 = B · e_shock` (one shock hits), then propagate: `x_t = A^t · x_0`. Analytical.
4. **Variance decomposition**: Easily computed from the IRF matrices.

### The A Matrix Structure

```
           [ỹ]   [π]   [r̂]   [â]   [d̂]   [m̂]   [τ̂]   [s]   [D̂]
[ỹ]       [0.70   0    -1/σ   0    0.50   0    -0.30   0    0  ]
[π]       [κ    β      0    0.10   0      0     0.15   0    0  ]
[r̂]       [φ_y'  φ_π'  φ_r   0     0     1      0     0    0  ]
[â]       [0     0     0    ρ_a    0      0      0     0    0  ]
[d̂]       [0     0     0     0    ρ_d    0      0     0    0  ]
[m̂]       [0     0     0     0     0     ρ_m    0     0    0  ]
[τ̂]       [0     0     0     0     0      0    0.80   0    0  ]
[s]       [0.05  0     0     0     0      0    -0.40  0.99  0  ]
[D̂]       [0    -0.30  0.30  0     0      0     0     0   0.99]
```
*(Standard regime values; AED regime replaces several entries)*

Reading a row tells you how a variable evolves. Reading a column tells you which variables a given variable influences.

---

## 14. Impulse Response Functions

### What They Are

An **Impulse Response Function (IRF)** answers the question: *"If one specific shock hits the economy right now, how does each variable respond over the next 40 quarters?"*

It's the model's way of telling a causal story. Instead of watching a messy simulation with many simultaneous shocks, you isolate one shock, set it to a precise size (1 standard deviation), and watch the economy's response unfold cleanly.

### How They're Computed

```python
def irf(self, shock_idx, shock_size=1.0, H=40):
    X = np.zeros((9, H))
    eps0 = np.zeros(4)
    eps0[shock_idx] = shock_size  # One-time shock at t=0

    X[:, 0] = self.B @ eps0       # Impact on all variables
    for t in range(1, H):
        X[:, t] = self.A @ X[:, t-1]  # Propagation: no new shocks
    return X
```

Steps:
1. Create a 9-variable state of zeros (economy at rest)
2. Hit it with exactly one shock of size 1
3. Propagate forward using only the A matrix (no new shocks enter)
4. Plot how each variable responds over 40 quarters

### What the Model Shows

**After a 1-standard-deviation TFP (technology) shock:**

- **Standard regime**: Output rises, then falls back. Inflation also rises slightly (because the central bank may tighten). Labour share barely moves or worsens (Cantillon captures gains).
- **AED regime**: Output rises and stays elevated. Inflation is flat or falls slightly. Labour share rises because productivity gains flow to workers.

This single comparison encapsulates the paper's central argument.

---

## 15. Variance Decomposition

### What It Is

A **Forecast Error Variance Decomposition (FEVD)** answers: *"Over 40 quarters, what fraction of the variation in each variable was caused by each type of shock?"*

This separates the "blame" for economic fluctuations. Is inflation mainly driven by technology shocks? Demand shocks? The Cantillon wedge?

### How It's Computed

```python
def variance_decomp(self):
    fevd = np.zeros((9, 4))  # 9 variables × 4 shocks

    for k in range(4):  # For each shock type
        irf_k = self.irf(k, shock_size=1.0, H=40)
        fevd[:, k] = np.sum(irf_k**2, axis=1)  # Sum of squared impulse responses

    # Normalise to percentages
    return fevd / fevd.sum(axis=1, keepdims=True) * 100
```

### The Math

If shock k has impulse response `IRF_k(h)` at horizon h, then its contribution to variable i's variance is:
$$\text{FEVD}_{i,k} = \frac{\sum_{h=0}^{H} [\text{IRF}_{i,k}(h)]^2}{\sum_{k'}\sum_{h=0}^{H} [\text{IRF}_{i,k'}(h)]^2} \times 100\%$$

This tells you, say, that "60% of labour share variation over 10 years is explained by the Cantillon shock, not technology." That's the kind of result that motivates policy reform.

---

## 16. Bootstrap Confidence Bands

### Why We Need Them

The IRFs look precise — a single clean line. But real-world parameter estimates have uncertainty. What if `φ_π` is actually 1.4 not 1.5? Or if `κ` is slightly different? The **bootstrap** is a way to show a range of plausible IRFs rather than a false sense of precision.

### How They're Computed

```python
def bootstrap_irf(self, shock_idx, H=40, N=300):
    irfs = np.zeros((N, 9, H))

    for b in range(N):
        # Slightly perturb the A matrix (simulating parameter uncertainty)
        noise_A = np.random.normal(0, 0.01, A.shape)
        A_perturbed = self.A + noise_A * 0.3

        # Compute IRF with this perturbed model
        irf_b = propagate(A_perturbed, shock_idx)
        irfs[b] = irf_b

    # Return 5th, 16th, 84th, 95th percentiles
    return (np.percentile(irfs, 5, axis=0),
            np.percentile(irfs, 16, axis=0),
            np.percentile(irfs, 84, axis=0),
            np.percentile(irfs, 95, axis=0))
```

The result: the plots show **68% and 90% confidence bands** (the shaded regions around each IRF line). The 68% band is tighter, the 90% wider. If the bands for AED and Standard regimes don't overlap, the difference is statistically meaningful.

---

## 17. The NKPC Slope κ: The Critical Derived Parameter

### What It Is

κ (kappa) is perhaps the most important parameter in New Keynesian economics. It's the slope of the Phillips Curve — how much inflation rises for each 1% increase in the output gap.

### The Formula

$$\kappa = \frac{(1-\theta)(1-\beta\theta)}{\theta} \cdot \frac{\sigma + \eta}{1 + \eta \cdot \varepsilon}$$

### Why This Formula?

This is derived from the microeconomics of firm pricing under Calvo (1983) stickiness. Let's build intuition for each piece:

| Piece | Value | Meaning |
|---|---|---|
| `(1-θ)/θ` | (0.25/0.75) ≈ 0.33 | If only 25% of firms can reprice, each repricing firm adjusts more aggressively to compensate for the stuck 75% |
| `(1-βθ)` | (1 - 0.99×0.75) ≈ 0.257 | The forward-looking discount: firms don't only think about today but future quarters too |
| `(σ + η)` | (1.5 + 2.0) = 3.5 | How much costs rise when demand increases. σ drives interest-sensitive costs; η drives labour costs |
| `1/(1 + ηε)` | 1/(1 + 2×6) ≈ 0.077 | Competition dampener: in competitive markets (high ε), firms can't pass costs through as easily |

With the baseline parameters, κ ≈ **0.028** — meaning a 1% output gap pushes inflation up by about 0.028% per quarter, or ~0.11% per year. This is consistent with estimated New Keynesian Phillips Curves from real data.

**Key insight**: Low κ means **monetary policy is powerful but slow**. The Fed must maintain a recession for many quarters to bring inflation down by 1%. This is why disinflation is always costly.

---

## 18. AED vs. Standard Policy: A Side-by-Side Comparison

| Feature | Standard Regime | AED Regime |
|---|---|---|
| **Inflation target** | 2% p.a. (`π* = 0.005/quarter`) | ~0% (k ≈ 0.005/quarter buffer) |
| **Interest rate rule** | Taylor Rule: responds to inflation + output gap | Productivity-anchored; near-zero by default |
| **Money creation trigger** | Central bank discretion / QE programs | `ΔQ > 0`: real output growth only |
| **Money distribution** | Through financial markets → banks → assets | Direct to productivity creators (innovators + implementers) |
| **Cantillon wedge** | Persistent (ρ = 0.80), ongoing shocks | Rapid decay (ρ = 0.10), no new shocks |
| **Labour share trend** | Eroded by -0.40 × τ̂ each period | Enhanced by +0.10 × â (TFP gains flow to workers) |
| **Debt dynamics** | Slow decay (0.99 coefficient) | Faster decay (0.90) + active annihilation via TFP |
| **Stagflation** | Possible (supply shocks + loose policy) | **Impossible by construction** (emission requires ΔQ > 0) |
| **Technological deflation** | Fought with inflation to protect debt | Welcomed; triggers debt annihilation, not crisis |

---

## 19. Why This Model Matters: The Intuition Behind the Math

The model builds a formal case for a simple observation that many people intuitively feel but can't prove rigorously:

**When central banks create money and inject it through financial markets, productivity gains get captured by capital owners, not workers.**

Here's how the math crystallizes it:

1. **Technology shock hits** (`â_t` rises) — the economy produces more
2. **Cantillon mechanism** (`τ̂_t` rises in standard regime) — financial markets capture the gain first via asset inflation
3. **IS curve** (`ỹ_t` rises less than it should) — workers' purchasing power doesn't rise proportionally
4. **NKPC** (`π_t` rises) — prices go up even though more stuff is being made, because Cantillon adds cost-push
5. **Taylor Rule** (`r̂_t` rises) — the central bank raises rates to fight the inflation it helped cause
6. **Labour share** (`s_t` falls) — the combination of Cantillon extraction and rate hikes squeezes wages
7. **Debt** (`D̂_t` persists or rises) — higher rates increase debt burdens on households

Under AED, steps 2, 4, 5, 6, and 7 all work differently, producing the opposite distributional outcome.

---

## 20. Calibration: Where the Numbers Come From

| Parameter | Value | Source |
|---|---|---|
| β = 0.99 | Discount factor | Smets & Wouters (2007); standard quarterly calibration |
| σ = 1.50 | Inv. EIS | Estimated from US consumption data; ranges 1.0–2.0 in literature |
| θ = 0.75 | Calvo stickiness | Survey evidence: firms change prices every ~4 quarters (Nakamura & Steinsson 2008) |
| φ_π = 1.50 | Taylor inflation | Taylor (1993) original specification |
| τ_can = 0.35 | Cantillon extraction | EPI (2019): productivity +70%, compensation +12% from 1979–2018; Bivens & Mishel (2015) decomposition |
| V = 1.80 | Money velocity | Fed data on M2 velocity, smoothed quarterly |
| d₀ = 1.50 | Initial debt/GDP | US household + government debt circa 2020 |
| g = 0.005 | TFP growth | ~2% p.a. trend productivity growth, US BLS data |
| ρ_a = 0.90 | TFP persistence | Standard in RBC/DSGE literature (Kydland & Prescott 1982) |

---

## 21. Glossary

| Term | Definition |
|---|---|
| **AR(1)** | Autoregressive process of order 1: today's value = persistence × yesterday's value + random shock |
| **Blanchard-Kahn Conditions** | Mathematical conditions ensuring a model has a unique, stable solution (all eigenvalues of A < 1) |
| **Calvo Pricing** | Each quarter, only a random fraction (1-θ) of firms can reset prices. The rest are stuck. Named after Guillermo Calvo (1983). |
| **Cantillon Effect** | The distributional consequence of money entering the economy at one point and spreading outward, benefiting early recipients at the expense of later ones |
| **DSGE** | Dynamic Stochastic General Equilibrium — a class of macroeconomic model |
| **Eigenvalue** | A mathematical property of a matrix. In DSGE, eigenvalues < 1 mean the system returns to equilibrium after shocks |
| **Euler Equation** | The optimality condition for consumption smoothing: marginal utility of spending today = discounted marginal utility of spending tomorrow |
| **FEVD** | Forecast Error Variance Decomposition — what fraction of a variable's fluctuations are caused by each type of shock |
| **Frisch Elasticity** | How much labour supply responds to wage changes. Low elasticity = people work roughly the same hours regardless of wages |
| **IRF** | Impulse Response Function — the path of economic variables after a one-time shock |
| **IS Curve** | Investment-Savings curve: the negative relationship between real interest rates and output |
| **Log-linearization** | Approximating non-linear equations as linear by taking percentage deviations from steady state. Makes the math tractable. |
| **NKPC** | New Keynesian Phillips Curve — the relationship between inflation and the output gap, forward-looking |
| **Output Gap** | Actual GDP minus potential GDP. Negative in recessions, positive in booms. |
| **QE** | Quantitative Easing — central bank creates money and buys financial assets from banks |
| **Real Interest Rate** | Nominal rate minus inflation. The true cost of borrowing in purchasing-power terms. |
| **State-Space Form** | Compact matrix representation of a dynamic system: x_{t+1} = Ax_t + Bε_t |
| **Sticky Prices** | The empirical fact that firms do not instantly adjust prices to all cost and demand changes |
| **Taylor Principle** | The requirement that the central bank's inflation response coefficient φ_π > 1, ensuring stability |
| **TFP** | Total Factor Productivity — output growth that cannot be explained by more labour or capital alone; a measure of technology and efficiency |

---

*This wiki page documents the DSGE model in `dsge_aed_model.py`, which is based on the paper "Monetary Emission as Financial Extraction: The Adaptive Emission Doctrine." The New Keynesian core follows Smets & Wouters (2007); the AED extensions are novel contributions of that work.*