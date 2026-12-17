T3-ORBIT Anonymous Reproducibility Package
This repository contains the anonymous implementation and supporting materials for T3-ORBIT (Teacher Tri-Task Ordinal Retrieval with Bias-Aware In-Context Transfer). The package is organized for double-blind review and focuses on the code, configuration files, documentation, tests, and reproducibility utilities used by the project.

This README describes the contents of the repository only. It does not report experimental results, performance values, or comparative conclusions.
Repository Contents
.
├── artifacts/
│   └── reference_traces/
├── configs/
│   ├── ablations/
│   ├── base.yaml
│   ├── data_contract.yaml
│   └── source_variable_map.csv
├── data/
│   ├── processed/
│   └── raw/
├── docs/
├── outputs/
├── scripts/
├── src/
│   └── t3orbit/
│       ├── data/
│       ├── evaluation/
│       ├── model/
│       ├── training/
│       └── utils/
├── tests/
├── .gitignore
├── LICENSE
├── pyproject.toml
├── requirements.lock.txt
└── requirements.txt
Core Source Package
The main Python package is located in src/t3orbit/.
Model components
The src/t3orbit/model/ directory contains the model architecture and its principal components:
- t3orbit.py: integrates the complete T3-ORBIT architecture.
- tokenizer.py: converts numerical, ordinal, nominal, binary, and missing-value inputs into model-ready feature tokens.
- backbone.py: implements the shared recurrent interaction backbone.
- ctol.py: implements construct-aligned tri-task ordinal learning.
- spcd.py: implements shift-aware prototype context distillation.
- cugf.py: implements context-uncertainty gated fusion.
- copb.py: implements the fixed cross-cycle ordinal probability bridge.
- ordinal.py: provides ordinal-output and probability-conversion utilities.
Data processing
The src/t3orbit/data/ directory contains:
- io.py: input and output helpers for harmonized data files.
- schema.py: schema definitions and data-field validation.
- preprocess.py: fold-fitted preprocessing for mixed feature types.
- splits.py: grouped data-splitting utilities used by the validation workflow.
Training
The src/t3orbit/training/ directory contains:
- dataset.py: dataset and batch-construction utilities.
- losses.py: loss functions for the multi-task ordinal-learning workflow.
- trainer.py: model fitting, validation, checkpointing, and prediction routines.
- baselines.py: implementations and interfaces for baseline models.
Evaluation
The src/t3orbit/evaluation/ directory contains:
- metrics.py: ordinal prediction, discrimination, calibration, and error metrics.
- calibration.py: temperature-fitting and calibrated-probability utilities.
- protocol.py: internal and external evaluation procedures.
- robustness.py: robustness and perturbation-analysis utilities.
- statistics.py: clustered uncertainty estimation and paired statistical-testing functions.
- interpretation.py: feature-interpretation support functions.
Utilities
The src/t3orbit/utils/ directory contains configuration-loading and random-seed utilities used across the pipeline.
Configuration Files
The configs/ directory contains the experiment and data specifications:
- base.yaml: main configuration for data paths, preprocessing, model construction, training, calibration, and evaluation.
- data_contract.yaml: required schema for the harmonized development and external-cycle inputs.
- source_variable_map.csv: mapping template between source-release variables and stable canonical feature names.
- ablations/all.yaml: configuration for component-ablation runs.
Executable Scripts
The scripts/ directory contains command-line entry points for the repository workflow:
- verify_package.py: checks required files, configurations, imports, and data-contract settings.
- check_reference_traces.py: validates the structure and manifest of the supplied reference traces.
- audit_data.py: audits harmonized input files against the declared data contract.
- train_cv.py: runs grouped cross-validation for T3-ORBIT.
- run_baselines.py: executes the supported baseline workflow.
- run_external.py: performs frozen external-cycle evaluation.
- run_ablations.py: runs configured component ablations.
- run_robustness.py: runs robustness and calibration checks.
- run_statistics.py: performs clustered uncertainty estimation and paired tests.
- run_interpretability.py: produces model-interpretation artifacts.
- benchmark_efficiency.py: records computational-efficiency information.
- render_paper_tables.py: converts machine-readable output files into table-ready summaries.
- _common.py: provides shared script-level loading and runtime utilities.
Documentation
The docs/ directory contains supporting documentation:
- DATA_PREPARATION.md: describes local data preparation and harmonization requirements.
- REPRODUCTION_PROTOCOL.md: specifies the intended workflow and execution order.
- RESULTS_MAP.md: maps generated output files to reporting components without embedding result values in the source code.
- OFFICIAL_BASELINE_CONTRACT.md: defines the file and identity-alignment requirements for externally produced comparison-model probabilities.
- REFERENCE_TRACE_NOTICE.md: explains the status and permitted use of the supplied reference traces.
- ANONYMITY_CHECKLIST.md: lists checks used to remove identifying information from the review package.
Tests
The tests/ directory contains unit checks for:
- ordinal probability operations;
- cross-cycle bridge behavior;
- metric calculations;
- leakage-control safeguards.
The tests are implemented with pytest.
Data Directories
The repository includes empty data/raw/ and data/processed/ directories as local data locations. It does not redistribute ICILS records.

The processing and training code expects the following harmonized files when the complete workflow is run:
data/processed/icils_2023_harmonized.parquet
data/processed/icils_2018_harmonized.parquet
The required columns and feature types are specified in configs/data_contract.yaml. The source-to-canonical mapping boundary is provided in configs/source_variable_map.csv.
Reference Traces and Output Directory
The artifacts/reference_traces/ directory contains manuscript-aligned reference trace files and a manifest for checking file structure and table-rendering targets. These files are supplied reference materials and are not runtime-generated outputs.

The outputs/ directory is reserved for machine-readable files produced when the scripts are executed. It is initially retained through .gitkeep and may receive CSV and JSON files from training, evaluation, robustness, statistics, efficiency, and manifest-generation routines.
Environment Files
- requirements.txt: supported dependency ranges.
- requirements.lock.txt: pinned reference dependencies.
- pyproject.toml: package metadata, build configuration, dependencies, and test/lint settings.
The reference environment uses Python 3.11. The package metadata supports Python 3.10 or later.
License and Anonymity
The repository includes an MIT license attributed to anonymous authors for the review stage. The package contains no author names, institutional affiliations, workstation identifiers, absolute local paths, or embedded source-data records.
