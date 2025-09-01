# Goéland

## People

Goéland was initally designed by Julie Cailler. Further contributors are Johann Rosain, David Delahaye, Isaac Lluís, and others. 


## Short Description

Goéland is a concurrent automated theorem prover based on the tableau method for first-order logic. It explores branches in parallel, supports theory reasoning through Deduction Modulo Theory, and performs deskolemization, enabling it to export proofs to various proof assistants.

## Capabilities

- [x] Proving
- [ ] Model finding

## Input Language

The input format is [TPTP](Format-TPTP) FOF and TFF files.

[//]: # "Format-In-TPTP"

## Output

Goeland follows the [SZS reporting standard](Format-TPTP#SZS).

## Proof Format

Goéland provide proofs in multiple format:
* [TPTP](Format-TPTP), SZS notation
* [Rcoq](https://rocq-prover.org/)
* [LambdaPi](https://lambdapi.readthedocs.io/en/latest/)
* [SC-TPTP](https://github.com/SC-TPTP/sc-tptp)
* Answers in the native Goéland format

[//]: # "Format-Out-TPTP"

## Official Page

[https://github.com/GoelandProver/Goeland](https://github.com/GoelandProver/Goeland)

## Other relevant information

Goéland is licensed under the CeCILL 2.1 License. See [LICENSE](LICENSE).

Goéland must be called on a TPTP file. Running vanilla Goéland on `problem.p` can be done via the following command:
```console
$ ./_build/goeland problem.p
```

See [USAGE](https://github.com/GoelandProver/Goeland/blob/master/USAGE.md) for an overview of the useful options.


## Status

Maintained


## References

[CRDRB22] Julie Cailler, Johann Rosain, David Delahaye, Simon Robillard and Hinde
L. Bouziane, [Goéland: A Concurrent Tableau-Based Theorem Prover (System
Description)](https://doi.org/10.1007/978-3-031-10769-6_22).
In IJCAR22, 11th International Joint Conference on Automated Reasoning (Jasmin
Blanchette, Laura Kovács, Dirk Pattinson eds.), Springer, LNCS, volume 13385,
pp. 359-368, 2022.

[RBCH24] Johann Rosain, Richard Bonichon, Julie Cailler and Olivier Hermant,
[A Generic Deskolemization Strategy](https://doi.org/10.29007/g1tm).
In LPAR-25, 25th Conference on Logic for Programming, Artificial Intelligence
and Reasoning (Nikolaj Bjørner, Marijn Heule, Andrei Voronkov eds.),
EasyChair, EPiC Series in Computing, volume 100, pp. 246-263, 2024.

## Tools

Goéland is included as a background reasoner in the [Lisa](https://github.com/epfl-lara/lisa) proof assistant.
