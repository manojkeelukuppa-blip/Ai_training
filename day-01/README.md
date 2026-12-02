# AI Training Day 01 — Local RAG FAQ Assistant

## Project Overview

This project implements a simple FAQ Assistant using a **local Retrieval-Augmented Generation (RAG) approach**.

The application uses a predefined FAQ knowledge base and retrieves the most relevant FAQ for a user's question using local text vectorization and cosine similarity.

### Key Features

- Local RAG-style FAQ retrieval
- No OpenAI API
- No API key
- No `.env` file
- No Hugging Face API/token
- No external LLM service
- TF-IDF based local vector representation
- Cosine similarity for document retrieval
- Interactive FAQ assistant
- Fully self-contained Jupyter Notebook

## Project Structure

```text
ai-training/
└── day-01/
    ├── assignment.ipynb
    ├── README.md
    └── requirements.txt
```

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity

## RAG Workflow

```text
User Question
      ↓
Question Vectorization
      ↓
TF-IDF Vector Representation
      ↓
Cosine Similarity
      ↓
Retrieve Relevant FAQ
      ↓
Use Retrieved FAQ as Context
      ↓
Return Grounded Answer
```

## How to Run

1. Open `assignment.ipynb` in VS Code or Jupyter Notebook.
2. Select the Python environment containing the required packages.
3. Run the notebook cells from top to bottom.
4. Use the interactive assistant cell to ask FAQ questions.
5. Type `exit` or `quit` to stop the interactive assistant.

## Example

**Question:**

```text
How long does delivery take?
```

**Answer:**

```text
Standard delivery usually takes 3 to 5 business days.
Express delivery usually takes 1 to 2 business days.
```

## GitHub Submission

Only the project files required for the assignment should be committed.

Do **not** commit:

- `.venv/`
- Python cache files
- `.pyc` files
- IDE-specific files
- Local model/cache directories
- Chroma databases from previous versions

The intended Day 01 submission is:

```text
ai-training/
└── day-01/
    ├── assignment.ipynb
    ├── README.md
    └── requirements.txt
```
