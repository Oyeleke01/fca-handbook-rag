# FCA Handbook Assistant

A retrieval-augmented question-answering assistant over selected chapters of the FCA Handbook (PRIN, SYSC, FCG, DISP, COBS). It answers in plain English, cites the provisions it used, checks every citation against the retrieved text, and refuses questions the loaded text does not cover.

**Not legal advice.** This is a research aid.

## How it works
1. **Ingest:** 22 chapters fetched from the FCA Handbook API (1,246 provisions).
2. **Clean and chunk:** HTML stripped, placeholders dropped, long provisions split into 1,500 chunks of up to 300 tokens.
3. **Embed:** `all-mpnet-base-v2`.
4. **Retrieve:** top 100 by embedding similarity, reranked by a cross-encoder, merged by reciprocal rank fusion with a small bonus for binding rules. A relevance cutoff rejects off-topic questions.
5. **Generate:** Gemma 2 9B via Ollama, temperature 0, with a prompt that restricts answers to the retrieved provisions.
6. **Verify:** citations not among the retrieved provisions are replaced with "[unverified citation]", and uncited points trigger a warning.
7. **App:** a Gradio interface that shows the answer and the retrieved provisions.

## Results
30 test questions (22 answerable, 8 that should be refused).

| Metric | Result |
|---|---|
| Retrieval recall@5, dense / rerank / fused | 0.86 / 0.86 / 0.91 |
| Retrieval recall@5 with rule bonus (exploratory) | 0.95 |
| Correct refusals | 7/8 |
| Wrongly refused answerable questions | 1/22 |
| Answers citing a gold provision | 20/22 |
| Answers with an unverified citation | 2 (both flagged) |
| Manual grading, 7 specific questions: correct / supported / complete | 0.93 / 0.93 / 0.64 |

The gold sets were corrected after the first run (first-run recall: 0.73 / 0.73 / 0.77). The rule bonus was tuned on the same questions, so treat it as exploratory. Full answers are in `results/`.

## Limitations
- Answers are accurate but often incomplete: the model uses one to three of the five retrieved provisions.
- One question is answered from general knowledge despite the refusal rule, one broad question gets a thin answer, and one two-topic question is refused.
- Small test set and a single grader.
- Only parts of the Handbook are loaded (for example, no MCOB).
- A hosted version (Hugging Face Inference Providers) was prepared but not deployed, because the provider requires payment details. The app runs locally.

## Run it
1. Install [Ollama](https://ollama.com) and run `ollama pull gemma2:9b`.
2. `conda create -n fca-rag python=3.11`, activate it, then `pip install -r requirements.txt`.
3. Create a `.env` file with `FCA_API_TOKEN=...` and `FCA_API_BASE_URL=https://api.handbook.fca.org.uk` (a token comes from registering for the FCA Handbook API).
4. Open `notebooks/fca-rag.ipynb` and run it top to bottom. The last cell launches the app.

## Data and licence
Handbook content is © FCA, fetched through the FCA Handbook API under its published terms. This repository contains no Handbook data: `data/` is git-ignored, and you fetch the text yourself with your own token.
