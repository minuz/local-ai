# Local AI Stack

Local AI environment using:

- Ollama (LLM runtime)
- Open WebUI (ChatGPT-style interface)
- SearXNG (web search)
- Valkey (SearXNG cache)

## Prerequisites

### Homebrew

Install Homebrew if required:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Docker Desktop

Install Docker Desktop for Mac and ensure it is running.

https://www.docker.com/products/docker-desktop/

---

# Ollama

## Install Ollama

```bash
brew install ollama
```

Start Ollama:

```bash
ollama serve
```

Verify installation:

```bash
ollama list
```

---

# Models

Models are downloaded directly through Ollama.

## General Assistant

```bash
ollama pull qwen3:8b
```

```bash
ollama pull qwen3:14b
```

## Coding Assistant

```bash
ollama pull qwen3-coder:30b
```

## Reasoning

```bash
ollama pull deepseek-r1:14b
```

List installed models:

```bash
ollama list
```

Run a model from terminal:

```bash
ollama run qwen3:14b
```

Show loaded models:

```bash
ollama ps
```

---

# Repository Setup

Clone the repository:

```bash
git clone <repository-url>
cd local-ai
```

Start the stack:

```bash
docker compose up -d
```

Stop the stack:

```bash
docker compose down
```

View logs:

```bash
docker compose logs -f
```

Restart services:

```bash
docker compose restart
```

---

# Services

| Service | URL |
|----------|----------|
| Open WebUI | http://localhost:3000 |
| SearXNG | http://localhost:8080 |
| Open Terminal | http://localhost:8000 |

---

# Open WebUI

Open:

```text
http://localhost:3000
```

Create an administrator account on first launch.

## Configure Ollama

Navigate to:

```text
Settings
→ Connections
```

Ensure Ollama is configured as:

```text
http://host.docker.internal:11434
```

Verify models are visible inside Open WebUI.

---

# Configure Web Search

Navigate to:

```text
Admin Settings
→ Web Search
```

Configure:

```text
Web Search: Enabled
Web Search Engine: searxng
Searxng Query URL:
http://host.docker.internal:8080/search?q=<query>
```

Ensure SearXNG is running before enabling web search.

---

# Verify SearXNG

From the host machine:

```bash
curl "http://localhost:8080/search?q=ollama&format=json"
```

Expected result:

```json
{
  "query": "ollama",
  "results": [...]
}
```

---

# Useful Commands

## Show running containers

```bash
docker ps
```

## Show all containers

```bash
docker ps -a
```

## Enter Open WebUI container

```bash
docker exec -it open-webui bash
```

or

```bash
docker exec -it open-webui sh
```

## Test SearXNG connectivity from Open WebUI

```bash
curl "http://host.docker.internal:8080/search?q=ollama&format=json"
```

---

# Updating Containers

Pull latest images:

```bash
docker compose pull
```

Recreate containers:

```bash
docker compose up -d
```

---

# Troubleshooting

## Ollama models not showing

Verify Ollama is running:

```bash
ollama ps
```

Verify Open WebUI can reach Ollama:

```text
http://host.docker.internal:11434
```

---

## Web search not working

Verify SearXNG:

```bash
curl "http://localhost:8080/search?q=test&format=json"
```

Verify Open WebUI can reach SearXNG:

```bash
docker exec -it open-webui curl "http://host.docker.internal:8080/search?q=test&format=json"
```

---

## Rebuild Everything

```bash
docker compose down
docker compose pull
docker compose up -d
```
