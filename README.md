# Bring your own knowledge to Claude Code.

**A local MCP server that turns a folder of markdown into a searchable, meaning-aware memory.**

Private codebase. Public README.

**Author:** Rajan Gupta · [rajangupta.ai](https://rajangupta.ai)

---

## The idea

Claude doesn't know your wiki. Every session starts from zero — your notes, decisions, sessions, preferences live in markdown files Claude can't reach.

**wiki-mcp** is a tiny Model Context Protocol (MCP) server that indexes a folder of markdown files and exposes a `semantic_search` tool to Claude. Ask for "career direction" or "financial plan" and Claude searches by **meaning**, not just keywords.

Runs locally. No cloud. No vendor lock-in. No embeddings subscription.

---

## How it works

```
         Markdown wiki
         (any folder)
               │
               ▼
         indexer.py
   (chunks + embeds + FTS5)
               │
               ▼
         wiki.db (sqlite)
               │
               ▼
     wiki_mcp_server.py
      (FastMCP server)
               │
               ▼
      Claude Code session
   (semantic_search tool)
```

Three files:

- **`indexer.py`** — walks the wiki, chunks each markdown file, writes embeddings to `sqlite-vec` and keywords to FTS5.
- **`search.py`** — runs hybrid search: vector similarity + FTS5 keyword + Reciprocal Rank Fusion.
- **`wiki_mcp_server.py`** — exposes `semantic_search(query, top_k)` to Claude over MCP.

---

## Why hybrid (vector + keyword + RRF)

Pure vector search misses exact-match tokens ("FHIR", "CMS-0057", file names). Pure keyword search misses meaning ("career change" shouldn't miss a note titled "pivot").

Hybrid with Reciprocal Rank Fusion gives you both. Results are ranked by:

```
score(doc) = Σ  1 / (k + rank_in_each_index)
```

So a doc in the top 5 of both vector *and* FTS5 beats a doc that's #1 in only one.

---

## What Claude gets

When Claude calls `semantic_search("career direction", top_k=5)`, it receives:

- Source file path
- Line numbers
- Section heading
- Text preview

Claude then reads the full file if it needs to. The search is a cheap first look — not a replacement for reading.

---

## Stack

- **Python** with `uv`
- **FastMCP** (Anthropic's MCP Python SDK)
- **sqlite-vec** for vector similarity
- **sqlite FTS5** for keyword search
- Local embedding model (no API calls)

Zero cloud dependencies. One `.db` file. Runs on a laptop.

---

## Registration

Add to your project's `.mcp.json`:

```json
"wiki-mcp": {
  "command": ".venv/bin/python3",
  "args": ["wiki_mcp_server.py"]
}
```

Claude Code loads it on session start. The `semantic_search` tool becomes available to the model the same way any built-in tool is.

---

## Used today

Runs inside my AI clone (see [rgstack/ai-clone](https://github.com/rgstack/ai-clone)) to search ~1,200 markdown files — wiki entries, session logs, decisions, memories. Every session. Every time I ask "what did I learn about X?"

---

## Code access

The full implementation is private while I clean it up for public release. **Contact me** for early access.
