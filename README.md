# Engineering Notes & Applied Models

This repository contains a set of engineering papers that relate to the architecture, behaviour, and design principles used within the [Trade Control system](https://github.com/tradecontrol). Each paper examines a specific system or domain using the same underlying approach: describe the components, define the interactions, and analyse the resulting behaviour.

The papers fall into two categories:

## 1. System‑Facing Notes

Documents that relate directly to the structure or operation of Trade Control, its execution model, or its design assumptions.

### [Production Theory (SPO)](SPO/production-theory.md)

A paper on how abstraction drives component design and system behaviour. Although written in general terms, it reflects the same architectural logic used throughout Trade Control.

### [Applied Production Theory (APT)](APT/apt.md)

A transaction‑grained framework for operating a recursive firm inside a capitalist economy.  

### [Cash Statement Proofs (DEBK Invariants)](DEBK/debk.md)

Formal proofs showing that profit after tax can be reconstructed from balance‑sheet deltas alone.  

## 2. Cross‑Domain Applied Models

Documents that apply the same architectural reasoning to systems outside software, demonstrating how the approach behaves in unrelated domains.

### [The Milk‑Fat Globule Membrane as a Produced Interface](MFGM/mfgm.md)

A worked example showing how the same component‑interaction model can be applied to a biological membrane system. Included here as an illustration of cross‑domain behaviour using the same engineering method.

## Purpose

Each paper is a structured engineering analyses of systems, written in the same style and discipline as technical documentation. Their role is to clarify how the architecture behaves, both within Trade Control and in external systems where the same method applies.

Additional papers will be added as the architecture is extended or applied to new domains.

## Related Work

These notes complement the operational documentation of the Trade Control system.

For the deployed system and user‑facing materials, see:

[tradecontrol.github.io](https://tradecontrol.github.io)

## Licence

![Creative Commons](https://i.creativecommons.org/l/by-nd/4.0/88x31.png)

Licenced by I.A.Monnox under a [Creative Commons Attribution-NoDerivatives 4.0 International License](http://creativecommons.org/licenses/by-nd/4.0/)
