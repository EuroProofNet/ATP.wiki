# Princess

## People

Princess was originally designed and is maintained by Philipp
Rümmer. Further contributors are Peter Backeman, Peter Baumgartner,
Angelo Brillout, Zafer Esen, Amanda Stjerna.


## Short Description

Princess is a theorem prover (aka SMT Solver) for Presburger
arithmetic with uninterpreted predicates, written entirely in
Scala. Princess can reason about problems in integer arithmetic,
augmented with predicates that can be axiomatised arbitrarily. Such
problems can contain arbitrary quantifiers to express that some
formula is supposed to hold for all or for some integers. Princess
also contains theory modules for, among others, non-linear arithmetic,
rationals, bit-vectors, arrays, heaps, algebraic data-types, strings.

## Capabilities

- [X] Proving
- [X] Model finding

## Input Language

Princess can read input in three different formats:

* [SMT-LIB 2.6](Format-SMT-LIB), supporting EUF, LIA, NIA, LRA, NRA, bit-vectors, arrays, data-types, strings. Beyond the standard, also problems with heaps and sequences can be parsed. Quantifiers are supported.

* [TPTP](Format-TPTP), supporting CNF, FOF, TFF.

* [Princess (.pri)](http://www.philipp.ruemmer.org/princess-manual.shtml)

[//]: # "Format-In-SMT-LIB"
[//]: # "Format-In-TPTP"

## Output

The output notation corresponds to the input format:

* [[SMT-LIB reporting standard|Format-SMT-LIB#reporting]]

* [TPTP](Format-TPTP), SZS notation.

* Answers and models in the native Princess format.

## Proof Format

Princess can output proofs, and uses proofs internally to compute
Craig interpolants, but it does not yet output proofs in a
machine-readable format.

We plan to support the Alethe proof format in future versions.

## Official Page

http://www.philipp.ruemmer.org/princess.shtml

## Other relevant information

Princess is distributed under BSD 3-clause license. Since Princess is
implemented in Scala, it runs on any platform with a JVM. The main
application area of Princess is program verification. Princess is the
underlying SMT solver of the Horn solver Eldarica, and supported by
the Java-SMT library.

## Status

Maintained

## References

Philipp Rümmer: A Constraint Sequent Calculus for First-Order Logic with Linear Integer Arithmetic. LPAR 2008: 274-289. DOI: [10.1007/978-3-540-89439-1_20](https://doi.org/10.1007/978-3-540-89439-1_20).

