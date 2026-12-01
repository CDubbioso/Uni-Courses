# Principles of Asset Trading — Lecture 2

**Topics:** simple, compound and continuous interest → nominal vs effective return → bond pricing → yield to maturity → US bonds → duration and volatility → convexity

---

## 1. Interest conventions

### 1.1 Simple interest

**Intuition:** every period you earn interest on the _original_ amount only, so the balance grows linearly.

$$A_n = (1 + n \cdot r) \cdot A_0 = A_{n-1} + r \cdot A_0$$

_Example:_ €1,000 at 4% earns €40 every period. After 4 periods the interest is $4 \cdot 40 = €160$, so the balance is €1,160.

![Simple interest: the same €40 every period](../Figures/PrAssTr/PrAssTr_lecture2_simple-interest.png)

### 1.2 Compound interest

**Intuition:** interest is added to the balance and earns interest itself. Growth is exponential.

$$A_n = A_0 \cdot (1+r)^n = (1+r) \cdot A_{n-1}$$

_Example:_ €1,000 at 4%, interest earned each year:

| Year         | 1     | 2     | 3     | 4     | Total  |
| ------------ | ----- | ----- | ----- | ----- | ------ |
| Interest (€) | 40.00 | 41.60 | 43.26 | 44.99 | 169.86 |

After 4 years the balance is €1,169.86, compared with €1,160 under simple interest.

![Compound interest: interest on interest](../Figures/PrAssTr/PrAssTr_lecture2_compound-interest.png)

### 1.3 Nominal vs effective return

Banks usually pay interest more than once a year. A **nominal** annual rate $r$ paid $m$ times a year means you receive $r/m$ per sub-period.

$$r_{\text{eff}} = \left(1 + \frac{r}{m}\right)^m - 1$$

The **effective return** is the rate that, paid once a year, gives the same final amount.

_Example:_ a 5% nominal rate paid quarterly means 1.25% per quarter. Balance at the start of each quarter:

| Quarter start | 1      | 2      | 3      | 4      | 5 (= after 1 year) |
| ------------- | ------ | ------ | ------ | ------ | ------------------ |
| Balance (€)   | 100.00 | 101.25 | 102.52 | 103.80 | **105.09**         |

$$r_{\text{eff}} = 1.0125^4 - 1 = 5.09\%$$

### 1.4 Continuous compounding

Keep increasing the payment frequency $m$. The growth factor converges:

$$\lim_{m \to \infty} \left(1 + \frac{r}{m}\right)^m = e^r \qquad A_t = A_0 \cdot e^{r \cdot t} \qquad r_{\text{eff}} = e^r - 1$$

_Example:_ 12% nominal on €1,000 after one year.

| Frequency  | Rate per period | Final amount | Effective |
| ---------- | --------------- | ------------ | --------- |
| Yearly     | 12%             | €1,120.00    | 12.00%    |
| Quarterly  | 3%              | €1,125.51    | 12.55%    |
| Monthly    | 1%              | €1,126.83    | 12.68%    |
| Continuous | —               | €1,127.50    | 12.75%    |

> **Exam trap:** "5% per year" is incomplete without the payment frequency. Always convert to the rate **per payment period** (nominal / m) and use $n$ in those same periods.

---

## 2. Bonds

### 2.1 Cash-flow stream

You buy a **5% Bund** (a German government bond, annual coupon) with 6 years to maturity and €100 nominal value:

| t         | 0      | 1   | 2   | 3   | 4   | 5   | 6       |
| --------- | ------ | --- | --- | --- | --- | --- | ------- |
| Cash flow | −price | 5   | 5   | 5   | 5   | 5   | 5 + 100 |

![Cash-flow stream of a 6-year 5% Bund](../Figures/PrAssTr/PrAssTr_lecture2_bund-cash-flows.png)

### 2.2 Price = PV of the cash flows

With coupon $C$, nominal $N$, maturity $T$ and discount rate $r$:

$$P = \sum_{k=1}^{T} \frac{C}{(1+r)^k} + \frac{N}{(1+r)^T} = \underbrace{\frac{C}{r}\left(1 - \frac{1}{(1+r)^T}\right)}_{\text{annuity } P_{(0,T]}} + \frac{N}{(1+r)^T}$$

The coupons are just an annuity from Lecture 1, and the nominal is a single discounted cash flow.

**Worked example:** the 5% Bund, with 4% as the return on an equivalent investment.

$$PV_{\text{coupons}} = 5 \cdot \left[\frac{1}{0.04} - \frac{1}{0.04 \cdot 1.04^6}\right] = 26.21$$

$$PV_{\text{nominal}} = \frac{100}{1.04^6} = 79.03$$

$$P = 26.21 + 79.03 = €105.24$$

**Par / premium / discount rule:**

- Coupon > market rate: price > 100 (**premium**)
- Coupon = market rate: price = 100 (**par**)
- Coupon < market rate: price < 100 (**discount**)

### 2.3 Yield to maturity (YTM)

This is the reverse question: the market price is known, so what return does the investor demand? The **YTM** is the single rate $y$ that solves

$$P_{\text{market}} = \sum_{k=1}^{T-1} \frac{C}{(1+y)^k} + \frac{C + N}{(1+y)^T}$$

- It is the IRR of buying the bond.
- In general there is **no closed form**, so it must be solved **numerically**, for example by bisection or Newton's method.

### 2.4 US bonds vs European bonds

|             | European govt bonds (e.g. Bund) | US Treasuries                                               |
| ----------- | ------------------------------- | ----------------------------------------------------------- |
| Coupon      | once a year                     | **twice a year** (semi-annual)                              |
| Price quote | decimal                         | in **32nds**: 106-04+ = $106 + \frac{4.5}{32} = 106.140625$ |

**US maturity classes:**

- **Bills:** up to 1 year
- **Notes:** 1–10 years
- **Bonds:** more than 10 years (20 and 30 years)

⚠️ The lecture's table labels "Bonds [1,10]" and "Notes [10,..]", which is **swapped**. Notes are 1–10 years; Bonds are longer than 10 years.

**The Bloomberg screen example (T 2¼ 01/31/15):**

![Bloomberg description of the T 2¼ 01/31/15 Treasury note](../Figures/PrAssTr/PrAssTr_lecture2_bloomberg-treasury.png)

- Coupon 2.25% per year, paid as 1.125% every half-year (CPN FREQ = 2, FIXED).
- Maturity 31 Jan 2015.
- Day count ACT/ACT: accrued interest uses actual days.
- Price 106-04+ in 32nds, which is 106.140625 in decimal.

**US pricing** discounts each semi-annual coupon $C/2$ at $y/2$ per half-year, over $2T$ periods:

$$P = \sum_{k=1}^{2T} \frac{C/2}{(1+y/2)^k} + \frac{N}{(1+y/2)^{2T}}$$

**The WSJ yield table:** yields rise with maturity, from about 3.9% at 1 month to about 5.4% at 20–30 years. That is an upward-sloping **yield curve** **[beyond slides]**.

![US Treasury yields by maturity (WSJ)](../Figures/PrAssTr/PrAssTr_lecture2_treasury-yields.png)

---

## 3. Interest-rate risk: duration and volatility

### 3.1 Price reacts opposite to the yield

A higher yield means you discount harder, so the PV falls. Three bonds at 5%, repriced at ±0.5%:

| Yield                      | 3 yr 10%   | 3 yr 4%    | 5 yr 10%   |
| -------------------------- | ---------- | ---------- | ---------- |
| 4.5%                       | 115.12     | 98.63      | 124.14     |
| 5.0%                       | 113.62     | 97.28      | 121.65     |
| 5.5%                       | 112.14     | 95.95      | 119.22     |
| Price change (4.5% → 5.5%) | −2.98      | −2.68      | −4.92      |
| **% change = volatility**  | **−2.62%** | **−2.75%** | **−4.04%** |

**Intuition:** cash flows that are **far away** react more strongly to the discount rate, because they are discounted more times. So:

- A **longer** maturity gives higher sensitivity.
- A **lower coupon** puts relatively more weight on the final payment, which also gives higher sensitivity.

### 3.2 Duration

Duration is the **PV-weighted average payment time**:

$$D = \frac{PV(t_1) \cdot t_1 + PV(t_2) \cdot t_2 + \dots + PV(t_n) \cdot t_n}{PV}$$

- **Zero-coupon bond:** $D = T$ (there is only one payment).
- **Bond with coupons:** $0 < D < T$ (the coupons pull the average forward).

**Worked example:** the 3 yr 10% bond at 5%.

| t     | Cash flow | Discount factor | PV         | PV · t     |
| ----- | --------- | --------------- | ---------- | ---------- |
| 1     | 10        | 0.9524          | 9.52       | 9.52       |
| 2     | 10        | 0.9070          | 9.07       | 18.14      |
| 3     | 110       | 0.8638          | 95.02      | 285.07     |
| **Σ** |           |                 | **113.62** | **312.73** |

$$D = \frac{312.73}{113.62} = 2.75 \text{ years}$$

The other two bonds come out at 3 yr 4%: D = 2.88, and 5 yr 10%: D = 4.25.

### 3.3 Volatility (modified duration)

**Volatility** is the percentage price change when the yield changes by 1%. For all three bonds, $D / \text{volatility} = -1.05 = -(1+y)$. That gives:

$$\text{volatility} = -\frac{D}{1+y} \qquad\qquad \Delta P \approx -\Delta y \cdot \frac{D}{1+y} \cdot P$$

Check for the 3 yr 10% bond: $-2.75 / 1.05 = -2.62\%$, matching the table.

**Worked example:** the 5% Bund at 4% has $P = 105.24$ and $D = 5.35$, so

$$\text{volatility} = -\frac{5.35}{1.04} = -5.14\%$$

- If the yield falls to 3.8% ($\Delta y = -0.002$):

$$\Delta P \approx -(-0.002) \cdot 5.14 \cdot 105.24 = +1.08$$

- The exact new price is 106.33, i.e. a change of **+1.09**.
- The gap of 0.01 is **convexity** (§5).

> **Exam traps**
>
> - $\Delta y$ enters as a decimal: 0.2% = 0.002, and 1% = 0.01.
> - The formula is a **first-order approximation**. It is good for small $\Delta y$ and gets worse for large moves.
> - Sign convention: the lecture includes the minus sign in "volatility". Brealey & Myers quote modified duration as the positive number $D/(1+y)$.
> - For US bonds, use the semi-annual yield: $D/(1 + y/2)$ **[beyond slides]**.

---

## 4. Convexity

The price–yield relation is a **curve**, not a straight line. It is convex, meaning it bends upward.

![Price vs yield for a 5% bond with 5 and 20 years to maturity](../Figures/PrAssTr/PrAssTr_lecture2_price-vs-yield.png)

- **Consequence:** for the same size of yield move, the price **gain** when yields fall is larger than the price **loss** when yields rise.
  - _Example:_ a 5% 20-year bond priced at 100 at a 5% yield. At 4% its price is +13.59; at 6% it is −11.47.
- **Longer maturity gives more duration and more convexity.** In the chart, the 20-year bond's curve is much steeper and more curved than the 5-year bond's. At 1%, the prices are 172 vs 119.
- **"Bonds with equal duration should react similarly…"** Only for **small** yield changes. For large moves, the bond with more convexity performs better, in both directions.

---

## Key-formulas box

$$\text{Simple: } A_n = (1 + n \cdot r) \cdot A_0 \qquad \text{Compound: } A_n = A_0 \cdot (1+r)^n \qquad \text{Continuous: } A_t = A_0 \cdot e^{r \cdot t}$$

$$r_{\text{eff}} = \left(1 + \frac{r}{m}\right)^m - 1 \qquad r_{\text{eff, cont}} = e^r - 1$$

$$P = \frac{C}{y}\left(1 - \frac{1}{(1+y)^T}\right) + \frac{N}{(1+y)^T} \qquad \text{US: } y \to y/2,\ C \to C/2,\ T \to 2T$$

$$D = \frac{\sum_t PV(t) \cdot t}{PV} \qquad \text{volatility} = -\frac{D}{1+y} \qquad \Delta P \approx -\Delta y \cdot \frac{D}{1+y} \cdot P$$

---

## Links to earlier lectures

- **Intro:** the bond definition (coupon, nominal, credit spread) is now **priced**. Semi-annual US coupons are a market convention, like the Euronext trading hours.
- **Lecture 1:** bond price = annuity $P_{(0,T]}$ + a discounted nominal. The YTM is the IRR of the bond. The monthly-mortgage rate (5.4%/12) is exactly the nominal-rate convention from §2.3.
- **Lecture 1:** risk-free cash flows are discounted at the government rate. A Bund's yield is that benchmark.

## Open questions

1. Is the lecture's convexity sentence ("more effect for high yields") a typo, or does it mean something else, such as absolute vs relative changes?
2. How do you compute accrued interest when you buy a bond between coupon dates (dirty vs clean price, ACT/ACT)? **[beyond slides]**
3. How does duration change as time passes and as yields change?
4. Can a portfolio be protected against rate moves by matching duration (immunisation)? This is what pension funds do with long liabilities. **[beyond slides]**
