# AI Training Day 01 — Local RAG FAQ Assistant

## Submission structure

```text
ai-training/
└── day-01/
    └── assignment.ipynb
```

## Run

Open `ai-training/day-01/assignment.ipynb` in VS Code/Jupyter and select the Python environment that has pandas, numpy and scikit-learn installed.

Run the notebook cells from top to bottom.

This version uses no OpenAI API, no API key, no `.env` file, and no Hugging Face download. Retrieval is local using TF-IDF and cosine similarity, and the final response is selected locally from retrieved FAQ context.

The `.venv` folder is intentionally NOT included in the GitHub submission.
