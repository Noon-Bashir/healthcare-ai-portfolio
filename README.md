# Healthcare AI & Clinical Interoperability Portfolio

Hands-on clinical data science, predictive machine learning, and HL7/FHIR interoperability projects built in Python.

### Core Focus Areas
* **Clinical Data Engineering:** Cleaning corrupted Electronic Health Record (EHR) datasets, handling missing lab values (`NaN`), and engineering patient risk features using `Pandas` and `NumPy`.
* **Predictive Healthcare AI:** Training and evaluating clinical risk models (`scikit-learn`) using healthcare-grade metrics (Sensitivity, Specificity, and AUROC).
* **US Health Interoperability:** Working with HL7 FHIR R4 APIs, US Core profiles, and clinical terminologies (`LOINC`, `SNOMED CT`).

### Featured Projects
1. **Project 1: Clinical Diabetes Cohort Data Cleaning (`Project1_US_Diabetes_Data_Cleaning.ipynb`)**
   * Identified and imputed physiologically impossible zero-value lab readings (`Glucose`, `BloodPressure`, `BMI`) across 768 patient records and engineered a composite `Metabolic_Risk` screening flag.
