# Solver: veriT

## Short Description

veriT is an SMT (Satisfiability Modulo Theories) solver. It is open-source, proof-producing, and complete for quantifier-free formulas with uninterpreted functions and linear arithmetic on real numbers and integers. It also offers good support for quantifiers.

veriT is open-source and distributed under the BSD license.

## Input Language

The input format is [[SMT-LIB 2.6]](Format-SMT-LIB.md).  The language accepted by veriT corresponds to the quantified and unquantified logic with uninterpreted symbols and linear arithmetic.

## Proof Format

The input format is [[SMT-LIB 2.6]](Format-SMT-LIB.md).

## Official Page

[[The veriT web site is here]](https://www.veriT-solver.org)

## Other relevant information

veriT is used within the Sledgehammer module of Isabelle.  veriT's support for proofs, together with a reasonable efficiency, makes it very appropriate in this context.

veriT is also used in the SMT plug-in for Rodin, an Eclipse-based development environment for Event-B.  The plug-in allows to use SMT-solvers to discharge proof obligations.

veriT participates to the annual SMT competition [[SMT-COMP]](https://smt-comp.org).
