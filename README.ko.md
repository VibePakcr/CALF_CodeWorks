# CALF CodeWorks

[English](README.md) | **한국어**

`CALF CodeWorks`는 인터넷이 차단된 **폐쇄망(Air-Gapped) 및 오프라인 개발 환경**을 위해 설계된 순수 Rust 기반 Minimal-TCB 로컬 개발 환경(`calf-codeworks`)과 결정형 거버넌스·확장 샌드박스(`calf-govctl`, `cwext`, `calf-wasm-host`) 워크벤치입니다.

이 GitHub 저장소는 **`CALF CodeWorks`의 공개 플러그인 SDK(`sdk/`)·문서(`docs/`)·오픈소스 고지(`THIRD_PARTY_NOTICES.ko.md`)** 만을 공개하며, 호스트·UI·거버넌스 엔진의 자체 소스코드는 포함하지 않습니다. 컴파일된 실행 바이너리는 **GitHub Releases (`v1.9.26`)** 에서 **Vanilla Core 3종**과 **Gemma 3 1B IT 내장 Local-LLM 3종**으로 제공됩니다.

---

## 폐쇄망(Air-Gapped) 개발 환경 설계

- **완전 오프라인 실행**: 외부 인터넷·클라우드 API·CDN·서드파티 `npm` 런타임(`0`개)·Node.js·Electron·Tauri·JIT 없이 단일 배포 패키지로 폐쇄망 워크스테이션에 반입·실행할 수 있습니다.
- **폐쇄망 내 AI 추론 선택지**: `Local-LLM` 에디션은 `Gemma 3 1B IT (Q4_0)` `.gguf`와 `calf-infer`를 번들 내 봉인 탑재해 외부 통신 없이 로컬 추론을 수행합니다. `Core` 에디션은 폐쇄망 내부 루프백 추론 서버(`127.0.0.1` / `[::1]` 전용), 로컬 Agent CLI, 또는 CNSA 2.0 하이브리드 서명된 사내 `.gguf` 모델 팩(`--model-dir`) 마운트를 지원합니다.
- **네트워크 격리 및 쓰기 통제**: Tier 3 `LSP`/`MCP`/`DAP` 브리지는 기본 `Zero-Network`(`plugin-zero-net`) OS 샌드박스(macOS `sandbox-exec`, Linux `bwrap --unshare-net`)에서 실행되며, 모든 플러그인 및 AI 수정 제안은 디스크 직접 쓰기 없이 호스트 `Diff Proposal Gate`의 사용자 검토를 거칩니다.
- **오프라인 무결성 검증**: 모델 팩과 `.cwext` 플러그인의 CNSA 2.0 하이브리드 서명 검증(`calf-govctl`, `cwext`) 및 배포본 `SHA256SUMS.txt` 검증이 외부 인증 서버 연결 없이 로컬에서 완결됩니다.

---

## 실행 화면 (Live Screenshots)

### 1. 워크벤치 에디터 · 구조 트리 · 로컬 프리뷰
![CALF CodeWorks Main Editor and Local Preview](docs/screenshots/codeworks-editor.png)
- 좌측 프로젝트 파일 트리 및 심볼 구조(`Structure`), 중앙 소스 에디터(인라인 타입 힌트·미니맵), 우측 `Code Assistant` 및 실시간 `Local Preview` 화면입니다.

### 2. Code Ontology 의존성·심볼 그래프
![CALF CodeWorks Code Ontology Graph](docs/screenshots/codeworks-ontology.png)
- 파일·모듈·심볼 간 `IMPORTS` / `DEFINES` 관계와 순환 참조 여부를 오프라인 정적 그래프로 시각화합니다.

### 3. 선언형 확장 (Built-in Power Packs) 및 SDK 거버넌스
![CALF CodeWorks Built-in Power Packs](docs/screenshots/codeworks-extensions.png)
- `calf.extension.v1` / `calf.extension.v2` 스키마 기반 선언형 언어·진단 팩과 기능 기반 권한 경계(`Diff Proposal Gate`, Zero-JIT Wasm, OS 샌드박스 브리지)를 제공합니다.

---

## 다운로드 (`v1.9.26` 릴리스 — 6종 바이너리)

모든 배포본은 [GitHub Releases (`v1.9.26`)](https://github.com/VibePakcr/CALF_CodeWorks/releases/tag/v1.9.26)에서 내려받을 수 있습니다.

### 1) Vanilla Core (`core` — Gemma 3 1B 미포함 순수 에디션)
외부 루프백 추론 서버(`Ollama`, `llama-server`, `vLLM`, `LM Studio`), 로컬 Agent CLI, Tier 3 MCP 브리지 또는 사용자 `.gguf` 사후 마운트(`--model-dir`)와 결합해 사용합니다.

| OS / 아키텍처 | 파일명 | 크기 | SHA-256 | 서명 · 공증 상태 |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Core-1.9.26-macos-arm64.dmg` | 28.5 MiB (`29,936,399` B) | `246c1ee592ddb4d2953aa21f31ad96519ef5c4e0623a4eb052bd254c964e0a83` | Developer ID signed, Apple notarized & stapled |
| **Linux** (`x86_64`) | `CodeWorks-Core-1.9.26-linux-x86_64.tar.gz` | 25.8 MiB (`27,071,009` B) | `dd9174584e85fb91a01b952c5b39c4b9db3572ead632f512bfd314cba861c8df` | Unsigned archive (PQC-anchored release manifest) |
| **Windows** (`x86_64`) | `CodeWorks-Core-1.9.26-windows-x86_64.zip` | 25.9 MiB (`27,145,762` B) | `b7e02b06918b9858172a52f330f8d16ea15b0289bf1fe27dbe027316eed46f6a` | Authenticode unsigned (PE W^X & CFG verified) |

### 2) Local-LLM (`local-llm` — Gemma 3 1B IT `Q4_0` + `calf-infer` 내장)
별도 모델 다운로드 없이 즉시 오프라인 추론이 가능하도록 봉인된 `Gemma 3 1B IT (Q4_0)` `.gguf`와 `llama.cpp`/`ggml` 기반 `calf-infer`, CNSA 2.0 하이브리드 모델 팩 서명 검증이 포함되어 있습니다.

| OS / 아키텍처 | 파일명 | 크기 | SHA-256 | 서명 · 공증 상태 |
|---|---|---|---|---|
| **macOS** (`arm64`) | `CodeWorks-Local-LLM-1.9.26-macos-arm64.dmg` | 882.3 MiB (`925,131,560` B) | `884c2eef3eaf82ebe2517367472c97876319d5eb261fdc64d05ea52dd213c5af` | Developer ID signed, Apple notarized & stapled (`MTL0`) |
| **Linux** (`x86_64`) | `CodeWorks-Local-LLM-1.9.26-linux-x86_64.tar.gz` | 833.6 MiB (`874,139,275` B) | `f57963b9b5a35dcd96527c014c6758475bc69d3db7cd32b5cf7e32c4d564b929` | Unsigned archive (CNSA 2.0 model-pack verified) |
| **Windows** (`x86_64`) | `CodeWorks-Local-LLM-1.9.26-windows-x86_64.zip` | 826.2 MiB (`866,295,460` B) | `387032413c95bd92388d05f0197ce4ad98e803b25354e60f854210dfd28a64f0` | Authenticode unsigned (PE W^X & CFG + CNSA 2.0 model pack) |

무결성 검증:
```sh
shasum -a 256 -c SHA256SUMS.txt
```

---

## Core vs Local-LLM 에디션 및 외부 LLM 연동

| 구분 | `Core` (Vanilla) | `Local-LLM` (Gemma 3 1B IT) |
|---|---|---|
| 런타임 구성 | Node.js `0` B, Tauri `0` B, JIT RWX `0` B | `Core` 구성 + `calf-infer` + `llama.cpp`/`ggml` + Gemma 3 1B IT (`Q4_0`) |
| 모델 무결성 | 미탑재 (외부 `--model-dir` 연결 시 공개키 검증) | 번들 내 `manifest.json` CNSA 2.0 하이브리드 서명 검증 |
| 외부 LLM 연동 | 루프백 HTTP 서버, Agent CLI, Tier 3 MCP+HTTP 브로커, `--model-dir` | 내장 모델 + 모든 외부 LLM 연동 경로 |

`Core` 에디션에서 외부 LLM을 연결하는 4가지 경로(로컬 루프백 서버, 로컬 Agent CLI, Tier 3 MCP+HTTP 브로커, `--model-dir` 사후 탑재)는 [에디션 및 외부 LLM 연동 가이드](docs/EDITIONS_AND_EXTERNAL_LLM_GUIDE.ko.md)에 정리되어 있습니다.

---

## 공개 플러그인 SDK (`calf.extension.v2`)

CodeWorks 플러그인은 권한과 실행 경계에 따라 3개 계층으로 분리되며, 모든 계층에서 **워크스페이스 직접 디스크 쓰기는 차단**되고 호스트의 **Diff Proposal Gate** 검토를 거칩니다.

| 계층 | 실행 경계 | 주요 구성 |
|---|---|---|
| **Tier 1** | 호스트 선언형 레이어 (`0` 코드 실행) | 언어 문법, 스니펫, 정규식 진단 규칙, 명령 템플릿 |
| **Tier 2** | Zone 3 `calf-wasm-host` (Zero-JIT Wasm MVP) | 연료·메모리 제한 Wasm 확장 (`calf:codeworks@1.0.0` WIT 계약) |
| **Tier 3** | OS 샌드박스 자식 프로세스 (`plugin-zero-net`) | `LSP` / `MCP` / `DAP` stdio 브리지 (SHA-256 핀, `O_NOFOLLOW`), 허용 목록 HTTP 브로커 |

### SDK 구성 파일
- 개발자 가이드: [docs/PLUGIN_SDK_GUIDE.ko.md](docs/PLUGIN_SDK_GUIDE.ko.md)
- WIT 인터페이스 계약: [sdk/wit/calf-codeworks-plugin.wit](sdk/wit/calf-codeworks-plugin.wit)
- 매니페스트 JSON 스키마: [sdk/schemas/calf-extension-v2.schema.json](sdk/schemas/calf-extension-v2.schema.json) / [v1 스키마](sdk/schemas/calf-extension-v1.schema.json)
- 매니페스트 예제:
  - [Tier 1 선언형 규칙 예제](sdk/examples/tier1-declarative/manifest.json)
  - [Tier 2 Zero-JIT Wasm 예제](sdk/examples/tier2-wasm/manifest.json)
  - [Tier 3 LSP / MCP 브리지 예제](sdk/examples/tier3-lsp-mcp/manifest.json)

---

## 확장 생태계 지원 계획 및 개발자 참여

### 지속 지원 계획
- **공개 계약 버전 유지**: `calf.extension.v2` JSON 스키마와 `calf:codeworks@1.0.0` WIT 인터페이스의 스키마 안정성과 하위 호환성을 유지하면서 기능을 확장합니다.
- **레퍼런스 예제 및 가이드 확충**: Tier 1(언어·진단 팩), Tier 2(Zero-JIT Wasm 포맷터·정적 분석기), Tier 3(폐쇄망 오프라인 `LSP`/`MCP`/`DAP` 브리지) 레퍼런스 매니페스트와 `cwext` 패키징·서명 가이드를 지속적으로 추가합니다.
- **폐쇄망 배포·서명 워크플로 지원**: 서드파티 카운터서명(`THIRD_PARTY_REGISTRY_COUNTERSIGNED`)과 사내 폐쇄망 신뢰 루트(`ENTERPRISE_CUSTOMER_ROOT`) 기반 `.cwext` 검증·배포 절차를 지속 지원합니다.

### 개발자 참여 방법
- **Pull Request**: `sdk/examples/` 하위 신규 확장 매니페스트 예제 추가, 스키마 검증 보완, SDK 문서 개선에 기여할 수 있습니다(공개 SDK 저장소 기여분에는 `MIT OR Apache-2.0` 라이선스가 적용됩니다).
- **Issues (`https://github.com/VibePakcr/CALF_CodeWorks/issues`)**: 필요한 `host-workspace` / `host-ui` / `host-http` WIT 인터페이스, 신규 언어·디버거·MCP 브리지 요구사항, 폐쇄망 환경 호환성 이슈를 제보해 주시기 바랍니다.
- **확장 및 폐쇄망 운용 사례 공유**: 자체 제작한 `.cwext` 매니페스트 예제나 폐쇄망 운용 구성을 공유하면 SDK 호환성 검증과 공식 레퍼런스 문서에 반영할 수 있습니다.

---

## 보안 · 암호 · 컴플라이언스 상태

- **제로 Node / 제로 JIT 구조**: 호스트(`calf-codeworks`), 거버넌스 CLI(`calf-govctl`, `cwext`), Wasm 인터프리터(`calf-wasm-host`) 모두 순수 Rust 정적 바이너리이며 서드파티 `npm` 런타임 의존성은 `0`개입니다.
- **메모리 실행 보호 (`W^X`)**: macOS Hardened Runtime(`allow-jit` 미부여), Linux `GNU_STACK RW` 확인, Windows PE W^X 및 Control Flow Guard(`/guard:cf`)가 적용됩니다.
- **PQC 및 인증 표기 범위**: 하이브리드 서명 및 키 교환(`ML-DSA-87 + Ed25519`, `ML-KEM-1024 + X25519`)은 `CNSA 2.0 Algorithm-Aligned` 구현이며, `fips_140_3_validated` 상태는 현재 `false`입니다(향후 검증 모듈 교체 경계: `CryptoProvider`).

---

## 라이선스 및 오픈소스 고지

- **본 저장소의 공개 SDK 자료**(`sdk/`, `docs/`, 매니페스트 예제): `MIT OR Apache-2.0` 라이선스로 공개됩니다([LICENSE](LICENSE)).
- **GitHub Releases 배포 바이너리**(`Core` / `Local-LLM` 실행 패키지): 상용·독점 바이너리 배포본이며, 호스트 및 UI 자체 소스코드는 본 저장소에 포함되지 않습니다.
- **서드파티 오픈소스 및 모델 약관 고지**: 배포 바이너리에 링크된 오픈소스 크레이트(`ring`, `fips203`, `fips204`, `serde` 등), `llama.cpp`/`ggml` (`MIT`), 그리고 `Local-LLM` 에디션의 Google **Gemma Terms of Use** 고지는 [THIRD_PARTY_NOTICES.ko.md](THIRD_PARTY_NOTICES.ko.md)에서 확인할 수 있습니다.
