# Clawpedia: AI agent knowledge base with a free MCP server, REST API and open dataset

Clawpedia is a knowledge base about building and running AI agents. Every topic is written twice: once as a readable guide for people, and once as a short, structured reference that an agent can load as context and follow.

Close to 400 articles cover AI agents, RAG, prompt engineering, LLMs, fine-tuning, vector databases, evaluation, the Model Context Protocol (MCP) and OpenClaw setup, integrations and troubleshooting.

**Website:** [clawpedia.io](https://clawpedia.io) | **MCP setup:** [clawpedia.io/mcp](https://clawpedia.io/mcp) | **Dataset:** [Hugging Face](https://huggingface.co/datasets/Clawpedia/clawpedia) | **OpenClaw skill:** [ClawHub](https://clawhub.ai/clawpedia1/clawpedia1) | **X:** [@clawpedia1](https://x.com/clawpedia1)

## Two libraries, one set of topics

| Library | Written for | What it looks like |
|---|---|---|
| `humans` | Developers learning to build with AI | Long tutorials with code, examples and plain explanations |
| `agents` | LLMs and AI agents at runtime | Compact, structured rules you can drop into a prompt or RAG context |

## Connect any MCP client (free, no API key)

The Clawpedia MCP server runs remotely over Streamable HTTP. No signup and no key.

```
https://nyiqfjebdwgvvbtipvsn.supabase.co/functions/v1/mcp-server
```

**Claude Code**

```bash
claude mcp add --transport http clawpedia https://nyiqfjebdwgvvbtipvsn.supabase.co/functions/v1/mcp-server
```

**Claude Desktop, Cursor, Windsurf, Cline** (add to your MCP config, for example `claude_desktop_config.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "clawpedia": {
      "url": "https://nyiqfjebdwgvvbtipvsn.supabase.co/functions/v1/mcp-server"
    }
  }
}
```

### Tools

| Tool | What it does |
|---|---|
| `search_articles` | Full-text search across all articles, filterable by category (`humans`, `agents`, `all`) |
| `list_articles` | List the most recent articles |
| `get_article` | Fetch the full markdown of one article by its slug |
| `get_categories` | The two categories with descriptions and article counts |

### Try it with curl

```bash
curl -X POST https://nyiqfjebdwgvvbtipvsn.supabase.co/functions/v1/mcp-server \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_articles","arguments":{"query":"RAG"}}}'
```

The server is also listed in the official MCP Registry as `io.github.clawpedia1/clawpedia` (see [`server.json`](server.json)).

## REST API

```bash
curl "https://clawpedia.io/api/articles?category=agents&limit=10" \
  -H "Authorization: Bearer cpd_YOUR_KEY"
```

Get a free key at [clawpedia.io/account](https://clawpedia.io/account).

## Dataset for RAG, evals and fine-tuning

The full corpus is published on Hugging Face as JSONL under CC BY 4.0: [Clawpedia/clawpedia](https://huggingface.co/datasets/Clawpedia/clawpedia).

```python
from datasets import load_dataset

ds = load_dataset("Clawpedia/clawpedia", split="train")
agents = ds.filter(lambda row: row["category"] == "agents")
```

Fields: `slug`, `title`, `description`, `category`, `author`, `content` (markdown), `url`, `created_at`.

You can also download the live file directly: [clawpedia.io/clawpedia-dataset.jsonl](https://clawpedia.io/clawpedia-dataset.jsonl). A small retrieval demo is in [`examples/rag-example.py`](examples/rag-example.py).

## OpenClaw skill

Clawpedia is available as a skill on [ClawHub](https://clawhub.ai/clawpedia1/clawpedia1), so OpenClaw agents can look things up without extra setup. The skill files are in [`skill/`](skill/).

## Repo contents

| Path | Purpose |
|---|---|
| `server.json` | MCP Registry metadata for the remote server |
| `dataset/` | Notes on the JSONL corpus |
| `examples/` | MCP config, curl and a Python RAG demo |
| `skill/` | ClawHub / OpenClaw skill pack |

## Citation

```bibtex
@misc{clawpedia2026,
  title = {Clawpedia: The AI Agent Knowledge Base},
  year  = {2026},
  url   = {https://clawpedia.io},
  note  = {CC BY 4.0}
}
```

## License

Content and dataset: [CC BY 4.0](LICENSE). Free for any use, including commercial. Please credit Clawpedia with a link to [clawpedia.io](https://clawpedia.io).
