# 🏦 Banking Transaction Analyzer

A Python project that analyzes customer banking transactions: it calculates deposits and withdrawals, finds repeated transactions, detects negative balances, and flags suspicious activity. It is built with **core Python only** (lists, dictionaries, loops, file handling), with no external analytics libraries.

> Developed and executed in a **Databricks notebook**.

---

## 📌 Project Scenario

A banking application needs to analyze customer transactions and surface useful insights, such as how much was deposited or withdrawn, whether any amount repeats, and whether an account shows suspicious behaviour.

## 🎯 Objectives

| # | Task | Output (sample data) |
|---|------|----------------------|
| 1 | Store customer transactions in a list | `1000 -500 2000 -300 1000 -700` |
| 2 | Calculate total deposits and withdrawals | Deposits: `4000`, Withdrawals: `1500` |
| 3 | Find the highest transaction (without `max()`) | `2000` |
| 4 | Find the first repeated transaction amount | `1000` |
| 5 | Identify customers with a negative balance | `-500`, `-300`, `-700` |
| 6 | Find two transactions whose sum equals a target | Target `1500` → `1000, 500` |
| 7 | Detect customers with many withdrawals | Suspicious activity: 3 withdrawals |
| 8 | Store transaction history in a text file | Saved to `transaction_history.txt` |

---

## 📊 Visual Analysis

**Sample input:** 6 transactions → `1000, -500, 2000, -300, 1000, -700`
(positive = deposit, negative = withdrawal)

### Transaction Sequence

```mermaid
xychart-beta
    title "Transaction Sequence (Deposits > 0, Withdrawals < 0)"
    x-axis ["Tx 1", "Tx 2", "Tx 3", "Tx 4", "Tx 5", "Tx 6"]
    y-axis "Amount" -1000 --> 2500
    bar [1000, -500, 2000, -300, 1000, -700]
```

### Deposits vs Withdrawals

```mermaid
pie showData
    title Total Deposits vs Total Withdrawals
    "Total Deposits" : 4000
    "Total Withdrawals" : 1500
```

### Summary

| Metric | Value |
|--------|-------|
| Total Deposits | **4,000** |
| Total Withdrawals | **1,500** |
| Net Balance | **+2,500** |

```mermaid
xychart-beta
    title "Deposits, Withdrawals and Net Balance"
    x-axis ["Deposits", "Withdrawals", "Net Balance"]
    y-axis "Amount" 0 --> 4500
    bar [4000, 1500, 2500]
```

---

## 🧠 Implementation Overview

| Task | Approach |
|------|----------|
| **1. Store transactions** | Read `N`, then append each integer input to a list |
| **2. Deposits & withdrawals** | Split into two lists (positive values / absolute value of negatives) and use `sum()` |
| **3. Highest transaction** | Linear scan, updating a `high` variable (no `max()`) |
| **4. First repeated amount** | Build a frequency dictionary, then scan in original order for the first count > 1 |
| **5. Negative balances** | Filter all values `< 0` and print with a customer index |
| **6. Pair with target sum** | Nested loops over deposits and withdrawals, stopping at the first match |
| **7. Suspicious activity** | Count negative transactions and compare against a threshold |
| **8. File storage** | Write labelled entries to `transaction_history.txt`, then read them back to verify |

### Example: Finding the first repeated transaction

```python
freq = {}
for t in transactions:
    freq[t] = freq.get(t, 0) + 1

for t in transactions:
    if freq[t] > 1:
        print("Repeated Transaction:", t)
        break
```

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Environment:** Databricks Notebook
- **Concepts used:** lists, dictionaries, loops, conditionals, file I/O, f-strings

## ▶️ How to Run

1. Open the notebook in Databricks (or any Jupyter / Python environment).
2. Run the cells in order.
3. When prompted, enter the number of transactions, then each amount (positive for deposits, negative for withdrawals).
4. Check the generated `transaction_history.txt` for the saved history.

**Sample input**
```
6
1000
-500
2000
-300
1000
-700
```

**Sample `transaction_history.txt`**
```
Deposit: +1000
Withdrawal: -500
Deposit: +2000
Withdrawal: -300
Deposit: +1000
Withdrawal: -700
```

---

## 🔧 Known Improvements / Future Work

- **Task 6:** initialize `found = False` before the loop to avoid a `NameError` when no pair matches.
- **Task 7:** the requirement is *more than three* withdrawals, so use `count > 3` instead of `count >= 3`.
- **Task 2:** use `elif t < 0:` so zero-value transactions are not counted as withdrawals.
- **Task 3:** add an `if transactions:` check to avoid an `IndexError` when `N = 0`.
- **Spelling:** standardize "Withdrawl" → "Withdrawal" in labels and file output.

## 📚 What I Learned

- Applying fundamental data structures to a real-world banking scenario
- Writing algorithms (linear search, frequency counting, pair search) without built-in shortcuts
- Handling edge cases and reviewing code for correctness
- Reading from and writing to files in Python

---

## 👤 Author

**Jeshu Denzil Deve**
GitHub: [@jeshu2003](https://github.com/jeshu2003)
