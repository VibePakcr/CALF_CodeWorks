# CALF CodeWorks Plugin SDK Developer Guide

**English** | [한국어](PLUGIN_SDK_GUIDE.ko.md)

This guide specifies how external developers and partners build, sign, and deploy language support, static analyzers, debuggers, MCP tools, declarative UI panels, and sandboxed webviews on `CALF CodeWorks`.

---

## 1. Three-Tier Plugin Architecture

Instead of a single shared Node.js Extension Host with unrestricted filesystem and network access, CodeWorks isolates extensions across three privilege tiers:

| Tier | Execution Boundary | Use Cases | Security & Resource Controls |
|---|---|---|---|
| **Tier 1 (Declarative JSON)** | Host UI data layer | Grammars, completions, snippets, regex diagnostics, command templates | Zero code execution (`calf.extension.v2` schema validation) |
| **Tier 2 (Zero-JIT Wasm)** | Zone 3 separate process (`calf-wasm-host`) | AST/code transforms, formatters, linters, parsers, declarative reports | Pure-Rust Zero-JIT Wasm MVP (`0` JIT RWX), `fuelLimit`, `memoryLimitMb`, `idleUnloadMs`, WIT contract (`calf:codeworks@1.0.0`) |
| **Tier 3 (OS-Sandboxed Bridge)** | Zone 3 OS-sandboxed child process | `LSP` (`rust-analyzer`, `pyright`), `MCP` tool servers, `DAP` debug adapters | macOS `sandbox-exec` / Linux `bwrap --unshare-net` / Windows Job Object, Zero-Network (`plugin-zero-net`), read-only workspace, SHA-256 pin + `O_NOFOLLOW` |

**Direct workspace disk writes by plugins are disallowed across all tiers.** Edit proposals pass through the host **Diff Proposal Gate** for user review and application.

---

## 2. Manifest Specification (`calf.extension.v2`)

The complete JSON Schema is defined in [calf-extension-v2.schema.json](../sdk/schemas/calf-extension-v2.schema.json) (see [calf-extension-v1.schema.json](../sdk/schemas/calf-extension-v1.schema.json) for v1 compatibility).

### Key Fields
- `schema`: `"calf.extension.v2"`
- `id`: Matches `^[a-z0-9][a-z0-9._-]{2,64}$` (e.g., `org.example.strict-rust-rules`)
- `activationEvents`: Lazy triggers (`"onStartup"`, `"onLanguage:<lang>"`, `"onCommand:<id>"`, `"onWorkspaceContains:<glob>"`) — host returns `403` if a Wasm worker start is requested without a matching trigger
- `capabilities[]` (Closed Allowlist):
  - Tier 1/UI: `ui:declarative`, `ui:sandboxed-webview`
  - Tier 2/Workspace: `fs:read:workspace`, `fs:write:proposal`, `net:allowlist`
  - Tier 3/Bridge: `process:lsp-stdio`, `process:mcp-stdio`, `process:dap-stdio`
- `netAllowlist`: Permitted FQDN list when `net:allowlist` is granted (no scheme/port, no private IPs or wildcards)
- `runtime`: Execution config (`tier`: `1|2|3`, `engine`: `"pulley-zero-jit"` | `"shared-quickjs"`, `wasmEntry`, `witWorld`, `fuelLimit`, `memoryLimitMb`, `idleUnloadMs`)
- `protocolBridges[]`: `kind` (`"lsp"` | `"mcp"` | `"dap"` | `"stdio"`), `command`, `args`, `languages`, `sandbox: "plugin-zero-net"`, per-platform `targets` (`darwin-arm64`, `linux-x86_64`, `linux-aarch64`, `win32-x64` with 64-hex `sha256` pin)
- `signature.trustScope`: `LOCAL_DEV_UNSIGNED`, `THIRD_PARTY_REGISTRY_COUNTERSIGNED`, `ENTERPRISE_CUSTOMER_ROOT`

---

## 3. `.cwext` Packaging, Signing & Trust Policy (`cwext` CLI)

External distribution packages are bundled and CNSA 2.0 hybrid-signed (ML-DSA-87 + Ed25519 + domain-separated SHA-384) using the static Rust `cwext` CLI included in release bundles.

```sh
# 1. Generate developer/publisher hybrid keypair
cwext keygen --key-id publisher-2026-v1 --out-dir ./keys

# 2. Deterministically pack extension directory into .cwext (rejects symlinks and hidden files)
cwext pack --src ./my-extension --out ./dist/my-extension.cwext

# 3. Sign .cwext bundle (THIRD_PARTY_REGISTRY_COUNTERSIGNED or ENTERPRISE_CUSTOMER_ROOT)
cwext sign \
  --bundle ./dist/my-extension.cwext \
  --private-key ./keys/publisher-2026-v1.private.json \
  --trust-scope THIRD_PARTY_REGISTRY_COUNTERSIGNED \
  --out ./dist/my-extension.signed.cwext

# 4. Verify against trust roots and CRL
cwext verify \
  --bundle ./dist/my-extension.signed.cwext \
  --trust-roots ./plugin-trust-roots.json \
  --crl ./plugin-crl.json
```

### Trust Scope Policy Matrix
- `LOCAL_DEV_UNSIGNED`: Local development only; **Tier 1 permitted only** (`process:lsp-stdio`, `process:mcp-stdio`, `process:dap-stdio`, `net:allowlist`, and third-party Wasm rejected by default)
- `THIRD_PARTY_REGISTRY_COUNTERSIGNED` / `ENTERPRISE_CUSTOMER_ROOT`: Declared Tier 2/Tier 3 capabilities and `netAllowlist` permitted upon valid verification
- Any `extension_id` or `key_id` listed in the CRL is rejected immediately with `403` (Fail-Closed)

Install API: `POST /api/extensions`
- `{ "action": "install_bundle", "bundle": <CwextBundleJSON> }`: Reads `plugin-trust-roots.json` and `plugin-crl.json` from host state with `O_NOFOLLOW`, verifies signatures, and installs on success.

---

## 4. Tier 2 Wasm Development (`calf:codeworks@1.0.0` WIT + `calf-wasm-host`)

See [calf-codeworks-plugin.wit](../sdk/wit/calf-codeworks-plugin.wit) for the full WIT contract.

- **Host-Provided Import Interfaces**:
  - `host-workspace`: `read-file(path, start-line, max-bytes)`, `read-buffer(path)`, `propose-diff(proposal)`
  - `host-http`: `request-allowlisted(req)` (enforces `netAllowlist`, HTTPS/443, and SSRF filtering)
  - `host-ui`: `render-panel(doc)`
- **Plugin Export Contract**: `export invoke: func(command: string, args-json: string) -> result<string, string>`
- **Host Control Endpoint (`/api/plugins/wasm`)**:
  - `GET /api/plugins/wasm`: Lists active Wasm workers and `zeroJitWxEnforced` status
  - `POST /api/plugins/wasm`:
    - `action: "start"`: `{ extId, wasmHostBin, expectedSha256, workspaceRoot, activationEvents, activationTrigger }`
    - `action: "load_module"`: `{ extId, wasmBase64 | wasmPath, memoryLimitMb, idleUnloadMs, capabilities }`
    - `action: "invoke"`: `{ extId, export, args, fuelLimit }`
    - `action: "health"` / `"unload"` / `"stop"`

---

## 5. Tier 3 Protocol Bridges (`LSP` / `MCP` / `DAP`) & `host-http`

### 5.1 Bridge Control (`/api/plugins/bridge`)
- `GET /api/plugins/bridge`: Returns the current OS sandbox platform (`darwin-arm64`, `linux-x86_64`, `win32-x64`, etc.) and running bridges
- `POST /api/plugins/bridge`:
  - `action: "start"`: `{ id, kind: "lsp"|"mcp"|"dap", binPath, expectedSha256, workspaceRoot, extraRoDirs, args }`
  - `LSP`: `action: "lsp_call"` (`method`, `params`), `action: "lsp_notify"`, `action: "diagnostics"` (reads buffered `textDocument/publishDiagnostics`)
  - `MCP`: `action: "mcp_call"` (NDJSON JSON-RPC such as `tools/list`, `tools/call`)
  - `DAP`: `action: "dap_call"` (`initialize`, `setBreakpoints`, `launch`, `stackTrace`, `disconnect`), `action: "dap_events"` (`stopped`, `output`, etc.)
  - `action: "stop"`

Diagnostics (`publishDiagnostics`), completions (`textDocument/completion`), and go-to-definition (`textDocument/definition`) from active Tier 3 LSP bridges merge with built-in host editor analysis.

### 5.2 Host HTTP Broker (`POST /api/plugins/http-broker`)
- Evaluates `{ manifest, trustLevel, url, method, bodyBytes, timeoutMs, resolveDns }`, enforcing `net:allowlist` trust scope, HTTPS/443 only, FQDN match against `netAllowlist`, and blocking private/reserved IPs (loopback, RFC1918, CGNAT, link-local, ULA, IPv4-mapped IPv6).

---

## 6. Declarative UI & Opaque Webview Isolation

1. **Declarative UI**
   - Restricts UI nodes to `tree`, `table`, `badge`, `diff`, and `metrics`, binding all strings via `textContent` to prevent HTML injection.
2. **Sandboxed Webview (`GET /plugin-webview/:ext_id/*`)**
   - Serves only `.html/.htm/.js/.mjs/.css/.svg/.json` (`<= 512 KiB`) under `extensions/webview/<ext_id>/` via `O_NOFOLLOW`.
   - Enforces `sandbox="allow-scripts"` (without `allow-same-origin`), `connect-src 'none'`, and `referrerPolicy="no-referrer"` via HTTP headers and iframe attributes to isolate host session cookies, storage, and arbitrary network access.

---

## 7. Manifest Examples

Schema-validated JSON examples are included under `sdk/examples/`:

- [Tier 1 Declarative Rules Example](../sdk/examples/tier1-declarative/manifest.json)
- [Tier 2 Wasm Formatter Example](../sdk/examples/tier2-wasm/manifest.json)
- [Tier 3 LSP/MCP Bridge Example](../sdk/examples/tier3-lsp-mcp/manifest.json)
