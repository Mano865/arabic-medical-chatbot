# Arabic medical question answering · DEPI Team 4

Fine-tune AraBART on Arabic question and answer pairs for a team research prototype.

[Team 4 presentation](Medical_ChatBot.pdf) · DEPI group project. The repository contains the shared implementation.

[Open the notebook](notebooks/arabic_medical_chatbot.ipynb) · [Setup and workflow](docs/README.md) · [Evaluation](docs/evaluation.md) · [License](LICENSE)

## How it works

The cleaning stage drops missing pairs, applies quality checks and retains one answer per question. A medical prefix conditions the input. Seq2SeqTrainer fine-tunes `moussaKam/AraBART` against tokenized answers.

```mermaid
flowchart TD
    N0["Arabic questions and answers"]
    N0 --> N1["Clean and filter pairs"]
    N1 --> N2["Deduplicate questions"]
    N2 --> N3["Add task prefix"]
    N3 --> N4["AraBART encoder and decoder"]
    N4 --> N5["Generated answer"]
    classDef result fill:#123648,color:#e6f7ff,stroke:#39d0c3
    class N5 result
```

## Start here

Provide an authorized, de-identified `Train_Cleaned.xlsx` workbook with q_body and a_body columns. The notebook takes up to 40,000 rows. Keep the workbook outside Git. Use synthetic examples for demonstrations.

From the repository root, follow the [environment instructions](docs/README.md) before running the notebook. Inspect a synthetic pair before training. Save the model and tokenizer together under `arabart_medical_chatbot`. Use `generate_response` only for research evaluation.

## Reading the results

The generator can produce fluent but incorrect answers. The prototype has no demonstrated clinical validation and must not guide diagnosis or treatment. Review failure cases with qualified experts.
