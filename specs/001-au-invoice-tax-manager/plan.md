# Implementation Plan: Australian Invoice Tax Management System

**Branch**: `001-au-invoice-tax-manager` | **Date**: 2025-11-08 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-au-invoice-tax-manager/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

Build a local GPU-accelerated Gradio web application for Australian small businesses to automate invoice tax record-keeping. The system uses the Qwen2.5-VL-7B-Instruct-AWQ vision-language model to extract tax-relevant data from invoice images, validates against Australian tax regulations (GST, ABN), stores records in dual format (database + spreadsheet), and provides a conversational chatbot for querying invoice data and ATO tax guidance.

## Technical Context

**Language/Version**: Python 3.10+ (required for Gradio 4.x and transformers library compatibility)
**Primary Dependencies**: Gradio (web UI), transformers + AutoAWQ (Qwen model), torch (GPU acceleration), [NEEDS CLARIFICATION: database choice - SQLite for simplicity vs PostgreSQL for robustness]
**Storage**: Relational database for invoice records + XLSX/CSV files for spreadsheet export + local file system for uploaded invoice images + [NEEDS CLARIFICATION: vector database for tax regulation RAG - ChromaDB, FAISS, or Qdrant]
**Testing**: pytest (unit/integration tests), gradio.TestClient (UI testing)
**Target Platform**: Local workstation with NVIDIA GPU (CUDA-capable for AWQ quantization), Windows/Linux
**Project Type**: Single web application (Gradio-based interface)
**Performance Goals**: Model inference optimized for GPU (AWQ quantization), spreadsheet operations handle 10,000+ invoice records efficiently
**Constraints**: Must run locally (no cloud dependencies for core functionality), offline-capable after initial ATO document download, GPU memory <16GB VRAM for model loading
**Scale/Scope**: Single-user application, ~100-500 invoices per year typical small business, chatbot query response <5 seconds

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

[Gates determined based on constitution file]

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
# [REMOVE IF UNUSED] Option 1: Single project (DEFAULT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [REMOVE IF UNUSED] Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
