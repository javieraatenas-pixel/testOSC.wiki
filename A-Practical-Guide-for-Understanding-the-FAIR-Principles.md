# A Practical Guide for Understanding the FAIR Principles

**Designed for Researchers and Principal Investigators (PIs) Across All Disciplines**


## Introduction

Research today is characterised by increasing digital complexity, interdisciplinary collaborations, and expectations of integrity, transparency, and responsible stewardship. The **FAIR principles — Findable, Accessible, Interoperable, and Reusable —** provide a coherent and flexible framework for ensuring that research data, metadata, and outputs are well-managed, shareable, and usable by both humans and machines.

Although originally formulated in the context of scientific data, the FAIR principles are **discipline-agnostic**. They are adaptable to:

- Laboratory research  
- Clinical studies  
- Social science projects  
- Archaeology  
- Linguistics  
- Literary analysis  
- Computational research  
- Any research domain where data is produced  

FAIR is not a rigid checklist. It is a set of guiding principles designed to support good data stewardship across diverse research environments.


## Key Authoritative Resources

This guide complements and draws on the following core resources:

- [GO FAIR – FAIR Principles](https://www.go-fair.org/fair-principles/)  
- [The FAIR Guiding Principles (Nature, 2016)](https://www.nature.com/articles/sdata201618)  
- [Durham University Open Research FAIR Guide](https://libguides.durham.ac.uk/open_research/fair)  
- [Open Science EU – Guide to FAIR Principles](https://www.openscience.eu/article/infrastructure/guide-fair-principles)  
- [Pistoia Alliance FAIR Toolkit](https://fairtoolkit.pistoiaalliance.org/fair-guiding-principles/)  
- [OpenAIRE – How to Make Your Data FAIR](https://www.openaire.eu/how-to-make-your-data-fair)  
- [The Turing Way – FAIR Chapter](https://book.the-turing-way.org/reproducible-research/rdm/rdm-fair/)  


## What the FAIR Principles Are — and How They Operate

The FAIR principles were introduced in 2016 in response to the growing complexity, volume, and diversity of research data. They are **guiding principles**, not strict rules, designed to promote responsible and effective data management.

A dataset created by:

- A biomedical laboratory  
- A social science research team  
- A historian working with medieval manuscripts  

…will look very different. Yet all can become more intelligible, discoverable, and reusable through FAIR practice.

FAIR provides a shared language for good data practice across research cultures.

### Across Disciplines

**Health and biosciences**  
Supports clinical reproducibility, secure data sharing, and compliance with governance frameworks.

**STEM fields**  
Encourages structured metadata, persistent identifiers, and computational interoperability.

**Humanities**  
Supports rich contextual metadata, detailed source description, and ethical handling of cultural materials.

**Social sciences**  
Strengthens transparency, enhances discoverability of qualitative and quantitative data, and promotes responsible reuse under appropriate licences.

> **Important:** FAIR is *not* synonymous with “open.”  
> Data can be FAIR and closed, provided access conditions and reuse terms are clearly described.
![FAIR Principles Foster](https://www.openaire.eu/images/Guides/FAIRdataprinciples_foster.png "FAIR Principles Foster")


## Why FAIR Matters

The fundamental purpose of FAIR is to ensure that research data and metadata remain:

- Meaningful  
- Discoverable  
- Interpretable  
- Usable  

— long beyond the lifetime of a single project.

FAIR enables data to be understood not only by future human researchers but also by machines. This is increasingly critical in research environments reliant on:

- Automation  
- Large-scale analytics  
- Machine learning  
- Artificial intelligence  

FAIR operates as a coherent ecosystem, where each component reinforces the others.
![FAIR Data Lifecycle](https://www.prf.jcu.cz/templates/yootheme/cache/8e/lifecycle-8e800442.webp "FAIR Data Lifecycle")


# The Four FAIR Principles in Detail


## 1. Findable — Creating Data That Can Be Discovered

Data cannot be used if they cannot be found.

### How Findability Operates

**Persistent Identifiers (PIDs)**  
Datasets are assigned stable identifiers (e.g., DOIs) so they remain locatable even if storage locations change.

**Rich, Structured Metadata**  
Metadata describe:

- Content  
- Context  
- Methods  
- Variables  
- Conditions of creation  

The richer and more structured the metadata, the easier it is for search engines, repositories, and software systems to index and interpret them.

**Repository Storage**  
Depositing data in recognised repositories enables:

- Indexing  
- Citation  
- Integration with discovery platforms  

**Human and Machine Discoverability**  
Findable data support both researchers browsing repositories and automated systems harvesting metadata.

## 2. Accessible — Making Data Reachable Under Clear Conditions

Accessibility does **not** necessarily mean openness. It means that:

- Procedures for obtaining data are transparent  
- Metadata remain publicly visible  
- Retrieval conditions are clearly described  

### How Accessibility Operates

**Clear Access Mechanisms**  
Data should be retrievable via standard protocols (e.g., HTTP, APIs).  
If restricted, application procedures must be explained.

**Metadata Remain Visible**  
Even when data are sensitive or restricted (e.g., clinical, commercial, cultural materials), metadata should remain discoverable.

**Unambiguous Licences and Access Terms**  
Licensing may include:

- Creative Commons licences  
- Restricted-access agreements  
- Clinical governance procedures  

*See [Introduction to Open Licences Guide](https://github.com/javieraatenas-pixel/testOSC/wiki/A-Practical-Guide-for-Understanding-the-FAIR-Principles)*

**Long-Term Availability**  

**Long-Term Availability**  
Repositories help ensure metadata and access pathways persist beyond the life of the project.



## 3. Interoperable — Enabling Integration Across Systems

Interoperability allows data to be combined, compared, and reused across disciplines and platforms without extensive reformatting.

### How Interoperability Operates

**Standard Formats and Encodings**  
Use open, widely recognised formats such as:

- CSV  
- XML  
- JSON  
- HDF5  
- TEI-XML  
- WAV  
- TIFF  

**Controlled Vocabularies and Ontologies**

Examples include:

- **Health:** SNOMED CT, ICD  
- **Life sciences:** Gene Ontology  
- **Humanities:** Dublin Core, TEI Ontologies  
- **Social sciences:** Data Documentation Initiative (DDI)  

**Machine-Readable Metadata**  
Metadata must be structured in ways that software systems can interpret reliably.

**Linked Data and Identifiers**  
Datasets should reference related:

- Publications  
- Instruments  
- Samples  
- Other datasets  

— using persistent identifiers.


## 4. Reusable — Supporting Responsible and Long-Term Use

Reusability represents the culmination of the FAIR process.

### How Reusability Operates

**Comprehensive Documentation**  
Data must include clear descriptions of:

- Collection methods  
- Instruments  
- Cleaning procedures  
- Analytical steps  

**Clear Licensing and Rights Information**  
Users must understand what they are legally and ethically permitted to do.

**Defined Provenance**  
Metadata should record:

- Origin  
- Research protocols  
- Transformations applied  

**Ethical and Legal Compliance**  
Reusable data respect:

- Participant rights  
- Community interests  
- Cultural and historical contexts  

**Quality Assurance**  
Datasets should be:

- Complete  
- Reliable  
- Transparent about limitations  


# How the FAIR Principles Work Together

The FAIR principles operate synergistically:

- **Findable** data must also be **Accessible** to be useful  
- **Accessible** data gain value when they are **Interoperable**  
- **Interoperable** data become meaningful when they are **Reusable**  
- **Reusable** data depend on all other principles functioning effectively  

FAIR is therefore a holistic framework, not a checklist of isolated requirements.

It guides researchers toward creating datasets that are:

- Robust  
- Discoverable  
- Transparent  
- Adaptable  
- Ethically responsible  

By embedding FAIR practices into research workflows, scholars ensure that public and institutional investment in research generates long-term scholarly, social, and scientific value.


## Suggested Next Steps for Researchers and PIs

- Review your funder’s data management requirements  
- Integrate FAIR principles into your Data Management Plan (DMP)  
- Use trusted repositories  
- Assign persistent identifiers  
- Provide structured, rich metadata  
- Clarify licensing and access conditions early  
- Document workflows and provenance throughout the project  

FAIR is not an administrative burden — it is a strategic framework for strengthening research quality, integrity, and impact.