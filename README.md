# Keeler Theorem (Futurama Mind-Switching Theorem)

This notebook (`keeler_theorem.ipynb`) presents a mathematical and computational exploration of the **Futurama Mind-Switching Theorem**, also known as the **Keeler Theorem**.

---

## Problem Setup

In the Futurama universe, a sequence of mind-swap operations can arbitrarily permute minds across bodies, producing a scrambled configuration of body–mind assignments.

The central question is:

> What is the minimum number of additional bodies required to guarantee that any such scrambled configuration can be fully restored to the original state?

---

## Keeler (Futurama) Theorem

The theorem states that:

> **Two additional bodies are sufficient to undo any sequence of mind swaps, no matter how complicated the resulting permutation is.**

Equivalently, any permutation of minds over bodies can be reduced back to the identity configuration using swap operations involving just two auxiliary bodies.

---

## Approach in this notebook

We proceed in two complementary steps:

1. **Theoretical justification:**  
   We present a rigorous explanation of why two extra bodies are sufficient to generate enough transpositions to reverse any permutation of minds.

2. **Computational verification:**  
   We implement the swap operations explicitly and simulate their action step-by-step on the body–mind configuration.

---

## What this notebook does

In this notebook we:

- Model body–mind assignments as permutations
- Simulate sequences of swaps computationally
- Track the full evolution of the system step-by-step
- Verify that the final configuration returns to the original (body, mind) pairing when two auxiliary bodies are included

---

## Result

We prove the Keeler Theorem theoretically and then confirm it computationally by explicitly simulating the swap sequence, showing that the system is restored to its initial configuration.
Additionally, we show that it is possible to transform any initial configuration of (mind, body) pairs into any other configuration using only two additional people.

---

## Implementation

The simulation is implemented in Python using:

- dictionaries to represent body–mind mappings
- sequential swap operations

---

## Goal

The goal is to connect the abstract group-theoretic structure behind mind-swapping operations with an explicit computational realization, making the theorem both provable and observable.
