# Running Arabic medical question answering · DEPI Team 4

[Project overview](../README.md) · [Source notebook](../notebooks/arabic_medical_chatbot.ipynb) · [Evaluation guide](evaluation.md)

## Environment

Start in the repository root with a fresh Python environment. Python 3.11 is a suggested starting point. The [dependency list](../requirements.txt) comes from the imports and is not a tested lockfile.

```sh
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# On macOS or Linux use: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m jupyter lab notebooks/arabic_medical_chatbot.ipynb
```

Choose the kernel for that environment. Run `import os, sys; print(sys.executable, os.getcwd())` to check the interpreter and working directory. Relative paths below assume the kernel starts in `notebooks/`. Skip inline installers for packages already installed.

## Input contract

Provide an authorized, de-identified `Train_Cleaned.xlsx` workbook with q_body and a_body columns. The notebook takes up to 40,000 rows. Keep the workbook outside Git. Use synthetic examples for demonstrations.

## Notebook map

Cell positions count from 1 and include Markdown. Use the symbol names to navigate after inserting cells.

| Cell | Functions and classes |
| ---: | --- |
| 12 | `clean_arabic_text`, `is_quality_medical_qa` |
| 16 | `add_medical_prefix`, `tokenize_seq2seq` |
| 28 | `generate_response` |

## Execution

The cleaning stage drops missing pairs, applies quality checks and retains one answer per question. A medical prefix conditions the input. Seq2SeqTrainer fine-tunes `moussaKam/AraBART` against tokenized answers.

Inspect a synthetic pair before training. Save the model and tokenizer together under `arabart_medical_chatbot`. Use `generate_response` only for research evaluation.

```mermaid
flowchart TD
    N0["Remove identifying content"]
    N0 --> N1["Separate related questions across splits"]
    N1 --> N2["Check generated answers for unsupported claims"]
    N2 --> N3["Record errors for expert review"]
    classDef result fill:#123648,color:#e6f7ff,stroke:#39d0c3
    class N3 result
```

## Troubleshooting

If the kernel cannot import a dependency, compare its interpreter with `python -m pip --version` in the activated shell. If memory is limited, try a small representative subset first and record any changes to the run configuration. Restart the kernel before a full comparison.
