# COPP Step 1 - Stage 2 RAG + Agents

## Purpose

This branch implements Stage 2 of the COPP Step 1 automation framework.

Stage 1 created the synthetic/unclassified training dataset.
Stage 2 uses that dataset as a RAG knowledge base and applies specialist agents using a Hugging Face open-source model API.

## Branch

`stage-2-rag-agents`

## Model

Generation model:

`Qwen/Qwen2.5-7B-Instruct`

Embedding model:

`sentence-transformers/all-MiniLM-L6-v2`

## Specialist Agents

1. DirectiveExtractionAgent
2. FourCFAgent
3. HigherAssumptionAgent
4. CommandRelationshipAgent
5. CommanderGuidanceAgent
6. WarningOrderAgent
7. CollationAgent
8. ValidationAgent

## COPP Step 1 Outputs

- step1_planning_state.json
- directive_register.csv
- four_cf.csv
- higher_assumptions.csv
- command_relationships.csv
- commander_guidance.csv
- master_planning_register.csv
- initial_warning_order.md
- command_relationship_graph.html
- quality_flags.json

## Stage 2 Logic

This stage is not fine-tuning. It is a RAG + agent orchestration layer.

The AI model is used for:
- extraction
- classification
- drafting deductions
- identifying assumptions
- generating initial warning order
- collating planning outputs

Non-AI logic is used for:
- schema validation
- AHP priority scoring
- missing element detection
- ambiguity flagging
- command relationship graphing

## Next Branches

Stage 3:

`stage-3-qlora-finetune`

Stage 4:

`stage-4-evaluation`