A list of rule engines can be found in the Wikipedia article [Semantic Reasoner](https://en.wikipedia.org/wiki/Semantic_reasoner).

The following have been identified as potentially useful for Rules As Code:
- [json-rules-engine](https://github.com/cachecontrol/json-rules-engine/)
- [OpenFisca](https://openfisca.org/en/)
- [Data61's RaaP](https://digital-legislation.net/)
- [Flora-2](http://flora.sourceforge.net/) and [ErgoAI](http://coherentknowledge.com/ergo-documentation/), which belong to the Prolog tradition
- [LPS](http://lps.doc.ic.ac.uk/)
- Stanford's [Worksheets (open)](http://worksheets.stanford.edu/homepage/index.php) and [Symbium (commercialisation)](https://symbium.com/services)
- [Neota Logic](https://www.neotalogic.com/)
- [DocAssemble](https://docassemble.org/) and [Blawx](https://www.blawx.com/)

All of these technologies remain to be evaluated under a variety of RaC requirements, such as
- suitability for embedding into a web application
  - as a front-end Javascript app
  - as a back-end traditional web app
  - as a set of APIs
- expressiveness and tractability
- tooling support

Closely associated with rules engines are ontology management systems:
- [Protégé](https://protege.stanford.edu/)

The Object Management Group champions a number of standards which may be relevant:
- SBVR
- DMN
- BPMN

Other standards for rules include:
- [LegalRuleML](https://www.oasis-open.org/committees/legalruleml/) (and RuleML generally attempt to represent semantics)
- [Akoma Ntoso](http://www.akomantoso.org/) (syntax)
- [RIF](https://www.w3.org/TR/rif-overview/) (Semantic Web)

See discussion of the [Symbol Management Problem by Dorian Taylor](https://t.co/inK0A7u980?amp=1); it offers a perspective on the history of Semantic Web and how it is relevant today.

A number of research projects are underway in the field of computational law and rules-as-code:
- Legalese.com's L4 language, under construction, has the ambition of doing for law what SQL did for databases.
- Accord Project has put forward a simplified schema language called [Concerto](https://www.accordproject.org/projects/concerto), for smart contracts.