<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0f2027,50:203a43,100:2c5364&amp;height=250&amp;section=header&amp;text=AVA%20EMMETT&amp;fontSize=64&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Staff%20Backend%20Architect%20%7C%20Distributed%20Systems%20%C2%B7%20AI%20Agents&amp;descSize=18&amp;descAlignY=60&amp;descColor=00D4FF" width="100%" alt="AVA EMMETT"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=600&amp;size=20&amp;duration=3000&amp;pause=900&amp;color=00D4FF&amp;center=true&amp;vCenter=true&amp;width=900&amp;lines=Founder+%26+CTO+%40+FlowUp;Staff+Backend+Architect+%7C+Distributed+Systems;Go+%C2%B7+Rust+%C2%B7+Python+%C2%B7+C%2B%2B23;Production+AI+Agents+%7C+LangChain+%7C+LangGraph+%7C+RAG" alt="Typing animation"/>
</a>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/prob-Avahh-real/prob-Avahh-real/output/pacman-contribution-graph-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/prob-Avahh-real/prob-Avahh-real/output/pacman-contribution-graph.svg" />
  <img alt="Pac-Man contribution graph" src="https://raw.githubusercontent.com/prob-Avahh-real/prob-Avahh-real/output/pacman-contribution-graph.svg" width="100%" />
</picture>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=prob-Avahh-real&amp;style=for-the-badge&amp;color=0E75B6&amp;label=PROFILE+VIEWS" alt="Profile views"/>
<img src="https://img.shields.io/github/followers/prob-Avahh-real?style=for-the-badge&amp;color=007ACC&amp;logo=github&amp;label=FOLLOWERS" alt="Followers"/>
<img src="https://img.shields.io/badge/OPEN%20TO-Remote%20Systems%20%26%20AI%20Advisory-28A745?style=for-the-badge" alt="Open to remote systems and AI advisory"/>

<br/><br/>

<img src="https://img.shields.io/badge/Role-Founder%20%26%20CTO%20%2F%20Staff%20Backend%20Architect-1E90FF?style=flat-square" alt="Role"/>
<img src="https://img.shields.io/badge/Company-FlowUp-8A2BE2?style=flat-square" alt="Company"/>
<img src="https://img.shields.io/badge/Core%20Stack-Go%20%C2%B7%20Rust%20%C2%B7%20Python%20%C2%B7%20C%2B%2B23-FF6B35?style=flat-square" alt="Core stack"/>
<img src="https://img.shields.io/badge/Focus-Distributed%20Systems%20%26%20AI%20Agents-00D4FF?style=flat-square" alt="Focus"/>

</div>

---

## 👋 About Me

Hello, I am **Ava Emmett**. Public GitHub profile: Founder, Innocreator, CTO at **FlowUp**. I work as a Staff Backend Architect on distributed systems, systems reliability, and production AI/LLM engineering.

The work on this page is the public engineering record: six end-to-end systems covering cryptography, resilient AI pipelines, distributed transactions in Java and Go, low-level RPC, and safety-critical desktop tooling.

> **Failure modes should be deterministic, claims should be reproducible, and a green demo is not a substitute for tests under concurrency, sanitizers, and chaos.**

### 📑 Contents

[About Me](#-about-me) · [Engineering Focus](#-engineering-focus) · [Projects](#-selected-engineering-projects) · [Tech Stack](#-tech-stack-and-capabilities) · [GitHub Activity](#-github-activity) · [Principles](#-engineering-principles) · [Connect](#-lets-connect)

---

## 🧭 Engineering Focus

Six flagship domains, each backed by a public repository on this profile.

```mermaid
flowchart LR
    A[Cryptography and local-first security] --- B[Resilient AI pipelines]
    B --- C[Distributed transactions]
    C --- D[Low-level RPC]
    D --- E[Safety-critical desktop tooling]
    E --- F[Idempotent sagas in Go and Java]
    F --- A
```

| Domain | Flagship | What the repo actually ships |
|:--|:--|:--|
| Cryptography | [openpass](https://github.com/prob-Avahh-real/openpass) | Zero-knowledge vault, TOTP/HOTP, WASM + MV3 |
| AI pipelines | [podtrans](https://github.com/prob-Avahh-real/podtrans) | ASR → LLM → TTS with deterministic agent degradation |
| Distributed transactions | [microservice-demo-java](https://github.com/prob-Avahh-real/microservice-demo-java) | Idempotency-Key, orchestrated Saga, chaos, 14/14 E2E |
| Zero-dependency Go services | [microservice-demo-go](https://github.com/prob-Avahh-real/microservice-demo-go) | Same contracts in Go 1.23+, 25 `-race` tests, 11/11 E2E |
| Low-level RPC | [vortex](https://github.com/prob-Avahh-real/vortex) | C++23, io_uring/epoll, lock-free queues, sanitizer CI |
| Safety-critical desktop | [weclean](https://github.com/prob-Avahh-real/weclean) | Non-overridable chat-data guards, dry-run default |

---

## 💻 Selected Engineering Projects

Staff Backend Architect focused on distributed systems, systems reliability, and production AI/LLM engineering. Below are six end-to-end systems spanning cryptography, resilient AI pipelines, distributed transactions, low-level RPC, and safety-critical desktop tooling:

| Project | Stack | Focus & Verification |
| :--- | :--- | :--- |
| **[openpass](https://github.com/prob-Avahh-real/openpass)** | Rust, WASM, TypeScript, MV3 | Zero-knowledge, local-first password & 2FA manager (`Argon2id` 64 MiB, `HKDF-SHA256`, `XChaCha20-Poly1305` / `AES-256-GCM`, constant-time TOTP/HOTP, `zeroize`, strict envelope/AAD validation). Multi-backend sync (local/iCloud/WebDAV/Git) with per-item conflict merging, MV3 origin isolation, and adversarial/property security tests. |
| **[podtrans](https://github.com/prob-Avahh-real/podtrans)** | Python, FastAPI, LLM Agent | End-to-end Chinese podcast → multilingual audio & SRT pipeline (`faster-whisper` → DeepSeek → `edge-tts`/Piper → timeline alignment) with an LLM tool-loop agent that degrades deterministically (`degraded=True`). Cross-run caching, job-recovery HTTP API, SSH-signed releases, and 99 passing tests including offline E2E. |
| **[microservice-demo-java](https://github.com/prob-Avahh-real/microservice-demo-java)** | Java 21, Spring Boot 4, Spring Cloud 2025 | Zero-external-dependency 5-service architecture (Gateway, Eureka, Config, Order, Inventory) with `Idempotency-Key` replay/409 handling, orchestrated Saga (`PENDING` → `CREATED`/`DEGRADED`/`COMPENSATED` + recovery), chaos fault injection, CircuitBreaker fallback, `X-Trace-Id` MDC propagation, Micrometer/Prometheus metrics, 3-OS CI, and 14/14 E2E assertions. |
| **[microservice-demo-go](https://github.com/prob-Avahh-real/microservice-demo-go)** | Go 1.23+, Prometheus, slog | Zero-dependency 5-service Go rewrite of `microservice-demo-java` (`api-gateway`, `discovery-server`, `config-server`, `order-service`, `inventory-service`) with `Idempotency-Key` replay/409 conflict handling, orchestrated Saga (`PENDING` → `CREATED`/`DEGRADED`/`COMPENSATED` + recovery loop), chaos fault injection, circuit breaker, `X-Trace-Id` propagation, and 25 `-race` tests + 11/11 E2E assertions passing. |
| **[vortex](https://github.com/prob-Avahh-real/vortex)** | C++23, CMake | High-performance RPC framework with direct `io_uring` + `epoll` fallback, lock-free queues (Vyukov MPMC, Chase-Lev work-stealing), multiplexed framing with flow control, source-built IDL codegen, DNS SRV/in-memory discovery, circuit breaker, and adaptive limiter. 117/117 tests passing across 14 CI jobs (GCC 14/Clang 19, ASan/UBSan/TSan, `clang-tidy`). |
| **[weclean](https://github.com/prob-Avahh-real/weclean)** | Rust, Tauri v2, TypeScript, CLI | Cross-platform (macOS/Windows) WeChat cache cleaner with a shared Rust core and non-overridable chat-data safety invariants (hardcoded protected DB/directory guards, symlink-root & path-traversal rejection, dry-run default, trash-only fallback), backed by 12 adversarial safety tests and automated CI. |

---

## 🧰 Tech Stack and Capabilities

<div align="center">

<img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go"/>
<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&amp;logo=rust&amp;logoColor=white" alt="Rust"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white" alt="C++"/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white" alt="Java"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript"/>
<img src="https://img.shields.io/badge/WebAssembly-654FF0?style=for-the-badge&amp;logo=webassembly&amp;logoColor=white" alt="WebAssembly"/>
<br/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI"/>
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&amp;logo=langchain&amp;logoColor=white" alt="LangChain"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&amp;logo=langchain&amp;logoColor=white" alt="LangGraph"/>
<img src="https://img.shields.io/badge/TensorRT-76B900?style=for-the-badge&amp;logo=nvidia&amp;logoColor=white" alt="TensorRT"/>
<img src="https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&amp;logo=tauri&amp;logoColor=white" alt="Tauri"/>
<br/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&amp;logo=linux&amp;logoColor=black" alt="Linux"/>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&amp;logo=prometheus&amp;logoColor=white" alt="Prometheus"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git"/>

</div>

| Area | Focus |
|:--|:--|
| Languages | Go, Rust, Python, C++23, Java 21, TypeScript |
| Distributed systems | Service discovery, API gateways, Idempotency-Key, orchestrated Saga, circuit breakers, chaos injection |
| Systems & RPC | C++23 RPC, io_uring with epoll fallback, lock-free queues, IDL codegen |
| Security & local-first | Argon2id, AEAD vault envelopes, TOTP/HOTP, WASM, MV3 origin isolation |
| Production AI | LLM tool-loop agents, RAG, LangChain, LangGraph, TensorRT, deterministic degradation |
| Desktop & observability | Tauri v2, CLI, Prometheus metrics, `X-Trace-Id` propagation, sanitizer CI |

---

# 📈 GITHUB ACTIVITY

<div align="center">

<img src="https://github-stats-extended.vercel.app/api?username=prob-Avahh-real&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true" alt="GitHub stats"/>
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=prob-Avahh-real&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=prob-Avahh-real&amp;theme=tokyonight&amp;hide_border=true" alt="Streak"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=prob-Avahh-real&amp;theme=tokyo-night&amp;hide_border=true" alt="Activity graph" width="100%"/>

<img src="https://gitshine.com/trophy?username=prob-Avahh-real&amp;theme=tokyonight&amp;no-frame=true&amp;row=1&amp;column=7" alt="Trophies"/>

</div>

---

## 📜 Engineering Principles

1. **Deterministic failure modes.** Timeouts, chaos, and missing dependencies produce named outcomes (`DEGRADED`, `PENDING`, `COMPENSATED`, `degraded=True`), never a silent success.
2. **Zero-dependency reproducibility.** A reviewer should be able to start the system from the README without Docker, a broker, or a hidden local service.
3. **Safety invariants over convenience.** Protected paths, envelope AAD, and origin isolation stay hardcoded. Configuration cannot turn them off.
4. **Test under concurrency and sanitizers.** Race detectors, ASan/UBSan/TSan, and adversarial safety tests are part of the claim, not an optional extra.
5. **Idempotency before retries.** The same `Idempotency-Key` must replay; a mismatched body must 409. Retries without a key are documented as unsafe.
6. **Verifiable claims only.** Test counts, E2E assertions, and CI matrices on this page come from the public repositories. If it is not in the repo, it is not on this profile.

---

## 🤝 Let's Connect

GitHub: [github.com/prob-Avahh-real](https://github.com/prob-Avahh-real)

Open a GitHub Issue on the relevant repository for design review, reproduction steps, or collaboration on distributed systems and production AI agents. Discussions are welcome on the project issue trackers.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:2c5364,100:0f2027&amp;height=130&amp;section=footer" width="100%" alt=""/>

</div>
