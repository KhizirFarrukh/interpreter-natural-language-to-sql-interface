# Plan: Interpreter (Natural Language to SQL Interface)

## Objective

**Given:** A question and database schema.

**Produce:** SQL and its results.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a chat interface over a sample database.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: Spider and BIRD: many databases with held-out schemas for testing. Databases about alcohol, gambling or lending are excluded.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Schema linking

Select relevant tables and columns.

### Phase 2: Generate

Prompted LLM and a fine-tuned open model.

### Phase 3: Execute safely

Read-only connection, timeouts and row limits.

### Phase 4: Self-correct

Feed execution errors back once or twice.

### Phase 5: Evaluate

Execution accuracy by difficulty.

### Phase 6: Package and write up

- Build the deliverable: a chat interface over a sample database.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Template baseline, zero-shot prompt, schema-linked prompt, fine-tuned model.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Execution accuracy on unseen databases, with cost and latency.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Destructive SQL | Read-only role and statement allow-list |
| Plausible but wrong results | Show the SQL and ask to clarify ambiguous questions |

## Tools

Python, SQLite/PostgreSQL, sqlglot, transformers or an LLM API, Streamlit

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Schema linking
- [ ] Phase 2: Generate
- [ ] Phase 3: Execute safely
- [ ] Phase 4: Self-correct
- [ ] Phase 5: Evaluate
- [ ] Phase 6: Package and write up
