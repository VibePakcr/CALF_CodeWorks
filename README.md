# CALF CodeWorks

**English** | [한국어](README.ko.md)

`CALF CodeWorks` is a pure-Rust Minimal-TCB local development environment (`calf-codeworks`) paired with a deterministic governance and extension sandbox (`calf-govctl`, `cwext`, `calf-wasm-host`), built for **air-gapped and offline development environments**.

This repository publishes only the **public Plugin SDK (`sdk/`), documentation (`docs/`), and open-source notices (`THIRD_PARTY_NOTICES.md`)** for `CALF CodeWorks`. Proprietary host, UI, and governance engine source code is not included in this repository. Prebuilt binaries are distributed via **GitHub Releases (`v1.9.26`)** across **3 Vanilla Core** packages and **3 Local-LLM (Gemma 3 1B IT)** packages.

---

## Air-Gapped Development Environment Design

- **Full Offline Execution**: Runs on air-gapped workstations from a single self-contained archive with no external internet access, cloud APIs, CDNs, third-party `npm` runtime dependencies (`0`), Node.js, Electron, Tauri, or JIT execution.
- **Offline AI Inference Options**: The `Local-LLM` edition bundles sealed `Gemma 3 1B IT (Q4_0)` `.gguf` weights and `calf-infer` for local inference without outbound traffic. The `Core` edition supports loopback inference servers (`127.0.0.1` / `[::1]` only), local Agent CLIs, and post-install mounting of CNSA 2.0 hybrid-signed internal `.gguf` model packs (`--model-dir`).
- **Network Isolation & Write Control**: Tier 3 `LSP`/`MCP`/`DAP` bridges run inside the default `Zero-Network` (`plugin-zero-net`) OS sandbox (macOS `sandbox-exec`, Linux `bwrap --unshare-net`, Windows Job Object). No plugin or AI suggestion can write directly to workspace files; edits pass through the host `Diff Proposal Gate` for explicit user review.
- **Offline Integrity Verification**: CNSA 2.0 hybrid signature verification for model packs and `.cwext` plugins (`calf-govctl`, `cwext`) and archive `SHA256SUMS.txt` checks complete locally without online certificate authorities.

---

## Live Screenshots

### 1. Workbench Editor, Symbol Structure, and Local Preview
![CALF CodeWorks Main Editor and Local Preview](docs/screenshots/codeworks-editor.png)
- Integrates the workspace file tree and `Structure` symbol outline on the left, source editor with inline type hints and minimap in the center, and `Code Assistant` alongside `Local Preview` on the right.

### 2. Code Ontology Dependency & Symbol Graph
![CALF CodeWorks Code Ontology Graph](docs/screenshots/codeworks-ontology.png)
- Renders an offline static graph of `IMPORTS` and `DEFINES` edges across files, modules, and symbols, including cycle detection.

### 3. Declarative Extensions (Built-in Power Packs) & SDK Governance
![CALF CodeWorks Built-in Power Packs](docs/screenshots/codeworks-extensions.png)
- Displays `calf.extension.v1` / `calf.extension.v2` declarative language and diagnostic packs alongside capability boundaries (`Diff Proposal Gate`, Zero-JIT Wasm, OS-sandboxed bridges).

---

## Downloads (`v1.9.26` Release — 6 Binaries)

All release archives are distributed on [GitHub Releases (`v1.9.26`)](https://github.com/VibePakcr/CALF_CodeWorks/releases/tag/v1.9.26).

### 1) Vanilla Core (`core` — No Embedded Model)
Intended for loopback inference servers (`Ollama`, `llama-server`, `vLLM`, `LM Studio`), local Agent CLIs, Tier 3 MCP bridges, or post-install `.gguf` mounting (`--model-dir`).

| OS / Architecture | Archive | Size | SHA-256 | Signing & Notarization Status |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Core-1.9.26-macos-arm64.dmg` | 28.5 MiB (`29,936,399` B) | `246c1ee592ddb4d2953aa21f31ad96519ef5c4e0623a4eb052bd254c964e0a83` | Developer ID signed, Apple notarized & stapled |
| **Linux** (`x86_64`) | `CodeWorks-Core-1.9.26-linux-x86_64.tar.gz` | 25.8 MiB (`27,071,009` B) | `dd9174584e85fb91a01b952c5b39c4b9db3572ead632f512bfd314cba861c8df` | Unsigned archive (PQC-anchored release manifest) |
| **Windows** (`x86_64`) | `CodeWorks-Core-1.9.26-windows-x86_64.zip` | 25.9 MiB (`27,145,762` B) | `b7e02b06918b9858172a52f330f8d16ea15b0289bf1fe27dbe027316eed46f6a` | Authenticode unsigned (PE W^X & CFG verified) |

### 2) Local-LLM (`local-llm` — Embedded Gemma 3 1B IT `Q4_0` + `calf-infer`)
Includes sealed `Gemma 3 1B IT (Q4_0)` `.gguf` weights, the `llama.cpp`/`ggml`-based `calf-infer` engine, and CNSA 2.0 hybrid model-pack signature verification for immediate offline inference.

| OS / Architecture | Archive | Size | SHA-256 | Signing & Notarization Status |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Local-LLM-1.9.26-macos-arm64.dmg` | 882.3 MiB (`925,131,560` B) | `884c2eef3eaf82ebe2517367472c97876319d5eb261fdc64d05ea52dd213c5af` | Developer ID signed, Apple notarized & stapled (`MTL0`) |
| **Linux** (`x86_64`) | `CodeWorks-Local-LLM-1.9.26-linux-x86_64.tar.gz` | 833.6 MiB (`874,139,275` B) | `f57963b9b5a35dcd96527c014c6758475bc69d3db7cd32b5cf7e32c4d564b929` | Unsigned archive (CNSA 2.0 model-pack verified) |
| **Windows** (`x86_64`) | `CodeWorks-Local-LLM-1.9.26-windows-x86_64.zip` | 826.2 MiB (`866,295,460` B) | `387032413c95bd92388d05f0197ce4ad98e803b25354e60f854210dfd28a64f0` | Authenticode unsigned (PE W^X & CFG + CNSA 2.0 model pack) |

Integrity check:
```sh
shasum -a 256 -c SHA256SUMS.txt
```

---

## Core vs Local-LLM Editions & External LLM Integration

| Aspect | `Core` (Vanilla) | `Local-LLM` (Gemma 3 1B IT) |
|---|---|---|
| Runtime Footprint | Node.js `0` B, Tauri `0` B, JIT RWX `0` B | `Core` runtime + `calf-infer` + `llama.cpp`/`ggml` + Gemma 3 1B IT (`Q4_0`) |
| Model Integrity | Not bundled (verifies public key when `--model-dir` is attached) | Bundled `manifest.json` with CNSA 2.0 hybrid signature verification |
| External LLM Integration | Loopback HTTP servers, Agent CLIs, Tier 3 MCP+HTTP broker, `--model-dir` | Embedded model + all external LLM integration paths |

The four official integration paths for attaching external LLMs or custom `.gguf` packs to the `Core` edition are documented in [Editions and External LLM Integration Guide](docs/EDITIONS_AND_EXTERNAL_LLM_GUIDE.md).

---

## Public Plugin SDK (`calf.extension.v2`)

CodeWorks isolates extensions across three tiers according to privilege and execution boundary. Direct workspace disk writes are blocked across all tiers, and proposed changes require user approval through the host **Diff Proposal Gate**.

| Tier | Execution Boundary | Scope |
|---|---|---|
| **Tier 1** | Host Declarative Layer (`0` code execution) | Language grammars, snippets, regex diagnostics, command templates |
| **Tier 2** | Zone 3 `calf-wasm-host` (Zero-JIT Wasm MVP) | Fuel- and memory-bounded Wasm modules (`calf:codeworks@1.0.0` WIT contract) |
| **Tier 3** | OS-Sandboxed Child Process (`plugin-zero-net`) | `LSP` / `MCP` / `DAP` stdio bridges (SHA-256 pinned, `O_NOFOLLOW`), allowlisted HTTP broker |

### SDK Files
- Developer Guide: [docs/PLUGIN_SDK_GUIDE.md](docs/PLUGIN_SDK_GUIDE.md)
- WIT Interface Contract: [sdk/wit/calf-codeworks-plugin.wit](sdk/wit/calf-codeworks-plugin.wit)
- Manifest JSON Schemas: [sdk/schemas/calf-extension-v2.schema.json](sdk/schemas/calf-extension-v2.schema.json) / [v1 schema](sdk/schemas/calf-extension-v1.schema.json)
- Reference Manifest Examples:
  - [Tier 1 Declarative Example](sdk/examples/tier1-declarative/manifest.json)
  - [Tier 2 Zero-JIT Wasm Example](sdk/examples/tier2-wasm/manifest.json)
  - [Tier 3 LSP / MCP Bridge Example](sdk/examples/tier3-lsp-mcp/manifest.json)

---

## Extension Ecosystem Support Plan & Participation

### Ongoing Support Plan
- **Stable Public Contracts**: Maintain schema compatibility for `calf.extension.v2` JSON manifests and the `calf:codeworks@1.0.0` WIT interface across feature additions.
- **Expanded Reference Examples & Tooling Guides**: Continuously publish Tier 1 (language and diagnostic packs), Tier 2 (Zero-JIT Wasm formatters and static analyzers), Tier 3 (air-gapped offline `LSP`/`MCP`/`DAP` bridges), and `cwext` packaging/signing guides.
- **Air-Gapped Distribution & Trust Workflows**: Maintain offline `.cwext` packaging, signing, and CRL verification workflows for both `THIRD_PARTY_REGISTRY_COUNTERSIGNED` and `ENTERPRISE_CUSTOMER_ROOT` trust scopes.

### How Developers Can Participate
- **Pull Requests**: Contribute new extension manifest examples under `sdk/examples/`, schema validation improvements, or SDK documentation updates (contributions to this public SDK repository are licensed under `MIT OR Apache-2.0`).
- **Issues (`https://github.com/VibePakcr/CALF_CodeWorks/issues`)**: Request additional `host-workspace` / `host-ui` / `host-http` WIT surfaces, report language/debugger/MCP bridge requirements, or raise air-gapped compatibility issues.
- **Share Extension & Air-Gapped Patterns**: Submit `.cwext` manifest templates or offline toolchain setups for inclusion in compatibility validation and official SDK documentation.

---

## Security, Cryptography & Compliance Status

- **Zero Node / Zero JIT**: The host (`calf-codeworks`), governance CLIs (`calf-govctl`, `cwext`), and Wasm interpreter (`calf-wasm-host`) are compiled pure-Rust static binaries with `0` third-party `npm` runtime dependencies.
- **Memory Execution Protection (`W^X`)**: macOS Hardened Runtime (without `allow-jit`), Linux `GNU_STACK RW` verification, and Windows PE W^X with Control Flow Guard (`/guard:cf`) are enforced.
- **PQC & Certification Scope**: Hybrid signing and key encapsulation (`ML-DSA-87 + Ed25519`, `ML-KEM-1024 + X25519`) follow `CNSA 2.0 Algorithm-Aligned` specifications. Current `fips_140_3_validated` status is `false` (modular boundary reserved at `CryptoProvider`).

---

## License & Open-Source Notices

- **Public SDK Materials in This Repository** (`sdk/`, `docs/`, manifest examples): Dual-licensed under `MIT OR Apache-2.0` ([LICENSE](LICENSE)).
- **GitHub Releases Prebuilt Binaries** (`Core` / `Local-LLM` packages): Proprietary binary distributions; proprietary host and UI source code is not included in this repository.
- **Third-Party Open-Source & Model Notices**: Static Rust crate attributions (`ring`, `fips203`, `fips204`, `serde`, etc.), `llama.cpp`/`ggml` (`MIT`), and Google **Gemma Terms of Use** for `Local-LLM` are detailed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
