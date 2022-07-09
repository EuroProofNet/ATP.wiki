# Solver/Prover Template

## Short Description

LEO-II is a standalone, resolution-based theorem prover for higher-order logic (HOL) designed for fruitful cooperation with specialist provers for natural fragments of higher-order logic. At present LEO-II can cooperate with [TPTP](../Format-TPTP) compliant first-order automated theorem provers such as [E](../Solver-and-Prover-E), [SPASS](../Solver-and-Prover-SPASS), [Gandalf](../Solver-and-Prover-Gandalf) and [Vampire](../Solver-and-Prover-Vampire).

LEO-II was developed by [Christoph Benzmüller](http://christoph-benzmueller.de), Frank Theiss and Nik Sultana. It is is implemented in Objective CAML and open-source under BSD 3-Clause License.

## Input Language

The input language is [TPTP THF](../Format-TPTP#THF), more precisely its monomorphic variant TH0. This corresponds to simply typed classical higher-order logic, including, e.g., quantification over functions and predicates. Additionally, LEO-II also supports reasoning with choice.

## Proof Format

LEO-II can output proofs in the [TSTP](../Format-TSTP) format.

## Official Page

http://leoprover.org/
GitHub page at https://github.com/leoprover/LEO-II

## Other relevant information

LEO-II was the winner of the THF division (automation of higher-order logic) at CASC-J5. LEO-II was the first theorem prover to support THF, FOF and CNF syntax.

The development of LEO-II was supported by the EPRSC grant EP/D070511/1 at Cambridge University, England. Subsequently the project received support from EU grant PIIF-GA-2008-219982 (THFTPTP) and the German BMBF project Verisoft XT. More recently, LEO-II has been supported by the DFG research grant BE 2501/6-1 ONTOLEO.

LEO-II is included in the Sledgehammer tool of Isabelle/HOL.

