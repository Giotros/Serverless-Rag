# Evaluation plan

Retrieval quality should be a number, not a feeling. This is the smallest
harness that would make changes to chunking, embeddings or prompts honest.

## The fixed set

Keep 20 to 30 questions in a file under version control. For each question
record the expected source document, and where it helps, the expected
passage. Write questions the way a real user would ask them, not by copying
sentences out of the documents.

## What to measure

- Retrieval hit rate: how often an expected source appears in the top few
  retrieved chunks.
- Answer grounding: does the answer use the retrieved context, and does it
  say so when the context has no answer.
- Cost and latency per question, since serverless billing is part of the
  design, not an afterthought.

## How to run it

Run the set after any change to chunk size, embedding model, index settings
or prompt. Compare against the previous run saved next to the questions.
A change that lifts hit rate but doubles cost is a trade-off to decide on
purpose, not by accident.

## Limits

A small set can be overfitted. Add questions from real failures as they
happen, and keep a few held back that nobody tunes against.
