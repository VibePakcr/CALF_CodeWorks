# Third-Party Open Source Software Notices

[English](THIRD_PARTY_NOTICES.md) | **한국어**

이 문서는 `CALF CodeWorks` 배포 바이너리(`core`, `local-llm`)에 포함된 서드파티 오픈소스 의존성 및 라이선스 고지 사항입니다.

---

## 1. 웹 IDE / JavaScript 계층

- **서드파티 `npm` 런타임 의존성**: `0`개
- **외부 UI 번들러 / 프레임워크**: 없음 (순수 HTML/CSS/ESM 구현)

---

## 2. Core Edition (`core`, Vanilla Minimal-TCB)

Core 에디션 바이너리에는 다음 Rust 오픈소스 크레이트가 정적 링크됩니다(Gemma 3 1B 모델 가중치 및 `llama.cpp`/`ggml`은 포함되지 않음).

### 2.1 `calf-codeworks`
- **직접 의존 크레이트**:
  - `base64` (`=0.22.1`) — `MIT OR Apache-2.0`
  - `libc` (`=0.2.186`) — `MIT OR Apache-2.0`
  - `regex` (`=1.13.1`) — `MIT OR Apache-2.0`
  - `ring` (`=0.17.14`) — `Apache-2.0 AND ISC` (BoringSSL 유래 어셈블리 포함)
  - `serde` (`=1.0.228`) — `MIT OR Apache-2.0`
  - `serde_json` (`=1.0.150`) — `MIT OR Apache-2.0`
- **`Cargo.lock` 전이 의존성 포함 전체 외부 크레이트**: `67`개 (`MIT`, `Apache-2.0`, `BSD-3-Clause`, `ISC`, `Unlicense`, `Unicode-3.0`, 선택적 이중/삼중 라이선스 등)

### 2.2 `calf-govctl` / `cwext` (`calf-governance-core`)
- **직접 의존 크레이트**:
  - `base64` (`=0.22.1`) — `MIT OR Apache-2.0`
  - `curve25519-dalek` (`=4.1.3`) — `BSD-3-Clause`
  - `fips203` (`=0.5.0`, `ml-kem-1024`) — `MIT OR Apache-2.0`
  - `fips204` (`=0.5.0`, `ml-dsa-87`) — `MIT OR Apache-2.0`
  - `libc` (`=0.2.186`) — `MIT OR Apache-2.0`
  - `ring` (`=0.17.14`) — `Apache-2.0 AND ISC`
  - `serde` (`=1.0.228`) — `MIT OR Apache-2.0`
  - `serde_json` (`=1.0.150`) — `MIT OR Apache-2.0`
  - `sha2` (`=0.10.9`) — `MIT OR Apache-2.0`
  - `sha3` (`=0.10.9`) — `MIT OR Apache-2.0`
  - `zeroize` (`=1.9.2`) — `Apache-2.0 OR MIT`
- **`Cargo.lock` 전이 의존성 포함 전체 외부 크레이트**: `63`개

### 2.3 `calf-wasm-host`
- **직접 의존 크레이트**:
  - `base64` (`=0.22.1`) — `MIT OR Apache-2.0`
  - `serde` (`=1.0.228`) — `MIT OR Apache-2.0`
  - `serde_json` (`=1.0.150`) — `MIT OR Apache-2.0`
- **`Cargo.lock` 전이 의존성 포함 전체 외부 크레이트**: `25`개 (`0` JIT 순수 Rust Wasm MVP 인터프리터, `wasmtime`/`cranelift` 미포함)

### 2.4 `codeworks-count`
- **직접 의존 크레이트**: `regex` (`=1.12.4`), `serde_json` (`=1.0.150`) — `MIT OR Apache-2.0` (`Cargo.lock` 외부 `15`개)

---

## 3. Local-LLM Edition (`local-llm`) 추가 구성 요소

Local-LLM 에디션에는 Core 구성 외에 다음 오픈소스 추론 엔진과 모델 가중치가 추가됩니다.

1. **`llama.cpp` / `ggml`**
   - 플랫폼별 동적 라이브러리: macOS(`libllama*.dylib`, `libggml*.dylib`), Linux(`libllama.so*`, `libggml*.so*`), Windows(`llama.dll`, `ggml*.dll`)
   - License: `MIT`
2. **Gemma 3 1B IT (`Q4_0`) 모델 가중치 (`.gguf`, 봉인 번들 포함)**
   - License / Terms: Google **Gemma Terms of Use** (<https://ai.google.dev/gemma/terms>)
   - 오픈소스 Rust/MIT 코드와 별도 모델 약관이 적용되며, Gemma 3 모델 가중치가 제외된 패키지가 필요한 경우 Vanilla Core 에디션(`CodeWorks-Core-*`)을 사용할 수 있습니다.

---

## 4. 재배포 및 감사 확인 사항

- `ring`, `curve25519-dalek`, `fips203`/`fips204`, `serde`/`serde_json`/`regex`/`base64` 등 정적 링크 크레이트의 저작권·라이선스 고지는 바이너리 배포 시 함께 유지해야 합니다.
- `Local-LLM` 에디션 재배포 시에는 `llama.cpp` `MIT` 고지와 Google **Gemma Terms of Use**를 분리해 고지해야 합니다.
