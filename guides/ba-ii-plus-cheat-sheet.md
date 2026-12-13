# TI BA II Plus Cheat Sheet for CFA Candidates

Quick exam-day setup checklist and high-frequency keystroke workflows for the **Texas Instruments BA II Plus** and **BA II Plus Professional** (approved by CFA Institute).

- Full interactive guide: [MiloPrep BA II Plus Guide](https://www.miloprep.com/cfa/calculator/ba-ii-plus)
- Approved calculator policy: [MiloPrep CFA Calculator Guide](https://www.miloprep.com/cfa/calculator)

---

## 1. Pre-Exam Reset & Configuration Checklist

| Setting | Keystrokes | Exam-Day Target | Why It Matters |
| :--- | :--- | :--- | :--- |
| Full Reset | `2ND` `RESET` `ENTER` | Clean memory | Clears stale TVM / CF registers |
| Decimal Places | `2ND` `FORMAT` `4` `ENTER` *(or `9` for floating)* | `4`–`9` decimals | Prevents intermediate rounding errors |
| Calculation Method | `2ND` `FORMAT` `↓` `↓` `↓` `↓` `2ND` `SET` | **`AOS`** (Algebraic Operating System) | Standard PEMDAS order of operations |
| Payments per Year | `2ND` `P/Y` `1` `ENTER` | **`P/Y = 1, C/Y = 1`** | Match `N` and `I/Y` directly to compounding periods |
| Annuity Mode | `2ND` `BGN` `2ND` `SET` | **`END`** (blank display) | Switch to `BGN` only for annuities due, then switch back! |

---

## 2. Core Worksheet Workflows

### TVM — Semi-Annual Bond Valuation
Example: 10-year bond, `5%` annual coupon (semi-annual), `6%` YTM, `$1,000` par.
1. `2ND` `CLR TVM`
2. `20` `N` · `3` `I/Y` · `25` `PMT` · `1000` `FV`
3. `CPT` `PV` → **`-925.6126`** (bond price = `$925.61`)

### Cash Flow (`CF`) — NPV & IRR
Example: `CF0 = -100`, `CF1 = 40`, `CF2 = 50`, `CF3 = 60`, discount rate `10%`.
1. `CF` → `2ND` `CLR WORK`
2. `100` `+/-` `ENTER` `↓`
3. `40` `ENTER` `↓` `↓` (`F01 = 1`) → `50` `ENTER` `↓` `↓` → `60` `ENTER`
4. **NPV:** `NPV` → `10` `ENTER` `↓` `CPT` → **`22.7648`**
5. **IRR:** `IRR` → `CPT` → **`21.65%`**

### Interest Conversion (`ICONV`) — Effective Annual Rate (EAR)
Convert `8%` nominal rate compounded quarterly (`C/Y = 4`) to EAR:
1. `2ND` `ICONV`
2. `8` `ENTER` (`NOM`) → `↑` `4` `ENTER` (`C/Y`) → `↑` `CPT` (`EFF`) → **`8.2432%`**

### Amortization (`AMORT`) — Mortgage / Bond Principal & Interest
After solving a TVM loan (e.g. `N`, `I/Y`, `PV`, `PMT`):
1. `2ND` `AMORT` → enter `P1` `ENTER` `↓` `P2` `ENTER`
2. Scroll `↓` to read **`BAL`** (ending balance), **`PRN`** (principal paid), and **`INT`** (interest paid).

### Statistics (`DATA` / `STAT`) — Sample vs. Population SD
1. `2ND` `DATA` → `2ND` `CLR WORK` → enter `X01`, `X02`, … (leave `Y = 1` for 1-variable stats).
2. `2ND` `STAT` → verify **`1-V`** (toggle with `2ND` `SET` if needed).
3. Scroll `↓` for `n`, `x̄` (mean), **`Sx`** (sample SD, `n-1`), and **`σx`** (population SD, `n`).

---

*Related worked Python notebooks: [miloprep/frm-cfa-quant-notebooks](https://github.com/miloprep/frm-cfa-quant-notebooks)*
