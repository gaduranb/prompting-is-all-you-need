# Tití: agentic-rag-mcp

> **Tití design map** — artifact of the [Tití](https://github.com/gaduranb/prompting-is-all-you-need)
> methodology. This map is the project's **structural hypothesis**: declared
> before designing in depth, corrected when construction contradicts it.
> Version: v1 · Status: 🟡 estimated (not yet validated in construction)

## Identity

| Field | Value |
|---|---|
| **Purpose** | Answer user questions with context retrieved from a private corpus (RAG) or the live web, orchestrated by an MCP agent. |
| **Tití type** | Backend service + chat front-end (hypothesis: single deployable in v1) |
| **Users** | End users asking questions from a web front-end |
| **Outside the Tití** | Docs corpus (source), vector DB, web search API, LLM provider |

## Map

```mermaid
graph LR
    subgraph EXT[Outside the Titi]
        DOC[Docs corpus]
        WEB[Web search API]
        VDB[Vector DB]
        LLM[LLM]
    end

    subgraph TITI[agentic-rag-mcp]
        CLI([mcp-client])
        AG([agent])
        ING([ingestion])
    end

    USR((User)) -->|query / response| CLI
    CLI -->|forwards query| AG
    AG -->|tool: semantic search| VDB
    AG -->|tool: web search| WEB
    AG -->|prompt + context| LLM
    DOC -.->|documents, batch| ING
    ING -->|persists embeddings| IDX[(index.vec)]
    IDX -.-|lives in| VDB
```

## Nodes (domains)

### `mcp-client` — 3 features · map pending
- **Purpose:** receive the user's query, forward it to the agent, present
  the final response.
- **NOT its responsibility:** choosing sources, generating answers.

### `agent` — 5 features · map pending
- **Purpose:** the brain. Interprets the query, picks the tool (vector DB
  or web), assembles the prompt with retrieved context, calls the LLM.
- **NOT its responsibility:** indexing documents, rendering UI.

### `ingestion` — 4 features · [map](titi-child-ingestion.md)
- **Purpose:** batch pipeline — loads the corpus, chunks it, generates
  embeddings, persists the index.
- **NOT its responsibility:** answering queries in real time.

## Relationships (edges)

| From → To | Meaning | Nature |
|---|---|---|
| user → `mcp-client` | Query in, response out | Synchronous (UI) |
| `mcp-client` → `agent` | Forwards the query | Synchronous |
| `agent` → vector DB | tool: semantic search over the private corpus | Synchronous |
| `agent` → web search API | tool: web search for public/current info | Synchronous |
| `agent` → LLM | Prompt + retrieved context → final answer | Synchronous |
| docs corpus → `ingestion` | Documents arrive in batches | **Asynchronous** |
| `ingestion` → index.vec | Persists the embeddings | Internal |
| index.vec ⇢ vector DB | The artifact physically lives there | Cross-cutting |

## Open hypotheses (refute by building)

1. **Single deployable:** client, agent and ingestion in one service.
   If ingestion load grows, it may deserve its own worker. Signal to
   revisit, not a decision to make now. *(Doesn't block any domain.)*
2. **Corpus delivery:** how do documents reach ingestion — push (webhook /
   upload) or pull (scheduled crawl)? **Resolve before designing
   `ingestion` in depth.** *(Blocks the ingestion domain.)*
3. **Index versioning:** re-index in place or blue/green index swap?
   Infrastructure decision, doesn't block the map.

---
*Map generated in one conversation. If a future feature doesn't fit
cleanly in one domain, the map is outdated or the feature is poorly
delimited — either way, stop and review here first.*

## Changelog

- v1 (2026-07-13): initial design — 3 domains, 4 externals, 1 artifact.
