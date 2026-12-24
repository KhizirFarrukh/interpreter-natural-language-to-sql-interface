# Natural Language to SQL Interface

**Project name:** Interpreter
**Category:** LLM Systems
**Difficulty:** Advanced

## Overview

Translate plain-English questions into executable SQL over an unfamiliar multi-table schema. Covers schema linking, execution-guided decoding, self-correction on SQL errors, and execution-accuracy eval rather than string match.

## Motivation

Most people with data questions cannot write SQL, and a wrong query that runs is worse than an error.

## Problem definition

- **Input:** A question and database schema
- **Output:** SQL and its results

## Data

Spider and BIRD: many databases with held-out schemas for testing. Databases about alcohol, gambling or lending are excluded.

- <https://yale-lily.github.io/spider>
- <https://bird-bench.github.io/>
- <https://huggingface.co/datasets/xlangai/spider>

## Approach

- **Schema linking:** Select relevant tables and columns.
- **Generate:** Prompted LLM and a fine-tuned open model.
- **Execute safely:** Read-only connection, timeouts and row limits.
- **Self-correct:** Feed execution errors back once or twice.
- **Evaluate:** Execution accuracy by difficulty.

**Models compared:** Template baseline, zero-shot prompt, schema-linked prompt, fine-tuned model.

## How success is measured

Execution accuracy on unseen databases, with cost and latency.

## Challenges

- Destructive SQL.
- Plausible but wrong results.

## Deliverable

A chat interface over a sample database.

## Technology

Python, SQLite/PostgreSQL, sqlglot, transformers or an LLM API, Streamlit

## Possible extensions

- Few-shot example retrieval from past queries.
