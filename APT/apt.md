# Applied Production Theory: Recursive Operation Inside a Capitalist Economy  

A Transaction‑Grained Framework for Real Firms  

I.A. Monnox  
Somerset, England  

29 May 2026  

## 0. Abstract

This paper presents an applied production theory[^1] based on a continuous, transaction‑grained balance sheet. Economic events are recorded at the moment they complete, removing the distortions introduced by period boundaries and accrual conventions. Transformations are treated as the fundamental units of production, and their execution updates the state of the firm directly.

We introduce cash polarity as a directional representation of value flow, providing a consistent basis for transaction‑level accounting. Projects are represented as directed acyclic graphs (**DAGs**) of transformations whose execution can be simulated, scheduled, and evaluated against feasibility constraints. This allows future acts of production to be analysed using the same mechanics as live operations.

Innovation is priced at the point of productive use, aligning valuation with real economic effect. Under this representation, the accounting construct of “capital” becomes unnecessary as a ledger category: productive assets remain physically real but no longer require capitalisation to be represented. The framework supports continuous computation of tax, reserves, liquidity, and obligations, enabling firms to evaluate projected state trajectories and adjust schedules to maintain feasibility.

Recursive firms that reinvest and minimise leakage can be analysed mechanically, showing how their long‑term behaviour diverges from firms constrained by extraction. The result is a practical architecture for operating a firm recursively inside a capitalist economy. Costing becomes a state‑delta, pricing converges to transformation price, and the production side of the economy becomes a computable graph of transformations.

## 1. Introduction

Economic systems are typically described through financial abstractions that sit at one remove from the physical processes they represent. Concepts such as capital, depreciation, and profit arise from accounting practice rather than from the mechanics of production. If we want a structural account of capitalism, we must begin with the underlying flows of goods, services, and information, and build representation outward from there.

Traditional ledgers struggle to express these flows. They aggregate activity into periods, forcing continuous processes into static snapshots. Accruals, adjustments, and role‑specific semantics (customer, supplier, creditor, debtor) are used to compensate for the mismatch between productive behaviour and financial representation. The result is a system that cannot operate at real‑time resolution and cannot express the structure of production with fidelity.

A different approach is possible. Representing economic activity at the resolution of individual transactions removes the need for period boundaries and aligns representation with the moment productive events complete. This transaction‑grain resolution provides the foundation for continuous valuation, continuous tax computation, and a mechanical account of capitalism grounded in its physical substrate. To support this, we introduce three representational primitives that align financial representation with productive flow.

### 1.1 The Production Network

The Production Network is the interconnected structure of resources and operations through which goods and services are transformed. It is the intersection of supply chains, not an abstraction above them. In manufacturing contexts it corresponds directly to the physical arrangement of labour, machines, and processes—the places where information deposition occurs and productive work is done.

![Figure 1 — The Production Network](fig1-production-network.png)

### 1.2 Cash Polarity

Cash polarity is the directional representation of value flow. It is the contraflow to quantity: money moves opposite to the goods or services being exchanged. Defined at the moment a transaction completes, polarity provides a consistent mapping between physical processes and financial representation and forms the basis of the transaction‑grained balance sheet.

### 1.3 Subjects

A Subject is an actor with a vector in the polarity field. Unlike traditional categories such as customer or supplier, a Subject’s identity is defined by its position in the flow, not by its role. Because polarity is directional, Subjects can be arranged in a directed acyclic namespace that provides stable identity and enables transaction‑grained computation without the relational overhead of role resolution.[^2]

## 2. Supply Chains Reconsidered

Supply chains are usually described as the movement of materials and services between firms. This is accurate, but incomplete. A supply chain exists because something needs to be made, and making anything requires two things:

1. **A structure** — the set of things that must exist and how they fit together.  
2. **A transformation** — the set of operations that turn inputs into outputs.

Lean Thinking captured the first of these by reframing supply chains as **Demand Networks**: the downstream pull that determines what must be produced. This is the structural side of production. It tells us what is required.[^3]

But production is not only structural. It is also transformational. Something must perform the work that turns requirements into reality. This is the part that traditional supply‑chain theory leaves implicit. The missing piece is the **Production Network**.

Where the Demand Network follows the structure of what must be made, the Production Network follows the transformations by which it is made. It consists of the capabilities, processes, and operations that perform the actual work. The two networks run together:

- **Demand Network** defines the required interfaces.  
- **Production Network** provides the means of realising them.

A supply chain is therefore not a single chain at all. It is the interaction of these two networks. Materials and services move because the Demand Network requires them, and they are transformed because the Production Network can act on them.

Innovation enters through the Production Network. A new capability—a new material, process, or method—changes what transformations are possible. This, in turn, reshapes the Demand Network: new paths open, old ones close, and the structure of the supply chain changes.

Seen this way, supply chains are not just logistics. They are the outward expression of two underlying networks:

- **Structure** (Demand Network)  
- **Transformation** (Production Network)

The Production Network is the part that has been missing from economic representation. It is the function that turns structure into reality, and the medium through which innovation takes effect.

## 3. Cash Polarity

Every act of production involves two flows: a flow of quantity and a flow of money. These flows move in opposite directions. When something moves downstream to be consumed or transformed, money moves upstream to pay for it. This directional relationship is **cash polarity**.

Polarity is not a financial convention. It is a physical fact of exchange. A unit of quantity moves one way; the payment for it moves the other. Representing this explicitly removes the need for role‑based semantics such as customer, supplier, creditor, or debtor. A participant’s role is determined entirely by the direction of flow at the moment of exchange.

Once polarity is introduced, it propagates through the entire system. Every transaction has a direction, and every participant has a vector in that field. This has four immediate consequences:

1. **Orders disappear.** A sales order and a purchase order are the same thing with opposite polarity. Flipping the direction of flow converts one into the other. There is no need for separate constructs.  
2. **Customers and suppliers disappear.** A participant is simply a Subject with a vector. Whether they are “buying” or “selling” is determined by the direction of the transaction, not by their identity.  
3. **Ledgers disappear.** Sales, purchase, and nominal ledgers are all directional partitions of the same flow. Once polarity is explicit, these partitions are unnecessary. The balance sheet becomes a continuous expression of net flow.  
4. **Supply‑chain communication becomes mechanical.** Because a transaction can be inverted by flipping polarity, downstream demand can be turned into upstream supply without translation. This provides the foundation for hyper‑efficient communication across both the Demand Network and the Production Network.

![Figure 2 — Cash Polarity](fig2-cash-polarity.png)

## 4. Subjects and Namespaces

### 4.1 Why Subjects Exist

Once cash polarity is introduced, the traditional roles of customer, supplier, vendor, contact, and resource become unnecessary. A participant’s role in any transaction is determined entirely by the direction of flow. What remains is the need for a single, stable representation of identity.

This representation is the **Subject**. A Subject is an actor in the system. It may be an organisation, a department, a team, a machine, a person, or a virtual entity such as an account or wallet. All participants in production and exchange are Subjects.

### 4.2 Why Subjects Need Structure

Identity in production is not flat. Real organisations have hierarchy, grouping, and cross‑cutting classifications. A single actor may belong to multiple contexts: a machine belongs to a production line and to a maintenance group; a supermarket chain belongs to a retail channel and to a distribution network.

Traditional ERP systems handle this by creating multiple role‑specific tables and classification systems. This fragments identity and forces the system to maintain several inconsistent representations of the same actor. To avoid this, Subjects must have structure. They must live in a namespace that reflects how identity is organised in practice.

### 4.3 The Subject Namespace

The Subject Namespace is a directed acyclic graph (**DAG**). Each Subject has a position in this graph. Internal nodes represent structural Subjects such as organisations, divisions, or departments. Leaf nodes represent real or virtual Subjects such as machines, individuals, or accounts.

Because the namespace is a DAG rather than a tree, a Subject may have multiple parents. This allows cross‑cutting classifications, shared entities, and multi‑channel structures to be represented without duplication. A single Subject can appear in several contexts without being copied or re‑typed.

The namespace replaces the need for multiple identity tables. It becomes the single source of identity for the entire system.

### 4.4 The Three Subject Types

The Subject model uses three primitives:

- **Structural Subjects**: Provide hierarchy and grouping. Examples: work groups, departments, teams, locations.  
- **Real Subjects**: Represent physical actors. Examples: machines, people, production assets.  
- **Virtual Subjects**: Represent abstract actors. Examples: business entities such as companies and sole traders, bank accounts and crypto wallets.

These three types are sufficient to model all identity structures found in production and distribution. A machine, a person, a supermarket chain, and a Bitcoin wallet are all Subjects because they are all actors with positions in the namespace. Their behaviour is determined by polarity and structure, not by their real‑world category.

### 4.5 SPO Revisited

The SPO triad—Subject, Project, Object—describes the mechanics of production:

- A **Subject** performs work  
- within a **Project**  
- on an **Object**

This triad only works when Subjects have structure. Without the namespace, Subjects cannot be addressed consistently, Projects cannot be owned cleanly, and Objects cannot be assigned unambiguously. With the namespace, the triad becomes stable and universal.

### 4.6 Consequences for ERP Schema Design

The Subject Namespace eliminates entire categories of ERP schema design. Because identity is unified, the following constructs become unnecessary:

- Customer tables  
- Vendor tables  
- Contact tables  
- Resource tables  
- Location tables  
- Dimension tables  
- Responsibility centres  
- Salesperson tables  
- Work centres  
- Production lines  
- Channel classifications  
- Industry‑specific identity structures  

All of these, and more, are replaced by:

- **Subject**  
- **Subject Type** (structural, real, virtual)  
- **Namespace DAG**

For example, an ERP built on this model would not need a Resource table. Machines, people, and production assets are simply Subjects placed under structural nodes such as “Machines”, “Shop Floor”, or “Assembly”. The namespace provides the structure; polarity provides the roles; SPO provides the mechanics. Identity becomes unified, stable, and role‑free. The namespace becomes the identity model for production and exchange.

### 4.7 Implementation Note

This model is not theoretical. A complete implementation of the Subject Namespace exists in the Trade Control system, demonstrating that three Subject types and a namespace DAG are sufficient to model the full range of identity structures found in real production environments.[^2]

## 5. The Transaction‑Grained Balance Sheet

### 5.1 Why the Traditional Balance Sheet Is Discontinuous

Conventional accounting treats the balance sheet as a periodic snapshot. It is reconstructed at arbitrary intervals—month‑end, quarter‑end, year‑end—using journals, adjustments, classifications, and closing entries. These operations are not part of the business; they are part of the reporting cycle. The balance sheet is therefore discontinuous: it jumps from one reconstructed state to the next. This discontinuity is a consequence of the ledger architecture, not of economic reality.

### 5.2 Transaction‑Grain and the Removal of Periodicity

In a transaction‑grain system, every transaction is a state transition.

- There is no reconstruction step.  
- There is no periodic boundary.  
- There is no need for journals or adjustments to “close” anything.

The system evolves continuously:

- each transaction changes balances  
- each change is directional (polarity)  
- each change has endpoints (Subjects)  
- each change is structurally located (namespace)

Because the ledger is granular, the balance sheet becomes a continuous object. There is no conceptual difference between “year‑end” and “ten minutes ago”.

### 5.3 The Balance Sheet as a State Machine

Double‑Entry Book‑Keeping (**DEBK**) is the traditional accounting system used globally. In a separate paper, we prove a DEBK invariant: a relation that reconstructs profit after tax from balance‑sheet deltas alone.[^4]

The DEBK invariant shows that the balance sheet can be expressed purely in terms of:

- capital positions  
- capital movements  
- opening terms  
- a rounding residual  

All of these are defined as differences between two states of the system. None depend on the interval between those states.

Therefore:

> **The balance sheet is a state machine that evolves one transaction at a time.**

Assets, liabilities, and equity are not periodic constructs. They are positions in the state space. Transactions move the system from state \(Sₙ\) to state \(Sₙ₊₁\). The invariant holds for any two states, regardless of when they occur.

![Figure 3 — State Transitions on the Balance Sheet](fig3-state-transitions.png)

### 5.4 Capital as a Derived Quantity

Capital does not need to be stored or journalled. At any timestamp it is simply:

> **Capital(𝑡) = Assets(𝑡) − Liabilities(𝑡)**

Because the ledger is transaction‑grain, assets and liabilities are always known. So capital is always known. The change in capital between two timestamps gives you the profit for that interval, once you account for tax and any explicit capital movements.

In this system, tax is not a period‑end adjustment—it is just another transaction. Its amount and timing are calculated directly from the order book and the full transaction history back to genesis. If any past transaction changes, the tax position, bank balance, receivables, payables, and capital all update immediately. This makes capital a live value, not a reconstructed one. And because it is available at every point in time, the balance sheet becomes forward‑looking: given any projected sequence of future transactions, the system can compute future assets, liabilities, capital, tax, and distributable reserves.

### 5.5 The DEBK Invariant at Transaction‑Grain

The DEBK invariant establishes that:

- profit after tax  
- capital movement  
- opening positions  
- the rounding residual  

are sufficient to reconcile any two balance‑sheet states.

Because the invariant is defined purely in terms of deltas, it holds for:

- two consecutive transactions  
- two arbitrary transactions  
- two arbitrary timestamps  
- two arbitrary balance‑sheet snapshots  

The invariant is time‑independent. It is a universal relation between states of the system. This is the mathematical foundation for treating the balance sheet as continuous.

### 5.6 Consequences for Accounting Practice

Once the balance sheet is understood as a state machine:

- year‑end becomes a timestamp, not a process  
- the P&L becomes a derived view, not a ledger  
- journals and adjustments become unnecessary  
- accruals and prepayments become explicit flows  
- the trial balance becomes redundant  
- the entire periodic accounting cycle collapses  

The business is no longer reconstructed at intervals. It is represented continuously. This is the natural consequence of transaction‑grain, polarity, structured Subjects, and the DEBK invariant.

### 5.7 Implications for Scheduling and Decision‑Making

Traditional scheduling algorithms operate with partial information. They can see tasks, durations, dependencies, and resources, but they cannot see the financial state of the business. They do not know the bank balance, the tax position, the liabilities, or the capital impact of the sequences they choose. As a result, even simple constraints such as “Do not exceed a £5,000 overdraft” are outside their scope.

In a transaction‑grained system, this limitation disappears. Every transaction updates assets, liabilities, capital, tax, and cashflow immediately. If any historical transaction changes, the entire forward projection updates with it. The balance sheet is continuous, not periodic.

This gives a scheduler access to the full economic state of the business at every timestamp. It can evaluate the financial consequences of alternative sequences directly from the balance sheet, rather than through approximations or external models. Decisions can therefore be made in terms of capital, tax exposure, cashflow, and profitability, not just feasibility.

This changes what a scheduler can do. It can respond to instructions such as:

- “Do not breach the overdraft limit.”  
- “Minimise taxable profit this quarter.”  
- “Tax is irrelevant; prioritise launch Z.”  
- “Maximise distributable reserves by date Y.”

Because Projects in the recursive SPO sense have real financial footprints, their scheduling choices alter the balance sheet directly. The scheduler is no longer operating on an abstract plan; it is operating on the business itself. The result is a unified operational–financial decision engine. Scheduling becomes an economic activity, not just a resource‑allocation exercise.

In the SPO model, a Project is not a task list but a projection of a Subject’s intention. Because these projections have direct balance‑sheet effects, scheduling becomes a way of expressing what the business wants. The scheduler is therefore optimising not only for feasibility but for the Subject’s actual objectives, which are reflected immediately in the economic state of the system.

## 6. Innovation and Price Discovery in Recursive Networks

### 6.1 The Dual Structure of a Supply Chain

A supply chain consists of two interconnected networks:

- **Demand Network** — the projection of interfaces that define what must be produced.  
- **Production Network** — the transformations that produce those interfaces.

These networks are **mutually recursive**. The Demand Network requires transformations; the Production Network requires tools and resources that originate in other Demand Networks. This recursion is structural and is reflected directly in operational systems such as ERP, where operations are attached to BOM items and resources belong to different supply chains.

### 6.2 Price Discovery Inside the Recursion

Consumer price is typically expressed as:

> **Price = Cost + Margin**

constrained by competition. Sustainable reductions in price require reductions in **cost**, which depend on improvements in the Production Network. These improvements rely on tools, processes, and capabilities supplied by other industries, each with their own recursive structure. Thus, the price of any component is shaped by transformations across multiple interconnected Production Networks. Price discovery is therefore a **recursive process**, even if this recursion is not represented explicitly.

### 6.3 The Historical Absence of Recursion

Historically, only the Demand Network was visible. The Production Network was treated as an external concern, and its recursive structure was not represented. This led to the emergence of **two separate price discovery mechanisms**:

1. **Consumer price**, determined within the Demand Network.  
2. **Producer price**, determined externally through financial investment.

Innovation was funded through capital markets rather than through the recursive structure of production.

### 6.4 A Mechanical Illustration: C₁ and C₂

Consider two manufacturers of the same component.

#### C₁ — Innovation‑priced manufacturer

Price:

> **P₁ = C₁ + M + I**

Innovation is funded through the recursive mechanism: revenue from the Demand Network supports improvements in the Production Network.

#### C₂ — Capital‑funded manufacturer

Initial price:

> **P₂ = C₂ + M − S**

where **S** is a capital subsidy. Recursion is bypassed. The artificially lower price allows C₂ to win orders. C₁ loses market share, loses cashflow, and cannot fund its own Production Network. C₁ exits the market. The recursive mechanism is removed.

After the initial subsidy, C₂’s price becomes:

> **P₂ = C₂ + M + D**

The capital subsidy is replaced by a permanent requirement for surplus extraction. Productive capability is now priced according to the yield demanded by external investors rather than by transformations within the Production Network.

### 6.5 Structural Consequences of Bypassing Recursion

This sequence has two mechanical consequences:

1. **The recursive Demand–Production mechanism is displaced.** Innovation is no longer priced through production but through capital.  
2. **The economy becomes path‑dependent on capital markets.** The mechanism that would have priced innovation through production has been eliminated.

The existence of two price discovery systems is therefore not fundamental. It is the result of recursion being broken.

### 6.6 Restoring Recursion

Once the recursion between Demand and Production Networks is made explicit, the separation between consumer price and producer price is no longer necessary. Every supplier—of materials, tools, or services—has its own recursive structure. All prices arise from transformations within Production Networks. The distinction between consumer price and producer price is therefore an artefact of the historical absence of recursion in the representation of supply chains.

### 6.7 Unification of Price Discovery

When recursion is restored:

- innovation is priced through the transformations that depend on it  
- the cost of productive capability is determined within the Production Network  
- external capital markets are no longer required to set producer prices  
- the two historical price discovery systems collapse into one  

This leads to the central deduction:

> **Every price is ultimately a recursive function of transformations.**

This unification provides the foundation for reconsidering the role of capital in the balance sheet, which is addressed in the following section.

## 7. Restoring Recursion: The Transaction‑Grained Balance Sheet

### 7.1 The Requirement for a Recursive State Representation

A recursive firm requires a recursive state representation. The continuous balance sheet introduced in Section 5 expresses every transaction as a state transition, allowing the firm to observe:

- cost evolution  
- innovation yield  
- transformation propagation  
- tax leakage  
- recursive dependencies between Demand and Production Networks  

Without this representation, the recursive mechanism described in Section 6 cannot operate. A firm that cannot see its own recursion cannot survive long enough for recursion to run.

### 7.2 The Dynamics of a Recursive Firm

Let a firm **C₁** have:

- **C₁₍ₜ₎**: cost at time \(t\)  
- **M**: margin  
- **I₁₍ₜ₎**: innovation expenditure  
- **D**: dividend obligation (for comparison with C₂)  
- **P₁₍ₜ₎**: price  

For a recursive firm (C₁):

> **P₁₍ₜ₎ = C₁₍ₜ₎ + M + I₁₍ₜ₎**

Innovation reduces future cost:

> **C₁₍ₜ₊₁₎ = C₁₍ₜ₎ − f(I₁₍ₜ₎)**, with **f(I) > 0** for all **I > 0**.

The continuous balance sheet records each transformation as a transaction, so the firm can measure \(f(I₁₍ₜ₎)\) directly. This allows it to reinvest optimally and minimise profit (and therefore tax). The recursive structure is self‑reinforcing:

- **I₁₍ₜ₊₁₎ ≥ I₁₍ₜ₎**  
- **C₁₍ₜ₊₁₎ < C₁₍ₜ₎**

### 7.3 The Dynamics of a Dividend‑Burdened Firm

For a capital‑funded firm (C₂):

> **P₂₍ₜ₎ = C₂₍ₜ₎ + M + D**

Innovation is secondary to dividend obligations:

> **C₂₍ₜ₊₁₎ = C₂₍ₜ₎ − g(I₂₍ₜ₎)**

where \(g(I₂₍ₜ₎) ≈ 0\) because \(I₂₍ₜ₎ \ll I₁₍ₜ₎\). Tax leakage is higher:

> **T₂₍ₜ₎ = T(M + D)**

Thus:

- **C₂₍ₜ₊₁₎ ≈ C₂₍ₜ₎**

C₂’s cost stagnates; C₁’s cost falls.

### 7.4 The Cross‑Over Point

The long‑term price trajectories are:

- **P₁₍ₜ₊₁₎ = C₁₍ₜ₊₁₎ + M + I₁₍ₜ₊₁₎**  
- **P₂₍ₜ₊₁₎ = C₂₍ₜ₊₁₎ + M + D**

Since:

- \(f(I₁₍ₜ₎)\) compounds  
- **D** is permanent  
- **T₂₍ₜ₎ > T₁₍ₜ₎**  
- **I₁₍ₜ₊₁₎ ≥ I₁₍ₜ₎**

there exists a time \(t^\*\) such that:

> **P₁₍ₜ^\*₎ < P₂₍ₜ^\*₎**

and for all \(t > t^\*\):

> **P₁₍ₜ₎ < P₂₍ₜ₎**

This is the **mechanical restoration of recursion**. Once the recursive mechanism runs, the recursive firm dominates.

![Figure 4 — Turning‑Point Graph for C₁ and C₂](fig4-turning-point.png)

### 7.5 The Survival Condition

The only requirement is:

> **C₁ survives until \(t^\*\).**

C₁’s economics are superior, but without a recursive state representation, C₁ cannot:

- measure innovation yield  
- observe cost trajectory  
- minimise tax leakage  
- demonstrate long‑term advantage  
- withstand early distortion from capital  

C₁ dies not because it is inefficient, but because it is **blind**.

### 7.6 The Transaction‑Grained Balance Sheet as a Survival Mechanism

The transaction‑grained balance sheet provides the minimum information required for C₁ to survive:

- every transformation recorded as a transaction  
- every transaction updating continuous state  
- innovation yield measurable  
- cost evolution visible  
- tax leakage controllable  
- recursive dependencies explicit  
- transformation pricing accurate  
- recursion able to run  

Formally:

> **TGBS ⇒ C₁ survives ⇒ P₁₍ₜ₎ < P₂₍ₜ₎**

This is not a conceptual improvement. It is a **functional requirement** for recursion to operate.

### 7.7 Unification of Price Discovery

Once recursion is restored:

- innovation is priced through transformations  
- tools and materials are priced identically  
- surplus extraction is no longer structurally required  
- the two historical price systems collapse into one  

This yields the central unification result:

> **Every price is a recursive function of transformations.**

## 8. Multi‑Structural What‑If Scenarios

### 8.1 Projects as DAGs of Transformations

A Project is a directed acyclic graph:

> **Project = (Nodes = Transformations, Edges = Dependencies)**

Each transformation is a transaction. Each transaction updates the continuous balance sheet. Therefore:

> **Project ⇒ Sequence of StateTransitions**

A Project is not a Subject. A Project is a **projection** by a Subject, instantiated as an interface that expresses an act of production.

### 8.2 Why Projects Appear on the Balance Sheet

A Project:

- consumes resources  
- creates obligations  
- generates cashflow  
- affects VAT  
- affects business tax  
- affects reserves  
- affects feasibility under constraints  
- interacts with all other Projects  

Therefore a Project is **ledger‑visible**:

> **Project ∈ BalanceSheetInterfaces**

The balance sheet records the consequences of the projection.

### 8.3 Simulation Mode: Executing Future Transactions

A Project with status = Simulation or Quote has:

- defined transformations  
- defined timing  
- defined resource usage  
- defined cashflow  
- defined VAT consequences  
- defined tax consequences  

but its transactions are not yet committed.

Simulation is:

> **Sim(Project, State₍ₜ₎) = State₍ₜ₎ + Σ(ProjectTransactions)**

This produces a **projected state trajectory**, not a forecast. It is the same execution logic as live transactions, but applied to a copy of the state.

### 8.4 VAT and Business Tax as State Transitions

VAT and business tax are not external calculations. They are **transactions** that arise from the Project’s transformations. Simulation therefore includes:

- **VATAccrual(Project)**  
- **BusinessTaxAccrual(Project)**  

These update the projected bank balance and reserves. This is why simulation produces a **complete** future balance sheet, not a partial one.

### 8.5 Constraints: Overdraft, Reserves, Commitments

Simulation is subject to feasibility constraints such as:

- **BankBalance₍ₜ₎ ≥ OverdraftLimit**  
- **Reserves₍ₜ₎ ≥ MinimumReserve**

These constraints must hold at **every** step of the simulated trajectory:

> **Constraint(State₍ₖ₎) = true for all k ∈ [t, t + n]**

If a Project violates a constraint at any point, it is not feasible. This is the first time feasibility is defined as a **state‑trajectory property**, not a scalar budget.

### 8.6 Scheduling the Balance Sheet Itself

Because the balance sheet is a state machine, the scheduler can:

- move Project transactions in time  
- reorder independent transformations  
- adjust internal transfers  
- shift VAT and tax accrual points  
- interleave Projects  
- resolve resource contention  
- maintain feasibility under constraints  

Formally:

> **Find Schedule(Project) such that Constraint(State₍ₖ₎) holds and interference with other Projects is minimised.**

This is **scheduling the balance sheet**, not just scheduling tasks. The scheduler is not optimising a Gantt chart. It is optimising the **state trajectory** of the firm.

### 8.7 Applying the Schedule Back to the Projects

Once a feasible schedule is found:

- the adjusted timings  
- the adjusted cashflows  
- the adjusted VAT and tax points  
- the adjusted internal transfers  

can be written back to the Project.

If the Project is then released:

- its transactions become live  
- the simulated state becomes the real state  
- the continuous balance sheet updates accordingly  

Formally:

> **Release(Project) ⇒ State₍ₜ₊₁₎ = Sim(Project, State₍ₜ₎)**

If there is only one Project DAG (e.g. an aeroplane with all its parts), then:

> **Sim(Project) = LiveStateAfterRelease**

Simulation and reality coincide.

### 8.8 Gestalt Costing: The Whole‑System View

Gestalt Costing is the execution of a Project DAG on the continuous balance sheet, producing a projected state trajectory that includes:

- cashflow  
- VAT  
- business tax  
- inventory  
- liabilities  
- reserves  
- timing effects  
- resource contention  
- interference with other Projects  
- feasibility under constraints  

Formally:

> **Cost(Project) = StateAfter(Project) − StateBefore(Project)**

This recursive cost function is a state delta, not a scalar.

### 8.9 Why Gestalt Costing Restores Recursion in Practice

Section 7 showed:

> **TGBS ⇒ C₁ survives ⇒ P₁₍ₜ₎ < P₂₍ₜ₎**

Section 8 now shows:

> **TGBS + GestaltCosting ⇒ RecursiveDecisionMaking**

Because Gestalt Costing allows a recursive firm to:

- evaluate future acts of production  
- evaluate feasibility under constraints  
- evaluate VAT and tax consequences  
- evaluate sequencing  
- evaluate interference with all other commitments  
- evaluate the entire state trajectory  

This is the operational expression of recursion. It is how a recursive firm **computes the future**.

### 8.10 Trade Control Implementation

Here is the base for the live balance sheet:

- [Cash.vwStatementBase](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwStatementBase.sql)

And this integrates a simulation:

- [Cash.vwStatementWhatIf](https://github.com/TradeControl/sqlnode/blob/HEAD/src/tcNodeDb4/Cash/Views/vwStatementWhatIf.sql)

## 9. Implications

### 9.1 Costing Becomes State‑Based

Once cost is defined as:

> **Cost(Project) = StateAfter − StateBefore**

then costing becomes a property of the state machine. Cost depends on:

- timing  
- constraints  
- interactions with other Projects  
- VAT and tax points  
- resource contention  

Implication:

> **Costing = StateMachineEvaluation**

Scalar costing cannot represent this behaviour.

### 9.2 Pricing Converges to Transformation Price

From the C₁/C₂ divergence presented in Section 7:

> **P₁₍ₜ₎ < P₂₍ₜ₎ for t > t^\***

Once recursion runs:

- innovation is priced through transformations  
- tools and materials follow the same logic  
- leakage is minimised  
- tax is minimised  

Implication:

> **Price = TransformationFunction**

The historical split between “cost‑plus” and “market price” collapses.

### 9.3 The Firm Behaves as a Dynamical System

With:

- a continuous balance sheet  
- transaction‑grained updates  
- simulation  
- scheduling  
- constraints  

the firm behaves as:

> **Firm = StateMachine(Transformations, Constraints)**

Implications:

- planning = simulation  
- scheduling = optimisation  
- costing = state‑delta  
- feasibility = trajectory‑based  

This is a shift from static accounting to dynamic control.

### 9.4 Capital’s Structural Role Reduces

From the recursive advantage:

- C₁ reinvests  
- C₁ compounds innovation  
- C₁ minimises leakage  
- C₁ minimises tax  
- C₁ out‑competes dividend‑burdened firms  

Capital becomes:

> **Capital = LiquidityProvider**

not a structural determinant of the firm.

Implications:

- ownership and extraction lose mechanical justification  
- liquidity remains useful  
- dividends do not drive long‑term performance  

### 9.5 The Economy Becomes Computable

Given:

- every transformation is a transaction  
- every transaction updates state  
- every Project is a DAG  
- every DAG is executable  
- every execution is simulatable  
- every simulation is schedulable  

the production side of the economy becomes:

> **Economy = GraphOfTransformations**

Implications:

- industrial behaviour is computable  
- feasibility is a property of state trajectories  
- optimisation is possible at the system level  

### 9.6 Summary

The mechanical consequences of Sections 5–8 are:

- costing becomes recursive  
- pricing becomes unified  
- firms become dynamical systems  
- capital becomes optional  
- the economy becomes computable  

## 10. Conclusion

This paper has shown that once the balance sheet is made continuous and transaction‑grained, the behaviour of a firm becomes mechanically clear. Transformations update state. Projects are executable graphs of those transformations. Simulation produces future state trajectories. Scheduling adjusts those trajectories to satisfy constraints. Cost becomes a state delta. Price becomes a function of transformations.

The divergence between recursive firms and dividend‑burdened firms follows directly from these mechanics. A recursive firm that can see and evaluate its own state transitions will compound innovation, minimise leakage, and outperform firms constrained by extraction. This is not a matter of policy or preference. It is a structural consequence of recursion.

Gestalt Costing provides the operational mechanism. By executing projected transformations on the balance sheet, a firm can evaluate future acts of production with the same logic it uses for live operations. Simulation and reality become two modes of the same system.

The implications are straightforward. Costing becomes recursive. Pricing becomes unified. Firms behave as dynamical systems. Capital becomes optional. Production becomes a computable graph of transformations. The machinery is simple. The consequences are not. But once the balance sheet is allowed to express the underlying structure of production, the behaviour of the firm—and the economy built from such firms—follows directly from the logic of state transitions.

## Licence

![Creative Commons](https://i.creativecommons.org/l/by-nd/4.0/88x31.png)

Licensed by I.A. Monnox under a [Creative Commons Attribution‑NoDerivatives 4.0 International License](http://creativecommons.org/licenses/by-nd/4.0/).

[^1]: Monnox, I. (2019). *Theory of Production*.  
[^2]: Monnox, I. (2026). *Abstraction as Production: How Components Realise Meaning in Real and Virtual Systems*.  
[^3]: Womack, J. P., & Jones, D. T. (2003). *Lean Thinking*.  
[^4]: Monnox, I. (2026). *Cash Statement Proofs (DEBK Invariants)*.
