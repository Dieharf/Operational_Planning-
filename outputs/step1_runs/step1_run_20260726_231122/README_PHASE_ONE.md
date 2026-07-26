# Phase One — Step 1 COPP-NOA Setup

## Project
Integrated COPP-NOA Quantitative Decision Support Framework

## Run
- Run ID: `20260726_231122`
- Run Name: `step1_run_20260726_231122`
- Branch: `step1-phase1-repo-source-setup`
- Created: `2026-07-26 23:16:02`

## Purpose of Phase One

This phase prepares the repository and run structure for Step 1 modelling.

It includes:
1. Git clone and branch setup.
2. Standard folder structure.
3. Generic Step 1 sub-stage configuration.
4. Generic source-type and authority rules.
5. Quantitative model configuration.
6. Model and QLoRA adapter policy.
7. Unified Step 1 row schema.
8. Source packet upload and source file register.
9. Execution manifest.

## Important Model Policy

No base model is loaded in Phase One.

Base model loading is provider-neutral and will be handled in Phase Two using the Colab A100 runtime or another local/runtime model path.

Hugging Face may be used later only to store QLoRA adapters if required.

## Phase One Outputs

- `configs/step1_substages.yaml`
- `configs/source_type_rules.yaml`
- `configs/quantitative_config.yaml`
- `configs/model_config.yaml`
- `configs/step1_row_schema.yaml`
- `outputs/step1_runs/step1_run_20260726_231122/manifest/source_upload_register.csv`
- `outputs/step1_runs/step1_run_20260726_231122/manifest/source_file_register.csv`
- `outputs/step1_runs/step1_run_20260726_231122/manifest/phase_one_manifest.json`

## Phase Two Will Do

Phase Two will:
1. Load the selected high-end model on A100.
2. Load or prepare QLoRA adapter.
3. Build source blocks from uploaded files.
4. Run LLM extraction for each Step 1 sub-stage.
5. Validate output against source-authority gates.

