# Clause-to-phase map

Open Document Format for Office Applications (OpenDocument) Version 1.3, OASIS Standard, 27 April 2021.
The four parts are one work product of that date. Part 1 says the other parts each name their own normative references. No approved errata file was found on 9 December 2026 at the `errata01` paths under `docs.oasis-open.org/office/OpenDocument/v1.3/`.

Namespace `https://hiltonroscoe.com/ns/gufo/odf13#`. Prefix `odf`. No `w3id.org` ontology IRI.
The ontology license is CC BY 4.0. The pinned HTML keeps the OASIS copyright notice inside each file.

## Pin list

`HiltonRoscoe/formalize-everything` `master` does not name `gufo-odf13` in `data/family-weights.json`, `data/board.ttl`, or `data/normative-references.ttl`. The only OpenDocument 1.3 location in that repository is the crawler seed in `scripts/build-normative-graph.mjs`:

`https://docs.oasis-open.org/office/OpenDocument/v1.3/os/part1-introduction/OpenDocument-v1.3-os-part1-introduction.html`

That URL is the part 1 pin. Part 1 names the other three parts and the schema directory as the same work product, so those parts are pinned with it. The undated latest-stage URLs are not the pin. `ci/upstream.lock` keeps the archetype's branch name `main` for `gufo-coverage`, `gufo-harness`, and `gufo-markup`. Those lines are not rewritten to a SHA. Callers of `gufo-ci` use `@main`.

| Part | File | SHA-256 |
|---|---|---|
| 1 Introduction | `references/OpenDocument-v1.3-os-part1-introduction.html` | `2979c37510e8de0a9d58b8188c4e3bf764a900818df1bed79a93688c43987ee3` |
| 2 Packages | `references/OpenDocument-v1.3-os-part2-packages.html` | `57bc0a7710c095e4f97d96f00ae7882ef67d067d915c44d80eaf2eb7d9006780` |
| 3 OpenDocument Schema | `references/OpenDocument-v1.3-os-part3-schema.html` | `c65b52bb88110eb266fd5e97d40530b02ba4370b8af5cbf6eee3a19c72fa6b3e` |
| 4 Recalculated Formula (OpenFormula) | `references/OpenDocument-v1.3-os-part4-formula.html` | `95e6113ec03abfbda4ee5bbdaa5117cd9761541be2383ada32e0598fa50c481a` |

The schema directory `https://docs.oasis-open.org/office/OpenDocument/v1.3/os/schemas/` is part of the work product and is not copied here. The plain-text schema is the copy that prevails when it disagrees with the prose. A later change pins those files.

The terminology clause uses shall, should, and may as in the ISO/IEC Directives. `ci/policy.properties` is `iso`, so the extractor uses those words and the gate rejects a committed PDF.

## How this ontology refers to others

The spine `owl:imports` `http://purl.org/nemo/gufo#` and `https://hiltonroscoe.com/ns/gufo/markup#` only. Those two imports are not rows. Grove, XDM, the function library, and serialization are not incorporated. T1 does not match. This ontology does not import those IRIs and does not declare their classes.

Publication, formal language, constraint, violation, amends, and alignsWith stay in `https://hiltonroscoe.com/ns/gufo/markup#`. An OASIS Standard is an individual of `markup:NormativePublication`. It is not a second publication kind, and it is not `markup:Recommendation` or `markup:InternationalStandard`. `markup:amends` is not used for OpenDocument 1.0 or 1.1.

A T2 row is a citation. The spine does not import that ontology and does not subclass it. `markup:alignsWith` is written in an alignment module when the class exists. This change declares no domain class, so it states no alignment triple.

A T5 row names an import that is written with the first axiom that uses the owner's class. This spine has no domain class, so it does not import those ontologies yet. It does not declare those classes in this namespace.

A T4 row is a citation. No classes of that document are declared here.

The citation individuals are in `ontology/references.ttl`. That module imports `https://hiltonroscoe.com/ns/gufo/citation#`. The spine does not.

OpenFormula is the formula language of part 4. It is not an XPath 1.0 expression.

| Document | Cited edition | Ontology and modeled edition | Test and row | Parts |
|---|---|---|---|---|
| [ISO/IEC Directives] | ISO/IEC Directives, Part 2 (Fifth Edition), 2004 | none | T4 citation. No ontology. Citation. The shall, should, and may words of this standard are that annex. Not an import. | 1, 2, 3, 4 |
| [OWL] | OWL Web Ontology Language Overview, 10 February 2004 | none | T4 citation. No repository models that recommendation. gufo-rdf11-owl2 is not a repository. Not an import. No OWL class is declared here. | 2, 3 |
| [PNG] | Portable Network Graphics (PNG) Specification (Second Edition), 10 November 2003 | `https://hiltonroscoe.com/ns/gufo/png#` models PNG Third Edition, 24 June 2025 | T2 citation. Citation. Not an import. Not a subclass. An image aligns with the PNG class when that class is added. | 2, 3 |
| [RDF-CONCEPTS] | RDF Concepts and Abstract Syntax, 10 February 2004 | none | T4 citation. No repository models that recommendation. Not an import. No RDF class is declared here. | 2, 3 |
| [RDF-XML] | RDF/XML Syntax Specification (Revised), 10 February 2004 | none | T4 citation. No repository models that recommendation. Not an import. No RDF/XML class is declared here. | 2 |
| [RFC2898] | PKCS #5, Password-Based Cryptography Specification Version 2.0, RFC 2898, 2000 | none | T4 citation. No ontology. Citation. Not an import. | 2 |
| [RFC3174] | US Secure Hash Algorithm 1 (SHA-1), RFC 3174, 2001 | none | T4 citation. No ontology. Citation. Not an import. | 2 |
| [RFC3986] | Uniform Resource Identifier (URI): Generic Syntax, RFC 3986, January 2005 | `https://hiltonroscoe.com/ns/gufo/uri#` models RFC 3986, STD 66, January 2005 | T5, import with the first using axiom. Editions match. An absolute URI uses uri:URI. This file declares no second URI class. A relative reference is not a URI that has a scheme. This spine does not import the URI ontology: it declares no class. | 2, 4 |
| [RFC3987] | Internationalized Resource Identifiers (IRIs), RFC 3987, January 2005 | `https://hiltonroscoe.com/ns/gufo/iri#` models RFC 3987, January 2005 | T5, import with the first using axiom. Editions match. An absolute IRI uses iri:IRI. The IRI grammar has a scheme, so a relative reference is not that class. This spine does not import the IRI ontology: it declares no class. No second IRI class. | 2, 3, 4 |
| [RFC4880] | OpenPGP Message Format, RFC 4880, November 2007 | none | T4 citation. No ontology. Citation. Not an import. | 2 |
| [RFC6838] | Media Type Specifications and Registration Procedures, RFC 6838, January 2013 | none | T4 citation. No ontology of RFC 6838. gufo-rfc7303-xmlmedia models RFC 7303, a different document. Not an import. | 2, 3 |
| [RNG] | ISO/IEC 19757-2:2003, RELAX NG | none | T4 citation. No repository. The family leaves iso-19757-dsdl off the board. Not an import. No RELAX NG class is declared here. | 2, 3 |
| [XAdES] | XML Advanced Electronic Signatures (XAdES), ETSI TS 101 903 v1.4.2, December 2010 | none | T4 citation. No ontology. Citation. Not an import. | 2 |
| [XML1.0] | Extensible Markup Language (XML) 1.0 (Fourth Edition), 16 August 2006 | `https://hiltonroscoe.com/ns/gufo/xml#` models XML 1.0 Fifth Edition, 26 November 2008 | T2 citation. The dated URL is the Fourth Edition. Part 2's prose year says 2004. T2. Not an import. An ODF element is not a subclass of xml1:Element. alignsWith is written when that class is added. | 2, 3, 4 |
| [XML-ID] | xml:id Version 1.0, W3C Recommendation 9 September 2005 | `https://hiltonroscoe.com/ns/gufo/xmlid#` models xml:id Version 1.0, W3C Recommendation 9 September 2005 | T5, import with the first using axiom. The dated URL is that recommendation. Editions match. An xml:id attribute uses xmlid:XmlIdAttribute. This file does not declare that class. This spine does not import the xml:id ontology: it declares no class. | 2, 3 |
| [xml-names] | Namespaces in XML 1.0 (Second Edition), 16 August 2006 | `https://hiltonroscoe.com/ns/gufo/xmlns#` models Namespaces in XML 1.0 Third Edition, 8 December 2009 | T2 citation. Citation. Not an import. Not a subclass of an expanded name. alignsWith is written when that class is added. | 2, 3 |
| [xmlenc-core] | XML Encryption Syntax and Processing, 10 December 2002 | `https://hiltonroscoe.com/ns/gufo/xmlenc#` models XML Encryption Syntax and Processing Version 1.1, W3C Recommendation 11 April 2013 | T2 citation. Citation. Not an import. Not a subclass. alignsWith is written when that class is added. | 2, 3 |
| [xmlschema-2] | XML Schema Part 2: Datatypes Second Edition, 28 October 2004 | `https://hiltonroscoe.com/ns/gufo/xsddt#` models W3C XML Schema Definition Language (XSD) 1.1 Part 2: Datatypes, W3C Recommendation 5 April 2012 | T2 citation. Citation. Not an import. Schema datatypes are not declared in this namespace. | 2, 3 |
| [xmldsig-core] | XML Signature Syntax and Processing (Second Edition), 10 June 2008 | `https://hiltonroscoe.com/ns/gufo/xmldsig#` models XML Signature Syntax and Processing Version 1.1, W3C Recommendation 11 April 2013 | T2 citation. Citation of the Second Edition. Not an import. Not a subclass. | 2 |
| [xmldsig-core1] | XML Signature Syntax and Processing Version 1.1, W3C Recommendation 11 April 2013 | `https://hiltonroscoe.com/ns/gufo/xmldsig#` models XML Signature Syntax and Processing Version 1.1, W3C Recommendation 11 April 2013 | T5, import with the first using axiom. Editions match. A ds:Signature uses that ontology's signature class. The ODF signature-file wrapper is not that class. This file does not declare a second signature class. This spine does not import the signature ontology: it declares no class. | 2 |
| [ZIP] | Zip APPNOTE Version 6.2.0, PKWARE, 2004 | none | T4 citation. No ontology. Citation. Not an import. | 2 |
| [CSS2] | Cascading Style Sheets, level 2, 12 May 1998 | `https://hiltonroscoe.com/ns/gufo/css#` models Cascading Style Sheets Level 2 Revision 1 (CSS 2.1), W3C Recommendation 07 June 2011, edited in place 12 April 2016 and 07 December 2021 | T2 citation. Citation. Not an import. Not a subclass. | 3 |
| [CSS3Text] | CSS3 Text Module, Candidate Recommendation 14 May 2003 | none | T4 citation. gufo-css-core does not model that candidate recommendation. Not an import. No CSS text class is declared here. | 3 |
| [DAISY] | ANSI/NISO Z39.86-2005 (R2012), Specifications for the Digital Talking Book | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [DCMI] | Dublin Core Metadata Element Set, Version 1.1, 14 January 2008 | none | T4 citation. No ontology. The bibliography's prose year and the dated URL differ; the URL is 14 January 2008. Citation. Not an import. | 3 |
| [DOMEvents2] | Document Object Model (DOM) Level 2 Events Specification, 13 November 2000 | none | T4 citation. gufo-dom models the DOM Standard review draft of 15 June 2020, a different document. Not an import. No DOM class is declared here. | 3 |
| [GRDDL] | Gleaning Resource Descriptions from Dialects of Languages (GRDDL), 11 September 2007 | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [HTML4] | HTML 4.01 Specification, 24 December 1999 | `https://hiltonroscoe.com/ns/gufo/html#` models HTML5, W3C Recommendation, 28 October 2014 | T2 citation. Citation. Not an import. Not a subclass of an HTML element. | 3 |
| [ISO639-1] | ISO 639-1:2002, alpha-2 language codes | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [ISO639-2] | ISO 639-2:1998, alpha-3 language codes | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [ISO639-3] | ISO 639-3:2007, alpha-3 language codes | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [ISO3166-1] | ISO 3166-1:2006/Cor 1:2007, country codes | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [ISO3166-2] | ISO 3166-2:2007, country subdivision codes | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [ISO3166-3] | ISO 3166-3:1999, formerly used country names | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [ISO8601] | ISO 8601:2004, representation of dates and times | none | T4 citation. No local text and no repository. Citation. Not an import. Date value-spaces that need the tables stay recorded later, and the rationale names this owner. | 3, 4 |
| [ISO15924] | ISO 15924:2004, codes for the representation of names of scripts | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [JIS X 0301] | JIS X 0301:2002, representation of dates and times | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [MathML] | Mathematical Markup Language (MathML) Version 2.0 (Second Edition), 21 October 2003 | `https://hiltonroscoe.com/ns/gufo/mathml#` models MathML Core, W3C Candidate Recommendation Snapshot, 24 June 2025 | T2 citation. Citation. Not an import. Not a subclass. alignsWith is written when that class is added. | 3 |
| [MIMETYPES] | MIME Media Types, IANA registry, undated | none | T4 citation. No ontology of that registry. An undated registry is not a modeled edition. Not an import. | 3 |
| [ODF10] | OpenDocument v1.0, OASIS Standard, May 2005 | none | T4 citation. An earlier edition of this standard. No other ontology. Not markup:amends. Not an import. | 3 |
| [ODF11] | OpenDocument v1.1, OASIS Standard, February 2007 | none | T4 citation. An earlier edition of this standard. No other ontology. Not markup:amends. Not an import. | 3 |
| [OLE] | Inside OLE, Microsoft Press, 1995 | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [RDFa] | RDFa in XHTML: Syntax and Processing, 14 October 2008 | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [RFC2045] | MIME Part One, RFC 2045, November 1996 | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [RFC2616] | Hypertext Transfer Protocol -- HTTP/1.1, RFC 2616, June 1999 | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [RFC3066] | Tags for the Identification of Languages, RFC 3066, January 2001 | `https://hiltonroscoe.com/ns/gufo/bcp47#` models RFC 5646 (September 2009) and RFC 4647 (September 2006) | T2 citation. An earlier language-tag edition. The BCP 47 ontology cites it and does not import it. This spine does not import it. | 3 |
| [RFC4514] | LDAP: String Representation of Distinguished Names, RFC 4514, June 2006 | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [RFC5646] | Tags for Identifying Languages, RFC 5646, September 2009 | `https://hiltonroscoe.com/ns/gufo/bcp47#` models RFC 5646 (September 2009) and RFC 4647 (September 2006) | T2 citation. The modeled edition is the pair, not RFC 5646 alone. Citation. Not an import. No second language-tag class. | 3 |
| [SMIL20] | Synchronized Multimedia Integration Language (SMIL) 2.0 Second Edition, 7 January 2005 | `https://hiltonroscoe.com/ns/gufo/smil#` models Synchronized Multimedia Integration Language (SMIL) 3.0, W3C Recommendation, 1 December 2008 | T2 citation. The dated URL is the Second Edition of 7 January 2005. The prose year says 2001. Citation. Not an import. Not a subclass. | 3 |
| [SQL] | ISO/IEC 9075-1:2008, SQL, the bibliography names Part 2 Foundation | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [SVG] | Scalable Vector Graphics (SVG) 1.1, 14 January 2003 | `https://hiltonroscoe.com/ns/gufo/svg2#` models Scalable Vector Graphics (SVG) 2, W3C Candidate Recommendation Snapshot, 6 October 2026 | T2 citation. Citation. Not an import. Not a subclass. alignsWith is written when that class is added. | 3 |
| [UAX9] | Unicode Standard Annex #9, The Bidirectional Algorithm, revision tr9-15, 2005 | `https://hiltonroscoe.com/ns/gufo/uax9#` models UAX #9 revision 52, 2026-09-01, Unicode 18.0.0 | T2 citation. Citation. Not an import. Not a subclass. | 3 |
| [UNICODE] | The Unicode Standard, Version 5.2.0, 2009 | none | T4 citation. No ontology models Unicode 5.2.0. The UAX ontologies cite Unicode 18.0.0. Not an import. No character-code chart is declared here. | 3, 4 |
| [UTR18] | Unicode Regular Expressions, Unicode Technical Report #18, revision tr18-13, 2008 | `https://hiltonroscoe.com/ns/gufo/uax18#` models Unicode Technical Standard #18, revision 25, 2025-01-16 | T2 citation. Citation. Not an import. Not a subclass. | 3 |
| [UTR20] | Unicode in XML and other Markup Languages, Unicode Technical Report #20, revision tr20-7, 2003 | none | T4 citation. No ontology. Citation. Not an import. | 3 |
| [XForms] | XForms 1.0 (Third Edition), 29 October 2007 | `https://hiltonroscoe.com/ns/gufo/xforms#` models XForms 1.1, W3C Recommendation 20 October 2009 | T2 citation. Citation. Not an import. Not a subclass. | 3 |
| [XLink] | XML Linking Language (XLink) Version 1.0, 27 June 2001 | `https://hiltonroscoe.com/ns/gufo/xlink#` models XML Linking Language (XLink) Version 1.1, W3C Recommendation 6 May 2010 | T2 citation. Citation. Not an import. Not a subclass. alignsWith is written when that class is added. | 3 |
| [XPath] | XML Path Language (XPath) Version 1.0, W3C Recommendation 16 November 1999 | `https://hiltonroscoe.com/ns/gufo/xpath10#` models XPath 1.0, W3C Recommendation 16 November 1999 | T5, import with the first using axiom. Editions match. A part 3 XPath expression uses that ontology's expression class. OpenFormula is not an XPath expression and is not a subclass of it. This spine does not import the XPath ontology: it declares no class. | 3 |
| [XSL] | Extensible Stylesheet Language (XSL), 15 October 2001 | `https://hiltonroscoe.com/ns/gufo/xslfo#` models Extensible Stylesheet Language (XSL) Version 1.1, W3C Recommendation 5 December 2006 | T2 citation. Citation. Not an import. Not a subclass. | 3 |
| [XSLT] | XSL Transformations (XSLT) Version 1.0, 16 November 1999 | `https://hiltonroscoe.com/ns/gufo/xslt30#` models XSL Transformations (XSLT) Version 3.0, W3C Recommendation 8 June 2017 | T2 citation. Citation. Not an import. A template is not a subclass of the element that spells it, and it is not a subclass of an XSLT 3.0 template. | 3 |
| [CharModel] | Character Model for the World Wide Web 1.0: Fundamentals, W3C Recommendation 15 February 2005 | `https://hiltonroscoe.com/ns/gufo/charmod#` models Character Model for the World Wide Web 1.0: Fundamentals, W3C Recommendation 15 February 2005 | T4 citation. Editions match. Naming the recommendation is not a construct of the same idea. No Charmod class is declared here. Not an import. | 4 |
| [ISO4217] | ISO 4217:2008, codes for the representation of currencies and funds | none | T4 citation. No ontology. Citation. Not an import. | 4 |
| [UTR15] | Unicode Normalization Forms, Unicode Technical Report #15, revision tr15-25, 2005 | `https://hiltonroscoe.com/ns/gufo/uax15#` models UAX #15 revision 58, 2026-08-12, Unicode 18.0.0 | T2 citation. Citation. Not an import. Not a subclass. | 4 |

## Phases

| Phase | Module | What this change does |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Spine. Imports gUFO and markup. No domain class. |
| P2 | packages, not started | Part 2. A package is a functional complex. A signature wrapper is not the XML Signature class. |
| P3 | schema, not started | Part 3. An element is a functional complex and is not a subclass of `xml1:Element`. An attribute is an intrinsic mode. |
| P4 | formula, not started | Part 4. The formula language is an abstract individual. Evaluation is an event. The language is not that event. |

A before/after sentence is not a new class. It is read with `skills/eventb-spec-reading/SKILL.md`. The reading is in `README.md`. No clause has a closure document, and this repository has no Camille source.

## Leaf rules

`ontology/extracted-manifest.txt` and `ontology/provisions.tsv` are the re-extraction of the four HTML files. `ontology/clauses.ttl` has no leaf. A shall sentence is not closed by a recorded rationale in this change. Coverage entries start with the phase that encodes the leaf.

## Type / token

Settled before any class, and not yet axiomatized. A package and a document are functional complexes. An element is a functional complex. An attribute is an intrinsic mode. The language is an abstract individual, a subclass of `markup:FormalLanguage` when it is added. A formula evaluation is an event. The publication is an object, an individual of `markup:NormativePublication`, because gUFO has no social object and a publication is not a functional complex.

