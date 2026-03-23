# Documentation Ablation Study - Evaluation Logs

Raw evaluation logs from the paper: *"From Metadata to Semantics: Documentation Levels and Their Effect on Text-to-SQL LLM Performance"*

## Overview

- **4 models**: GPT-4o-mini, GPT-4.1-mini, Gemini 2.0 Flash, Gemini 2.5 Flash
- **3 iterations** per model
- **11 configurations** per iteration (D0_full through D3_full)
- **70 questions** per configuration
- **9,240 total evaluations**

## File Structure

```
raw_evaluations/
  catalog_eval_YYYYMMDD_HHMMSS_s-<session>_iter<N>.json
```

### Session IDs

| Session ID | Model |
|---|---|
| `3aa62496` | GPT-4o-mini |
| `ae058489` | Gemini 2.0 Flash |
| `gemini25flash_v2` | Gemini 2.5 Flash |
| `gpt41mini_v2_clean` | GPT-4.1-mini |

## JSON Structure

Each file contains:
- `evaluation_timestamp`: ISO timestamp of the evaluation run
- `model`: Model identifier
- `session_id`: Session identifier
- `iteration`: Iteration number (1-3)
- `configs`: Dictionary of 11 configurations, each containing 70 evaluated questions with generated SQL, execution results, and scoring metrics
