# Eight Documents and a Threshold

Technical note on the Semantic Support Atlas / rag-demo: what the retrieval tests actually measure, and what the demo cannot do.

- Read the published version: https://doi.org/10.5281/zenodo.25108144 (Zenodo, CC BY 4.0)
- Short version: https://dev.to/ankushsingh21123blip/eight-documents-and-a-threshold-what-my-rag-demos-tests-actually-measure-12no
- Source code: https://github.com/ankushsingh21123-blip/rag-demo

## What the demo is

A FastAPI service that answers questions over eight fictional support passages using a browser-local quantised embedding model (`Xenova/all-MiniLM-L6-v2`, 384 dimensions, ~23 MB). Retrieval runs in Postgres/pgvector through an RPC bounded to five rows and a one-second statement timeout. There is no generative model in the deployed path: answers are concatenated quotations from the retrieved passages, and a passage is only quoted if its cosine similarity clears a 0.30 threshold set by hand.

## What the tests measure

62 pytest tests pass (20 semantic, 42 legacy). They verify the plumbing: that the embedder is deterministic, that the vector round trip is exact to >0.999, that the RPC honours its row bound and timeout, that the threshold rejects unrelated questions, and that the fallback path works without a network. They do not measure retrieval quality. The evaluation set is twenty paraphrases written by the author over the same eight passages, so a high score there shows the retriever recognises the author's own wording, not that it generalises.

## What it cannot do

It cannot answer a question whose answer is not already a sentence in one of the eight passages, it cannot reason across passages, and it cannot say "I don't know" in words it generated itself. The similarity score is a retrieval score, not a confidence score, and nothing in the demo calibrates it. The Gemini embedding path (`text-embedding-004`) is only exercised against a fake client; the Vercel and Render deployment configs have never been deployed.

## Contents

- `report.md` - the note in Markdown
- `Eight-Documents-and-a-Threshold.pdf` - the same note as submitted to Zenodo
