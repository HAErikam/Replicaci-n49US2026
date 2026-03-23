# INVEST Experimental Package: Evaluation, Improvement, and Reevaluation of User Stories with GPT-5.1
 
This package provides an experimental implementation of a 3-phase INVEST protocol, preserving the complete protocol, methodological traceability, and the statistical analysis artifacts associated with this project.

## Structure

```text
REPLICACION49ST2026/
├── .env (no disponible, se debe crear)
├── README.md
├── requirements.txt
├── run_pipeline.py
├── results/
├── statistical_analysis/
│   ├── diferencias_evaluadores_con_kruskal.csv
│   ├── estadisticas_descriptivas.csv 
│   ├── kruskal_results.csv
│   ├── variability_by_criterion.csv
│   ├── Wilcoxon pre–post results (Holm-adjusted).xlsx 
│   └── results_summary_table.pdf
└── invest_protocol/
    ├── __init__.py
    ├── cli.py
    ├── constants.py
    ├── pipeline.py
    ├── core/
    │   ├── openai_client.py
    │   └── prompts.py
    ├── io/
    │   └── excel_io.py
    ├── protocols/
    │   ├── loader.py
    │   └── protocolo_invest_completo.txt
    └── utils/
        └── helpers.py
```

## Description

1. **Responsibilities**:
   - `pipeline.py`: orchestrates the 3 phases of the protocol.
   - `prompts.py`: builds the prompts used in each phase.
   - `openai_client.py`: centralizes model calls and usage metrics.
   - `excel_io.py`: manages reading and writing the experimental Excel file.
   - `loader.py`: loads the protocol from an external reusable file.

2. **Reusable protocol**:  
   The full protocol is stored in `protocols/protocolo_invest_completo.txt`, so it can be invoked from other scripts, interfaces, or tests.

3. **Comments**:  
   The code includes comments in Spanish to explain clearly what each part does and why it is performed.

4. **Experimental replicability**:  
   The following elements are preserved:
   - the complete 3-phase workflow,
   - multiple Phase 1 runs, specifically 6,
   - a baseline run for Phase 2 and Phase 3,
   - Excel export with 4 sheets,
   - `meta.json` export,
   - token usage metrics,
   - reinforced rules for incident handling.

## Installation

```bash
pip install -r requirements.txt
```

## Configuration

> Execution incurs a USD cost for each model call in Phase 1 and Phase 2 per user story.

Create a `.env` file with:

```bash
OPENAI_API_KEY=sk-...
```

This information must not be included in any repository. It is recommended to add the corresponding restriction to `.gitignore`.

## Running from Python

```python
from invest_protocol.pipeline import ejecutar_pipeline_invest_excel

meta = ejecutar_pipeline_invest_excel(
    ruta_excel_entrada="historias_entrada.xlsx",
    runs_fase1=6,
    model="gpt-5.1",
    temperature=0.2,
    usar_corrida_base_f2_f3=1,
)
print(meta)
```

## Running from the terminal

```bash
python -m invest_protocol.cli historias_entrada.xlsx --runs-fase1 6 --model gpt-5.1 --temperature 0.2 --corrida-base-f2-f3 1
```

## Expected input format

Input data must be anonymized in advance and must not contain real data from people, databases, or infrastructure elements. This is essential for security reasons when using industrial-context data. This anonymization process is not included here; the information is generated and stored only in a local environment. Likewise, the changes made must not be published in any repository.

The `Entrada` sheet must contain exactly the following columns:

- `ID`
- `Estado de tarea`
- `Título`
- `Descripción`
- `Proyecto`
- `Criterios de aceptación`

## Generated outputs

- One `.xlsx` file with the following sheets:
  - `Entrada`
  - `Evaluada`
  - `Mejorada`
  - `Reevaluada`

- One `*.meta.json` file with run information:
  - `ID_corrida`
  - `fecha_corrida_utc`
  - `modelo`
  - `temperature`

These metadata fields are preserved for traceability and transparency in the `Evaluada`, `Mejorada`, and `Reevaluada` sheets.

## Technical notes

- Detected incidents are not converted into user stories during Phase 2. This only applies if such cases exist, as they may result from an incident being incorrectly recorded as a requirement. Although this should not be the norm in projects, the protocol explicitly handles and controls this scenario.

- If the model response in Phase 2 does not include valid `items`, the system uses a safe fallback mechanism to continue execution without interrupting the process.

## Statistical analysis included in the experimental package

In addition to the protocol implementation, this package includes statistical analysis files used to examine the behavior of the protocol in this project.

### Purpose of the statistical analysis

These statistical files document three complementary aspects:

1. **Pre–post improvement**  
   To assess whether reevaluated user stories improve relative to the baseline across the INVEST criteria.

2. **Differences between evaluators**  
   To examine whether experts and GPT-5.1 show systematic differences in the reevaluation stage.

3. **Variability and consistency**  
   To quantify dispersion and agreement among evaluators for each INVEST criterion.

### Included statistical files

- `Wilcoxon pre–post results (Holm-adjusted).xlsx`  
  Contains Wilcoxon signed-rank test results for paired comparisons between baseline and reevaluation, with Holm correction for multiple comparisons.

- `kruskal_results.csv`  
  Contains Kruskal–Wallis test results used to identify differences between evaluators by criterion in the reevaluation stage.

- `estadisticas_descriptivas.csv`  
  Includes descriptive statistics by evaluator and criterion, useful for interpreting inferential results.

- `variability_by_criterion.csv`  
  Summarizes observed variability by INVEST criterion, enabling analysis of consistency and dispersion.

- `diferencias_evaluadores_con_kruskal.csv`  
  Presents pairwise evaluator differences to help identify which comparisons best explain the observed discrepancies.

- `results_summary_table_en.docx`  
  Editable Word document that synthesizes, in a single table, the main evidence on execution, pre–post improvement, evaluator differences, and observed consistency in this context.

## Editable summary table of results

The package also includes an editable Word summary table:

- `results_summary_table.pdf`

This document synthesizes, in a single table, the analyzed components, the included evidence, what each artifact evaluates within this project, the main observed result, and its project-specific interpretation. Its purpose is to facilitate the incorporation of results into reports, appendices, or dissemination materials without relying only on the Excel or CSV files.

## Interpretation of the results in this project

In this project, the statistical results support that the protocol produces observable improvements in several INVEST criteria after reevaluation, especially in:

- `Negotiable`
- `Estimable`
- `Testable`

However, not all criteria behave in the same way. The largest evaluator differences are observed in:

- `Independent`
- `Small`

This indicates that, in this implementation, the protocol shows consistent improvements in several dimensions, but some categories remain more sensitive to evaluator interpretation than others.

## Methodological value of the statistical files

Including these files in the experimental package improves:

- process **transparency**,
- results **traceability**,
- and the study’s **methodological replicability**.

These artifacts allow other researchers to review:

- whether the protocol produces measurable improvements,
- in which criteria agreement is stronger,
- and where interpretation differences still remain.

## Important note

The statistical results included in this package must be interpreted within the specific context of this project and the analyzed sample. They are provided as complementary evidence of the protocol’s behavior and should not be generalized beyond this dataset without additional validation.
