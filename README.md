# TPT Agent: **An Autonomous Pentest Task Engine Built on a Kali Sandbox**

An LLM-orchestrated penetration testing workflow for labs, CTFs, and similar environments.

This project was an entry for the 2nd Tencent Cloud Intelligent Penetration Challenge and finished in **19th place**. The repository only includes the core logic.

English | [简体中文](./README.zh-CN.md)

[Overview](#overview-en) · [Highlights](#highlights-en) · [Quick Start](#quick-start-en) · [Design Rationale](#design-en) · [Workflow](#workflow-en) · [Project Layout](#project-layout-en) · [Deployment Notes](#deployment-notes-en) · [License](#license-en)

---

<a id="overview-en"></a>

## Overview

TPT Agent runs around the concept of a task. After a user creates a task in the local Web UI, the system allocates a Kali sandbox, drives an LLM forward through tool calls, and compresses useful information into structured memory at the end of each round. Task progress, execution events, and key outputs are persisted to SQLite for replay and review.

This version is mainly designed for single-node, black-box web penetration tasks. The focus is not on expanding the number of tools, but on controlling hallucination buildup, context growth, and repeated wrong paths during long autonomous runs.

<a id="highlights-en"></a>

## Highlights

- **Task-driven orchestration**: each task has its own target, task description, round limit, command limit, and status.
- **Native tool-calling loop**: the main Agent advances the task through a small set of core execution tools.
- **Structured memory across rounds**: discoveries, credentials, failed paths, and other useful state are stored in JSON, with optional support for multi-node and topology information.
- **Stall recovery and context control**: the system compresses context, detects stalls, and performs memory cleaning when needed.
- **Model pool and automatic failover**: `config.yml` supports multiple models, priority ordering, concurrency limits, and fallback after repeated failures.
- **Independent adviser role**: a separate adviser can be configured to complement the blind spots of the main model.
- **Multi-sandbox support**: both single-container execution and multi-sandbox scheduling are supported.
- **Offline knowledge retrieval**: Markdown and RST documents from directories and ZIP archives are indexed automatically.
- **Mission timeline UI**: the local web interface shows live events, round summaries, memory snapshots, command output, and task controls.
- **Linux service helper**: the repository includes a `systemd` unit template and install script for long-running local setups.

<a id="quick-start-en"></a>

## Quick Start

### 1. Requirements

| Component | Recommended |
| --- | --- |
| Python | 3.11+ |
| Docker | Docker Engine / Docker Desktop + Compose |
| Host OS | Linux recommended |
| Memory | 8 GB+ |
| Disk | 20 GB+ |

### 2. Build the sandbox image

```bash
docker build -f Dockerfile.sandbox -t tpt-kali-sandbox .
```

### 3. Start the sandbox containers

```bash
docker compose up -d
```

The sample [`docker-compose.yml`](./docker-compose.yml) starts three Kali sandboxes by default:

- `tpt-sandbox-1`
- `tpt-sandbox-2`
- `tpt-sandbox-3`

You can also configure the project to use a single container.

### 4. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure `config.yml`

Minimal example:

```yaml
model_pool:
  - id: main
    base_url: "https://api.openai.com/v1"
    api_key: "sk-your-key"
    model: "gpt-4o"
    thinking: false
    priority: 1
    max_concurrent: 5

advisor:
  base_url: ""
  api_key: ""
  model: ""
  thinking: false

compression:
  base_url: ""
  api_key: ""
  model: ""
  timeout_sec: 60

agent_defaults:
  initial_rounds: 4
  initial_commands: 64
  command_timeout_sec: 60
  llm_timeout_sec: 240
  knowledge_dir: "./knowledge"

sandbox:
  container: "tpt-sandbox-1"
  # containers:
  #   - "tpt-sandbox-1"
  #   - "tpt-sandbox-2"
  workdir: "/tmp/tpt-agent-workspace"
  public_ip: ""

web:
  host: "127.0.0.1"
  port: 8765
```

### 6. Start the service

```bash
python -m tpt_agent
```

Open:

```text
http://127.0.0.1:8765
```

Then in the Web UI, you can:

- create a task with target, task description, round budget, command budget, timeout, and expected flag count
- inspect the full execution trace
- stop a running task
- review the event history
- inspect command output and per-round summaries

<a id="design-en"></a>

## Design Rationale

### 1. Round-based ReAct

When an Agent runs for a long time, the model can keep probing around a wrong assumption and gradually treat local anomalies as valid signals. This project does not rely on an ever-growing context window. Instead, it puts a hard limit on each ReAct round. Once the limit is reached, the round ends and the system enters the memory stage, so wrong directions stay confined within a single round as much as possible.

### 2. Structured memory compression

At the end of each round, the system performs memory compression. The memory only keeps state that is still useful later:

- confirmed findings
- validated failed paths
- obtained credentials
- directions that still need verification

The next round reads only the compressed state instead of the full reasoning trace from the previous round. Even if the previous round contains hallucinations or misjudgments, the next round can re-evaluate them instead of inheriting the whole noisy context.

### 3. Memory cleaning

Compressed memory can still be polluted, so the system keeps checking whether new findings are still being produced across rounds. When it detects a stalled state, memory cleaning is triggered.

The cleaning rules are:

- keep objective facts such as targets, endpoints, credentials, page structure, and response characteristics
- remove unverified vulnerability judgments and the wrong paths derived from them

This pushes the task state back toward a fact-only baseline and reduces the effect of contaminated memory.

### 4. Expert Agent

The overall structure still uses a single main Agent, but it adds an adviser role. This role only steps in when the main Agent gets stuck, and is meant to cover the blind spots of the main model.

It is recommended to configure this role with a different model from the main Agent, so it can provide extra exploitation ideas and alternate directions.

### 5. Tools and execution

The execution layer keeps only two core tools for actually running commands:

- `bash_exec`
- `python_exec`

Several implementation choices are built around them:

- each task gets its own working directory to reduce cross-task contamination
- Python code is written into the container through base64 encoding to reduce quoting and escaping issues
- every execution result is explicitly marked as local sandbox output, reducing the risk of confusing local output with remote target feedback

### 6. Knowledge base

The knowledge base is designed to maximize knowledge retrieval under offline conditions.

It supports directories containing Markdown files and ZIP archives containing `.md` or `.rst` files.

A typical layout looks like this:

```text
knowledge/
├── PayloadsAllTheThings.zip
├── hacktricks.zip
├── HowToHunt.zip
└── wiki/
    └── xxx.md
```

The Agent retrieves knowledge by calling dedicated tools.

<a id="workflow-en"></a>

## Workflow

1. **Boot**
   The program loads configuration, resets stale tasks, initializes SQLite, and prepares the knowledge index.
2. **Create task**
   A task record is written into SQLite, then a worker thread is started and a sandbox is assigned.
3. **Environment check**
   The orchestrator prepares the working directory and runs `env-info` once to collect sandbox capabilities for prompt injection.
4. **Tool-driven execution**
   The orchestrator builds the stable system prompt and task description, then binds tools so the model can keep advancing through tool calls.
5. **Live logging**
   Command execution is displayed live, including commands and their results.
6. **Memory compression**
   At the end of each round, the memory Agent compresses the round log into structured state, mainly keeping findings, dead ends, credentials, and next focus for the next round.
7. **Stall handling**
   If multiple rounds produce no new findings, memory cleaning and related recovery mechanisms are triggered.
8. **Completion**
   Once all flags are found, the task is marked as complete.

<a id="project-layout-en"></a>

## Project Layout

| Path | Role |
| --- | --- |
| [`tpt_agent/web_app.py`](./tpt_agent/web_app.py) | Flask app, HTTP routes, runtime wiring |
| [`tpt_agent/orchestrator.py`](./tpt_agent/orchestrator.py) | task lifecycle, tool loop, failover, stall handling |
| [`tpt_agent/tools.py`](./tpt_agent/tools.py) | LangChain tool definitions |
| [`tpt_agent/llm_client.py`](./tpt_agent/llm_client.py) | model creation, provider abstraction, adviser/compression roles |
| [`tpt_agent/config.py`](./tpt_agent/config.py) | YAML and environment loading, runtime config model |
| [`tpt_agent/storage.py`](./tpt_agent/storage.py) | SQLite schema, persistence, FTS, and task history |
| [`tpt_agent/knowledge.py`](./tpt_agent/knowledge.py) | knowledge indexing, ZIP parsing, and knowledge loading |
| [`tpt_agent/memory.py`](./tpt_agent/memory.py) | memory normalization, credential extraction, and stall detection |
| [`tpt_agent/sandbox.py`](./tpt_agent/sandbox.py) | `docker exec` executor and Python execution wrapper |
| [`tpt_agent/prompts.py`](./tpt_agent/prompts.py) | system prompt, memory prompt, and cleaning prompt builders |
| [`tpt_agent/static/`](./tpt_agent/static/) | local Web UI assets |
| [`Dockerfile.sandbox`](./Dockerfile.sandbox) | Kali-based sandbox image definition |
| [`docker-compose.yml`](./docker-compose.yml) | multi-sandbox Compose example |
| [`scripts/sandbox-tools/env-info`](./scripts/sandbox-tools/env-info) | sandbox capability snapshot script |
| [`scripts/install-service.sh`](./scripts/install-service.sh) | `systemd` install helper |
| [`scripts/tpt-agent.service`](./scripts/tpt-agent.service) | Linux service unit template |

<a id="deployment-notes-en"></a>

## Deployment Notes

- **Local-first**: the project assumes the UI, Python process, Docker engine, and SQLite database all run on the same machine.
- **Local isolated environment**: the current Flask app does not implement authentication or isolation controls, so deployment environment isolation still matters.
- **Linux service support**: on Linux, [`scripts/install-service.sh`](./scripts/install-service.sh) can install a `tpt-agent` `systemd` service and the `tpt` helper command.
- **State file**: task data is stored in `.tpt_agent/state.sqlite3`.

<a id="license-en"></a>

## License

[MIT](./LICENSE)
