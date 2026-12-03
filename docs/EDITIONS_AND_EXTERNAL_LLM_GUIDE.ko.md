# CALF CodeWorks 에디션 구분 및 외부 LLM 연동 가이드

[English](EDITIONS_AND_EXTERNAL_LLM_GUIDE.md) | **한국어**

이 문서는 `CALF CodeWorks`의 **Vanilla Core (`core`)** 에디션과 **Gemma 3 1B IT 탑재 (`local-llm`)** 에디션의 차이점과, 외부 LLM 및 사용자 보유 GGUF 모델을 `core` 에디션에 연결·탑재하는 4가지 공식 경로를 설명합니다.

---

## 1. 두 에디션 비교

| 항목 | `Core` (Vanilla Minimal-TCB) | `Local-LLM` (Sealed Gemma 3 1B IT) |
|---|---|---|
| macOS 번들 ID | `local.calf.codeworks.core` (`CodeWorksCore.app`) | `local.calf.codeworks.local-llm` (`CodeWorksLocal.app`) |
| 내장 모델 / 추론 엔진 | 없음 (경량 Core 배포본) | 포함 (`CodeWorksModel/`: `manifest.json` + Gemma 3 1B IT `Q4_0` `.gguf` + `calf-infer` + `llama.cpp`/`ggml` 라이브러리) |
| 모델 무결성 서명 | 미포함 (사후 `--model-dir` 탑재 시 PQC 공개키 검증 가능) | 포함 (CNSA 2.0 하이브리드 서명 검증: `calf-govctl verify-model-pack`) |
| 기본 포함 바이너리 | `calf-codeworks`, `calf-govctl`, `cwext`, `calf-wasm-host` (macOS 번들에 `codeworks-count` 포함) | Core 구성 + `calf-infer` |
| 외부 LLM 사용 | 루프백 서버, 로컬 Agent CLI, Tier 3 MCP+HTTP 브로커, 사후 `--model-dir` 마운트 | 내장 Gemma 3 1B + 모든 외부 연동 경로 |

---

## 2. 배포 바이너리 실행

배포 아카이브(`macOS .dmg`, `Linux .tar.gz`, `Windows .zip`)에는 번들 구조를 자동 인식하는 `calf-codeworks` 실행 파일이 포함되어 있습니다.

- **macOS**: `.dmg`를 열고 `.app`을 `Applications`로 복사해 실행합니다.
- **Linux**: `.tar.gz`를 해제한 디렉터리에서 `./bin/calf-codeworks`를 실행하면 인접한 `share/CodeWorksEditor/` 및 `share/CodeWorksModel/`(Local-LLM)을 자동으로 탐색합니다.
  ```sh
  tar -xzf CodeWorks-Core-1.9.26-linux-x86_64.tar.gz
  cd codeworks-*
  ./bin/calf-codeworks --projects-dir ~/CodeWorksProjects --listen 127.0.0.1:4178
  ```
- **Windows**: `.zip` 압축을 푼 뒤 `bin\calf-codeworks.exe`를 실행합니다.
  ```powershell
  Expand-Archive CodeWorks-Core-1.9.26-windows-x86_64.zip -DestinationPath .\CodeWorks
  .\CodeWorks\bin\calf-codeworks.exe --projects-dir $HOME\CodeWorksProjects --listen 127.0.0.1:4178
  ```

---

## 3. Vanilla Core에 외부 LLM을 연동·탑재하는 4가지 방식

모델이 번들되지 않은 `Core` 에디션에서도 호스트 AI 계층과 Tier 3 플러그인 브리지·HTTP 브로커를 통해 외부 LLM을 연결할 수 있습니다.

### 방식 1: 로컬 루프백 추론 서버 연동 (`Ollama`, `llama-server`, `vLLM`, `LM Studio`)
폐쇄망이나 로컬 GPU 워크스테이션에서 실행 중인 추론 서버를 HTTP 루프백으로 연결합니다.

- **허용 호스트**: `127.0.0.1` 또는 `[::1]`만 허용(원격 IP 직접 호출 차단)
- **기본 탐색 포트 (`ALLOWED_LOCAL_LLM_PORTS`)**:
  - `11434` (`protocol: "ollama"` -> `/api/tags`, 스트리밍 `/api/chat`)
  - `8080` (`protocol: "openai-chat"` -> `/v1/models`, 스트리밍 `/v1/chat/completions`) — `llama-server`, `vLLM` 등
  - `1234` (`protocol: "openai-chat"` -> `/v1/models`, 스트리밍 `/v1/chat/completions`) — LM Studio 등
- **연결 절차**:
  1. 워크벤치 UI 설정 또는 `POST /api/workbench/ai`로 `{ "kind": "local", "endpoint": "http://127.0.0.1:11434", "protocol": "ollama", "model": "<MODEL_NAME>" }`를 저장합니다.
  2. `POST /api/workbench/ai/chat`은 SSE 델타를 스트리밍하며, 모델 응답에 포함된 `SEARCH/REPLACE` 블록을 추출해 **Diff Proposal Gate** 검토용 제안으로만 UI에 전달합니다(디스크 직접 수정 불가).

### 방식 2: 로컬 에이전트 CLI 연동 (`codex`, `claude`, `agy`)
사용자 장비에 이미 설치된 AI 코딩 CLI를 SHA-256 검증 후 단일 턴 제안 생성기로 호출합니다.

- **허용 바이너리**: `agy`, `agy.exe`, `codex`, `codex.exe`, `claude`, `claude.exe`
- **보안 경계**:
  - 심볼릭 링크 거부(`O_NOFOLLOW`) 및 실행 파일 SHA-256 핀(`executableSha256`) 검증
  - 도구·컴퓨터 제어 비활성화 및 비대화형 단일 텍스트 응답 모드로 호출 후 `SEARCH/REPLACE` 제안만 추출
- **연결 절차**: `GET /api/workbench/ai`의 자동 탐지(`antigravity`, `codex`, `claude`) 결과에서 공급자를 선택해 활성화합니다.

### 방식 3: 사내 LLM 게이트웨이 / 원격 API 연동 (Tier 3 MCP 브리지 + `host-http` 브로커)
사내 프록시(`https://llm-gateway.internal`)나 클라우드 API에 연결해야 할 때는 **Tier 3 플러그인**과 **HTTP 브로커**를 사용합니다.

1. 플러그인 매니페스트(`calf.extension.v2`)에 `"capabilities": ["net:allowlist"]` 및 `"netAllowlist": ["llm-gateway.internal"]`를 선언하고 신뢰 PKI(`THIRD_PARTY_REGISTRY_COUNTERSIGNED` 또는 `ENTERPRISE_CUSTOMER_ROOT`)로 서명(`.cwext`)합니다.
2. 호스트 `/api/plugins/http-broker`는 미서명(`LOCAL_DEV_UNSIGNED`) 상태의 외부 네트워크 요청을 `403`으로 차단하고, HTTPS(443 포트 전용)와 사설·루프백·링크로컬 CIDR(`127/8`, `10/8`, `172.16/12`, `192.168/16`, `169.254/16`, `100.64/10`, `::1`, `fc00::/7`, `fe80::/10`) SSRF 차단을 적용합니다.
3. 모델 추론 결과나 코드 검색 도구 호출은 `/api/plugins/bridge`(`kind: "mcp"`)를 통해 OS 샌드박스(`plugin-zero-net`, 읽기 전용 워크스페이스) 내 MCP 서버와 JSON-RPC NDJSON으로 주고받습니다.

### 방식 4: Core 바이너리에 사용자 GGUF + `calf-infer` 사후 탑재 (`--model-dir`)
Core 배포본에 나중에 검증된 `.gguf` 모델 팩을 결합하려면 `calf-govctl`로 서명한 뒤 CLI 인자로 경로와 공개키를 전달합니다.

```sh
# 1. 외부 모델 디렉터리 서명 키 생성 및 manifest.json 서명
calf-govctl keygen-model-pqc \
  --out-private /secure/offline/model-pqc-private.json \
  --out-public ./model-pack-cnsa20-pubkey.json

calf-govctl sign-model-pack \
  --manifest /path/to/ModelPack/manifest.json \
  --private-key /secure/offline/model-pqc-private.json \
  --out-public ./model-pack-cnsa20-pubkey.json

# 2. Core 실행 시 모델 디렉터리·엔진·공개키 연결
calf-codeworks \
  --model-dir /path/to/ModelPack \
  --engine-path /path/to/ModelPack/calf-infer \
  --model-pqc-pubkey ./model-pack-cnsa20-pubkey.json \
  --projects-dir ~/CodeWorksProjects
```

- `calf-codeworks`는 공개키 핀(`--model-pqc-pubkey`)이 없는 상태로 무결성 미검증 모델 팩 실행을 기본적으로 거부(Fail-Closed)합니다.
