# API Security Docs Assistant

Ask a question about API security and get an answer drawn only from the [OWASP API Security Top 10 (2023)](https://github.com/OWASP/API-Security) and the security pages of the [NestJS docs](https://github.com/nestjs/docs.nestjs.com), with the sources listed so you can check it.

**[Live demo](https://rag-security-app.vercel.app)** · Next.js · TypeScript · Supabase + pgvector · Jina embeddings · Groq

<img src="docs/linkedin-rag-assistant.png" alt="A question about NestJS and its answer in the app" width="560">

## Retrieval results

I wrote the test questions by hand and measured retrieval before working on the UI.

| Setup | Questions | Hit@5 | MRR |
|---|---|---|---|
| Vector search only (baseline) | 14 | 0.93 | 0.80 |

- **Hit@5:** how often a correct section appears in the top 5 results. It did for 13 of 14 questions.
- **MRR:** how high the first correct section ranks, where 1.0 means it always comes first.

The miss was "What is API7 in the OWASP API Security Top 10 2023?". Vector search returned the introduction and overview pages instead of the API7 page. The question hinges on an exact label, "API7", so adding keyword search is the next thing to try.

This is a small test set, and it scores retrieval only, not the quality of the written answers. Full results are in [`eval/results`](eval/results).

## How it works

```mermaid
flowchart LR
  subgraph Ingest
    A[Markdown docs] --> B[Split by heading] --> C[Embed with Jina] --> D[(Supabase pgvector)]
  end
  subgraph Ask
    Q[Question] --> E[Embed with Jina] --> F[Top 5 chunks] --> G[Groq LLM] --> H[Answer + sources]
  end
  D --> F
```

The 30 source files become 246 chunks.

### Design choices

- **Split by heading, not by length.** The Markdown is parsed into a tree, so each chunk belongs to one section. Sections over 800 tokens are split between paragraphs or code blocks.
- **Keep code together.** A code block is only split if it is over 800 tokens by itself. It is then split between lines, and each part keeps its language tag.
- **Add the heading path before embedding.** Each chunk is embedded with a path such as `CORS > Getting started`, so a short section keeps its context.
- **Answer only from the docs.** The prompt tells the model to cite its sources, to say when the docs don't cover a question, and to ignore any instructions inside the retrieved text.

## Run it locally

You need [Bun](https://bun.sh), a Supabase project, and API keys for [Jina](https://jina.ai) and [Groq](https://console.groq.com).

1. Install:

   ```bash
   git clone https://github.com/abdulwahb1/rag-security-app.git
   cd rag-security-app
   bun install
   ```

2. Create `.env.local`:

   ```bash
   NEXT_PUBLIC_SUPABASE_URL=
   SUPABASE_SERVICE_ROLE_KEY=   # server only, never expose this to the browser
   JINA_API_KEY=
   GROQ_API_KEY=
   # LLM_MODEL=                 # optional, defaults to openai/gpt-oss-20b
   ```

3. In the Supabase SQL editor, run `migration01.sql` and then `migration02.sql` from `supabase/migrations`. **Before running the first one, change `vector(1536)` to `vector(1024)`** to match the Jina embeddings.

4. Load the docs, then start the app:

   ```bash
   bun scripts/ingest.ts
   bun dev
   ```

   Run the ingest once. Running it again adds duplicates, so empty the `documents` table first (its chunks are deleted with it).

To rerun the evaluation: `bun scripts/eval-retrieval.ts`

On Vercel, also set `CRON_SECRET`. A daily job queries the database so that a free Supabase project isn't paused for inactivity.

## Where things are

| Path | Contents |
|---|---|
| `app/api/chat` | Retrieves chunks and generates the answer |
| `lib/ingest` | Parsing, chunking and embedding |
| `lib/retrieval` | Vector search |
| `lib/prompts` | Answer prompt |
| `lib/config.ts` | Models, chunk size and number of results |
| `eval` | Test questions and results |
| `data/raw` | Source documents |

## Next steps

- [ ] Add keyword search and compare it with the baseline
- [ ] Rerank results
- [ ] Expand the test set, and score answers and refusals too
- [ ] Add rate limiting and input length limits to the chat endpoint
- [ ] Stream answers and render Markdown in the UI
