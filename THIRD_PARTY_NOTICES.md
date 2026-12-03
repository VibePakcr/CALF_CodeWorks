# Third-Party Open Source Software Notices

**English** | [한국어](THIRD_PARTY_NOTICES.ko.md)

This document lists third-party open-source software dependencies and model license notices included in `CALF CodeWorks` release binaries (`core`, `local-llm`).

---

## 1. Web IDE / JavaScript Layer

- **Third-party `npm` runtime dependencies**: `0`
- **External UI bundlers / frameworks**: None (pure HTML/CSS/ESM implementation)

---

## 2. Core Edition (`core`, Vanilla Minimal-TCB)

Core edition binaries statically link the following Rust open-source crates (Gemma 3 1B weights and `llama.cpp`/`ggml` are not included):

### 2.1 `calf-codeworks`
- **Direct crate dependencies**:
  - `base64` (`=0.22.1`) — `MIT OR Apache-2.0`
  - `libc` (`=0.2.186`) — `MIT OR Apache-2.0`
  - `regex` (`=1.13.1`) — `MIT OR Apache-2.0`
  - `ring` (`=0.17.14`) — `Apache-2.0 AND ISC` (includes BoringSSL-derived assembly)
  - `serde` (`=1.0.228`) — `MIT OR Apache-2.0`
  - `serde_json` (`=1.0.150`) — `MIT OR Apache-2.0`
- **Total external crates in `Cargo.lock` including transitive dependencies**: `67` (`MIT`, `Apache-2.0`, `BSD-3-Clause`, `ISC`, `Unlicense`, `Unicode-3.0`, and dual/triple-licensed crates)

### 2.2 `calf-govctl` / `cwext` (`calf-governance-core`)
- **Direct crate dependencies**:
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
- **Total external crates in `Cargo.lock` including transitive dependencies**: `63`

### 2.3 `calf-wasm-host`
- **Direct crate dependencies**:
  - `base64` (`=0.22.1`) — `MIT OR Apache-2.0`
  - `serde` (`=1.0.228`) — `MIT OR Apache-2.0`
  - `serde_json` (`=1.0.150`) — `MIT OR Apache-2.0`
- **Total external crates in `Cargo.lock` including transitive dependencies**: `25` (zero-JIT pure-Rust Wasm MVP interpreter; does not include `wasmtime` or `cranelift`)

### 2.4 `codeworks-count`
- **Direct crate dependencies**: `regex` (`=1.12.4`), `serde_json` (`=1.0.150`) — `MIT OR Apache-2.0` (`15` external crates in `Cargo.lock`)

---

## 3. Additional Components in Local-LLM Edition (`local-llm`)

In addition to the Core components, the Local-LLM edition includes the following inference engine and model weights:

1. **`llama.cpp` / `ggml`**
   - Platform shared libraries: macOS (`libllama*.dylib`, `libggml*.dylib`), Linux (`libllama.so*`, `libggml*.so*`), Windows (`llama.dll`, `ggml*.dll`)
   - License: `MIT`
2. **Gemma 3 1B IT (`Q4_0`) Model Weights (`.gguf`, inside sealed bundle)**
   - License / Terms: Google **Gemma Terms of Use** (<https://ai.google.dev/gemma/terms>)
   - Model terms are separate from the open-source Rust/MIT components. Environments requiring packages without Gemma 3 model weights should use the Vanilla Core edition (`CodeWorks-Core-*`).

---

## 4. Redistribution & Audit Notes

- Copyright and license notices for statically linked crates (`ring`, `curve25519-dalek`, `fips203`/`fips204`, `serde`, `serde_json`, `regex`, `base64`, etc.) must remain alongside binary distributions.
- Redistributors of the `Local-LLM` edition must preserve both the `llama.cpp` `MIT` notice and the Google **Gemma Terms of Use** notice separately.
