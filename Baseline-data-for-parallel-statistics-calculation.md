## Baseline data for parallel statistics calculation

### FAERS reports from Q1 2004 - Q4 2024 (this is actually a quarter behind as of 06252025 but we will hold off on Q1 2025 for now)

- all reports from FDA loaded into the postgres tables 

  - [ ] demo and demo legacy

  - [ ] indi and indi_legacy

  - [ ] outc and outc_legacy

  - [ ] reac and reac_legacy

  - [ ] rpsr and rpsr_legacy

  - [ ] ther and ther_legacy 

  - [ ] drug and drug_legacy 

- staging vocabulary - latest vocabulary with MeDDRA and RxNorm that corresponds date-wise with the FAERS data (currently true in cem_development_

  - [ ] concept

    - [ ] integrating the NaPDI NP concepts and mappings to RxNorm NP products

    - [ ] NOTE: multi-ingredient drug products are a known issue to be fixed later (meaning that all quarterly calculations are not correct for multi-ingredient drugs)

  - [ ] concept_relationship

    - [ ] integrating the NaPDI NP relationships

- Deduplication (part II) specific 

  - [ ] vigibase tables used for vigimatch - date corresponding with FAERS -- needs be checked (Current Vigibase is up through June 2025))

    - [ ] umc_der_safety_report

    - [ ] suspected_duplicate

  - [ ] country_code

  - [ ] combined_drug_mapping (after the workflow for creating the table has been ran for the most recent FAERS data)

  - [ ] standard_case_outcome (after the workflow for creating the table has been ran for the most recent FAERS data)
  
  - [ ] standard_case_outcome_drilldown (after the workflow for creating the table has been ran for the most recent FAERS data)

  - [ ] standard_case_drug (after the workflow for creating the table has been ran for the most recent FAERS data)

  - [ ] lit_ref (preferably b/c of the need to make calls to pubmed when build,  but we need to consider the implication of cumulative calculations and possibly manage so that there is not time leakage)



