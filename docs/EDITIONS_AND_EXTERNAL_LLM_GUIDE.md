# CALF CodeWorks Editions & External LLM Integration Guide

**English** | [한국어](EDITIONS_AND_EXTERNAL_LLM_GUIDE.ko.md)

This guide explains the differences between the **Vanilla Core (`core`)** and **Local-LLM (`local-llm`, Gemma 3 1B IT)** editions of `CALF CodeWorks`, along with the four supported paths for connecting external LLMs or custom GGUF models to `core`.

---

## 1. Edition Comparison

| Attribute | `Core` (Vanilla Minimal-TCB) | `Local-LLM` (Sealed Gemma 3 1B IT) |
|---|---|---|
| macOS Bundle ID | `local.calf.codeworks.core` (`CodeWorksCore.app`) | `local.calf.codeworks.local-llm` (`CodeWorksLocal.app`) |
| Embedded Model / Engine | None (lightweight Core archive) | Included (`CodeWorksModel/`: `manifest.json` + Gemma 3 1B IT `Q4_0` `.gguf` + `calf-infer` + `llama.cpp`/`ggml` shared libraries) |
| Model Integrity Signing | Not bundled (verifies public key when `--model-dir` is mounted) | Included (CNSA 2.0 hybrid signature check: `calf-govctl verify-model-pack`) |
| Included Binaries | `calf-codeworks`, `calf-govctl`, `cwext`, `calf-wasm-host` (`codeworks-count` in macOS bundle) | Core binaries + `calf-infer` |
| External LLM Support | Loopback servers, local Agent CLIs, Tier 3 MCP+HTTP broker, post-install `--model-dir` | Embedded Gemma 3 1B + all external integration paths |

---

## 2. Running Release Binaries

Each release archive (`macOS .dmg`, `Linux .tar.gz`, `Windows .zip`) ships `calf-codeworks`, which auto-detects adjacent bundle assets.

- **macOS**: Open the `.dmg` and copy the `.app` bundle into `Applications`.
- **Linux**: Extract the `.tar.gz` and run `./bin/calf-codeworks`; adjacent `share/CodeWorksEditor/` and `share/CodeWorksModel/` (Local-LLM) directories are detected automatically.
  ```sh
  tar -xzf CodeWorks-Core-1.9.26-linux-x86_64.tar.gz
  cd codeworks-*
  ./bin/calf-codeworks --projects-dir ~/CodeWorksProjects --listen 127.0.0.1:4178
  ```
- **Windows**: Extract the `.zip` archive and launch `bin\calf-codeworks.exe`.
  ```powershell
  Expand-Archive CodeWorks-Core-1.9.26-windows-x86_64.zip -DestinationPath .\CodeWorks
  .\CodeWorks\bin\calf-codeworks.exe --projects-dir $HOME\CodeWorksProjects --listen 127.0.0.1:4178
  ```

---

## 3. Four Paths to Attach External LLMs to Vanilla Core

Even without an embedded model, the `Core` edition integrates external LLMs through the host AI adapter layer and Tier 3 plugin bridges.

### Path 1: Local Loopback Inference Servers (`Ollama`, `llama-server`, `vLLM`, `LM Studio`)
Connects to an inference server running locally on the workstation or inside an air-gapped node.

- **Allowed Hosts**: Loopback only (`127.0.0.1` or `[::1]`; direct remote IPs blocked)
- **Allowed Discovery Ports (`ALLOWED_LOCAL_LLM_PORTS`)**:
  - `11434` (`protocol: "ollama"` -> `/api/tags`, streaming `/api/chat`)
  - `8080` (`protocol: "openai-chat"` -> `/v1/models`, streaming `/v1/chat/completions`) — `llama-server`, `vLLM`, etc.
  - `1234` (`protocol: "openai-chat"` -> `/v1/models`, streaming `/v1/chat/completions`) — LM Studio, etc.
- **Setup**:
  1. Configure `{ "kind": "local", "endpoint": "http://127.0.0.1:11434", "protocol": "ollama", "model": "<MODEL_NAME>" }` in Workbench UI settings or via `POST /api/workbench/ai`.
  2. `POST /api/workbench/ai/chat` streams SSE deltas and extracts `SEARCH/REPLACE` blocks strictly as **Diff Proposal Gate** proposals rather than writing files directly.

### Path 2: Local Agent CLIs (`codex`, `claude`, `agy`)
Invokes pre-installed local AI coding CLIs after SHA-256 verification in single-turn text proposal mode.

- **Allowed Binaries**: `agy`, `agy.exe`, `codex`, `codex.exe`, `claude`, `claude.exe`
- **Security Controls**:
  - Symlink rejection (`O_NOFOLLOW`) and executable `executableSha256` pin check
  - Tool/computer-control execution disabled; non-interactive text generation extracting `SEARCH/REPLACE` proposals only
- **Setup**: Select from auto-detected providers (`antigravity`, `codex`, `claude`) returned by `GET /api/workbench/ai`.

### Path 3: Enterprise LLM Gateways & Remote APIs (Tier 3 MCP Bridge + `host-http` Broker)
Connecting to an internal corporate gateway (`https://llm-gateway.internal`) or approved remote API uses **Tier 3 plugins** and the **host HTTP broker**.

1. Declare `"capabilities": ["net:allowlist"]` and `"netAllowlist": ["llm-gateway.internal"]` in the `calf.extension.v2` manifest and sign (`.cwext`) under `THIRD_PARTY_REGISTRY_COUNTERSIGNED` or `ENTERPRISE_CUSTOMER_ROOT`.
2. `/api/plugins/http-broker` rejects unsigned (`LOCAL_DEV_UNSIGNED`) outbound requests with `403`, enforces HTTPS (port 443 only), and blocks private, loopback, and link-local CIDRs (`127/8`, `10/8`, `172.16/12`, `192.168/16`, `169.254/16`, `100.64/10`, `::1`, `fc00::/7`, `fe80::/10`).
3. Tool and model calls run over JSON-RPC NDJSON inside the OS-sandboxed `/api/plugins/bridge` (`kind: "mcp"`, `plugin-zero-net`, read-only workspace).

### Path 4: Post-Install Mounting of Custom GGUF + `calf-infer` (`--model-dir`)
To attach a verified `.gguf` model pack to the `Core` binary, sign the model pack with `calf-govctl` and pass the directory and public key via CLI flags:

```sh
# 1. Generate model-pack PQC signing key and sign manifest.json
calf-govctl keygen-model-pqc \
  --out-private /secure/offline/model-pqc-private.json \
  --out-public ./model-pack-cnsa20-pubkey.json

calf-govctl sign-model-pack \
  --manifest /path/to/ModelPack/manifest.json \
  --private-key /secure/offline/model-pqc-private.json \
  --out-public ./model-pack-cnsa20-pubkey.json

# 2. Launch Core with mounted model directory, inference binary, and pinned public key
calf-codeworks \
  --model-dir /path/to/ModelPack \
  --engine-path /path/to/ModelPack/calf-infer \
  --model-pqc-pubkey ./model-pack-cnsa20-pubkey.json \
  --projects-dir ~/CodeWorksProjects
```

- `calf-codeworks` fails closed by default and refuses unverified model packs when `--model-pqc-pubkey` is absent.
