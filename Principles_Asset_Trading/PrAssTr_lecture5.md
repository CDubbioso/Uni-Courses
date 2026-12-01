# Principles of Asset Trading — Lecture 5

**Topics:** NPV vs IRR → IRR pitfalls (lend/borrow, multiple IRRs, no IRR, mutually exclusive projects, cash-flow timing) → IRR vs term structure → risk and return (historical data) → measuring risk → portfolio return and variance → diversification → systematic vs unique risk

**Summary:** The NPV rule (invest if $NPV>0$) and the IRR rule (invest if $IRR>$ opportunity cost of capital) agree for a "normal" project, but IRR breaks down when cash flows change sign (it can describe borrowing instead of lending, give several solutions or none), when you must choose between mutually exclusive projects of different size, and when cash flows have different timing. NPV is always the safe rule; IRR can be rescued by working with incremental cash flows. The opportunity cost of capital that IRR is compared with must be the expected return of an investment with the same risk and the same timing. That raises the question of what "risk" is: historically, riskier assets (stocks) earn higher average returns than bonds and bills. Risk is measured by the standard deviation (volatility) of returns. A portfolio's expected return is the weighted average of the assets' expected returns, but its variance depends on all covariances, so combining imperfectly correlated assets lowers risk (diversification). With many assets the unique risk disappears and only the market (systematic) risk, driven by the average covariance, remains.

---

## 1. NPV rule and IRR rule

### 1.1 Intuition
A company with cash can invest it in a real asset (a project) or pay it out to the shareholders, who then invest it in financial assets. Shareholders are better off with the project only if it beats what they could earn themselves in the financial market at the same risk: the **opportunity cost of capital** $r$.

![Cash flows from company to real investment or to shareholders, who invest in financial assets](../Figures/PrAssTr/PrAssTr_lecture5_npv-irr-capital-flow.png)

- Invest in the real asset if $NPV>0$.
- If $NPV<0$, pay the cash out; shareholders invest it at the opportunity cost of capital.

### 1.2 Definition of IRR
The **internal rate of return** is the discount rate at which the NPV of the project equals zero:

$$NPV = c_0 + \frac{c_1}{1+IRR} + \frac{c_2}{(1+IRR)^2} + \dots + \frac{c_n}{(1+IRR)^n} = 0$$

**IRR rule:** accept if $IRR > r$. For a project with one negative cash flow first and positive cash flows after, NPV is a decreasing function of $r$, so $NPV(r)>0 \iff IRR>r$: the two rules agree.

**Worked example.** $c_0=-1000$, $c_1=1500$, $r=10\%$.
- $NPV = -1000 + 1500/1.10 = -1000 + 1363.64 = 363.64 > 0$ → accept.
- $IRR$: $-1000 + 1500/(1+IRR)=0 \Rightarrow 1+IRR = 1.5 \Rightarrow IRR = 50\% > 10\%$ → accept.

> **Exam traps**
> - IRR is a property of the cash flows only; the opportunity cost of capital comes from the market. Don't confuse them.
> - $NPV>0 \iff IRR>r$ only holds for "normal" projects (outflow first, inflows after). The next sections are the exceptions.

---

## 2. IRR pitfalls

### 2.1 Pitfall 1: lending or borrowing?
Two projects with the same IRR:

| Project | $C_0$ | $C_1$ | IRR | NPV at 10% |
|---|---|---|---|---|
| A | −1000 | 1500 | 50% | +363.64 |
| B | +1000 | −1500 | 50% | −363.64 |

A is **lending**: you pay now, receive later, and you want a high rate. B is **borrowing**: you receive now, pay later, and you want a *low* rate. For B the NPV *increases* with $r$, so the rule flips: accept B only if $IRR < r$.

![NPV profiles of project A (decreasing) and B (increasing), crossing zero at 50%](../Figures/PrAssTr/PrAssTr_lecture5_irr-lend-vs-borrow.png)

Check at $r=0$: $NPV_A = -1000+1500 = 500$, $NPV_B = 1000-1500=-500$. Both NPVs are zero at $r=50\%$.

⚠️ The y-axis labels on this chart are off: the horizontal axis (NPV = 0) is labelled −200, and the curves start at ±500 at 0%, not near 300. Read the shape, not the numbers.

> **Exam traps**
> - Same IRR does not mean same decision. Always check whether the NPV curve slopes down (lending) or up (borrowing).
> - At $r=10\%$, B has $IRR=50\%>10\%$ but $NPV<0$: following the naïve IRR rule gives the wrong answer.

### 2.2 Pitfall 2: multiple IRRs
A project with a dismantling cost at the end:

| $C_0$ | $C_1 \dots C_9$ | $C_{10}$ |
|---|---|---|
| −600 | 120 each year | −150 |

The cash flows change sign twice (− → + → −), so the NPV equation can have two roots.

![NPV profile of the dismantling project with two IRRs, near −44% and +11.6%](../Figures/PrAssTr/PrAssTr_lecture5_irr-two-solutions.png)

Recomputed:
- $IRR_1 \approx -44.0\%$ and $IRR_2 \approx 11.56\%$.
- $NPV(0) = -600 + 9\cdot 120 - 150 = 330$.
- $NPV(10\%) = -600 + 120\cdot\frac{1-1.1^{-9}}{0.1} - \frac{150}{1.1^{10}} = -600 + 691.08 - 57.83 = 33.25 > 0$.

So at $r=10\%$ the project is (just) worth doing, but "the IRR" is not defined; you would not know which one to compare with 10%.

**Descartes' rule of signs** **[beyond slides]**: the number of positive roots in $x = 1/(1+IRR)$ is at most the number of sign changes in the cash-flow sequence. Two sign changes → up to two IRRs.

> **Exam traps**
> - A negative IRR (−44%) is still a mathematical root; don't discard it as "impossible" when counting solutions.
> - When there are several IRRs, use NPV.

### 2.3 Pitfall 3: no IRR

| $C_0$ | $C_1$ | $C_2$ |
|---|---|---|
| +1000 | −3000 | +2500 |

With $x = 1/(1+IRR)$: $2500x^2 - 3000x + 1000 = 0$. Discriminant $= 3000^2 - 4\cdot 2500 \cdot 1000 = 9\,000\,000 - 10\,000\,000 = -1\,000\,000 < 0$ → no real root, no IRR.

![NPV profile that stays above zero for every discount rate: no IRR](../Figures/PrAssTr/PrAssTr_lecture5_irr-no-solution.png)

The NPV is positive for every $r$ (its minimum is exactly 100, at $x=0.6$, i.e. $r=66.7\%$; at $r=0$ it is 500). The project is always worth taking, yet the IRR rule says nothing.

> **Exam traps**
> - "No IRR" does not mean "bad project". Here NPV > 0 for every rate.

### 2.4 Pitfall 4: mutually exclusive projects (scale)
Opportunity cost of capital 10%; you can do only one:

| Project | $C_0$ | $C_1$ | IRR | NPV at 10% |
|---|---|---|---|---|
| D | −10 000 | 20 000 | 100% | 8 182 |
| E | −20 000 | 35 000 | 75% | 11 818 |

**Choose E**: it creates more value (higher NPV), even though D has the higher IRR. IRR is a percentage and ignores scale.

**Making IRR give the same answer: incremental cash flows.** Start with the smaller project (D) and ask whether the *extra* investment to go to E is worth it:

| Project | $C_0$ | $C_1$ | IRR | NPV at 10% |
|---|---|---|---|---|
| E − D | −10 000 | 15 000 | 50% | 3 636 |

$IRR_{E-D} = 15000/10000 - 1 = 50\% > 10\%$ → the increment pays → prefer E. Check: $NPV_E - NPV_D = 11818 - 8182 = 3636$ ✓.

> **Exam traps**
> - Always subtract the smaller from the larger investment so the incremental project is a "normal" (lending-type) project. If you do D − E you get a borrowing project and the rule flips.
> - The incremental NPV equals the difference of the NPVs; the incremental IRR is **not** the difference of the IRRs ($100\%-75\% \ne 50\%$).

### 2.5 Pitfall 5: timing of cash flows

| Project | $C_0$ | $C_1$ | $C_2$ | $C_3$ | $C_4$ | $C_5\dots$ | IRR | NPV at 10% |
|---|---|---|---|---|---|---|---|---|
| F | −9 000 | 6 000 | 5 000 | 4 000 | 0 | 0 | 33.3% | 3 592 |
| G | −9 000 | 1 800 | 1 800 | 1 800 | 1 800 | 1 800 forever | 20% | 9 000 |

- G is a perpetuity: $NPV_G = -9000 + 1800/0.10 = 9000$; $IRR_G = 1800/9000 = 20\%$.
- $NPV_F = -9000 + 6000/1.1 + 5000/1.1^2 + 4000/1.1^3 = -9000 + 5454.55 + 4132.23 + 3005.26 = 3592.04$.
- F has the higher IRR but the lower NPV at 10%.

![NPV profiles of F and G crossing at about 15.6%](../Figures/PrAssTr/PrAssTr_lecture5_npv-profiles-f-g.png)

The NPV curves cross where $NPV_F(r) = NPV_G(r)$: at $r \approx 15.6\%$ (both NPVs ≈ 2 516). Below 15.6% G is better, above it F is better. F's IRR (33%) is where F hits zero; G's IRR (20%) is where G hits zero.

**Link to duration.** F pays early (duration at 10% ≈ 1.8 years); G pays far into the future (perpetuity duration $=(1+r)/r = 11$ years). Like a long bond, G's value is much more sensitive to the discount rate, so its NPV curve is much steeper. At low rates long-duration G wins; at high rates its distant cash flows are discounted away and F wins.

> **Exam traps**
> - Ranking by IRR is ranking at the IRR itself, not at your cost of capital. With different timing, the ranking can flip at the crossover rate.
> - The crossover rate is the IRR of the incremental cash flows G − F.

### 2.6 IRR and the term structure
In general each cash flow has its own discount rate (spot rate):

$$NPV = C_0 + \frac{C_1}{1+r_1} + \frac{C_2}{(1+r_2)^2} + \frac{C_3}{(1+r_3)^3} + \frac{C_4}{(1+r_4)^4} + \dots$$

The IRR is a single number, like a yield-to-maturity. If $r_1, r_2, \dots$ differ, there is no single "$r$" to compare it with. The right benchmark is the **expected yield-to-maturity of an investment with**
- a similar risk profile, and
- the same timing of the cash flows.

> **Exam traps**
> - IRR ↔ YTM; opportunity cost of capital ↔ YTM of a comparable traded investment. Comparing an IRR with a single short-term rate when the term structure is not flat can give the wrong decision.

---

## 3. Risk and return

### 3.1 Long-term evidence

| Investment | Avg. annual nominal return | Avg. annual real return | Avg. risk premium (vs bills) |
|---|---|---|---|
| Treasury bills | 4.0% | 1.1% | 0 |
| Government bonds | 5.2% | 2.4% | 1.2% |
| Common stocks | 11.7% | 8.5% | 7.6% |

- **Real return** ≈ nominal return − inflation.
- **Risk premium** = return − T-bill return. Bonds: $5.2-4.0 = 1.2\%$. Stocks: $11.7 - 4.0 = 7.7\%$; the table shows 7.6% (rounding of the underlying data).

Higher risk has historically been rewarded with a higher average return. A "similar risk profile" means: an asset that sits in the same risk class, so its expected return can serve as the opportunity cost of capital.

### 3.2 Measuring risk
A return $r$ is a random variable:

$$\mathbb{E}[r] = \bar r, \qquad \sigma_r = \sqrt{\mathbb{E}\left[(r-\bar r)^2\right]}$$

Historical estimates:

| Investment | $\mathbb{E}[r]$ | $\sigma(r)$ |
|---|---|---|
| Treasury bills | 4.0% | 2.8% |
| Government bonds | 5.2% | 8.1% |
| Common stocks | 11.7% | 19.8% |

Estimators from $N$ observations $r_1,\dots,r_N$:

$$\hat r = \frac{1}{N}\sum_{k=1}^{N} r_k, \qquad \hat\sigma^2 = \frac{1}{N-1}\sum_{k=1}^{N}(r_k - \hat r)^2$$

The $N-1$ (Bessel's correction) makes $\hat\sigma^2$ unbiased, because $\hat r$ is itself estimated from the same data.

**Worked example.** Returns over 4 years: 10%, −5%, 20%, 15%.
- $\hat r = (10 - 5 + 20 + 15)/4 = 10\%$.
- Deviations: $0, -15, 10, 5$ → squares $0, 225, 100, 25$ → sum $350$ (in %²).
- $\hat\sigma^2 = 350/3 = 116.67\ \%^2$ → $\hat\sigma = 10.80\%$.

> **Exam traps**
> - Divide by $N-1$ for the variance, by $N$ for the mean.
> - Volatility is in % (same unit as returns); variance is in %² (or decimals squared: $0.198^2 = 0.0392$).

---

## 4. Portfolio risk

### 4.1 Expected portfolio return
Portfolio of $n$ stocks with random returns $r_i$ and weights $w_i$ ($\sum w_i = 1$), portfolio return $r = \sum w_i r_i$:

$$\mathbb{E}[r] = \mathbb{E}\Big[\sum_{i=1}^n w_i r_i\Big] = \sum_{i=1}^n w_i\,\mathbb{E}[r_i] = \sum_{i=1}^n w_i \bar r_i$$

by linearity of expectation. The expected return is simply the weighted average.

### 4.2 Portfolio variance

$$\mathrm{var}[r] = \sigma^2 = \mathbb{E}\big[(r-\bar r)^2\big] = \mathbb{E}\Big[\Big(\sum_{i} w_i (r_i - \bar r_i)\Big)\Big(\sum_{j} w_j (r_j - \bar r_j)\Big)\Big] = \sum_{i,j=1}^n w_i w_j \sigma_{ij}$$

where $\sigma_{ij} = \mathrm{cov}[r_i, r_j]$ and $\sigma_{ii} = \sigma_i^2$. In matrix form **[beyond slides]**: $\sigma^2 = w^\top \Sigma\, w$.

For two assets:

$$\sigma^2 = w_1^2\sigma_1^2 + w_2^2\sigma_2^2 + 2w_1w_2\sigma_{12}, \qquad \sigma_{12} = \rho_{12}\,\sigma_1\sigma_2$$

The volatility is **not** the weighted average of volatilities. Since $\rho \le 1$, $\sigma \le w_1\sigma_1 + w_2\sigma_2$, with equality only at $\rho = 1$.

### 4.3 Example: AGN, ABN, DSM

![Average returns, volatilities, covariance and correlation matrix of AGN, ABN and DSM](../Figures/PrAssTr/PrAssTr_lecture5_agn-abn-dsm-covariance.png)

| | $\bar r$ | $\sigma$ | cov AGN | cov ABN | cov DSM |
|---|---|---|---|---|---|
| AGN | 7.5% | 27.7% | 0.077 | 0.033 | 0.015 |
| ABN | 5.0% | 26.1% | 0.033 | 0.068 | 0.008 |
| DSM | 2.5% | 21.3% | 0.015 | 0.008 | 0.045 |

Correlations: $\rho_{AGN,ABN} = 0.459$, $\rho_{AGN,DSM} = 0.259$, $\rho_{ABN,DSM} = 0.143$. (Check: $0.277^2 = 0.0767 \approx 0.077$; $0.033/(0.277\cdot 0.261) = 0.456 \approx 0.459$; differences come from rounding the covariances to three decimals.)

**Which scatter plot is ABN against DSM?** Two scatter plots of paired returns:

![Scatter plot (a): round, almost structureless cloud](../Figures/PrAssTr/PrAssTr_lecture5_scatter-plot-a.png)

![Scatter plot (b): cloud tilted upward along the diagonal](../Figures/PrAssTr/PrAssTr_lecture5_scatter-plot-b.png)

Plot (a) is ABN against DSM (see questions section).

**50/50 portfolios** (worked):

*ABN/AGN:*
- $\bar r = 0.5\cdot 7.5\% + 0.5\cdot 5.0\% = 6.25\%$
- $\sigma^2 = 0.25\cdot 0.077 + 0.25\cdot 0.068 + 2\cdot 0.5\cdot 0.5\cdot 0.033 = 0.01925 + 0.01700 + 0.01650 = 0.05275$
- $\sigma = \sqrt{0.05275} = 22.97\% \approx 23.0\%$

*ABN/DSM:*
- $\bar r = 0.5\cdot 5.0\% + 0.5\cdot 2.5\% = 3.75\%$
- $\sigma^2 = 0.25\cdot 0.068 + 0.25\cdot 0.045 + 2\cdot 0.25\cdot 0.008 = 0.01700 + 0.01125 + 0.00400 = 0.03225$
- $\sigma = \sqrt{0.03225} = 17.96\% \approx 18.0\%$

![Results table for the two 50/50 portfolios](../Figures/PrAssTr/PrAssTr_lecture5_5050-portfolios-table.png)

The ABN/DSM portfolio (18.0%) is less risky than *either* stock on its own (26.1% and 21.3%), thanks to the low correlation (0.143). ABN/AGN (23.0%) is below the average of 27.7% and 26.1% but not below the less risky stock, because $\rho = 0.459$ is higher.

![Mean–standard deviation diagram with the three stocks and the two 50/50 portfolios](../Figures/PrAssTr/PrAssTr_lecture5_mean-sd-diagram.png)

> **Exam traps**
> - Don't forget the factor 2 on the cross term (or, equivalently, sum over all ordered pairs $i,j$).
> - The weights enter squared: $0.5^2 = 0.25$.
> - Variances and covariances in the table are in decimals ($0.077 = 0.277^2$); take the square root before reporting volatility in %.

---

## 5. Diversification: systematic vs unique risk

### 5.1 Derivation
Take $n$ stocks with equal variance and equal pairwise covariance, and an equally weighted portfolio ($w_i = 1/n$):

$$\mathrm{var}[r_i] = \sigma^2, \qquad \mathrm{cov}[r_i, r_j] = 0.3\,\sigma^2 \quad (i\neq j)$$

$$\mathrm{var}[r] = \mathbb{E}\Big[\Big(\sum_{i=1}^n \tfrac{1}{n}(r_i - \bar r_i)\Big)^2\Big] = \mathbb{E}\Big[\Big(\sum_{i=1}^n \tfrac{1}{n}(r_i - \bar r_i)\Big)\Big(\sum_{j=1}^n \tfrac{1}{n}(r_j - \bar r_j)\Big)\Big]$$

$$= \frac{1}{n^2}\sum_{i,j}\sigma_{ij} = \frac{1}{n^2}\Big(\sum_{i=j}\sigma^2 + \sum_{i\ne j} 0.3\,\sigma^2\Big) = \frac{1}{n^2}\big(n\sigma^2 + 0.3(n^2-n)\sigma^2\big) = \frac{0.7\,\sigma^2}{n} + 0.3\,\sigma^2$$

There are $n$ diagonal terms and $n^2 - n$ off-diagonal terms.

### 5.2 Interpretation
- The first term, $0.7\sigma^2/n$, is **unique (diversifiable) risk**: it goes to zero as $n\to\infty$.
- The second term, $0.3\sigma^2$, is **systematic (market) risk**: the average covariance. It does not go to zero; you cannot diversify it away.

![Standard deviation falling with the number of securities toward the systematic-risk floor](../Figures/PrAssTr/PrAssTr_lecture5_diversification-curve.png)

**Worked example.** Single-stock volatility $\sigma = 40\%$ ($\sigma^2 = 0.16$):

| $n$ | $\sigma_p = \sigma\sqrt{0.7/n + 0.3}$ |
|---|---|
| 1 | 40.0% |
| 2 | 32.2% |
| 5 | 26.5% |
| 10 | 24.3% |
| 30 | 22.7% |
| 100 | 22.2% |
| ∞ | $40\%\cdot\sqrt{0.3} = 21.9\%$ |

Most of the benefit comes from the first 10–20 stocks.

**General form** **[beyond slides]**: with equal weights, $\sigma_p^2 = \frac{1}{n}\overline{\sigma^2} + \left(1-\frac{1}{n}\right)\overline{\mathrm{cov}}$, so the limit is the average covariance.

> **Exam traps**
> - The limit is in the **variance** ($0.3\sigma^2$); the volatility limit is $\sigma\sqrt{0.3}$, not $0.3\sigma$.
> - Count terms correctly: $n$ variances, $n^2-n$ covariances.
> - Diversification removes unique risk only. The market rewards only risk you cannot diversify away (this leads to CAPM in lecture 6).

---

## Slide errors

- ⚠️ **IRR lend/borrow chart:** the y-axis labels are misplaced. The NPV = 0 axis is labelled "−200", and at 0% the curves are at +500 and −500, not near 300.
- ⚠️ **Selection (2) table:** "1.8000" in G's $C_3$ column is a typo for 1.800 (1 800).
- ⚠️ **Risk table:** stock risk premium is $11.7\% - 4.0\% = 7.7\%$, shown as 7.6% (rounding in the source data).
- ⚠️ **Systematic risk derivation:** the terms are written as $(r_i - \bar r)$; they should be $(r_i - \bar r_i)$ (each stock's own mean), since the stocks are not assumed to have equal means.
- ⚠️ **Selection (1):** "excluding projects" means *mutually exclusive* projects; "than work with" should be "then work with".
- ⚠️ **Systematic risk (2):** "This it the result" → "This is the result".
- ⚠️ **Correlation matrix:** 0.459 / 0.259 / 0.143 don't exactly match the rounded covariances (0.456 / 0.255 / 0.145); rounding only, but use the given correlations if asked.

---

## Key formulas

| Concept | Formula |
|---|---|
| IRR | $\sum_{t=0}^{n} \dfrac{c_t}{(1+IRR)^t} = 0$ |
| NPV with term structure | $NPV = C_0 + \sum_t \dfrac{C_t}{(1+r_t)^t}$ |
| Perpetuity NPV | $NPV = C_0 + C/r$ |
| Incremental project | $C_t^{E-D} = C_t^{E} - C_t^{D}$ |
| Expected return | $\mathbb{E}[r] = \bar r$ |
| Volatility | $\sigma_r = \sqrt{\mathbb{E}[(r-\bar r)^2]}$ |
| Sample mean | $\hat r = \frac{1}{N}\sum_{k=1}^N r_k$ |
| Sample variance | $\hat\sigma^2 = \frac{1}{N-1}\sum_{k=1}^N (r_k - \hat r)^2$ |
| Portfolio return | $\bar r_p = \sum_i w_i \bar r_i$ |
| Portfolio variance | $\sigma_p^2 = \sum_{i,j} w_i w_j \sigma_{ij}$ |
| Two assets | $\sigma_p^2 = w_1^2\sigma_1^2 + w_2^2\sigma_2^2 + 2w_1w_2\rho_{12}\sigma_1\sigma_2$ |
| Correlation | $\rho_{ij} = \sigma_{ij}/(\sigma_i\sigma_j)$ |
| Equal-weight, equal-cov | $\sigma_p^2 = \dfrac{0.7\sigma^2}{n} + 0.3\sigma^2 \;\to\; 0.3\sigma^2$ |

---

## Links to earlier lectures

- **Intro / lecture 1:** NPV and the opportunity cost of capital are the starting point; IRR is the rate that sets that same NPV to zero.
- **Lecture 2 (bonds):** IRR is the project analogue of a bond's yield-to-maturity; the F vs G timing problem is the duration/volatility idea: long-duration cash flows are more sensitive to the discount rate.
- **Lecture 3 (term structure):** with different spot rates $r_1, r_2, \dots$ a single IRR cannot be compared with one rate; compare with the YTM of an investment with the same timing.
- **Lecture 4 (equity valuation):** $r = DIV_1/P_0 + g$ gave the required return on equity; this lecture starts explaining *where* that required return comes from: risk. The perpetuity project G is the same $C/r$ logic as $P_0 = DIV_1/(r-g)$ with $g=0$.

---

## Open questions

1. For a project with two IRRs (dismantling example), is the **modified IRR** (MIRR) part of this course, or should we always fall back on NPV?
2. Are the AGN/ABN/DSM statistics based on daily, weekly or monthly returns, and are the covariances annualised? The scatter plots show returns of a few percent, while the volatilities are ~20–28% a year.
3. In the systematic-risk derivation, should we be able to redo it for a general covariance $\rho\sigma^2$ instead of $0.3\sigma^2$ (limit $\rho\sigma^2$)?
4. For the historical table: are the averages arithmetic or geometric? This changes the risk premium and the real-return figures.
5. In the incremental-IRR method, what if the incremental cash flows themselves change sign more than once?

---

## Questions from the lecture

**Q1. Two mutually exclusive projects D and E at 10%: which would you choose?**
**E.** Its NPV (11 818) is higher than D's (8 182), so it adds more value. D's higher IRR (100% vs 75%) only reflects a higher return on a smaller investment. The incremental project E − D (−10 000 now, +15 000 next year) has IRR 50% > 10% and NPV 3 636 > 0, so the extra investment is worth it.

**Q2. F has a higher IRR but a smaller NPV than G. Can you link this to duration?**
Yes. F's cash flows come early (duration ≈ 1.8 years at 10%); G is a perpetuity with duration $(1+r)/r = 11$ years. As with bonds, a higher duration means the value is more sensitive to the discount rate, so G's NPV curve is steep and F's is flat. At a low rate (10%) the many distant payments of G are worth a lot (NPV 9 000), but G's value falls fast as $r$ rises and reaches zero at 20%. F's flat curve reaches zero only at 33%. The curves cross at 15.6%; above that, F is preferred.

**Q3. What is the concept to which you should compare IRR?**
The **expected yield-to-maturity of an investment with a similar risk profile and the same timing of cash flows**. IRR is a single yield-like number, so it must be compared with a yield on a comparable investment, not with one spot rate when the term structure is not flat.

**Q4. Why is the return on Treasury bills the lowest?**
Bills are the least risky asset: short maturity (little interest-rate risk), issued by the government (practically no default risk), and their nominal return is known in advance. Investors need no compensation for risk, so bills earn roughly the risk-free rate (only inflation makes their real return uncertain; the real return was just 1.1%).

**Q5. Why is the risk premium of interest?**
It is the extra return investors demand for bearing risk. It lets us build the opportunity cost of capital for a risky investment: $r = r_f + \text{risk premium}$. For example, with today's bill rate plus the historical equity premium of ~7.6% you get an estimate of the expected return on the stock market, which you can use to discount equity-like cash flows.

**Q6. What happens to the volatility of a portfolio?**
Unlike the expected return, it is **not** the weighted average of the individual volatilities. It depends on all covariances: $\sigma_p^2 = \sum_{i,j} w_iw_j\sigma_{ij}$. Because correlations are below 1, the portfolio volatility is lower than the weighted average of the volatilities. This is diversification.

**Q7. Which scatter plot is ABN against DSM?**
**Plot (a)**, the round, structureless cloud. ABN and DSM have the lowest correlation (0.143), so their returns barely move together. Plot (b) shows a clear upward tilt, which fits the higher correlation of ABN with AGN (0.459).

**Q8. What happens in this step of the derivation, and why?** (from writing the square to $\frac{1}{n^2}\sum_{i,j}\sigma_{ij}$)
The square of a sum is written as the product of two sums with different indices $i$ and $j$. Multiplying out gives a double sum of terms $\frac{1}{n^2}(r_i-\bar r_i)(r_j-\bar r_j)$. By linearity, the expectation can be moved inside the sum, and $\mathbb{E}[(r_i-\bar r_i)(r_j-\bar r_j)] = \sigma_{ij}$ by definition of covariance. This is why the portfolio variance involves *all* covariances, not just the variances. Then the $n$ terms with $i=j$ equal $\sigma^2$ and the $n^2-n$ terms with $i\ne j$ equal $0.3\sigma^2$.
