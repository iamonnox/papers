# Cash Statement Proofs (DEBK Invariants)

A unified Double-Entry Book-keeping (**DEBK**) invariant for companies and sole traders  

I.A.Monnox  
Somerset, England  

Published: 25 March 2026  
Revised: 29 September 2026

## Abstract

This paper states and proves a unified DEBK invariant that reconstructs annual profit after tax from balance‑sheet deltas alone. The invariant holds for companies and sole traders, VAT‑registered and non‑registered businesses, and any chart of accounts that implements a simple balance‑constraint flag.

Capital movement is defined directly from the balance sheet, independent of classification or equity‑movement conventions. Year‑1 opening terms are handled explicitly. Tax losses are carried in taxable‑profit units, keeping tax treatment coherent across losses and rate changes. The resulting identity produces profit after tax up to a small rounding residual, typically at penny resolution.

The invariant is implemented in the Trade Control accounting engine and verified across [synthetic scenarios](https://tradecontrol.github.io/admin/admin-manager-dataset/). It provides a deterministic, classification‑agnostic foundation for automated accounts, real‑time financial reasoning and AI‑assisted scheduling.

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

Annual profit after tax is reconstructible from balance‑sheet deltas alone, up to a small rounding residual (typically pennies, and 1p in Year 1 for VAT‑registered businesses). There are no classification‑dependent bridge terms or hand‑coded “equity movements”. The substantive claim is the independently testable bound on the residual, not the rearranged equality itself. Capital movement is measured directly from the balance sheet.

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

Two opening measures describe the initial state:

- **OpeningSubjectPositionᵧ** — net opening balances on subjects (customers, suppliers, etc.). This is diagnostic only: the corresponding debtors and creditors already appear in closing capital, so adding it to the bridge would double count them.
- **OpeningAccountPositionᵧ** — net opening balances on cash/bank accounts. This is the explicit Year‑1 bridge term.

For y > 1:

```text
OpeningCapitalᵧ = ClosingCapitalᵧ₋₁
```

### 2.4 Profit and Tax

For each year y:

- **Profitᵧ** — profit before business tax  
- **BusinessTaxExpenseᵧ** — current tax charged for the year

Then:

```text
ProfitAfterTaxᵧ = Profitᵧ − BusinessTaxExpenseᵧ
```

### 2.5 Loss Relief and Rate Changes

Let **Tᵧ** be the taxable result, **Lᵧ₋₁** the opening loss pool, and **Aᵧ** a monetary tax adjustment. Under the default carry‑forward policy:

```text
LossUsedᵧ       = min(Lᵧ₋₁, max(Tᵧ, 0))
ClosingLossᵧ    = Lᵧ₋₁ + max(−Tᵧ, 0) − LossUsedᵧ
TaxableProfitᵧ  = max(Tᵧ − Lᵧ₋₁, 0)
```

Losses are therefore carried in taxable‑profit units, not inferred from a monetary tax balance. If an accounting year spans rates **rₘ** applying for **dₘ** days, its effective rate is:

```text
rᵧ = Σ(dₘrₘ) / Σdₘ
BusinessTaxExpenseᵧ = rᵧ TaxableProfitᵧ + Aᵧ
```

Tax payments settle the liability but do not alter tax expense or the loss pool. Carryback, restricted loss use, marginal relief and deferred tax are policy extensions; they do not alter the equity invariant.

## 3. Year‑1 Treatment

Year 1 has no prior capital snapshot, so:

```text
OpeningCapital₁ = 0
CapitalDelta₁ = ClosingCapital₁
```

OpeningSubjectPosition₁ remains diagnostic because its balances are already represented in closing capital. OpeningAccountPosition₁ supplies the exceptional Year‑1 bridge term.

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
  + OpeningAccountPositionᵧ
  + Varianceᵧ
```

Rearranging:

```text
Varianceᵧ =
    CapitalDeltaᵧ
  − (ProfitAfterTaxᵧ
  +   CapitalMovementᵧ
  +   OpeningAccountPositionᵧ)
```

This equality defines the observed residual. The non‑trivial proposition is that, for correctly balanced records, it contains no economic or classification term and satisfies a known rounding bound **ρ**:

```text
|Varianceᵧ| ≤ ρ
```

A breach therefore identifies a reconciliation defect rather than creating a balancing item.

## 5. The Invariant

Rearranging the equity bridge yields the core invariant:

```text
ProfitAfterTaxᵧ =
    CapitalDeltaᵧ
  − CapitalMovementᵧ
  − OpeningAccountPositionᵧ
  − Varianceᵧ
```

**In words:**  
Annual profit after tax is reconstructible from balance‑sheet deltas alone, plus the explicit opening account term, up to a small rounding residual.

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

Company and sole‑trader taxes share one accounting structure: each derives a liability from profit under its applicable statutory policy. Entity form changes rates, reliefs and payment rules, but not the underlying DEBK model.

The common algorithmic spine separates three quantities that must not be conflated:

- taxable results and loss pools
- current tax expense
- payments against the tax liability

Rate changes alter the calculation of BusinessTaxExpenseᵧ; losses alter TaxableProfitᵧ; payments alter neither. Company and sole‑trader policies may therefore calculate different liabilities from profit while sharing the same invariant and implementation structure.

## 8. Temporal Consequence

DEBK ordinarily describes the state produced by posted transactions. Here the primitive is a dated transaction in an ordered event stream; ledgers and financial periods are reporting partitions over that stream, not its computational boundary.

A planned product may be expanded through its bill of materials into dependent production and supply‑chain transactions. At any temporal cut, a scheduler can evaluate quantities, projected bank balances, VAT and business tax together. It may then move, resize or resequence work before commitment and optimise under explicit rules—for example, no loss with maximum feasible throughput.

Absolute timestamps may be translated provided their ordering, durations and applicable policy relationships are preserved. The invariant therefore gives an AI scheduler a deterministic test of whether a proposed plan is operationally feasible, financially affordable and tax‑aware.

## 9. Implementation

The invariant is implemented in the open‑source Trade Control codebase.  
The SQL view [`Cash.vwEquityReconciliationByYear`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwEquityReconciliationByYear.sql) computes:

- capital positions  
- capital movements  
- opening terms  
- profit and tax  
- losses carried forward  
- the rounding residual  

…exactly as defined in this paper.

[`Cash.vwTaxBizComputationByYear`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwTaxBizComputationByYear.sql) independently computes taxable losses, time‑weighted rates and current tax expense. The proof script checks abstract profit/loss sequences, rate changes, payment independence and the live equity bridge.

## Conclusion

This paper establishes a single, unified DEBK invariant that holds for companies and sole traders, VAT‑registered and non‑registered businesses, and any chart of accounts that respects a simple balance‑constraint flag.

Benefits:

- **Determinism** — profit after tax is reconstructible from balance‑sheet deltas alone  
- **Simplicity** — capital movement is measured directly from the balance sheet  
- **Robustness** — classification‑agnostic and resistant to semantic drift  
- **Auditability** — explicit, testable, open‑source implementation  
- **Unification** — companies and sole traders share the same algebra and tax logic  
- **Foresight** — planned production can be tested for quantity, cash and tax consequences before commitment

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
- [`Cash.vwTaxBizComputationByYear`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwTaxBizComputationByYear.sql)
- [`Cash.vwFlowReconciliationByYear`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwFlowReconcilationByYear.sql)
- [`Cash.vwProfitAndLossByYear`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwProfitAndLossByYear.sql)
- [`Cash.vwBalanceSheet`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwBalanceSheet.sql)
- [`Cash.tbPayment`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Tables/tbPayment.sql), `Cash.tbCode`, `Cash.tbCategory`
- `Subject.tbAccount`
- `App.tbYear`, `App.tbYearPeriod`

## Additional Scripts / Diagnostics

To execute the invariant proof against a prepared dataset, use:

- [`PROOF_CashStatementReconciliation.sql`](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Scripts/PROOF_CashStatementReconciliation.sql)

This read‑only script:

- proves abstract profit, loss, rate‑change and payment‑independence cases
- independently recomputes the live tax result from accounting periods
- reports any tax or equity‑bridge result outside tolerance

## Licence

![Creative Commons](https://i.creativecommons.org/l/by-nd/4.0/88x31.png)

Licenced by I.A.Monnox under a [Creative Commons Attribution-NoDerivatives 4.0 International License](http://creativecommons.org/licenses/by-nd/4.0/)
