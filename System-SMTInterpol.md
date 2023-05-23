SMTInterpol
===========

People
------

The main developer of SMTInterpol is Jochen Hoenicke.
Other major parts have been written by Jürgen Christ, Elisabeth Henkel, Alexander Nutz, and Tanja Schindler.
See the official webpage for a list of contributors.

Short Description
-----------------

SMTInterpol is an interpolating SMT solver.
The solver supports all combinations of the theories of uninterpreted functions, linear real arithmetic, linear integer arithmetic, mixed linear real and integer arithmetic, arrays including constant arrays, and datatypes.
It also supports their quantified fragments.
In addition to satisfiability checks, SMTInterpol can provide interpolants, unsat cores, proofs, and models where applicable.

SMTInterpol has mostly been developed in the [Software Engineering group](https://swt.informatik.uni-freiburg.de/) at the [University of Freiburg](https://uni-freiburg.de/).

Capabilities
------------

- [x] Proving
- [x] Model finding

Input Language
--------------

The input format is [SMT-LIB 2.6](https://github.com/EuroProofNet/ATP/wiki/Format-SMT-LIB).
Additional non-standard commands, in particular for interpolation, are described on the webpage.

Output
------

SMTInterpol produces output according to the [SMT-LIB reporting standard](https://github.com/EuroProofNet/ATP/wiki/Format-SMT-LIB#reporting).

Proof Format
------------

SMTInterpol outputs proofs in the [RESOLUTE](https://ultimate.informatik.uni-freiburg.de/smtinterpol/proof-format.html) format, a simple resolution-based format.

Official Page
-------------

https://ultimate.informatik.uni-freiburg.de/smtinterpol/

Other relevant information
--------------------------

SMTInterpol is tightly integrated in the open-source model checking framework [Ultimate](https://www.ultimate-pa.org/).

SMTInterpol regularly participates in the [SMT-COMP](https://smt-comp.github.io).

SMTInterpol is written in Java, and only requires Java 8 JRE or higher to run.
It is open-source and licensed under LGPL version 3.
The code is [available on GitHub](https://github.com/ultimate-pa/smtinterpol).

Status
------

Maintained

References
----------

Jürgen Christ, Jochen Hoenicke, and Alexander Nutz. SMTInterpol: An Interpolating SMT Solver. In SPIN 2012.
DOI: https://doi.org/10.1007/978-3-642-31759-0_19

For a list of publications related to SMTInterpol, see the official webpage.

Tools
-----

A [proof checker](https://ultimate.informatik.uni-freiburg.de/smtinterpol/online/proof.html) for SMTInterpol's proof format is available.
