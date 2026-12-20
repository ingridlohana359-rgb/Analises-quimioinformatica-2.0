# Cheminformatics Virtual Screening Pipeline (Version 2.0)

> A modular Python pipeline for virtual drug screening, ADMET analysis, physicochemical filtering, and automated Excel reporting.

## About the project

This repository is the evolution of my original cheminformatics screening project. Version 1.0 established the first functional executive dashboards and compound screening. Version 2.0 raises the scientific rigor and software-engineering robustness by introducing:

- **Strict SMILES validation** — careful handling of connectivity and canonical forms, validated with RDKit
- **Advanced pharmacological filters** — TPSA, QED, Veber's rule, and ADMET parameters
- **Traceability of excluded compounds** — transparent records of rejected molecules and the reasons for each exclusion
- **Modular architecture** — core modules in `src/`, unit tests in `tests/`, and automated spreadsheet and report generation

## What changed from version 1.0 to 2.0

| Component | Version 1.0 | Version 2.0 (current) |
| --- | --- | --- |
| Code architecture | Linear consolidation scripts | Modular architecture (`src/`, tests, and decoupled scripts) |
| Molecule validation | Direct extraction without attribute checks | Fixed PubChem mapping (`ConnectivitySMILES` vs. `CanonicalSMILES`) and RDKit validation |
| Physicochemical parameters | Basic focus on molecular weight and LogP | Robust inclusion of **TPSA**, **QED** (drug-likeness), and **Veber's rule** |
| Excluded compounds | Only approved compounds shown | **Full traceability**: rejected molecules are saved with their exclusion reasons |
| Results presentation | Initial executive dashboard with KPIs | Improved executive dashboard, adjusted columns, and Excel type-conflict handling (`openpyxl`) |

## Technologies

- **Python 3** — main pipeline language
- **RDKit** — cheminformatics, descriptors, and structural validation
- **PubChemPy** — querying and integration with the PubChem database
- **Pandas** — manipulation, filtering, and structuring of ADMET datasets
- **OpenPyXL** — automation and styling of Excel dashboards

## Installation

```bash
git clone https://github.com/ingridlohana359-rgb/Analises-quimioinformatica-2.0.git
cd Analises-quimioinformatica-2.0
pip install -r requirements.txt
```

## How to run

Run the full pipeline from the repository root:

```bash
python executar_pipeline.py
```

To regenerate the executive Excel/PDF report (version 2.0):

```bash
python gerar_relatorio_pdf_excel_v2.py
```

Generated dashboards, reports, and logs of excluded compounds are written to `outputs/`.

<!-- Before publishing, check: if the pipeline needs a specific input file or
     command-line argument, add one small worked example here, for example the
     input format (compound names / SMILES) and a screenshot or table of the
     resulting dashboard. A results figure is the single most persuasive
     addition for a reader who has never run the code. -->

## Repository structure

```text
Analises-quimioinformatica-2.0/
├── outputs/                           # Excel dashboards (.xlsx), reports, and exclusion logs
├── src/                               # Core cheminformatics pipeline modules
├── tests/                             # Automated test cases
├── executar_pipeline.py               # Main script: runs the full workflow
├── gerar_relatorio_pdf_excel_v2.py    # Generates the v2.0 executive dashboard/report
├── requirements.txt                   # Project dependencies
├── LICENSE                            # MIT License
└── README.md                          # This documentation
```

## Author

**Ingrid Lohana** — Biological Sciences undergraduate working toward a master's degree in Computational Biology, with research interests in genomics, transcriptomics, and cheminformatics.

GitHub: [@ingridlohana359-rgb](https://github.com/ingridlohana359-rgb)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
