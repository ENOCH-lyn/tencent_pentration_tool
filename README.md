# TPT Agent — Tencent Penetration Tool

An LLM-powered autonomous penetration testing agent that runs in a Kali Linux sandbox. It uses a ReAct (Reason + Act) loop to analyze targets, execute commands, and capture flags — all without human intervention.

The work achieved 19th place in the competition.

The open-source version only retains the core logic.

## How It Works

```
Orchestrator (ReAct Loop)
  ├─ Main Agent (LLM) — analyze context → plan → issue commands
  ├─ Sandbox (Kali Docker) — execute bash/python commands
  ├─ Memory Agent — compress observations into structured memory
  ├─ Advisor Agent — expert consultation when stuck
  ├─ Knowledge Base — offline FTS search (HackTricks, PayloadsAllTheThings, etc.)
  └─ CVE/POC Search — product+version matching with embedded exploits
```

**Key Features:**
- **ReAct loop**: Analyze → Command → Execute → Compress → Repeat
- **Context management**: Importance-graded compression, output truncation, stall detection
- **CVE/POC index**: Product+version matching with embedded PoC code
- **Advisor tool**: Secondary LLM provides expert guidance when the agent is stuck

## Quick Start

### Prerequisites

| Component | Requirement |
|-----------|-------------|
| **OS** | Linux (Ubuntu 22.04+), macOS, or Windows with WSL |
| **Docker** | Docker Engine 24.0+ |
| **Python** | 3.11+ |
| **RAM** | ≥ 8GB |
| **Disk** | ≥ 20GB (Kali sandbox image ~6GB) |

### 1. Clone & Build

```bash
# Build Kali sandbox image
docker build -f Dockerfile.sandbox -t tpt-kali-sandbox .

# Start sandbox container
docker compose up -d

# Install Python dependencies
pip install -r requirements.txt
```

### 2. Configure

Edit `config.yml`:

```yaml
model_pool:
  - id: main
    base_url: "https://api.deepseek.com"
    api_key: "sk-your-key"
    model: "deepseek-reasoner"
    thinking: true
    priority: 1

advisor:
  base_url: "https://api.openai.com/v1"
  api_key: "sk-your-key"
  model: "gpt-4o"

sandbox:
  container: "tencent-pentest-agent-sandbox"
  workdir: "/tmp/tpt-agent-workspace"

web:
  host: "127.0.0.1"
  port: 8765
```

### 3. Run

```bash
python -m tpt_agent
# Open http://127.0.0.1:8765
```

## Knowledge Base

Place knowledge files under the configured `knowledge_dir` (default: `./knowledge/`).

Supported formats:
- **ZIP archives** — automatically extracted and indexed (e.g., `hacktricks.zip`, `PayloadsAllTheThings.zip`)
- **Directories** — recursively indexed

## Sandbox Tools

The Kali Docker sandbox includes 200+ pre-installed tools:

- **Network**: nmap, masscan, netcat, socat, chisel, proxychains
- **Web**: sqlmap, gobuster, ffuf, nikto, wpscan, commix
- **Exploit**: searchsploit, metasploit, nuclei, ysoserial
- **Python**: requests, httpx, PyJWT, flask-unsign, impacket, scapy
- **AD/Internal**: smbclient, bloodhound, certipy, crackmapexec
- **Crypto**: john, hashcat, hydra
- **Wordlists**: SecLists, rockyou.txt

## Configuration Reference

| Parameter | Default | Description |
|-----------|---------|-------------|
| `initial_rounds` | 8 | Max reasoning rounds per mission |
| `initial_commands` | 200 | Max tool calls per round |
| `command_timeout_sec` | 60 | Single command timeout |
| `llm_timeout_sec` | 240 | LLM API call timeout |
| `stdout_limit` | 8000 | Output truncation threshold (chars) |
| `knowledge_top_k` | 6 | Knowledge search results count |
| `knowledge_dir` | `./knowledge` | Path to knowledge base files |

## License

MIT