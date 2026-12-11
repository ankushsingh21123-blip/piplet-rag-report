# Eight Documents and a Threshold

### A technical report on the Semantic Support Atlas retrieval demo (rag-demo)

Ankush Singh - 12 December 2026

Published version: https://doi.org/10.5281/zenodo.25108144

## Abstract

This report describes a small retrieval demo, records exactly what it does, and separates what its tests prove from what they are often read as proving. The demo embeds eight fictional support passages in the browser, stores their vectors in PostgreSQL with pgvector, and returns exact quotations with a cosine similarity for each. It has no generative model, no document upload and no user accounts. Its twenty semantic tests show that a set of hand-written paraphrases retrieve the passage the author expected, and that one unrelated question retrieves nothing. They do not measure retrieval quality in any sense that would transfer to a real corpus. The report also records three things that failed or remain unverified: an earlier hash-based embedding path that produced similarity numbers without semantic meaning, a hosted Gemini embedding path that was never exercised against the live service, and a similarity threshold chosen by hand and presented nowhere as a calibrated confidence.

## 1. What the demo is

The repository is `ankushsingh21123-blip/rag-demo`, published under the name Semantic Support Atlas. The verification described here is the one recorded in the repository on 22 November 2026. It was built as a portfolio artifact, with synthetic data throughout.

The pipeline has four parts:

1. **Client-side embedding.** Transformers.js runs a quantised `Xenova/all-MiniLM-L6-v2` in the browser, downloading roughly 23 MB of weights on first use, and produces normalised 384-dimensional vectors locally. The query never leaves the device as text.
2. **A narrow API.** `POST /query` accepts a question of 3 to 300 characters and a 384-dimensional vector, rejects vectors that are not finite, not bounded by 1.001 per component, or not of unit length, and caps request bodies at 20 KB.
3. **Retrieval.** A read-only Supabase RPC runs a pgvector cosine-distance search over the corpus schema, returns at most three rows for a query (the function itself is bounded to five), and carries a one-second statement timeout.
4. **Answer assembly.** A LangChain `RunnableLambda` chain keeps rows at or above a 0.30 cosine score and returns them as numbered exact quotations with source titles and scores. If nothing clears the threshold, it returns a fixed sentence saying no sufficiently close passage was found.

Two properties matter for reading the rest of this report. First, there is no language model in the deployed path: the "answer" is concatenated source text, labelled in the response as `extractive quotations, not an LLM`. Second, the corpus is eight hand-written passages, each stored with a precomputed vector from the same quantised model.

## 2. What the checks actually measure

The repository reports 62 passing pytest tests, of which 20 cover the semantic path and 42 cover the earlier mode. The semantic tests are behavioural assertions of this shape: given this question, the expected passage appears among the returned rows; given an unrelated question, nothing clears the threshold. Alongside them, a round-trip check confirms that storing a known vector and querying with it returns that row at a score above 0.999.

That last check is worth naming precisely, because it is easy to mistake for a quality result. A score of 0.999 on an exact vector confirms that the vector travels intact from client to database, that the distance operator is cosine, and that the RPC returns the nearest row. It is a plumbing test. It says nothing about whether the retrieval is good, because the vector is the same vector.

The paraphrase tests are stronger, but still narrower than they look:

- **The query set is not held out.** The author wrote both the passages and the questions. A question that fails is usually rewritten until it passes, which is a legitimate way to build a demo and an illegitimate way to estimate performance.
- **Relevance has one labeler and no adjudication.** There is no second annotator, no relevance grade, and no distinction between a passage that answers the question and a passage that merely shares its vocabulary.
- **There is no baseline.** No BM25 or TF-IDF comparison is reported, so the embedding model's contribution over lexical matching is unmeasured.
- **There is no ranking metric.** Recall at k, mean reciprocal rank and nDCG are all absent. With three rows returned and eight passages in the corpus, recall at 3 has a ceiling that is easy to reach and hard to interpret.
- **The threshold is a constant, not a finding.** 0.30 was chosen by hand. The code comment says so, and the response labels the number as a retrieval similarity rather than an answer confidence. No sweep shows how many false positives and false negatives sit either side of it.

The honest summary of the evidence is therefore: across a set of twenty semantic tests built on author-written paraphrases over eight short passages, the intended passage is retrieved, and one unrelated question is correctly refused. That is a useful smoke test. It is not a measurement of retrieval quality, and it cannot be extrapolated to a corpus of any realistic size, where the hard cases are near-duplicate passages, questions that need two documents, and questions whose vocabulary overlaps a wrong passage.

## 3. What the similarity number means

The score is the cosine similarity between two 384-dimensional quantised MiniLM vectors. It is comparable within one embedding model and one corpus. It is not comparable across models, not a probability, and not a statement that the quotation supports an answer, because nothing in the deployed path checks support: the passage is returned, not used to generate a claim that could then be verified against it.

Two consequences follow. A user who reads 0.62 as "62 percent confident" is reading something the system does not compute. And a threshold that behaves well on eight passages will need recalibration on any larger corpus, because the distribution of nearest-neighbour scores shifts with corpus size and with how topically similar the documents are to each other.

There is also a trust-boundary point that the demo does not hide but does not emphasise. The backend receives the query vector from the client and validates only that it is a finite unit vector. It cannot verify that the vector came from the stated model. A caller who sends an arbitrary unit vector can steer retrieval without sending a question that matches it. For a read-only demo over fictional text this is harmless. In any system where the corpus is sensitive, the embedding must move server-side or the vector must be bound to a signed request.

## 4. What failed, and what was never verified

**The earlier embedding path was not semantic.** The first version of this demo had no embedding model. It used a deterministic hash-based embedder so that the application and its tests could run with no API key and no cost. That path returns vectors whose cosine similarity tracks token overlap. It produced a number in the same place, in the same format, as a semantic score, and that number meant something different. The repository now labels it in code, in API responses and in the legacy readme, and the deployed entrypoint no longer uses it. The failure mode is worth recording because it is general: a fallback that preserves the shape of a result while changing its meaning is harder to notice than an error.

**The hosted embedding path was never exercised live.** The earlier mode's Gemini embeddings (`text-embedding-004`) and its grounded answer generation are covered by tests that use a fake HTTP client and record the request shape. No live call was made from the build machine, because no key was used and no Docker or Postgres was available there. The current semantic path is different: it was verified end to end against a real remote pgvector database on 22 November 2026. But the Gemini path should still be described as untested against the live service rather than as working.

**Deployment was unverified at build time.** The Vercel and Render configurations were written and not deployed from the build machine. The repository says so, and the honest status is that the first deploy is the verification step, not a formality after it.

**The documented test count drifted.** The repository description still says 36 of 36 tests pass, while the readme records 62 after the semantic work. Both numbers were true on different days. Anyone reading only the description gets an out-of-date figure, which is the ordinary cost of a description field that nobody re-reads.

## 5. What a real retrieval evaluation would need

None of this is expensive, and none of it is done here. In rough order of value:

1. **A held-out query set written by someone other than the passage author**, or at minimum frozen before tuning, with two annotators and a disagreement count.
2. **A lexical baseline** on the same queries, so the embedding model has to beat something.
3. **Recall at k and MRR**, reported with the corpus size, plus a threshold sweep showing the precision and recall trade-off rather than a single hand-picked cut-off.
4. **A larger corpus with deliberate near-duplicates**, including at least a few questions that need two passages, since single-passage retrieval flatters every retriever.
5. **An error analysis of the failures**, which is usually the most useful section of a retrieval paper and the one most often skipped.

## 6. Reproduction

The repository is public, MIT licensed for its code, and runs without keys or a database in its in-memory mode. The semantic path needs a Supabase project, the schema in `schema.semantic.sql`, and the eight seeded passages. The verification recorded in the readme used a local FastAPI server against the remote database:

```
python -m pip install -r requirements.txt
python -m uvicorn app.semantic:app --host 127.0.0.1 --port 8000
python -m pytest -q
```

## 7. What this report does not claim

It does not claim production readiness, security review, scale, or general competence with retrieval-augmented generation. It does not claim that the demo's retrieval quality has been measured, only that specific expected passages were returned for specific author-written questions. It does not claim novelty: the architecture is a standard embedding, vector-search and quotation pattern, assembled at small scale with free-tier services.

## 8. Disclosure

The demo was built with AI assistance, and this report was prepared with AI assistance from the repository's own code, readme and recorded verification. Every technical claim above was checked against the repository contents at the time of writing. The repository is the authority; where the readme and the code disagree, the code is quoted.
