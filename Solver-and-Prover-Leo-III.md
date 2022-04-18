# Solver/Prover Template

## Short Description

Leo-III is an automated theorem prover for (polymorphic) higher-order logic. It is based on a paramodulation calculus with ordering constraints and, in tradition of its predecessor [LEO-II](../Solver-and-Prover-LEO-II), heavily relies on cooperation with external (mostly first-order) theorem provers for increased performance. Nevertheless, Leo-III can also be used as a stand-alone prover without employing any external cooperation.
In addition for its HOL reasoning capabilities, Leo-III supports reasoning in many non-classical logics, e.g., quantified modal logics.

Leo-III is developed by [Alexander Steen](https://www.alexandersteen.de/), Max Wisniewski and [Christoph Benzmüller](http://christoph-benzmueller.de/) at Freie Universität Berlin (2014 - 2018), the University of Luxembourg (2018 - 2021) and the University of Greifswald (since 2022).

Leo-III is open-source and licensed under the BSD 3-clause "New" or "Revised" License. 

## Input Language

Leo-III supports all common [TPTP](../Format-TPTP) dialects, including FOF, TFF, and THF as well as their rank-1 polymorphic derivatives.
This corresponds to classical (unsorted and many-sorted) first-order logic and higher-order logics, respectively. Also, Leo-III supports some basic arithmetics and reasoning with choice.

Furthermore, Leo-III is the first ATP system to support the [non-classical TPTP format](../Format-TPTP#NCL), supporting first-order modal logics, deontic logics and epistemic logics, see [the Leo-III documentation](https://github.com/leoprover/Leo-III/blob/master/USAGE.md#modal-logic-reasoning) for details.

## Proof Format

LEO-II can output proofs in the [TSTP](../Format-TSTP) format.

## Official Page

https://github.com/leoprover/Leo-III

## Other relevant information

Leo-III is written in the Scala programming language.

From 2014 - 2018, it was supported by the German National Research Foundation (DFG) under project BE 2501/11-1 (Leo-III).
Leo-III may be cited with DOI [10.5281/zenodo.4435994](https://doi.org/10.5281/zenodo.4435994).

Leo-III is included in the Sledgehammer tool of Isabelle/HOL.