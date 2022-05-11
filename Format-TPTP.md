# Format: TPTP (I/O)

## Short Description

Automated Theorem Proving (ATP) is an area of automated deduction that studies methods for 
proving and disproving conjecture formnulae with respect to given axioms formulae, and for 
showing sets of formulae to be unsatisfiable or satisfiable.
The formulae are written in some logic, including classical first-order, classical higher-order,
and non-classical logics.
The TPTP World is a well established infrastructure that supports research, development, and 
deployment of Automated Theorem Proving (ATP) systems.
The TPTP language is a human-readable, easily machine-parsable, flexible, and extensible language,
used for writing formulae in ATP problems and ATP solutions.
The syntax is Prolog-like.
The TPTP language is the de facto standard in the ATP community; most ATP systems read problems
and produce solutions in the language.
Problems from the TPTP Problem Library, written in the TPTP laguage, are used for the annual
CASC competition between ATP systems.

## Syntax

The top level building blocks of the TPTP language are *annotated formulae*.
An annotated formula has the form:

&nbsp;&nbsp;&nbsp;&nbsp;*language*`(`*name*`,`*role*`,`*formula*`,`*source*`,`*useful_info*`).`

The *language*s supported are clause normal form (`cnf`), first-order form (`fof`), typed 
first-order form (`tff`), and typed higher-order form (`thf`).
The *role*, e.g., `axiom`, `lemma`, `conjecture`, defines the use of the formula in an ATP system.
In the *formula*, terms and atoms follow Prolog conventions -
functions and predicates start with a lowercase letter or are `'single quoted'`, and
variables start with an uppercase letter.
The TPTP language also supports interpreted symbols, e.g., the truth constant `$true` and 
numbers such as `27`, `-99.66`.
The basic logical connectives are
`!`, `?`, `~`, `|`, `&`, `=>`, and `<=>`, 
for universal quantification, existential qantification, negation, disjunction, conjunction,
implication, and equivalence.
Equality and inequality are expressed as the infix operators `=` and `!=`.
The *source* and *useful_info% are optional.

The syntax of the TPTP languages is available in an
[extended BNF](http://www.tptp.org/TPTP/SyntaxBNF.html).

## Semantics

The TPTP language provides syntax, and leaves semantics to the logic being used.

## Other Information

## Example

An example annotated first-order formula, supplied from a file, is:
```
    fof(union,axiom,
        ( ! [X,A,B] :
            ( member(X,union(A,B))
          <=> ( member(X,A)
              | member(X,B) ) )
        file('SET006+0.ax',union),
        [description('Definition of union'), relevance(0.9)]).
```

## External Links

The TPTP World is available from [`https://www.tptp.org`](https://www.tptp.org).

