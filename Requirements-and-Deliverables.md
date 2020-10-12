This page collects the _requirements_ and _deliverables_ for the MIMIC IV to OMOP conversion.

In a previous [project](https://github.com/MIT-LCP/mimic-omop) a conversion of the [MIMIC III](https://mimic.physionet.org/) dataset to OMOP was facilitated. 

We will build upon the experiences collected in this previous project, but as there are some changes in data model and the target architecture will be BigQuery on Google Cloud Platform, most of the logic will be built from scratch.

The development system will be maintained by Odysseus while the future production system will be maintained by PhysioNet.

The following requirements are in scope for the first phase:
- OMOP CDM in BigQuery on GCP
- ETL of MIMIC IV table sections Core, Hosp and ICU (Sections ED and CXR optional addition or part of second phase)
- Waveform metadata processing and mapping to standard concepts, association of waveform raw data

Scope and Approach are described in this [slide deck](https://github.com/OHDSI/MIMIC/blob/master/MIMIC-IV_Scope_Approach.pdf).