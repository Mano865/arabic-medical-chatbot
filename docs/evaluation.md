# Evaluating Arabic medical question answering · DEPI Team 4

[Setup](README.md) · [Implementation](../notebooks/arabic_medical_chatbot.ipynb)

## Interpretation

The generator can produce fluent but incorrect answers. The prototype has no demonstrated clinical validation and must not guide diagnosis or treatment. Review failure cases with qualified experts.

## Verification checklist

- Remove identifying content
- Separate related questions across splits
- Check generated answers for unsupported claims
- Record errors for expert review

## Run record

Keep a separate record for each experiment. Use the same split and preprocessing for any baseline comparison.

| Evidence | What to save |
| --- | --- |
| Source | Git revision, data revision and row or file counts |
| Environment | Python version, accelerator and output of `python -m pip freeze` |
| Protocol | Seed, split membership, transformations, settings and selection rule |
| Result | Metric definition, sample count, aggregate and failure cases |
| Reuse | Model and preprocessing artifacts from the same run |

Stored notebook output is historical. A new run must establish its own results.
