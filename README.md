# Interpreter: Natural Language to SQL Interface

Translate plain-English questions into executable SQL over an unfamiliar multi-table schema. Covers schema linking, execution-guided decoding, self-correction on SQL errors, and execution-accuracy eval rather than string match.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Most people with data questions cannot write SQL, and a wrong query that runs is worse than an error.

| | |
|---|---|
| **Input** | A question and database schema |
| **Output** | SQL and its results |
| **Category** | LLM Systems |
| **Difficulty** | Advanced |

## Planned work

1. **Schema linking**
2. **Generate**
3. **Execute safely**
4. **Self-correct**
5. **Evaluate**

The end product: a chat interface over a sample database.

## Data

Spider and BIRD: many databases with held-out schemas for testing. Databases about alcohol, gambling or lending are excluded.

- <https://yale-lily.github.io/spider>
- <https://bird-bench.github.io/>
- <https://huggingface.co/datasets/xlangai/spider>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd interpreter-natural-language-to-sql-interface
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, SQLite/PostgreSQL, sqlglot, transformers or an LLM API, Streamlit

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
