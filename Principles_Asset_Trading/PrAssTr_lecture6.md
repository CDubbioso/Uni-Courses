# Principles of Asset Trading — Lecture 6

**Topics:** mean–standard deviation diagram → two-asset portfolio curves and correlation → feasible set with three or more assets → minimal variance set, minimum variance point, efficient frontier → short selling → the Markowitz problem (with and without short selling) → risk-free asset and the One-Fund Theorem → Sharpe ratio → CAPM: assumptions, market portfolio, capitalization weights, Capital Market Line, beta

**Summary:** Every portfolio is a point (σ, $\bar r$) in the mean–standard deviation diagram. Mixing two assets traces a curve that bends to the left of the straight line between them whenever $\rho<1$; with more assets the reachable points form a left-convex feasible set. Rational investors are risk averse (minimum risk for a given return) and greedy (maximum return for a given risk), so they only hold portfolios on the upper-left edge: the efficient frontier, which starts at the minimum variance point. Finding a point on that edge is the Markowitz problem: minimise $\frac12\sum w_iw_j\sigma_{ij}$ subject to a target return and weights summing to one, with $w_i\ge 0$ if short selling is not allowed. Adding a risk-free asset turns the frontier into a straight line from $(0, r_f)$ tangent to the risky set at fund $F$; every efficient portfolio is a mix of the risk-free asset and $F$ (One-Fund Theorem), and the slope of the line is the Sharpe ratio. If everybody optimises this way with the same beliefs, everybody holds the same $F$, so $F$ must be the market portfolio $M$ with capitalization weights. That gives the Capital Market Line for efficient portfolios and the CAPM for every single asset: $\bar r_i - r_f = \beta_i(\bar r_M - r_f)$ with $\beta_i = \sigma_{iM}/\sigma_M^2$.

---

## 1. The Markowitz model

### 1.1 Two assets: the portfolio curve
Recall the AGN/ABN/DSM example from lecture 5: the stocks and the two 50/50 portfolios as points in the mean–standard deviation diagram. If you vary the weights continuously instead of only 50/50, each pair traces a curve.

![Curves of all ABN/AGN (green) and ABN/DSM (red) combinations, through the 50/50 points](../Figures/PrAssTr/PrAssTr_lecture6_two-asset-curves.png)

For two assets with weight $w$ in asset 1:

$$\bar r(w) = w\bar r_1 + (1-w)\bar r_2, \qquad \sigma^2(w) = w^2\sigma_1^2 + (1-w)^2\sigma_2^2 + 2w(1-w)\rho\,\sigma_1\sigma_2$$

The return is linear in $w$; the variance is quadratic, so the curve bends.

**Worked example (ABN/DSM),** with $\sigma_{ABN}^2 = 0.068$, $\sigma_{DSM}^2 = 0.045$, $\sigma_{12} = 0.008$:

| $w_{ABN}$ | $\bar r$ | $\sigma$ |
|---|---|---|
| 0 | 2.50% | 21.2% |
| 0.25 | 3.13% | 18.0% |
| 0.50 | 3.75% | 18.0% |
| 0.75 | 4.38% | 21.0% |
| 1 | 5.00% | 26.1% |

(DSM shows 21.2% here because $\sqrt{0.045} = 21.2\%$; the table's 21.3% uses the unrounded variance.)

**Minimum-variance mix of two assets** **[beyond slides]**: set $d\sigma^2/dw = 0$:

$$w_1^{*} = \frac{\sigma_2^2 - \sigma_{12}}{\sigma_1^2 + \sigma_2^2 - 2\sigma_{12}}$$

ABN/DSM: $w_{ABN}^* = (0.045 - 0.008)/(0.068 + 0.045 - 0.016) = 0.037/0.097 = 0.381$. Then $\bar r = 0.381\cdot 5\% + 0.619\cdot 2.5\% = 3.45\%$, $\sigma^2 = 0.0309$, $\sigma = 17.6\%$: lower than either stock.

### 1.2 The role of correlation

![Two-asset curve between the extremes ρ = 1 (straight line) and ρ = −1 (two lines meeting at σ = 0)](../Figures/PrAssTr/PrAssTr_lecture6_two-asset-correlation.png)

- $\rho = 1$: $\sigma = w\sigma_1 + (1-w)\sigma_2$ → **straight line** between A and B. No diversification.
- $\rho = -1$: $\sigma = |w\sigma_1 - (1-w)\sigma_2|$ → two straight lines that meet on the vertical axis: a **risk-free** combination exists.
- $-1 < \rho < 1$: a curve between these extremes, bulging to the left. The lower $\rho$, the bigger the bulge.

**Worked example ($\rho=-1$).** $\bar r_A = 12\%$, $\sigma_A = 30\%$; $\bar r_B = 6\%$, $\sigma_B = 20\%$. Zero risk if $w\sigma_A = (1-w)\sigma_B$: $w = \sigma_B/(\sigma_A+\sigma_B) = 20/50 = 0.4$. Return: $0.4\cdot 12\% + 0.6\cdot 6\% = 8.4\%$, risk-free.

> **Exam traps**
> - The curve is a hyperbola in (σ, $\bar r$), not a parabola; it is a parabola in (σ², $\bar r$).
> - With $\rho = -1$ the risk-free mix has weights inversely proportional to the volatilities: the more volatile asset gets the *smaller* weight.

### 1.3 Three assets and the feasible set
With a third asset C you can combine C with every A/B combination, and each of those pairs again traces a curve.

![Curves from stock C to each point on the A–B curve](../Figures/PrAssTr/PrAssTr_lecture6_three-assets.png)

Filling in all of them gives an area, the **feasible set**: all (σ, $\bar r$) points you can reach.

![Feasible set of three imperfectly correlated assets without short selling](../Figures/PrAssTr/PrAssTr_lecture6_feasible-set.png)

Without short selling it is a bounded, **left-convex** region: any line between two points on the left border stays inside (or to the left of) the region, because combining two portfolios never adds risk beyond the straight line ($\rho\le 1$).

For the AGN/ABN/DSM example, random weight combinations fill in the area to the left of the three stocks:

![Random three-stock portfolios of AGN, ABN and DSM in the mean–standard deviation diagram](../Figures/PrAssTr/PrAssTr_lecture6_example-feasible-set.png)

⚠️ In this chart the AGN dot appears at σ ≈ 0.25 and $\bar r$ ≈ 7.3%; from the data it should be at (0.277, 0.075).

### 1.4 Minimal variance set, minimum variance point, efficient frontier
- **Minimal variance set:** the left border of the feasible set. For every return, pick the portfolio with the smallest variance.

![For each return level, the portfolio furthest to the left lies on the minimal variance set](../Figures/PrAssTr/PrAssTr_lecture6_minimum-variance-set.png)

- **Risk aversion:** for a given return, investors choose the smallest risk → only the left border is interesting.

![Left border of the feasible set highlighted](../Figures/PrAssTr/PrAssTr_lecture6_risk-averse-border.png)

- **Greed:** for a given risk, investors want the highest return → drop the lower half of the border. What is left, from the **minimum variance point** upward, is the **efficient frontier**.

![Efficient frontier starting at the minimum variance point](../Figures/PrAssTr/PrAssTr_lecture6_efficient-frontier.png)

**Worked example [beyond slides]:** the global minimum variance portfolio of AGN/ABN/DSM, $w = \Sigma^{-1}\mathbf 1 / (\mathbf 1^\top\Sigma^{-1}\mathbf 1)$, is (14.8%, 29.7%, 55.4%), with $\bar r = 3.98\%$ and $\sigma = 17.2\%$. All weights are positive, so it is the same with or without short selling.

> **Exam traps**
> - Minimal variance set ≠ efficient frontier: the lower half of the left border is inefficient (same risk, lower return than the upper half).
> - The minimum variance point belongs to both.

### 1.5 Short selling
Short selling allows negative weights (sell borrowed shares and invest the proceeds in other assets).

![Feasible set with short selling (light, unbounded) around the set without short selling (dark)](../Figures/PrAssTr/PrAssTr_lecture6_short-selling-feasible-set.png)

- The feasible set gets **larger** and becomes unbounded to the right (you can lever up indefinitely).
- The minimal variance set becomes the full hyperbola, extending above the highest-return and below the lowest-return asset.
- The efficient frontier lies (weakly) to the left of the one without short selling: more choice can only lower the minimum risk for a given return.

> **Exam traps**
> - Short selling never *increases* the minimum variance for a given return; at best it leaves it unchanged (when the optimal weights are already all ≥ 0).

---

## 2. The Markowitz problem

### 2.1 Formulation

$$\begin{aligned}
\text{minimize} \quad & \tfrac12 \sum_{i,j=1}^n w_i w_j \sigma_{ij} \\
\text{subject to} \quad & \sum_{i=1}^n w_i \bar r_i = \bar r \\
& \sum_{i=1}^n w_i = 1
\end{aligned}$$

- The objective is half the portfolio variance; minimising variance is equivalent to minimising σ (σ is an increasing function of σ²), and the ½ only simplifies the derivative.
- The **(co)variance structure** enters through $\sigma_{ij}$ in the objective.
- The constraints: target return $\bar r$, and the weights are relative weights summing to 1.
- **Short selling** is allowed by default here: nothing stops $w_i < 0$.

Solving for every $\bar r$ traces the whole minimal variance set.

**Analytical solution with short selling [beyond slides]** (Lagrange): with $A = \mathbf 1^\top\Sigma^{-1}\mathbf 1$, $B = \mathbf 1^\top\Sigma^{-1}\bar r$, $C = \bar r^\top\Sigma^{-1}\bar r$, $D = AC - B^2$:

$$\sigma^2_{\min}(\bar r) = \frac{A\bar r^2 - 2B\bar r + C}{D}$$

For AGN/ABN/DSM: $A = 33.84$, $B = 1.349$, $C = 0.0813$, $D = 0.932$; at $\bar r = 3\%$: $\sigma^2 = 0.03307$, $\sigma = 18.2\%$ ✓.

### 2.2 Example: target return 3%

![Target return 3% in the AGN/ABN/DSM diagram: the leftmost portfolio at that height](../Figures/PrAssTr/PrAssTr_lecture6_example-3pct-target.png)

**With short selling** (Excel Solver, "Make unconstrained variables non-negative" **unchecked**):

![Solver solution with short selling: negative AGN weight, volatility 18.2%](../Figures/PrAssTr/PrAssTr_lecture6_solver-short-selling.png)

| $w_{AGN}$ | $w_{ABN}$ | $w_{DSM}$ | $\sigma^2$ | σ | $\bar r$ |
|---|---|---|---|---|---|
| −0.064 | 0.329 | 0.736 | 0.0333 | 18.2% | 3.0% |

Check: weights sum to $-0.064 + 0.329 + 0.736 = 1.000$; return $-0.064\cdot 7.5 + 0.329\cdot 5.0 + 0.736\cdot 2.5 = -0.48 + 1.64 + 1.84 = 3.0\%$ ✓.

Why short AGN? To get a low return of 3% with low risk you want mainly DSM, but DSM alone has 21.3% risk. Adding ABN diversifies (low correlation 0.143) but raises the return; shorting a little AGN pulls the return back down to 3%, and because AGN is positively correlated with both, the short also hedges part of their risk.

**Without short selling:** add $w_i \ge 0$, $i=1,\dots,n$.

$$\begin{aligned}
\text{minimize} \quad & \tfrac12 \sum_{i,j} w_i w_j \sigma_{ij} \\
\text{subject to} \quad & \sum_i w_i \bar r_i = \bar r, \quad \sum_i w_i = 1, \quad w_i \ge 0
\end{aligned}$$

![Solver solution without short selling: AGN weight 0, volatility 18.5%](../Figures/PrAssTr/PrAssTr_lecture6_solver-no-short-selling.png)

| $w_{AGN}$ | $w_{ABN}$ | $w_{DSM}$ | $\sigma^2$ | σ | $\bar r$ |
|---|---|---|---|---|---|
| 0 | 0.2 | 0.8 | 0.0344 | 18.5% | 3.0% |

Check: return $0.2\cdot 5 + 0.8\cdot 2.5 = 3.0\%$. Variance with the rounded covariances: $0.04\cdot 0.068 + 0.64\cdot 0.045 + 2\cdot 0.16\cdot 0.008 = 0.00272 + 0.02880 + 0.00256 = 0.03408$ → σ = 18.46%. The spreadsheet's 0.03436 / 18.5% uses unrounded inputs; same conclusion. The constraint binds ($w_{AGN} = 0$) and the risk is slightly higher than with short selling (18.5% vs 18.2%).

> **Exam traps**
> - Adding a constraint can never lower the minimum: σ without short selling ≥ σ with short selling.
> - With $w_{AGN}=0$ forced, only ABN and DSM remain, and the 3% target fixes the weights completely ($5w + 2.5(1-w) = 3 \Rightarrow w = 0.2$): no optimisation freedom left.
> - In Solver, short selling is controlled by the "non-negative" checkbox: a classic practical question.

---

## 3. The One-Fund Theorem

### 3.1 Adding a risk-free asset
A risk-free asset (savings account) has zero variance, zero covariance with everything, and return $r_f$. Put a fraction $\alpha$ in it and $1-\alpha$ in a risky portfolio with $(\sigma, \bar r)$:

$$\text{mean} = \alpha r_f + (1-\alpha)\bar r, \qquad \text{standard deviation} = (1-\alpha)\sigma$$

(The variance is $(1-\alpha)^2\sigma^2$ because the risk-free asset adds no variance or covariance.) Both are linear in α, so the combinations form a **straight line** from $(0, r_f)$ to the risky portfolio. $\alpha>0$ is saving (lending); $\alpha<0$ is borrowing to invest more than 100% in the risky portfolio.

![Triangular feasible set: lines from the risk-free point, saving (green) and borrowing (red)](../Figures/PrAssTr/PrAssTr_lecture6_triangular-feasible-set.png)

The feasible set becomes **triangular** (a cone from $(0, r_f)$). The picture assumes you are always long the risky portfolio; shorting it and depositing the proceeds is not drawn.

### 3.2 The new efficient frontier and fund F
The efficient frontier is now the line from $(0, r_f)$ with the **largest slope** that still touches the feasible set: it is tangent to the risky set at fund $F$.

![Efficient frontier: line from the risk-free rate tangent to the risky set at F](../Figures/PrAssTr/PrAssTr_lecture6_tangency-line.png)

**One-Fund Theorem.** There exists one fund $F$ such that every efficient portfolio can be duplicated by a combination of the risk-free asset and $F$.

![Slope of the line = Sharpe ratio](../Figures/PrAssTr/PrAssTr_lecture6_sharpe-ratio.png)

The slope is the extra return an investor gets per extra unit of risk, the **Sharpe ratio**:

$$S = \frac{\bar r_F - r_f}{\sigma_F}$$

$F$ solves:

$$\text{maximize} \quad \frac{\bar r(w_1,\dots,w_n) - r_f}{\sigma(w_1,\dots,w_n)} \qquad \text{subject to} \quad \sum_{i=1}^n w_i = 1$$

With short selling there is a closed form **[beyond slides]**: $w_F \propto \Sigma^{-1}(\bar r - r_f\mathbf 1)$, normalised to sum to 1.

![Example with r_f = 4%: tangency to the frontier with (red) and without (blue) short selling](../Figures/PrAssTr/PrAssTr_lecture6_one-fund-example.png)

This example (F ≈ 16% risk, 8% return) uses a different data set than AGN/ABN/DSM; see the note below.

**Worked example (AGN/ABN/DSM, short selling allowed, $r_f = 2\%$).** **[beyond slides — own numbers]**
- $\Sigma^{-1}(\bar r - r_f) $ normalised → $w_F = (1.025,\ 0.184,\ -0.209)$ for (AGN, ABN, DSM).
- $\bar r_F = 8.09\%$, $\sigma_F = 30.1\%$, Sharpe ratio $= (8.09 - 2)/30.1 = 0.202$.
- An investor who wants only 18.1% risk puts 60% in F and 40% in the savings account: $\bar r = 0.4\cdot 2\% + 0.6\cdot 8.09\% = 5.65\%$, $\sigma = 0.6\cdot 30.1\% = 18.1\%$. Compare: the ABN/DSM 50/50 portfolio had 18.0% risk for only 3.75%.
- An aggressive investor borrows 50% ($\alpha = -0.5$): $\bar r = -0.5\cdot 2\% + 1.5\cdot 8.09\% = 11.13\%$, $\sigma = 1.5\cdot 30.1\% = 45.1\%$.

Why not $r_f = 4\%$ with this data? The minimum variance portfolio returns only 3.98% < 4%, so the risk-free asset beats the bottom of the risky set and no tangency on the upper frontier exists (the formula gives nonsense weights of about −116, 15 and 102). A tangency portfolio requires $r_f$ below the return of the minimum variance point.

> **Exam traps**
> - Standard deviation of the mix is $(1-\alpha)\sigma$, not $\sqrt{\alpha^2\cdot 0 + (1-\alpha)^2\sigma^2}$ with extra terms: the risk-free asset has no covariance.
> - The choice of $F$ does **not** depend on the investor's risk preference; only the split α between $r_f$ and $F$ does. That is the "separation" in the One-Fund Theorem.
> - Maximising the Sharpe ratio finds F; minimising variance finds the minimum variance point. Different problems, different portfolios.

---

## 4. The Capital Asset Pricing Model (CAPM)

### 4.1 Two questions, one model
Investment theory asks: *What is the best way to invest?* (Markowitz) and *What is the correct price of an asset?* (CAPM). CAPM prices assets consistently with the Markowitz model.

**Assumptions:**
- Everybody is a mean–variance optimiser.
- Everybody agrees on the probability structure (same expected returns, same covariance matrix).
- No transaction costs; unlimited borrowing and saving at the same risk-free rate.

### 4.2 Everybody holds the market portfolio
Under these assumptions everybody draws the same diagram and finds the same $F$. Each investor only chooses how to split wealth between $r_f$ and $F$ (One-Fund Theorem). Since everybody holds risky assets only through $F$, $F$ must contain every asset in the market in proportion to its value: $F$ = the **market portfolio** $M$.

The weights are **capitalization weights**: the share of the total market value represented by each asset.

$$w_i = \frac{\text{shares outstanding}_i \cdot \text{price}_i}{\sum_j \text{shares outstanding}_j \cdot \text{price}_j}$$

![Market capitalizations and weights of AGN, ABN and DSM](../Figures/PrAssTr/PrAssTr_lecture6_capitalization-weights.png)

| | Shares outstanding | Price | Market cap | Weight |
|---|---|---|---|---|
| AGN | 1 570 000 000 | €6.30 | €9 891 000 000 | 19.5% |
| ABN | 833 000 000 | €24.50 | €20 408 500 000 | 40.2% |
| DSM | 273 000 000 | €75.00 | €20 475 000 000 | 40.3% |
| Total | | | €50 774 500 000 | 100% |

Check: $9.891/50.7745 = 19.48\%$, $20.4085/50.7745 = 40.19\%$, $20.475/50.7745 = 40.33\%$ ✓.

Why must $F = M$? A **balancing (equilibrium) argument**: if a stock were in less demand than its supply, its price would fall and its expected return rise until investors want to hold exactly the outstanding shares. Everybody rebalances when prices change, until demand equals supply.

### 4.3 Capital Market Line (CML)
Replace $F$ by $M$: the efficient frontier becomes the **Capital Market Line**.

![Capital Market Line through the risk-free rate and the market portfolio M, with the price of risk](../Figures/PrAssTr/PrAssTr_lecture6_capital-market-line.png)

$$\bar r = r_f + \frac{\bar r_M - r_f}{\sigma_M}\,\sigma$$

The slope $(\bar r_M - r_f)/\sigma_M$ is the **price of risk**: the market's Sharpe ratio. The CML applies only to **efficient** portfolios (combinations of $r_f$ and $M$).

**Worked example.** $r_f = 4\%$, $\bar r_M = 10\%$, $\sigma_M = 20\%$. Price of risk $= (10-4)/20 = 0.30$. An efficient portfolio with $\sigma = 15\%$: $\bar r = 4\% + 0.30\cdot 15\% = 8.5\%$ (it is 75% in M, 25% in the savings account).

### 4.4 CAPM for individual assets

$$\bar r_i - r_f = \beta_i(\bar r_M - r_f), \qquad \beta_i = \frac{\sigma_{iM}}{\sigma_M^2}$$

- The expected **excess return** of asset $i$ is proportional to the expected **excess return** of the market; the proportionality factor is $\beta_i$.
- $\beta_i$ is the covariance of the asset with the market, normalised by the market variance. So the excess return is proportional to the covariance with the market: only the risk you **cannot** diversify away (lecture 5) is rewarded.
- $\beta_M = 1$; a risk-free asset has $\beta = 0$; the cap-weighted average beta is 1.

**Worked example.** $r_f = 4\%$, $\bar r_M = 10\%$, $\beta_i = 1.2$: $\bar r_i = 4\% + 1.2\cdot(10\% - 4\%) = 11.2\%$.

**Worked example with the course data [beyond slides — own numbers].**
- Market portfolio with cap weights (19.5%, 40.2%, 40.3%): $\bar r_M = 4.48\%$, $\sigma_M^2 = 0.03134$, $\sigma_M = 17.7\%$.
- $\sigma_{iM} = (\Sigma w_M)_i$ → betas: AGN 1.09, ABN 1.18, DSM 0.77 (cap-weighted average = 1.00 ✓).
- CAPM-implied returns at $r_f = 4\%$: AGN 4.52%, ABN 4.57%, DSM 4.37%, far from the sample averages 7.5%, 5.0%, 2.5%. The cap-weighted portfolio is not the tangency portfolio of these estimates: real prices and three historical averages don't satisfy CAPM's "everyone agrees" equilibrium.
- Conversely, with $r_f = 2\%$ and the tangency portfolio $F$ from section 3.2 as "market": betas 0.904, 0.493, 0.082 and $\bar r_i = 2\% + \beta_i(8.09\% - 2\%)$ gives exactly 7.5%, 5.0%, 2.5%. The CAPM equation holds exactly for the tangency portfolio; CAPM's claim is that this portfolio is the market.

> **Exam traps**
> - CML: σ on the x-axis, only for efficient portfolios. CAPM / Security Market Line **[beyond slides: name]**: β on the x-axis, valid for **every** asset.
> - $\beta_i = \sigma_{iM}/\sigma_M^2$, not $\sigma_{iM}/\sigma_M$ and not $\sigma_i/\sigma_M$. Equivalently $\beta_i = \rho_{iM}\sigma_i/\sigma_M$.
> - A stock can have a high σ but a low β (much diversifiable risk): it then gets a low expected return.
> - Use the market's **excess** return $(\bar r_M - r_f)$, not $\bar r_M$.

---

## Slide errors

- ⚠️ **CAPM (5):** "the expected excess-return of asset $i$ is proportional with the expected average return of the market" should be "with the expected **excess** return of the market, $\bar r_M - r_f$", as the formula (and its blue underline) shows.
- ⚠️ **Markowitz (7) / Problem (2) chart:** the AGN dot is plotted at σ ≈ 0.25 and ≈ 7.3%; from the data it should be at (0.277, 0.075).
- ⚠️ **One-Fund (5) example:** F at ≈ (16%, 8%) and the frontier vertex at ≈ 15% risk do not come from the AGN/ABN/DSM data (their maximum return is 7.5% and the minimum risk is 17.2%). With that data and $r_f = 4\%$ no tangency exists, because the minimum variance return (3.98%) is below $r_f$.
- ⚠️ **Markowitz Problem (5):** variance shown as 0.03436; with the rounded table covariances it is 0.03408 (σ 18.46%). Rounding only; 18.5% is correct.
- ⚠️ **One-Fund (3):** "efficient fronties" → "frontier"; axis labels in Dutch ("gemiddelde rate of return", "standaard deviatie" = average rate of return, standard deviation).
- ⚠️ **One-Fund (6):** "maximaliseer" = maximize.
- ⚠️ **CAPM (3):** "balaning argument" → "balancing argument".
- ⚠️ **Markowitz (9):** "for a give rate of return" → "given".

---

## Key formulas

| Concept | Formula |
|---|---|
| Two-asset return | $\bar r = w\bar r_1 + (1-w)\bar r_2$ |
| Two-asset variance | $\sigma^2 = w^2\sigma_1^2 + (1-w)^2\sigma_2^2 + 2w(1-w)\rho\sigma_1\sigma_2$ |
| Two-asset min variance [beyond slides] | $w_1^* = \dfrac{\sigma_2^2 - \sigma_{12}}{\sigma_1^2 + \sigma_2^2 - 2\sigma_{12}}$ |
| Markowitz problem | $\min \tfrac12\sum_{i,j} w_iw_j\sigma_{ij}$ s.t. $\sum w_i\bar r_i = \bar r$, $\sum w_i = 1$ (and $w_i\ge 0$ without short selling) |
| Mix with risk-free asset | mean $= \alpha r_f + (1-\alpha)\bar r$, std $= (1-\alpha)\sigma$ |
| Sharpe ratio | $S = (\bar r_F - r_f)/\sigma_F$ |
| Fund F | $\max \dfrac{\bar r(w) - r_f}{\sigma(w)}$ s.t. $\sum w_i = 1$ |
| Tangency, short selling [beyond slides] | $w_F \propto \Sigma^{-1}(\bar r - r_f\mathbf 1)$ |
| Capitalization weight | $w_i = \dfrac{N_i P_i}{\sum_j N_j P_j}$ |
| Capital Market Line | $\bar r = r_f + \dfrac{\bar r_M - r_f}{\sigma_M}\sigma$ |
| CAPM | $\bar r_i - r_f = \beta_i(\bar r_M - r_f)$ |
| Beta | $\beta_i = \sigma_{iM}/\sigma_M^2$ |

---

## Links to earlier lectures

- **Lecture 5:** portfolio return $\sum w_i\bar r_i$ and variance $\sum w_iw_j\sigma_{ij}$ are the building blocks of every curve and the Markowitz objective. The AGN/ABN/DSM data and the 50/50 portfolios are reused. The systematic/unique risk split explains why CAPM rewards β (covariance with the market) and not σ.
- **Lecture 5 (IRR):** the opportunity cost of capital should be the expected return of an investment with similar risk; CAPM now gives that number: $r_f + \beta(\bar r_M - r_f)$.
- **Lecture 4 (equity valuation):** the discount rate $r$ in $P_0 = DIV_1/(r-g)$ can now be estimated with CAPM.
- **Lectures 2–3 (bonds, term structure):** $r_f$ is the (short) government rate; the risk-free asset here plays the role of the zero-risk bond.
- **Intro:** the NPV rule needs a risk-adjusted discount rate; this lecture is the theory behind it.

---

## Open questions

1. The One-Fund example with $r_f = 4\%$: which data set is behind it, and will the exam use the AGN/ABN/DSM data with an $r_f$ below the minimum variance return?
2. Do we need the closed-form solutions (Lagrange multipliers, $w_F \propto \Sigma^{-1}(\bar r - r_f\mathbf 1)$), or only the formulation and Solver?
3. CAPM assumes lending and borrowing at the same $r_f$. Will we discuss what happens with a higher borrowing rate (a kinked frontier)?
4. Is the Security Market Line (expected return against β) part of the course, or only the CML and the CAPM equation?
5. How should β be estimated in practice: regression of stock returns on index returns, and over which period/frequency?

---

## Questions from the lecture

**Q1. Which points in the diagram are feasible if you make all kinds of divisions between ABN and AGN, or ABN and DSM?**
All points on two curves: one from ABN to AGN through the 50/50 point ABN/AGN, and one from ABN to DSM through ABN/DSM. Because the correlations are below 1, both curves bend to the left of the straight lines between the stocks. The ABN/DSM curve bends more (ρ = 0.143 vs 0.459) and reaches a minimum risk of about 17.6% at 38% ABN, lower than either stock.

**Q2. What happens if we allow for a 3rd asset in the portfolio?**
C can be combined with every A/B combination, and each such pair traces its own curve. Together these curves fill an **area** instead of a line: the feasible set. Its left border lies further left than the A–B curve alone, so the minimum achievable risk for a given return falls: more assets, more diversification.

**Q3. What happens in case you allow for short selling?**
Weights may be negative, so the feasible set gets bigger and becomes unbounded (to the right, you can lever up without limit). The left border becomes the full minimal-variance hyperbola, extending above the highest and below the lowest expected return. The efficient frontier moves (weakly) to the left: for each return, the minimum risk is the same or lower.

**Q4. Where is the (co)variance structure of the stocks taken into account in the Markowitz problem?**
In the objective function: $\frac12\sum_{i,j} w_iw_j\sigma_{ij}$ is half the portfolio variance and contains every variance ($i=j$) and covariance ($i\ne j$). The constraints only use expected returns and the budget condition.

**Q5. How about short selling in the Markowitz problem?**
The basic formulation does not forbid it: weights can be negative, as in the 3% example (AGN −6.4%, σ = 18.2%). To exclude short selling, add $w_i \ge 0$ for all $i$ (in Solver: tick "Make unconstrained variables non-negative"). The solution then becomes (0, 0.2, 0.8) with σ = 18.5%: slightly riskier, because a constraint can never improve the optimum.
