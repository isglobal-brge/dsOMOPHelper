# dsOMOPHelper

> **Deprecated — no longer maintained.** `dsOMOPHelper` was written for dsOMOPClient 1.x. The workflows it
> offered (building analysis tables from several OMOP tables, browsing catalogues, choosing columns) are now part of
> **[dsOMOPClient](https://github.com/isglobal-brge/dsOMOPClient) 2.10 and later**: recipes (`omop_recipe()`,
> `recipe_execute()`), `ds.omop.tables()` and the analysis catalogue. Start with the tutorial book at
> https://isglobal-brge.github.io/dsOMOPClient/. This repository is kept for reference only.

## Introduction

<img src="man/figures/dsomophelper_logo.png" align="left" width="110" style="margin-right: 10px;" />

The `dsOMOPHelper` package is an extension of [**`dsOMOPClient`**](https://github.com/isglobal-brge/dsOMOPClient), designed to streamline the interaction with databases in the [Observational Medical Outcomes Partnership (OMOP) Common Data Model (CDM)](https://www.ohdsi.org/data-standardization/) format within the [DataSHIELD](https://datashield.org/) environment. This package simplifies the process of fetching tables and integrating them into the DataSHIELD workflow, adhering to the privacy standards and disclosure control mechanisms of DataSHIELD.

By combining commands from both `dsOMOPClient` and `dsBaseClient` (which invokes standard DataSHIELD workflow operations), `dsOMOPHelper` significantly reduces the complexity involved in utilizing `dsOMOPClient` for common use cases. This is particularly beneficial for epidemiological studies that require data from an OMOP CDM database to be analyzed securely within the DataSHIELD framework.

While `dsOMOPHelper` significantly enhances the functionality of `dsOMOPClient` by catering to common research needs, it is important to note that for more specific use cases, the functions of `dsOMOPHelper` may not offer sufficient flexibility. In such instances, the operations of `dsOMOPClient` should be directly utilized to ensure the desired outcomes. For users requiring advanced functionalities, exploring the comprehensive documentation of `dsOMOPClient` is highly recommended to fully leverage the potential of this tool in complex research scenarios: [https://github.com/isglobal-brge/dsOMOPClient](https://github.com/isglobal-brge/dsOMOPClient).

We strongly encourage the community to contribute by creating packages similar to `dsOMOPHelper` that are built on top of `dsOMOPClient`. By leveraging the foundational capabilities of `dsOMOPClient`, developers can craft specialized tools that address specific needs emerging at the intersection between the OMOP CDM and DataSHIELD environments.

## Installation

To install the package `dsOMOPHelper`, follow the steps below. This guide assumes you have R installed on your system and the necessary permissions to install R packages.

The `dsOMOPHelper` package can be installed directly from GitHub using the `devtools` package. If you do not have `devtools` installed, you can install it using the following command in R:
```R
install.packages("devtools")
```

You can then install the `dsOMOPHelper` package using the following command in R:
```R
devtools::install_github('isglobal-brge/dsOMOPHelper')
```

Once the package is installed, you can load it into your R environment using the following command:
```R
library(dsOMOPHelper)
```

## Acknowledgements

- The development of dsOMOP has been supported by the **[RadGen4COPD](https://github.com/isglobal-brge/RadGen4COPD)**, **[P4COPD](https://www.clinicbarcelona.org/en/projects-and-clinical-assays/detail/p4copd-prediction-prevention-personalized-and-precision-management-of-copd-in-young-adults)**, **[CADSET](https://www.ersnet.org/science-and-research/clinical-research-collaboration-application-programme/cadset-chronic-airway-diseases-early-stratification/)**, and **[DATOS-CAT](https://datos-cat.github.io/LandingPage)** projects. These collaborations have not only provided essential financial backing but have also affirmed the project's relevance and application in significant research endeavors.
- This project has received funding from the **[Spanish Ministry of Education, Innovation and Universities](https://www.ciencia.gob.es/en/)**, the **[National Agency for Research](https://www.aei.gob.es/en)**, and the **[Fund for Regional Development](https://ec.europa.eu/regional_policy/funding/erdf_en)** **(PID2021-122855OB-I00)**. We also acknowledge support from the grant **CEX2023-0001290-S** funded by **MCIN/AEI/10.13039/501100011033**, and support from the **[Generalitat de Catalunya](https://web.gencat.cat/en/inici/index.html)** through the **[CERCA Program](https://cerca.cat/en/)** and the **Consolidated Group on HEALTH ANALYTICS (2021 SGR 01563)**.
- Additionally, this project has received funding from the **[Instituto de Salud Carlos III (ISCIII)](https://www.isciii.es/)** through the project **"PMP21/00090,"** co-funded by the **[European Union's](https://european-union.europa.eu/index_en)** **Resilience and Recovery Facility**. It has also been partially funded by the **"Complementary Plan for Biotechnology Applied to Health,"** coordinated by the **[Institut de Bioenginyeria de Catalunya (IBEC)](https://ibecbarcelona.eu/)** within the framework of the **Recovery, Transformation, and Resilience Plan (C17.I1)** – Funded by the **[European Union](https://european-union.europa.eu/index_en)** – **[NextGenerationEU](https://next-generation-eu.europa.eu/index_en)**.

## Contact

For further information or inquiries, please contact:

- **Juan R González**: juanr.gonzalez@isglobal.org
- **David Sarrat González**: david.sarrat@isglobal.org

For more details about **DataSHIELD**, visit [https://www.datashield.org](https://www.datashield.org).

For more information about the **Barcelona Institute for Global Health (ISGlobal)**, visit [https://www.isglobal.org](https://www.isglobal.org).
