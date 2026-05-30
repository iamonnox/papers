# Cash Statement Proofs (DEBK Invariants)

A unified Double-Entry Book-keeping (**DEBK**) invariant for companies and sole traders  

I.A.Monnox  
Somerset, England  

Published: 25 March 2026  
Revised: 19 April 2026

## Abstract

This paper states and proves a unified DEBK invariant that reconstructs annual profit after tax from balance‑sheet deltas alone. The invariant holds for companies and sole traders, VAT‑registered and non‑registered businesses, and any chart of accounts that implements a simple balance‑constraint flag.

Capital movement is defined directly from the balance sheet, independent of classification or equity‑movement conventions. Opening terms are handled explicitly, and Year‑1 treatment is formalised. The resulting identity produces profit after tax up to a small rounding residual, typically at penny resolution.

The invariant is implemented in the Trade Control accounting engine and verified across [synthetic scenarios](https://tradecontrol.github.io/admin/admin-manager-dataset/). It provides a deterministic, classification‑agnostic foundation for automated accounts and real‑time financial reasoning.

## 1. Purpose

This paper establishes a single DEBK invariant that holds for:

- limited companies and sole traders  
- VAT‑registered and non‑registered businesses  
- any chart of accounts that respects a simple balance‑constraint flag

The invariant is expressed entirely in terms of:

- balance‑sheet snapshots  
- capital‑account deltas  
- tax and loss‑carry mechanics  
- explicit opening balances  

Annual profit after tax is reconstructible from balance‑sheet deltas alone, up to a small rounding residual (typically pennies, and 1p in Year 1 for VAT‑registered businesses). There are no classification‑dependent bridge terms, no hand‑coded “equity movements”, and no tautological definitions. Capital movement is measured directly from the balance sheet.

## 2. Core Definitions

### 2.1 Balance Constraint Code

Each account carries a `BalanceConstraintCode`:

- **0 Neutral** — ordinary bank/asset accounts (may be positive or negative)  
- **1 No Negatives** — assets that cannot go below zero  
- **2 No Positives** — capital/financing accounts (equity pool)

Only accounts with `BalanceConstraintCode = 2` contribute to capital.

### 2.2 Capital Position and Capital Movement

For each year y:

- **CapitalPositionᵧ** — the sum of balances of all accounts with `BalanceConstraintCode = 2` at the year‑end date.  
- **CapitalMovementᵧ** — the year‑on‑year change in capital position:

```text
CapitalMovementᵧ = CapitalPositionᵧ − CapitalPositionᵧ₋₁
```

This is classification‑free, derived purely from balance‑sheet snapshots, and valid for both companies and sole traders.

### 2.3 Opening Terms

Year 1 has no prior capital snapshot, so:

```text
OpeningCapital₁ = 0
```

Two explicit opening terms capture the initial state:

- **OpeningPositionᵧ** — net opening balances on subjects (customers, suppliers, etc.).  
- **OpeningAccountPositionᵧ** — net opening balances on cash/bank accounts (or other designated accounts).

For y > 1:

```text
OpeningCapitalᵧ = ClosingCapitalᵧ₋₁
```

### 2.4 Profit and Tax

For each year y:

- **Profitᵧ** — profit before business tax  
- **BusinessTaxExpenseᵧ** — tax charged for the year  

Then:

```text
ProfitAfterTaxᵧ = Profitᵧ − BusinessTaxExpenseᵧ
```

### 2.5 Losses Carried Forward

Losses carried forward are derived from the tax balance and tax rate:

- LossesCarriedForwardᵧ  
- OpeningLossesCarriedForwardᵧ  
- ClosingLossesCarriedForwardᵧ  
- LossesCarriedForwardDeltaᵧ  

These support analysis but do not appear directly in the invariant.

## 3. Year‑1 Treatment

Year 1 has no prior capital snapshot, so:

```text
OpeningCapital₁ = 0
CapitalDelta₁ = ClosingCapital₁
```

The entire initial state is represented by:

- OpeningPosition₁  
- OpeningAccountPosition₁  

For y > 1:

```text
OpeningCapitalᵧ = ClosingCapitalᵧ₋₁
CapitalDeltaᵧ = ClosingCapitalᵧ − OpeningCapitalᵧ
```

## 4. The Equity Bridge

For each year y:

```text
CapitalDeltaᵧ = ClosingCapitalᵧ − OpeningCapitalᵧ
```

The bridge identity is:

```text
CapitalDeltaᵧ =
    ProfitAfterTaxᵧ
  + CapitalMovementᵧ
  + OpeningPositionᵧ
  + OpeningAccountPositionᵧ
  + Varianceᵧ
```

Rearranging:

```text
Varianceᵧ =
    CapitalDeltaᵧ
  − (ProfitAfterTaxᵧ
  +   CapitalMovementᵧ
  +   OpeningPositionᵧ
  +   OpeningAccountPositionᵧ)
```

Varianceᵧ is a pure rounding residual, typically pennies.

## 5. The Invariant

Rearranging the equity bridge yields the core invariant:

```text
ProfitAfterTaxᵧ =
    CapitalDeltaᵧ
  − CapitalMovementᵧ
  − OpeningPositionᵧ
  − OpeningAccountPositionᵧ
  − Varianceᵧ
```

**In words:**  
Annual profit after tax is reconstructible from balance‑sheet deltas alone, plus explicit opening terms, up to a small rounding residual.

This holds for:

- companies and sole traders  
- VAT‑registered and non‑registered businesses  
- any chart of accounts that respects the balance‑constraint flag  

## 6. VAT and Penny‑Level Residuals

VAT introduces a three‑stage rounding chain:

1. VAT rounded on individual transactions  
2. Profit computed VAT‑exclusive  
3. Capital balances rounded at 2 dp  

In Year 1 this can produce a 1p residual.  
In later years the effect typically disappears or remains within the same tolerance.

## 7. Unified Business‑Tax Logic

Trade Control uses a unified business‑tax model:

- a common tax‑statement view  
- tax due, tax balance, and tax rate  
- losses carried forward inferred from tax balance and rate  
- business‑tax expense as the positive tax due for the year  

This logic feeds into ProfitAfterTaxᵧ and losses carried forward but does not alter the structure of the invariant.

## 8. Implementation

The invariant is implemented in the open‑source Trade Control codebase.  
The SQL view [`Cash.vwEquityReconciliationByYear`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwEquityReconciliationByYear.sql) computes:

- capital positions  
- capital movements  
- opening terms  
- profit and tax  
- losses carried forward  
- the rounding residual  

…exactly as defined in this paper.

## Conclusion

This paper establishes a single, unified DEBK invariant that holds for companies and sole traders, VAT‑registered and non‑registered businesses, and any chart of accounts that respects a simple balance‑constraint flag.

Benefits:

- **Determinism** — profit after tax is reconstructible from balance‑sheet deltas alone  
- **Simplicity** — capital movement is measured directly from the balance sheet  
- **Robustness** — classification‑agnostic and resistant to semantic drift  
- **Auditability** — explicit, testable, open‑source implementation  
- **Unification** — companies and sole traders share the same algebra and tax logic  

Longer term, this provides:

- a foundation for automated accounts  
- a platform for real‑time financial reasoning  
- a model that scales without conceptual fragility  
- a future where accounting becomes computational rather than clerical  

Trade Control is built on this invariant.  
This paper shows why it works — and why it will continue to work as the system grows.

## Appendix A: Relevant Objects & Supporting Material

This paper’s reference run uses the scenario runner script:

- [`EXEC_DatasetSyntheticMIS.sql`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Scripts/EXEC_DatasetSyntheticMIS.sql)

The script executes four scenarios (profit/loss; VAT on/off) by running [`App.proc_DatasetSyntheticMIS`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/App/Stored%20Procedures/proc_DatasetSyntheticMIS.sql) with configurable settings, including:

- `@IsCompany` (set to either company or sole trader scenarios)
- `@PriceRatio` (profit vs loss scenarios)
- `@IsVatRegistered` (VAT on/off scenarios)
- Major generation modules enabled/disabled

For full source, see [`EXEC_DatasetSyntheticMIS.sql`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Scripts/EXEC_DatasetSyntheticMIS.sql).

### Relevant objects

- [`Cash.vwEquityReconciliationByYear`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwEquityReconciliationByYear.sql)
- [`Cash.vwFlowReconciliationByYear`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwFlowReconcilationByYear.sql)
- [`Cash.vwProfitAndLossByYear`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwProfitAndLossByYear.sql)
- [`Cash.vwBalanceSheet`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwBalanceSheet.sql)
- [`Cash.tbPayment`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Tables/tbPayment.sql), `Cash.tbCode`, `Cash.tbCategory`
- `Subject.tbAccount`
- `App.tbYear`, `App.tbYearPeriod`

## Additional Scripts / Diagnostics

To prove all four synthetic scenarios (profit/loss; VAT on/off), use:

- [`PROOF_CashStatementReconciliation.sql`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Scripts/PROOF_CashStatementReconciliation.sql)

This script:

- regenerates the synthetic dataset for each scenario, and
- executes the proof checks per scenario, and
- returns a summary row plus any out-of-tolerance offenders.

## Licence

![Creative Commons](https://i.creativecommons.org/l/by-nd/4.0/88x31.png)

Licenced by I.A.Monnox under a [Creative Commons Attribution-NoDerivatives 4.0 International License](http://creativecommons.org/licenses/by-nd/4.0/)
