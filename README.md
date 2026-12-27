![Serverless RAG](assets/banner.svg)

# Serverless RAG

I wanted a retrieval-augmented generation setup that does not need a server
running all day. This project puts the moving parts on serverless pieces:
documents go in, they get chunked and embedded, and questions are answered
from the retrieved context instead of from the model's memory alone.

![Architecture](assets/architecture.svg)

## Stack

Python, OpenAI for embeddings and answers, Pinecone as the vector store, AWS
serverless resources (bucket, queue, table). The repo already has tests,
docs and infra folders.

## Run it

Copy `.env.example` to `.env`, fill in your own keys and AWS resource names,
then follow the infra notes in the repo.

## How to read this repo

Start with the docs and infra folders, then the tests. They show the intended
shape better than any diagram. The picture above is only a map: documents,
chunking and embedding, the vector store, retrieval, then the answer.

## Honest limits

This is a working prototype, not a product. Chunking is simple, there is no
evaluation harness yet, and costs depend on your own OpenAI, Pinecone and AWS
usage.

## Next idea

Add a small evaluation set: a fixed list of questions with expected source
documents, run on every change, so retrieval quality is measured instead of
guessed. That turns "it feels better" into a number I can trust. A first
version of that plan is written down in [EVALUATION.md](EVALUATION.md).
