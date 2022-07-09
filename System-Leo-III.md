# Leo-III

## People

Christoph Benzmüller, Alexander Steen, Max Wisniewski.

## Short Description

Leo-III is an automated theorem prover for (polymorphic) higher-order logic. It is based on a paramodulation calculus with ordering constraints and, in tradition of its predecessor [LEO-II](../Solver-and-Prover-LEO-II), heavily relies on cooperation with external (mostly first-order) theorem provers for increased performance. Nevertheless, Leo-III can also be used as a stand-alone prover without employing any external cooperation.
In addition for its HOL reasoning capabilities, Leo-III supports reasoning in many non-classical logics, e.g., quantified modal logics.

Leo-III is developed at Freie Universität Berlin (2014 - 2018), the University of Luxembourg (2018 - 2021) and the University of Greifswald (since 2022).

Leo-III is open-source and licensed under the BSD 3-clause "New" or "Revised" License. 

## Capabilities

- [X] Proving
- [ ] Model finding

## Input Language

Leo-III supports all common [TPTP](../Format-TPTP) dialects, including FOF, TFF, and THF as well as their rank-1 polymorphic derivatives.
This corresponds to classical (unsorted and many-sorted) first-order logic and higher-order logics, respectively. Also, Leo-III supports some basic arithmetics and reasoning with choice.

Furthermore, Leo-III is the first ATP system to support the [non-classical TPTP format](../Format-TPTP#NCL), supporting first-order modal logics, deontic logics and epistemic logics, see [the Leo-III documentation](https://github.com/leoprover/Leo-III/blob/master/USAGE.md#modal-logic-reasoning) for details.

[//]: # "Format-In-TPTP"

## Output

How can a user interpret the output of the system easily (top-level perspective)?
If you are following a standard (like TPTP SZS or SMT-Lib) just say so.
If not, you can provide a table with common outputs (please adjust the following template as you see fit):

| Output | Meaning |
| --- | --- |
| `Heureka x! ` | The system found a proof for input file `x`. |
| `No can do x` | The system did not succeed in establishing any result for input file `x`. |
| `Error error` | Something went wrong. |

## Proof Format

LEO-II can output proofs in the [TPTP](../Format-TPTP) format.

[//]: # "Format-Out-TPTP"

## Official Page

[Provide here a link to the tool and its documentation](https://github.com/leoprover/Leo-III)

## Other relevant information


Leo-III is written in the Scala programming language.

From 2014 - 2018, it was supported by the German National Research Foundation (DFG) under project BE 2501/11-1 (Leo-III).
Leo-III may be cited with DOI [10.5281/zenodo.4435994](https://doi.org/10.5281/zenodo.4435994).

Leo-III is included in the Sledgehammer tool of Isabelle/HOL.

## Status

Maintained

## References

If possible, give a list of papers/documents (preferrably via DOIs) that give further details to the system.

