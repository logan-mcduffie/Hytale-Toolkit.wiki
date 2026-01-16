# Hytale RAG

LLM-agnostic semantic search for Hytale code and game data. Includes indexed methods from both server and client code, plus 8,400+ game data items searchable by natural language.

## Quick Start with Docker (Recommended)

### 1. Download the Database

Download `lancedb.tar.gz` from [GitHub Releases](https://github.com/logan-mcduffie/Hytale-Toolkit/releases) and extract it:

```bash
tar -xzf lancedb.tar.gz
```

### 2. Get an API Key

Get a free API key at https://www.voyageai.com/

Save it to a `.env` file:

```bash
echo "VOYAGE_API_KEY=your-key-here" > .env
```

### 3. Run the Server

**Linux/Mac:**
```bash
docker run --env-file .env -p 3000:3000 \
  -v $(pwd)/lancedb:/app/data/lancedb:ro \
  ghcr.io/logan-mcduffie/hytale-rag
```

**Windows (PowerShell):**
```powershell
docker run --env-file .env -p 3000:3000 `
  -v "${PWD}/lancedb:/app/data/lancedb:ro" `
  ghcr.io/logan-mcduffie/hytale-rag
```

The REST API is now available at `http://localhost:3000`.

---

## Local Development Setup

```bash
cd hytale-rag
npm install

# Set up your API key
cp .env.example .env
# Edit .env and add your Voyage API key

npm start
```

---

## Server Modes

Set the `HYTALE_RAG_MODE` environment variable to choose which server(s) to run:

| Mode | Description |
|------|-------------|
| `mcp` | MCP server for Claude Code (default when running via stdio) |
| `rest` | REST API on port 3000 (default for Docker) |
| `openai` | OpenAI-compatible function calling on port 3001 |
| `all` | All servers simultaneously |

---

## REST API Usage

### Search Server Code

```bash
curl -X POST http://localhost:3000/v1/search/code \
  -H "Content-Type: application/json" \
  -d '{"query": "player inventory management"}'
```

### Search Client UI Files

```bash
curl -X POST http://localhost:3000/v1/search/client-code \
  -H "Content-Type: application/json" \
  -d '{"query": "inventory hotbar layout"}'
```

---

## Claude Code Integration

Use hytale-rag as an MCP server in Claude Code for AI-assisted modding.

### Setup

1. Get a free API key at https://www.voyageai.com/

2. Run the setup script:
   ```bash
   cd hytale-rag
   python setup.py
   ```
   The script will prompt for your API key, install dependencies, and configure Claude Code automatically. Works on Windows, macOS, and Linux.

3. Restart Claude Code

### Example Queries

Once configured, you can ask Claude things like:

- "Search the Hytale server code for player movement handling"
- "Search the client UI files for inventory layout"
- "Find methods related to inventory management"
- "What items drop from zombies?"
- "How does the farming system work?"

---

## Indexing Client UI Files

To index the client UI files for semantic search:

```bash
cd hytale-rag
npm run ingest-client "<path-to-your-hytale-install>/Client/Data"
```

This indexes XAML templates, .ui components, and NodeEditor definitions.
