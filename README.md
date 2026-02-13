# vai-workflow-url-qa

Instant RAG from any URL. Fetch a web page, chunk and embed the content into MongoDB Atlas, then ask questions about it — all in a single command.

## What It Does

This workflow runs a 7-step pipeline that turns any URL into a queryable knowledge base:

1. **Fetch** — Downloads the content at the given URL via HTTP GET
2. **Chunk** — Splits the content into overlapping chunks (configurable strategy and size)
3. **Filter** — Removes short/empty chunks (< 50 characters) to keep quality high
4. **Ingest** — Embeds each chunk with Voyage AI and stores it in MongoDB Atlas
5. **Search** — Runs a vector search against the freshly-ingested content using your question
6. **Rerank** — Reranks results with Voyage AI's `rerank-2.5` model for precision
7. **Answer** — Sends the top results to an LLM to generate a cited, grounded answer

## Prerequisites

- A MongoDB Atlas cluster with Vector Search configured
- A Voyage AI API key (`vai config set api-key <key>`)
- An LLM provider configured (`vai config set llm-provider anthropic` or `openai`)

## Inputs

| Input | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `url` | string | Yes | — | The URL to fetch and ingest |
| `question` | string | Yes | — | The question to answer about the content |
| `collection` | string | No | `url_content` | MongoDB collection for storing embedded content |
| `chunk_strategy` | string | No | `recursive` | Chunking strategy: `fixed`, `sentence`, `paragraph`, `recursive`, `markdown` |
| `chunk_size` | number | No | `512` | Target chunk size in characters |
| `chunk_overlap` | number | No | `50` | Overlap between adjacent chunks |
| `limit` | number | No | `10` | Max results to retrieve when searching |
| `topK` | number | No | `5` | Results to keep after reranking |

## Installation

```bash
vai workflow install vai-workflow-url-qa
```

Or with npm directly:

```bash
npm install vai-workflow-url-qa
```

## Usage

```bash
# Ask a question about a blog post
vai workflow run vai-workflow-url-qa \
  --input url="https://www.mongodb.com/blog/post/introducing-atlas-vector-search" \
  --input question="What are the key features of Atlas Vector Search?"

# Use markdown chunking for a documentation page
vai workflow run vai-workflow-url-qa \
  --input url="https://docs.anthropic.com/en/docs/build-with-claude/tool-use" \
  --input question="How do you define tools for Claude?" \
  --input chunk_strategy="markdown" \
  --input chunk_size=1024

# Store in a named collection for reuse
vai workflow run vai-workflow-url-qa \
  --input url="https://arxiv.org/abs/2005.11401" \
  --input question="What is RAG and how does it work?" \
  --input collection="research_papers"

# Dry run to see the execution plan
vai workflow run vai-workflow-url-qa \
  --input url="https://example.com" \
  --input question="test" \
  --dry-run
```

## Example Output

```
vai workflow: URL Question & Answer
════════════════════════════════════

  ✔ Fetch URL content               200 OK, 24.3 KB           [320ms]
  ✔ Chunk fetched content            47 chunks (recursive)     [12ms]
  ✔ Remove short/empty chunks        43 passed filter          [1ms]
  ✔ Embed and store chunks           43 chunks ingested        [4.2s]
  ✔ Search ingested content          43 results → 10 returned  [230ms]
  ✔ Rerank for relevance             10 → 5 reranked           [180ms]
  ✔ Generate answer                  Answer generated          [1.8s]

Complete. 7 steps, 6.74s total.

## Answer

Atlas Vector Search provides native vector similarity search directly
within MongoDB Atlas, eliminating the need for a separate vector database.
Key features include:

1. **Native Integration** — Vector search queries run alongside standard
   MongoDB queries in the same database, using the same connection string
   and drivers.

2. **Automatic Indexing** — The `vectorSearch` index type handles
   embedding storage and ANN index construction automatically...

Sources:
  [1] Section: "Key Features" (relevance: 0.96)
  [2] Section: "How It Works" (relevance: 0.93)
  [3] Section: "Getting Started" (relevance: 0.88)
```

## Tips

- **Reuse collections:** If you plan to ask multiple questions about the same URL, use a named `collection` — the content persists and you can run `vai query` against it directly without re-ingesting.
- **Markdown pages:** Use `chunk_strategy=markdown` for documentation sites — it respects heading boundaries and produces more coherent chunks.
- **Large pages:** Increase `chunk_size` to 1024 for long-form content to reduce the number of chunks and speed up ingestion.
- **Multiple URLs:** Run the workflow multiple times with different URLs but the same `collection` to build up a knowledge base from multiple sources.

## How It Works (Pipeline Diagram)

```
URL ──→ [HTTP Fetch] ──→ [Chunk] ──→ [Filter] ──→ [Loop: Ingest]
                                                        │
Question ──→ [Vector Search] ←──────────────────────────┘
                  │
                  ▼
             [Rerank] ──→ [Generate Answer] ──→ Output
```

## Author

Michael Lynn — [github.com/mrlynn](https://github.com/mrlynn)

## License

MIT
