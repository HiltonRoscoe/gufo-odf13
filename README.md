# gUFO-OpenDocument 1.3

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/odf13#`. Turtle prefix `odf`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.


## Edition

Open Document Format for Office Applications (OpenDocument) Version 1.3, OASIS Standard, 27 April 2021. The pin is the four HTML parts under `references/`. No errata file is pinned. The ontology is CC BY 4.0 (`LICENSE`). The HTML files keep the OASIS copyright notice. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `docs/clause-map.md` records every normative reference and the test that decides import, alignment, or citation.


```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `odf:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md` against Open Document Format for Office Applications (OpenDocument) Version 1.3, OASIS Standard, 27 April 2021. The pin is the four HTML parts under `references/`. No errata file is pinned. The schema directory named by part 1 is not copied.

`ontology/clauses.ttl` has no leaves and `ontology/coverage.ttl` has no entries. A missing leaf collects the classes under `ontology/` whose `cov:clauseNumber` is that clause, skipping A-boxes, alignment files, `references.ttl`, `clauses.ttl`, `coverage.ttl`, and `cq/`. The only reasoned module is `https://hiltonroscoe.com/ns/gufo/odf13#`. It declares no `owl:Class`, no object property, no datatype property, and no named individual, so the set of declaring documents is empty. The procedure records the sentence and lists those document IRIs. The list is empty. No clause has a closure document. The spine is not selected so that a package, a document, or a formula can be named.

`gufo-markup` `main` at `a3c15b3a8c965fec1522868f197a4f391aa95cdb` stays in OWL. This spine imports markup and does not restate that reading. The machines that already exist stay in their own repositories, because this spine does not import them:

- `gufo-xml1.0` `main` at `4e0100166aedf5c18c093a9dbe104569d7cc089a` discharges the XML processor laws. The cited XML edition is the Fourth Edition of 16 August 2006.
- `gufo-xmlns` `main` at `ea102b7516744e38e0fed25f0dba2529dcac4535` has no Event-B model. The cited Namespaces edition is the Second Edition of 16 August 2006.
- `gufo-xmlid` `main` at `83ca2686951acc0e5a0120c83477ca1cc765a253` discharges `xml:id`. The cited edition matches, and the import waits for a class this spine does not declare.
- `gufo-xmldsig11` `main` at `fcb4730b6af047d874ee6cc13ed269a99db570b7` discharges signature processing. Part 2 cites both the Second Edition of 10 June 2008 and Version 1.1 of 11 April 2013. The ODF signature-file wrapper is not that signature class.
- `gufo-smil3` `main` at `76dd6e2c38b15590c8e3f0b3e741b5fc1515b2b7` discharges SMIL 3.0 timing. Part 3 cites SMIL 2.0 Second Edition.
- `gufo-svg2` `main` at `883dd5f137021fe89db7f207a585d633aee6e308` has no transition of its own closure. Part 3 cites SVG 1.1.
- `gufo-mathml` `main` at `d3ace50b0d1779ba65df7553026922044bc4dd19` has no transition on a class in its closure. Part 3 cites MathML 2.0 Second Edition, and a formula document may use a `math:math` root.

`docs/clause-map.md` says a later phase would make formula evaluation an event and keep the formula language a different individual. This reading does not add that class and does not add an import. Until a class is declared, evaluation has no closure document.

No sentence is a transition of this closure. A calculated value, a ciphertext, or a restored text span is the product the edition names. Replacing that product with a Boolean phase would drop the value. There is no `eventb/` directory, no Camille text, and no coverage registry. The OWL modules are the whole formalization, so this repository generates no proof obligations.

| Clause | Reading |
|---|---|
| Part 1, 1.1–1.5 | Part 1 is the scope, the requirement words, and the statement that each later part names its own references. It names no event and no after-state. The words implementation-defined, implementation-dependent, and undefined are the terminology the later parts use when they leave a result open. |
| Part 2, 2.2–2.3 | A conforming package is a Zip file with a manifest, optional MIME type, and optional signature files. STORED and DEFLATED are the compression cases the package may use. Extended packages relax one manifest restriction. A producer creates such a package and documents its implementation-defined values. The files are present together. Zip has no ontology. |
| Part 2, 2.4 | A package consumer parses and interprets the package. The parser of the manifest and of the signature files is a nonvalidating XML processor, a Namespaces processor, and an `xml:id` processor. Those laws stay in the repositories above. This spine imports none of them. |
| Part 2, 3.2–3.3, 3.6–3.8, 4–7 | The manifest, the media type, metadata, preview, IRI usage, and the manifest and signature element catalogs are parts of one package. Datatypes are the value spaces of those attributes. RDF metadata points at a citation. No class is declared for a file entry or a signature wrapper. |
| Part 2, 3.4 | Encryption derives one start key, then a per-file key, then encrypts the already-deflated file. The manifest stays in the clear and records the algorithms that were used, together with the salt, the iteration count, the initialization vector, and the original size. Decryption recovers that deflated plaintext exactly. The legacy illustration of the three stages is SHA-1, PBKDF2, and Blowfish. Those algorithms, and Zip, are citations. The product is the ciphertext and, on decryption, the recovered file. No key class and no file class are declared. The three stages are not a flag that encryption has finished. |
| Part 2, 3.5 and 5 | Signature files live under `META-INF/` and their names contain “signatures”. The root is the ODF signature-file wrapper. A `ds:Signature` inside it is the cited XML Signature. That ontology is not imported, and the wrapper is not that class. Applying a signature is not a flag that the package is signed. |
| Part 2, 3.9 | A producer that both encrypts and signs should either encrypt first and then sign, leaving the signature files unencrypted, or sign first and then encrypt the signature files. The edition states both orders. Current practice prefers the first, and the edition does not withdraw the second. There is no single after-state, and neither order is a phase flag. |
| Part 3, 2.2–2.3 | Document conformance is which files and which root elements a package or a single XML document contains, including the media type of each document kind. A spreadsheet’s `table:formula` values are OpenFormula expressions. A formula document may have a `math:math` root, and MathML 2.0 is a citation. A producer creates a conforming document and documents its implementation-defined values. The files and the roots are present together. |
| Part 3, 2.4 | A consumer parses and interprets the document types it supports, consistently with the semantics it does interpret. Its XML parser is again the nonvalidating XML processor, the Namespaces processor, and the `xml:id` processor. Those machines are not imported and are not restated. |
| Part 3, 3–14, 16–20 | Document structure, metadata, text, fields, indexes, tables, graphics, charts, database front ends, forms, common content, styles, formatting properties, datatypes, and attributes are an inventory of elements that are present together. The spine declares none of those elements. An attribute value that is part of an element, including a closed token set, is the same inventory. |
| Part 3, 3.12–3.13 | `office:scripts` contains `office:script` elements. A script may be source, a compiled form, or a link, and the edition does not choose which. Event listeners assigned to the document are a further child. No script class is declared, and running a script is not given a result. |
| Part 3, 3.17 | An extended document may carry foreign elements and attributes. Schema validity of the extended document is judged after those foreign nodes are removed, or after their character content is kept when it sits in character data. Elsewhere a consumer should not interpret the foreign content and may preserve it. Removal would produce a document without those nodes. No document class is declared. The permission to preserve is a second outcome. Neither outcome is a flag that foreign markup was stripped. |
| Part 3, 3.18 | White space follows the cited XML 1.0 rules, and a consumer ignores whitespace-only element children that the schema does not allow. Paragraphs and headings have a further reduction of white-space sequences. The product is character data. XML 1.0 is not imported, and no text class is declared. The reduction is not a flag that white space was normalized. |
| Part 3, 5.5 | Text change tracking was under-specified in ODF 1.2, and this edition says interoperability has to be checked where it is required. A tracked-changes container lists changed regions. Each region is an insertion, a deletion, or a format change, tied to change marks by an identifier. Reconstructing the text from a deletion merges the stored deleted paragraphs back into the surrounding paragraph or heading. The product is that restored span. No text class is declared. The marks and the region are present together. The reconstruction is not a flag that the deletion was undone. |
| Part 3, 9.9 and 19.584, 19.739 | Spreadsheet changes are a list of insertions, deletions, movements, and cell-content changes. Each entry can store the previous cell, the deleted content, and the other changes it depends on. `table:track-changes` is a boolean on the container. `table:acceptance-state` is the closed set accepted, pending, and rejected, defaulting to pending. Those are values stored with the change. Accepting or rejecting is not described as an event that this spine types, and the previous cell value is the product a rejection would restore. No cell class is declared. The list is not a flag that a change was accepted. |
| Part 3, 15 | Animation elements, timing containers, audio, and commands use the concepts of SMIL 2.0, and some transformations use SVG 1.1. Both are citations. The SMIL 3.0 machines and the SVG 2 reading are not imported and are not restated. A sequential or parallel container orders children that are written together. |
| Part 3, 19.646 | `table:formula` carries a formula whose namespace selects the syntax. The default namespace is OpenFormula. The calculation is part 4. Host-dependent properties of a consumer that hosts an evaluator are the host properties in part 4, clause 3.4. |
| Part 4, 1–2.3 | OpenFormula defines types, syntax, and the semantics of recalculated formulas. It does not define a user interface. An expression follows the syntax and may use a subset or a superset. An evaluator implements one of the small, medium, or large groups and may add functions. The groups are lists of operators and functions the evaluator implements. They are present as that requirement. No evaluator class is declared. |
| Part 4, 2.4 | Variances the edition leaves open include automatic conversion of text to a number, whether Logical is distinct from Number, the error set beyond `#N/A`, and database criteria patterns. Each of those has no single after-state. |
| Part 4, 3.2–3.3 | Expression calculation returns the constant, reference, error, operator result, function result, named expression, label, or array the expression consists of. Arguments are computed first, except where a function says otherwise. An error argument may short-circuit. A value of the wrong type is converted, or the evaluation produces an Error when conversion is impossible. A reference or an array needed as one value is reduced by the non-scalar rules, and a missing intersection may be `#N/A` or a more specific error. The product is that value. Chapter 4’s types are not declared. The calculation is not a flag that evaluation has finished, and `#N/A` is not given a row of its own. |
| Part 4, 3.4 | Seven host properties parametrize comparison, precision, search, labels, regular expressions, wildcards, and two-digit years. The host supplies them. The edition does not choose a value for any of them. |
| Part 4, 3.5 | Implementations typically recalculate when a result is needed. They may recalculate when a value changes, or on user command. Volatile functions are recalculated whenever a recalculation occurs. The edition does not choose automatic or manual recalculation. The new result is a formula value, and that type is not declared. Recalculation is not a flag that the workbook was recalculated. |
| Part 4, 3.6–3.7 | No numerical model is specified, beyond the requirement that an operator such as division is not integer-only arithmetic. Basic limits are minimum capacities of an evaluator that claims them. The accuracy of a particular function is not a single after-state. |
| Part 4, 4 | Text, Number, Complex Number, Logical, Error, Empty Cell, Reference, ReferenceList, and Array are the value types. Error values other than `#N/A` are an open set. An error stored in a document is written as a string and restored as an Error on recalculation. Pseudotypes are specializations of those types. No type is declared. |
| Part 4, 4.11.7 | A day-count basis is one of five conventions. Procedures A through F compute a day count or a year length and return an integer. The product is that integer. No number class is declared. The steps are not a phase flag. |
| Part 4, 4.11.12 | A sequence from a reference list is processed in order. Inside a sheet the order is row-at-a-time or column-at-a-time, and the edition requires one of those two without choosing which. The values are the chapter 4 types. |
| Part 4, 5 | The expression grammar, operators, references, labels, named expressions, constant errors, inline arrays, and whitespace are parts of one syntax. Label lookup returns a reference. Whitespace outside string constants is ignored for calculation. The productions are present together. XML 1.0 is cited as the BNF notation and is not imported. |
| Part 4, 6 | Each function returns a value of a chapter 4 type, or an Error when its constraints fail. A constraint that names an Error names that value. It does not disable an event this spine types, and it is not `markup:Violation`. No function is a machine, and no function is a flag that it has run. |
| Bibliographies | A normative reference names a document. Naming it does not import its classes. The edition test for each cited document is `docs/clause-map.md`. |

```
references/                    pinned edition (PDF files are gitignored)
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class yet
ontology/foundational-abox.ttl Phase 1 examples. Empty until the first class
ontology/clauses.ttl           leaf manifest, empty until the clause map
ontology/coverage.ttl          one Coverage- entry per leaf, none yet
ontology/references.ttl       citation records. The spine does not import this module
ontology/extracted-manifest.txt  re-extraction of the four HTML parts
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before any class
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

Write the clause map before adding a class. Generation declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.
