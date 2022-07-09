# EuroProofNet Automated Theorem Prover wiki

<img alt="" style="border-width:0; margin:0" width="35%" align="left" src="https://repository-images.githubusercontent.com/469755587/a181ecd6-d2ce-4921-a4ad-94c249a569cc"> [EuroProofNet](https://europroofnet.github.io/) is the European research network on digital proofs. EuroProofNet aims at boosting the interoperability and usability of proof systems. EuroProofNet is a [COST action](https://www.cost.eu/) started on November 2021 gathering more than 220 researchers from 30 different countries.

The aim of [working group 2 (WG 2)](https://europroofnet.github.io/wg2/) is to promote the output of detailed, checkable proofs from automated theorem provers. Work is under way for FOL/HOL theorem provers and SMT solvers, but the expressivity of their input languages renders the task significantly more complicated than e.g., in the propositional SAT world, with a higher need of coordination.

The main purpose of this wiki is to provide
* an inventory of automated theorem provers producing proofs
* description of proof formats
* an inventory of checking tools for these proof formats.

## How to contribute

The inventory of provers and proof formats is open, freely accessible, and community-driven. For its build-up we depend on contributions from everybody building or using ATP systems, input and output formats, or related tools. Please help to complete the inventory by adding an entry for a theorem proving system. 

Please see [[How to contribute]] for step-by-step instructions.

## List of Solvers and Provers

The following table contains all provers that are currently curated by the EuroProofNet ATP inventory. Please click on the prover name for its detailed profile.

| Name | License | Web site | Logic(s) | Formats | Status |
| --- | ------ | :------: | -------- | ------- | ------| 
| [[LEO-II\|System-LEO-II]] | BSD-3 | [[link]](http://leoprover.org) | HOL | TPTP (THF) | archived |
| [[Leo-III\|System-Leo-III]]| BSD-3 | [[link]](https://github.com/leoprover/Leo-III) | HOL/FOL+poly, others | TPTP (various) | maintained |
| [[veriT\|System-veriT]] | BSD-3 | [[link]](http://www.verit-solver.org/) | FOL/SMT | SMT-LIB 2.6 | maintained |

This is a draft table, subject to changes.

TODO: Abbreviations for logics?

## List of Input/Proof Formats

| Name | Input/Output? | Web site | Logic(s) | Status |
| ---- | -------- | -------- | -------- | ------ |
| [[Alethe\|Format-Alethe]] | Output | [[link]](https://gitlab.uliege.be/verit/alethe/) | FOL/SMT | under development |
| [[SMT-LIB\|Format-SMT-LIB]] | Input | [[link]](https://www.smt-lib.org/) | FOL/SMT/HOL | stable/maintained |
| [[TPTP\|Format-TPTP]] | Input+Output | [[link]](https://www.tptp.org/) | CNF/FOL/HOL | stable/maintained |
| [[Zipperposition\|Format-Zipperposition]] | Input+Output | [[link]](https://github.com/sneeuwballen/zipperposition) | FOL/HOL | stable/maintained |

## License

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/80x15.png" /></a> The contents of this repository are licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>. Please observe the respective author(s) of the individual page(s).
