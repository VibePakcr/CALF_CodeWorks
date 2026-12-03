# CALF CodeWorks Plugin SDK 개발자 가이드

[English](PLUGIN_SDK_GUIDE.md) | **한국어**

이 문서는 외부 개발자 및 파트너가 `CALF CodeWorks` 위에서 언어 지원, 정적 분석기, 디버거, MCP 도구, 선언형 UI/웹뷰 확장을 개발·서명·배포하기 위한 공개 SDK 가이드입니다.

---

## 1. 3-Tier 플러그인 아키텍처

단일 Node.js Extension Host(동일 메모리 공간 및 무제한 파일/네트워크 접근) 대신, CodeWorks는 권한에 따라 3개 계층으로 격리합니다.

| 계층 | 실행 위치 | 적용 대상 | 보안·자원 통제 |
|---|---|---|---|
| **Tier 1 (Declarative JSON)** | 호스트 UI 데이터 레이어 | 문법 규칙, 자동완성, 스니펫, 정규식 진단, 명령 템플릿 | 코드 실행 없음 (`calf.extension.v2` 스키마 검증) |
| **Tier 2 (Zero-JIT Wasm)** | Zone 3 별도 프로세스 (`calf-wasm-host`) | 코드 변환, 포맷터, 린터, 파서, 선언형 리포트 생성 | 순수 Rust Zero-JIT Wasm MVP(`0` JIT RWX), 연료 상한(`fuelLimit`), 메모리 상한(`memoryLimitMb`), 유휴 언로드(`idleUnloadMs`), WIT 계약(`calf:codeworks@1.0.0`) |
| **Tier 3 (OS-Sandboxed Bridge)** | Zone 3 OS 샌드박스 자식 프로세스 | `LSP` (`rust-analyzer`, `pyright`), `MCP` 도구 서버, `DAP` 디버거 어댑터 | macOS `sandbox-exec` / Linux `bwrap --unshare-net` / Windows Job Object, Zero-Network(`plugin-zero-net`), 읽기 전용 워크스페이스, SHA-256 핀 + `O_NOFOLLOW` |

모든 계층에서 **플러그인의 워크스페이스 직접 디스크 쓰기는 허용되지 않습니다.** 수정 제안은 호스트의 **Diff Proposal Gate**를 거쳐 사용자가 검토·적용합니다.

---

## 2. 매니페스트 규격 (`calf.extension.v2`)

전체 JSON 스키마는 [calf-extension-v2.schema.json](../sdk/schemas/calf-extension-v2.schema.json)에 정의되어 있습니다(기존 v1 스키마는 [calf-extension-v1.schema.json](../sdk/schemas/calf-extension-v1.schema.json) 참고).

### 주요 필드
- `schema`: `"calf.extension.v2"`
- `id`: `^[a-z0-9][a-z0-9._-]{2,64}$` 형식(예: `org.example.strict-rust-rules`)
- `activationEvents`: 지연 활성화 트리거(`"onStartup"`, `"onLanguage:<lang>"`, `"onCommand:<id>"`, `"onWorkspaceContains:<glob>"`) — 일치하는 이벤트 없이 Wasm 워커 시작 요청 시 호스트가 `403`으로 차단
- `capabilities[]` (Closed Allowlist):
  - Tier 1/UI: `ui:declarative`, `ui:sandboxed-webview`
  - Tier 2/Workspace: `fs:read:workspace`, `fs:write:proposal`, `net:allowlist`
  - Tier 3/Bridge: `process:lsp-stdio`, `process:mcp-stdio`, `process:dap-stdio`
- `netAllowlist`: `net:allowlist` 권한 사용 시 허용할 FQDN 목록(포트·프로토콜 생략, 사설 IP/와일드카드 금지)
- `runtime`: Wasm 런타임 설정 (`tier`: `1|2|3`, `engine`: `"pulley-zero-jit"` | `"shared-quickjs"`, `wasmEntry`, `witWorld`, `fuelLimit`, `memoryLimitMb`, `idleUnloadMs`)
- `protocolBridges[]`: `kind` (`"lsp"` | `"mcp"` | `"dap"` | `"stdio"`), `command`, `args`, `languages`, `sandbox: "plugin-zero-net"`, 플랫폼별 `targets` (`darwin-arm64`, `linux-x86_64`, `linux-aarch64`, `win32-x64`별 `sha256` 64-hex 핀)
- `signature.trustScope`: `LOCAL_DEV_UNSIGNED`, `THIRD_PARTY_REGISTRY_COUNTERSIGNED`, `ENTERPRISE_CUSTOMER_ROOT`

---

## 3. `.cwext` 패키징, 서명 및 신뢰 정책 (`cwext` CLI)

외부 배포 패키지는 배포 번들에 포함된 정적 Rust CLI인 `cwext`로 번들링 및 CNSA 2.0 하이브리드 서명(ML-DSA-87 + Ed25519 + SHA-384 도메인 분리)을 수행합니다.

```sh
# 1. 개발/퍼블리셔 하이브리드 키쌍 생성
cwext keygen --key-id publisher-2026-v1 --out-dir ./keys

# 2. 확장 디렉터리를 결정적 .cwext 번들로 패키징 (심볼릭 링크·숨김 파일 거부)
cwext pack --src ./my-extension --out ./dist/my-extension.cwext

# 3. .cwext 서명 (THIRD_PARTY_REGISTRY_COUNTERSIGNED 또는 ENTERPRISE_CUSTOMER_ROOT)
cwext sign \
  --bundle ./dist/my-extension.cwext \
  --private-key ./keys/publisher-2026-v1.private.json \
  --trust-scope THIRD_PARTY_REGISTRY_COUNTERSIGNED \
  --out ./dist/my-extension.signed.cwext

# 4. 신뢰 루트 및 CRL 기준 검증
cwext verify \
  --bundle ./dist/my-extension.signed.cwext \
  --trust-roots ./plugin-trust-roots.json \
  --crl ./plugin-crl.json
```

### Trust Scope별 정책 매트릭스
- `LOCAL_DEV_UNSIGNED`: 로컬 개발 전용으로 **Tier 1만 허용**(`process:lsp-stdio`/`process:mcp-stdio`/`process:dap-stdio`/`net:allowlist`/서드파티 Wasm 기본 거부)
- `THIRD_PARTY_REGISTRY_COUNTERSIGNED` / `ENTERPRISE_CUSTOMER_ROOT`: 검증 통과 시 선언된 Tier 2/Tier 3 권한 및 `netAllowlist` 허용
- CRL 취소 목록에 등록된 `extension_id` 또는 `key_id`는 즉시 `403` 차단(Fail-Closed)

설치 API: `POST /api/extensions`
- `{ "action": "install_bundle", "bundle": <CwextBundleJSON> }`: 호스트 상태 저장소의 `plugin-trust-roots.json`과 `plugin-crl.json`을 `O_NOFOLLOW`로 읽어 검증 후 설치

---

## 4. Tier 2 Wasm 개발 (`calf:codeworks@1.0.0` WIT + `calf-wasm-host`)

표준 WIT 계약은 [calf-codeworks-plugin.wit](../sdk/wit/calf-codeworks-plugin.wit)를 참조하십시오.

- **호스트가 제공하는 Import 인터페이스**:
  - `host-workspace`: `read-file(path, start-line, max-bytes)`, `read-buffer(path)`, `propose-diff(proposal)`
  - `host-http`: `request-allowlisted(req)` (`netAllowlist` + HTTPS/443 + SSRF 필터 적용)
  - `host-ui`: `render-panel(doc)`
- **플러그인 Export 계약**: `export invoke: func(command: string, args-json: string) -> result<string, string>`
- **호스트 제어 엔드포인트 (`/api/plugins/wasm`)**:
  - `GET /api/plugins/wasm`: 실행 중인 Wasm 워커 목록 및 `zeroJitWxEnforced` 상태 조회
  - `POST /api/plugins/wasm`:
    - `action: "start"`: `{ extId, wasmHostBin, expectedSha256, workspaceRoot, activationEvents, activationTrigger }`
    - `action: "load_module"`: `{ extId, wasmBase64 | wasmPath, memoryLimitMb, idleUnloadMs, capabilities }`
    - `action: "invoke"`: `{ extId, export, args, fuelLimit }`
    - `action: "health"` / `"unload"` / `"stop"`

---

## 5. Tier 3 프로토콜 브리지 (`LSP` / `MCP` / `DAP`) 및 `host-http`

### 5.1 브리지 제어 (`/api/plugins/bridge`)
- `GET /api/plugins/bridge`: 현재 OS 샌드박스 플랫폼(`darwin-arm64`, `linux-x86_64`, `win32-x64` 등) 및 실행 중인 브리지 상태 조회
- `POST /api/plugins/bridge`:
  - `action: "start"`: `{ id, kind: "lsp"|"mcp"|"dap", binPath, expectedSha256, workspaceRoot, extraRoDirs, args }`
  - `LSP`: `action: "lsp_call"` (`method`, `params`), `action: "lsp_notify"`, `action: "diagnostics"` (`textDocument/publishDiagnostics` 버퍼 조회)
  - `MCP`: `action: "mcp_call"` (`tools/list`, `tools/call` 등 NDJSON JSON-RPC)
  - `DAP`: `action: "dap_call"` (`initialize`, `setBreakpoints`, `launch`, `stackTrace`, `disconnect`), `action: "dap_events"` (`stopped`, `output` 등 이벤트 버퍼 조회)
  - `action: "stop"`

활성 Tier 3 LSP 브리지의 진단(`publishDiagnostics`), 자동완성(`textDocument/completion`), 정의 이동(`textDocument/definition`)은 호스트 에디터 기본 분석 결과와 병합되어 표시됩니다.

### 5.2 호스트 HTTP 브로커 (`POST /api/plugins/http-broker`)
- `{ manifest, trustLevel, url, method, bodyBytes, timeoutMs, resolveDns }`를 검증해 신뢰 스코프(`net:allowlist` 포함 여부), HTTPS/443, `netAllowlist` 도메인 일치, 비공개·예약 IP(loopback, RFC1918, CGNAT, link-local, ULA, IPv4-mapped IPv6) 차단을 사전 판정합니다.

---

## 6. 선언형 UI 및 Opaque Webview 격리

1. **선언형 UI**
   - `tree`, `table`, `badge`, `diff`, `metrics` 노드만 허용하며 모든 문자열을 `textContent`로 바인딩해 HTML 문자열 인젝션을 방지합니다.
2. **샌드박스 Webview (`GET /plugin-webview/:ext_id/*`)**
   - `extensions/webview/<ext_id>/` 하위의 `.html/.htm/.js/.mjs/.css/.svg/.json`(`<= 512 KiB`) 파일만 `O_NOFOLLOW`로 읽습니다.
   - HTTP 응답 헤더와 iframe 속성에서 `sandbox="allow-scripts"`(`allow-same-origin` 미포함)와 `connect-src 'none'`, `referrerPolicy="no-referrer"`를 강제해 호스트 세션 쿠키·스토리지 접근과 임의 네트워크 전송을 차단합니다.

---

## 7. 매니페스트 예제

검증 가능한 전체 JSON 예제는 `sdk/examples/` 아래에 포함되어 있습니다.

- [Tier 1 선언형 규칙 예제](../sdk/examples/tier1-declarative/manifest.json)
- [Tier 2 Wasm 포맷터 예제](../sdk/examples/tier2-wasm/manifest.json)
- [Tier 3 LSP/MCP 브리지 예제](../sdk/examples/tier3-lsp-mcp/manifest.json)
