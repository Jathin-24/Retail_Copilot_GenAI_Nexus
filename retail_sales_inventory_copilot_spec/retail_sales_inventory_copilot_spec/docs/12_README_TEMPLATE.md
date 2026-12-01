# README TEMPLATE

The final README must begin EXACTLY:

TRACK_ID=PS6

Then include:

# Retail Sales and Inventory Copilot

## What it does

Explain:
- manager dashboard;
- multi-store view;
- product/sales/inventory analytics;
- natural-language copilot;
- attention alerts;
- recommendations;
- explainability;
- refusal behavior.

## How to run

Requirements:
- Python 3.11
- Gemini API key

Commands:

```bash
pip install -r requirements.txt
python app.py
```

Then open:
`http://localhost:8000`

Environment variable:

```bash
GEMINI_API_KEY=your_key_here
```

Never place the real key in the repository.

## Architecture

Explain deterministic analytics vs Gemini.

## Data

Explain:
- synthetic dataset;
- Excel template;
- generated documents;
- simulation scenarios.

## RAG

Explain local retrieval and Gemini embeddings.

## AI grounding

Explain that Gemini does not authoritatively calculate operational numbers.

## Demo

Include the final demo video link.

## Testing

Include test command and fresh-clone verification.

## Limitations

State:
- synthetic data;
- operational estimates are not guarantees;
- recommendations are decision support;
- causality is not inferred without evidence.

## Track-ID note

Do not change the first line from `TRACK_ID=PS6`, because the submission instructions explicitly require that exact first line even though the problem statement label says PS03.
