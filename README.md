# NUH EPR Research Metadata

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24781847.svg)](https://doi.org/10.5281/zenodo.24781847)
[![MIT License][license-badge]][repo]
[![Repo][github-badge]][repo]
[![Releases][releases-badge]][releases]
[![Docs][docs-badge]][docs]

Data dictionary, LinkML schema definition, and metadata for the **Electronic Patient Record (EPR)** research dataset from **Nottingham University Hospitals NHS Trust (NUH)**, one of the largest acute NHS trusts in England, serving a population of approximately 2.5 million across Nottinghamshire and surrounding counties.

The EPR dataset holds the core patient-level data from the hospital's electronic patient record, such as demographics. It is made of several linked tables, and more tables (for example visits, ward stays and follow-up status) will be added over time. All tables link to each other, and to the disease-specific datasets ([SACT](https://github.com/Health-Informatics-UoN/nuh-data-sact) and [COSD](https://github.com/Health-Informatics-UoN/nuh-data-cosd)), through the pseudonymised NHS number.

This repository describes the **structure and content** of the dataset — tables, field names, types, permitted values, and coding standards. The dataset is a pseudonymised research view; access to the data requires a formal data access request.

Full documentation is at **[health-informatics-uon.github.io/nuh-data-epr](https://health-informatics-uon.github.io/nuh-data-epr)**.

[repo]: https://github.com/Health-Informatics-UoN/nuh-data-epr
[docs]: https://health-informatics-uon.github.io/nuh-data-epr/
[releases]: https://github.com/Health-Informatics-UoN/nuh-data-epr/releases
[releases-badge]: https://img.shields.io/github/v/release/health-informatics-uon/nuh-data-epr?include_prereleases&style=flat-square

[license-badge]: https://img.shields.io/github/license/health-informatics-uon/nuh-data-epr.svg?style=flat-square
[docs-badge]: https://img.shields.io/badge/docs-black?style=flat-square&labelColor=%23222
[github-badge]: https://img.shields.io/badge/github-black?style=flat-square&logo=github&logoColor=white
