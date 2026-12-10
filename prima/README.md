## Introduction
This is the PIDA service for the **PRovenance Information in MAterials science** (PRIMA) ontology.

PRIMA is an ontology that captures provenance information in the materials science domain. PRIMA consists of six modules:
1. [PRIMA - Core module](https://purls.helmholtz-metadaten.de/prima/core)
2. [PRIMA - Data analysis lifecycle module](https://purls.helmholtz-metadaten.de/prima/dal)
3. [PRIMA - Dataset module](https://purls.helmholtz-metadaten.de/prima/dataset)
4. [PRIMA - Experiment module](https://purls.helmholtz-metadaten.de/prima/experiment)
5. [PRIMA - Computational workflow module](https://purls.helmholtz-metadaten.de/prima/computational)
6. [PRIMA - Workflow module](https://purls.helmholtz-metadaten.de/prima/workflow) (3.0 draft): schedules, schedule entries and scheduled instructions, and the link from a planned process to the instruction it carries out

[PRIMA - Complete](https://purls.helmholtz-metadaten.de/prima/complete) combines the core, data analysis lifecycle, dataset, experiment and computational workflow modules in one ontology. It does not include the workflow module.

Each module PURL returns HTML documentation to a web browser. Other clients receive RDF/XML, Turtle or JSON-LD according to the `Accept` header of the request; RDF/XML is the default.

Currently, the development happens in [this repository](https://github.com/Materials-Data-Science-and-Informatics/MDMC-NEP-top-level-ontology).
