# Principles of Asset Trading — Lecture 1

**Topics:** cash-flow streams → PV / FV / NPV → opportunity cost of capital → why the NPV rule works → perpetuities, annuities, amortization

---

## 1. Cash-flow streams

Cash flows at several points in time form a **Cash-Flow Stream**.

| Asset                        | t = 0          | t = 1      | t = 2                                   |
| ---------------------------- | -------------- | ---------- | --------------------------------------- |
| 2-year government bond       | −price         | +coupon    | +coupon + nominal                       |
| Buy and hold ING for 2 years | −current price | +dividend? | +dividend? + price in 2 yrs (uncertain) |

![Cash-flow stream of a 2-year government bond](../Figures/PrAssTr/PrAssTr_lecture1_bond-cash-flows.png)

![Cash-flow stream of buying and holding ING for 2 years](../Figures/PrAssTr/PrAssTr_lecture1_stock-cash-flows.png)

**Types of cash flow:**

- **Deterministic:** the amount is known in advance (bond coupons).
- **Stochastic:** a random amount at a possibly random time. That uncertainty is **risk**.

> **Investing** = trading assets so that the resulting cash flows best match the investor's preferences. To do this, you must know how each asset type behaves.

---

## 2. Present value and NPV

### 2.1 Intuition

**A euro now is worth more than a euro in a year**, because you can put today's euro in the bank and earn interest.

### 2.2 Definitions

- **Present value (PV):** the amount you need to put in the bank _now_ so that, at the appropriate rate, it grows to the future cash flow.
- **Future value (FV):** what a cash amount now grows to at that rate.

$$PV = \frac{C_1}{1+r} \qquad FV = C_0 \cdot (1+r)$$

- **NPV** = PV of the future cash flows − the initial investment.
- **Additivity rule:** you may only add or subtract cash flows after moving them to the **same point in time**.

### 2.3 Worked example: office building

Land costs €50,000 now and the building €320,000 now. You are _sure_ to sell it in 1 year for €420,000.

**(a) Risk-free, discounted at r = 5% (government bond):**

$$PV = \frac{420{,}000}{1.05} = 400{,}000 \qquad NPV = 400{,}000 - 50{,}000 - 320{,}000 = +30{,}000$$

![Discounting the 420 sale to now: PV 400, NPV +30](../Figures/PrAssTr/PrAssTr_lecture1_npv-office-building.png)

**(b) Same risk as stocks, discounted at r = 12%:**

$$PV = \frac{420{,}000}{1.12} = 375{,}000 \qquad NPV = 375{,}000 - 370{,}000 = +5{,}000$$

- A **higher discount rate gives a lower PV.** You pay less now for a _risky_ euro, which is the same as demanding a higher return.
- The gap 420 → 375 splits into two parts:
  - **Time Value of Money:** 420 → 400, i.e. €20k
  - **Risk:** 400 → 375, i.e. €25k

> **Rule:** discount uncertain cash flows at the average return of investments with the **same risk**, not at the risk-free rate.

---

## 3. Opportunity cost of capital

### 3.1 Definition

The **Opportunity Cost of Capital** is the average return the market offers on an investment with the **same risk profile**. It's what you give up by investing in the project instead. It sounds simple, but finding the "same" risk profile is hard.

$\longrightarrow$ _At this level of risk, can the project beat what the market already pays?_

### 3.2 Rate of Return (one period)

$$ROR = \frac{\text{Revenue} - \text{Investment}}{\text{Investment}} = \frac{420 - 370}{370} = 13.5\%$$

### 3.3 Two equivalent decision rules to determine whether to start a project:

1. **NPV rule:** accept if NPV > 0.
2. **Rate-of-Return rule:** accept if ROR > opportunity cost of capital.

- Check with the office building: 13.5% > 12%, which matches NPV = +5k > 0.
- The rate of return is also called the **internal rate of return (IRR)** and is expressed as an **annual** rate.

### 3.4 Worked example: three scenarios

You invest €100 today. Next year the payoff is 80, 110 or 140, each with probability ⅓.

$$E[\text{payoff}] = \tfrac{1}{3} \cdot (80 + 110 + 140) = 110$$

A stock with **exactly the same outcomes** trades at €95.65.

|         | Price today | Expected payoff | Expected return          |
| ------- | ----------- | --------------- | ------------------------ |
| Stock X | 95.65       | 110             | $110 / 95.65 - 1 = 15\%$ |
| Project | 100         | 110             | $110 / 100 - 1 = 10\%$   |

- The opportunity cost of capital is **15%**, because the stock has identical risk.
- The project returns 10% < 15%, so **reject** it.

$$NPV = \frac{110}{1.15} - 100 = 95.65 - 100 = -4.35$$

- Intuition: you can buy the same risky payoff for €95.65 in the market, so paying €100 for it destroys €4.35.

### Exam trap: "but the bank lends at 8%"

Suppose the company can borrow at 8%. **The opportunity cost stays at 15%**: it depends on the _project's risk_, not on how you finance it.

- **Why not?**
  - If you borrow €100 at 8%, the best use of it is still stock X, which offers 15% for the same risk.
  - Putting the money into the project instead forgoes that 15%, so the 15% is the cost.
- **Why does the bank lend at 8%?**
  - The bank's loan is **safer** than the project. The firm must repay whatever the project's outcome, and the bank has a claim on all the firm's assets and a higher priority than shareholders.
  - The 8% therefore prices the _loan's_ lower risk, not the project's risk.
  - The shareholders carry the project risk and demand 15%.

---

## 4. Why is the NPV rule true?

Take the office building again: invest 370, receive 420 in 1 year, rate 5%. **Capital markets let you move cash through time** at the rate that fits the risk (lend or borrow at 5%). The two options give two consumption lines, each with slope −1.05:

|                     | Max consume now      | Max consume next year  |
| ------------------- | -------------------- | ---------------------- |
| Without the project | 370                  | 370 · 1.05 = **388.5** |
| With the project    | 420 / 1.05 = **400** | **420**                |

![Consumption possibilities with and without the project (the 385 label should be 388.5)](../Figures/PrAssTr/PrAssTr_lecture1_consumption-lines.png)

- The "with project" line lies above the other one **everywhere**. The vertical gap at "now" is 400 − 370 = 30 = **NPV**.

### 4.1 Saver vs spender

Two investors each have €185k. That's half the project, so each gets 185/370 of the €420k payoff, i.e. €210k.

- **Saver A** wants the most money next year.
  - Invests in the project and ends up with **€210k**.
  - The bank alternative gives 185 · 1.05 = **€194.25k**.
- **Spender B** wants the most money now.
  - Puts €185k in the project, which pays €210k next year.
  - Borrows 210 / 1.05 = **€200k** today and spends it.
  - Next year, the €210k repays the loan: 200 · 1.05 = 210.
  - So B spends **€200k now** instead of 185.

B's gain of 200 − 185 = €15k is exactly B's share of the NPV: $30 \cdot \tfrac{185}{370} = 15$.

![Saver A and spender B both end on the higher line](../Figures/PrAssTr/PrAssTr_lecture1_saver-spender.png)

> Saver or spender, **every investor is better off with a positive-NPV project**. Managers don't need to know shareholders' time preferences. **This is only true if capital markets are efficient**, i.e. everyone can borrow and lend at the rate that fits the risk.

### 4.2 The goal of the company

- The board's goal is **CREATING SHAREHOLDER VALUE**. Managers should act in shareholders' interest by doing **NPV > 0 projects only**.
- **Why not maximise profit?** Accounting profit ignores the **timing** and the **risk** of cash flows. NPV includes both.

---

## 5. Valuation formulas

Notation: $A$ = cash flow per period, $r$ = rate per period, and the **first payment falls at the end of period 1** (not "now").

### 5.1 Perpetuity (infinite annuity)

![Perpetuity: A every period, starting at the end of period 1](../Figures/PrAssTr/PrAssTr_lecture1_perpetuity.png)

Split off the first term. Everything from period 2 onward is again a perpetuity, just one period later:

$$P = \sum_{k=1}^{\infty} \frac{A}{(1+r)^k} = \frac{A}{1+r} + \sum_{k=2}^{\infty} \frac{A}{(1+r)^k} = \frac{A + P}{1+r} \;\Rightarrow\; \boxed{P = \frac{A}{r}}$$

_Example:_ €50 per year forever at 5% gives $P = 50 / 0.05 = €1{,}000$.

### 5.2 n-step delayed perpetuity

![Delayed perpetuity: payments from now+n+1 onward](../Figures/PrAssTr/PrAssTr_lecture1_delayed-perpetuity.png)

Payments run from $n+1$ onward. At time $n$ this is a normal perpetuity worth $P$, which you then discount $n$ periods back:

$$\boxed{P_{(n,\infty]} = \frac{P}{(1+r)^n} = \frac{A}{r \cdot (1+r)^n}}$$

### 5.3 Annuity (until now + n)

![Annuity = perpetuity minus a perpetuity delayed by n](../Figures/PrAssTr/PrAssTr_lecture1_annuity.png)

An annuity = a perpetuity **minus** a perpetuity delayed by $n$. The minus cancels every payment after $n$:

$$\boxed{P_{(0,n]} = P - P_{(n,\infty]} = \frac{A}{r}\left(1 - \frac{1}{(1+r)^n}\right)}$$

_Example:_ €1,000 per year for 5 years at 5%:

$$P_{(0,5]} = \frac{1000}{0.05} \cdot \left(1 - \frac{1}{1.05^5}\right) = 20{,}000 \cdot (1 - 0.7835) = €4{,}329.48$$

### 5.4 Amortization (the inverse)

Question: how much $A$ can you pay per period to pay off a loan $P_{(0,n]}$?

$$\boxed{A = \frac{r \cdot (1+r)^n}{(1+r)^n - 1} \cdot P_{(0,n]}}$$

**Worked example: mortgage.** A €250,000 loan at 5.4% for 30 years, repaid monthly.

1. Annual rate: $R = 5.4\% / 12 = 0.0045 \lungrightarrow$ Montly rate: $r = 5.4\% / 12 = 0.054 / 12 = 0.0045$
2. Number of payments: $n = 30 \cdot 12 = 360$.
3. Monthly payment:

$$A = \frac{0.0045 \cdot 1.0045^{360}}{1.0045^{360} - 1} \cdot 250{,}000 \approx €1{,}404 \text{ per month}$$

- **Month 1 split:** interest $= 0.0045 \cdot 250{,}000 = €1{,}125$, so only €278.83 goes to repaying the loan. Early payments are mostly interest.
- **Total paid** $= 1{,}403.83 \cdot 360 \approx €505{,}378$, about twice the loan.

---

## Key-formulas box

$$PV = \frac{C_t}{(1+r)^t} \qquad FV = C_0 \cdot (1+r)^t \qquad NPV = -C_0 + \sum_t \frac{C_t}{(1+r)^t}$$

$$ROR = \frac{\text{Revenue} - \text{Investment}}{\text{Investment}} \qquad \text{Accept if } NPV > 0 \iff ROR > r_{\text{opp}}$$

$$P = \frac{A}{r} \qquad P_{(n,\infty]} = \frac{A}{r \cdot (1+r)^n} \qquad P_{(0,n]} = \frac{A}{r}\left(1 - \frac{1}{(1+r)^n}\right) \qquad A = \frac{r \cdot (1+r)^n}{(1+r)^n - 1} \cdot P_{(0,n]}$$
