# SMTCoq

## Author's Names
### Current team
* [Clark Barrett](http://www.cs.nyu.edu/~barrett) (Stanford University)
* [Valentin Blot](https://valentinblot.org/pro) (Inria Saclay - Île-de-France)
* Louise Dubois-de-Prisque (Inria Saclay - Île-de-France)
* [Guy Katz](http://stanford.edu/~guyk) (Stanford University)
* [Chantal Keller](https://www.lri.fr/~keller/index-en.html) (Université Paris-Saclay)
* [Andrew Reynolds](http://homepage.divms.uiowa.edu/~ajreynol) (The University of Iowa)
* [Cesare Tinelli](http://homepage.cs.uiowa.edu/~tinelli) (The University of Iowa)
* [Arjun Viswanathan](http://homepage.divms.uiowa.edu/~viswanathn) (The University of Iowa)

### Past contributors
* Mikaël Armand (Inria Sophia Antipolis)
* Amina Bousalem (Université Paris-Sud)
* Boris Djalal (Inria Saclay - Île-de-France)
* [Burak Ekici](http://ekiciburak.github.io/) (The University of Iowa)
* Germain Faure (Inria Saclay)
* Quentin Garchery (Université Paris-Sud, Inria Saclay - Île-de-France)
* [Benjamin Grégoire](https://www-sop.inria.fr/members/Benjamin.Gregoire/) (Inria Sophia Antipolis)
* Tianyi Liang (The University of Iowa)
* [Alain Mebsout](https://mebsout.github.io/) (OcamlPro)
* [Laurent Théry](https://www-sop.inria.fr/marelle/Laurent.Thery/moi.html) (Inria Sophia Antipolis)
* [Pierre Vial](https://pierrevial.github.io) (Inria Saclay - Île-de-France)
* [Benjamin Werner](http://www.lix.polytechnique.fr/Labo/Benjamin.Werner) (École polytechnique)

## One Line Description
SMTCoq is a proof checker written and proved in Coq for proofs coming from various SAT and SMT solvers.

## Short Description
SMTCoq is a [Coq](http://coq.inria.fr) plugin that checks proof witnesses coming from external SAT and SMT solvers. It provides:
* a certified checker for proof witnesses coming from the SAT solver [ZChaff](http://www.princeton.edu/~chaff/zchaff.html) and the SMT solvers [veriT](http://www.verit-solver.org) and [CVC4](http://cvc4.cs.stanford.edu/web). This checker increases the confidence in these tools by checking their answers a posteriori and allows to import new theroems proved by these solvers in Coq;
* decision procedures through new tactics that discharge some Coq goals to ZChaff, veriT, CVC4, and their combination.

It supports the following proof formats:
* lfsc
* verit2016
* ZChaff output

and a port to Alethe is under progress.

## Other Information

On top of SMTCoq, the ongoing project [Sniper](https://github.com/smtcoq/sniper) allows to enjoy SMT solvers in the Coq proof assistant.

## External Links

https://smtcoq.github.io

## References
### Main reference
[A Modular Integration of SAT/SMT Solvers to Coq through Proof Witnesses](http://hal.inria.fr/docs/00/63/91/30/PDF/cpp11.pdf), Armand, Michaël; Faure, Germain; Grégoire, Benjamin; Keller, Chantal; Thery, Laurent; Werner, Benjamin, [CPP - Certified Programs and Proofs - First International Conference - 2011](http://formes.asia/cpp).

### Other publications
1. [SMTCoq: A plug-in for integrating SMT solvers into Coq (Tool Paper)](http://homepage.divms.uiowa.edu/~tinelli/papers/EkiEtAl-CAV-17.pdf), Ekici, Burak; Mebsout, Alain; Tinelli, Cesare; Keller, Chantal; Katz, Guy; Reynolds, Andrew; Barrett, Clark, [CAV - International Conference on Computer Aided Verification](http://cavconference.org/2017) - 2017.
2. [Extending SMTCoq, a Certified Checker for SMT (Extended Abstract)](https://hal.inria.fr/hal-01388984/document), Ekici, Burak; Katz, Guy; Keller, Chantal; Mebsout, Alain; Reynolds, Andrew; Tinelli, Cesare, [HaTT - on Hammers for Type Theories - First International Workshop](https://hatt2016.inria.fr) - 2016.
3. [Verifying SAT and SMT in Coq for a fully automated decision procedure](http://hal.inria.fr/docs/00/61/40/41/PDF/ArmandAl.pdf), Armand, Mickaël; Faure, Germain; Grégoire, Benjamin; Keller, Chantal; Théry, Laurent; Wener, Benjamin, [PSATTT - International Workshop on Proof-Search in Axiomatic Theories and Type Theories](http://www.lix.polytechnique.fr/~lengrand/Events/PSATTT11) - 2011.
4. [SMTCoq : automatisation expressive et extensible dans Coq](https://hal.archives-ouvertes.fr/hal-02369249), Blot, Valentin; Bousalem, Amina; Garchery, Quentin; Keller, Chantal, [JFLA - Journées Francophones des Langages Applicatifs](http://dpt-info.u-strasbg.fr/~magaud/JFLA2019) - 2019.

### Overview talk
[Overview of SMTCoq (February, 2019)](https://github.com/smtcoq/smtcoq.github.io/blob/master/documents/overview_19-02-11.pdf)

## Links to Systems and Tools
* [veriT](https://github.com/EuroProofNet/ATP/wiki/System-veriT)
* [CVC5](https://github.com/EuroProofNet/ATP/wiki/System-cvc5)
* [Alethe](https://github.com/EuroProofNet/ATP/wiki/Format-Alethe)
* [SMT-LIB](https://github.com/EuroProofNet/ATP/wiki/Format-SMT-LIB)