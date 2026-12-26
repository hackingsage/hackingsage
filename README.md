# Arul Tripathi

**Systems engineer.** I build software from first principles (inference engines, operating systems,
backend services) and I measure what I build.

[📖 Inference From Scratch (book)](https://hackingsage.github.io/inference-engine/) ·
[📗 Ultimate Backend Engineer (book)](https://hackingsage.github.io/ultimate-backend-engineer/) ·
[📙 A Cloud From Scratch (book)](https://hackingsage.github.io/cloud-from-scratch/) ·
[LinkedIn](https://linkedin.com/in/arul-tripathi) ·
Codeforces 1700+

---

### ⭐ Flagship: [Inference From Scratch](https://github.com/hackingsage/inference-engine)

An LLM inference stack built from zero, plus a [43-chapter book](https://hackingsage.github.io/inference-engine/) that teaches how it works, for people who know only basic syntax.
**Rust** engine · **Go** OpenAI-compatible gateway and chat app · **Python** agent · **Vulkan** GPU backend

- **From 25 to 95 tokens/s on a laptop CPU** (360M model): AVX2 and AVX-VNNI int8 kernels, measured against the memory roofline.
- **GPU and CPU share the work**: an Intel Arc iGPU reads the prompt and the CPU writes the answer. On a 1.7B model, the first word of a 513-token prompt arrives in 1.2 s instead of 7.1 s.
- **Continuous batching over a paged KV cache** with prefix sharing: median time to first token with 8 users went from 11.5 s to 3.0 s.
- **Checked against llama.cpp**: identical token ids on four models, and an [honest speed comparison](https://hackingsage.github.io/inference-engine/advanced/vs-llamacpp.html) of where it ties, where it loses, and why.
- **Runs** SmolLM2, Llama 3.2 and Qwen2.5, with constrained JSON decoding, tool calling, tracing and an agent eval suite.

**Want to learn this by doing?** The [open issues](https://github.com/hackingsage/inference-engine/issues) say what each one teaches and where to start. Two of them need no code.

---

### 📗 [Ultimate Backend Engineer](https://github.com/hackingsage/ultimate-backend-engineer)

Nine backend systems in **Go** and **Python**, built from scratch and then connected, plus a [book](https://hackingsage.github.io/ultimate-backend-engineer/) that breaks each one on purpose before fixing it.
**9 of 9 done:** a double-entry ledger API and a job queue on PostgreSQL, an API gateway in front of the ledger, a distributed cache, a message broker, a RAG platform, webhooks, real-time analytics, and a service registry with its own Raft.

- **No lost or invented money**: the books still balance after hundreds of concurrent transfers, and after the server is killed in the middle of a load run.
- **Safe retries**: 50 identical requests at once make one transfer and get 50 byte-identical answers.
- **Jobs that survive crashes**: while 3,000 scheduled transfers run, a test kills queue servers and workers again and again. Some payments get sent twice, and exactly 3,000 arrive. [How](https://hackingsage.github.io/ultimate-backend-engineer/queue/chaos.html).
- **A dying server that nobody notices**: the gateway lost one of three ledgers under load, three times, and 0 of 73,558 transfers failed. It repeats only what is safe to repeat. [How](https://hackingsage.github.io/ultimate-backend-engineer/gateway/plugs.html).
- **A cache that votes**: three nodes elect who is in charge of which keys. When one is killed, another takes over in about 2 seconds, and 100,000 simulated disasters never produced two leaders. [How](https://hackingsage.github.io/ultimate-backend-engineer/cache/voting.html).
- **Events that survive power cuts**: the broker confirms an event only once it's on disk, and 4,000 simulated power cuts never lost a confirmed one. The ledger's events go out through an outbox, and a test that kills everything still ends with every balance exactly right. [How](https://hackingsage.github.io/ultimate-backend-engineer/broker/killing.html).
- **Answers from documents, with the search measured**: on 52 questions about the book itself, written before any search ran, the right passage is in the top five for 69% when search by words and by meaning are combined, against 44% and 62% alone. [How](https://hackingsage.github.io/ultimate-backend-engineer/rag/measuring.html).
- **Webhooks that arrive in order**: the news about one account keeps its order, and when a call fails, only that account waits. A test kills the programs ten times while the receivers refuse, lie and hang up, and still every event arrives. Beside 30 servers that hang, news takes a median of about 0.15 seconds, as without them. [How](https://hackingsage.github.io/ultimate-backend-engineer/webhooks/everything.html).
- **Analytics that count each transfer once**: events go into column files of our own format, and a transfer shows up in the answers after about 0.6 seconds. A test kills the programs twelve times and holds one ledger's events back, and still every minute matches the ledgers. With 10 million events, a month takes 0.2 to 1.3 seconds: faster than PostgreSQL with an index, but DuckDB wins most of the big questions. [How](https://hackingsage.github.io/ultimate-backend-engineer/analytics/everything.html).
- **A list of services that survives its own servers**: three nodes agree through a Raft written from scratch, and a new leader takes over in 1 to 2 seconds. A test kills ledgers, nodes and whole machines, and once hides the registry from everybody for 40 seconds. In eight runs, all 137,328 payments went through, each exactly once. [How](https://hackingsage.github.io/ultimate-backend-engineer/registry/nobody.html).
- **Measured, with the cost shown**: a median of 4,226 transfers/s across 1,000 accounts on a laptop, and 804/s when everybody uses the same two, because locked rows take turns. [How and why](https://hackingsage.github.io/ultimate-backend-engineer/api/testing.html).

---

### 📙 [A Cloud From Scratch](https://github.com/hackingsage/cloud-from-scratch)

What runs under every server, built in **C**, **Rust** and **Go**: eight projects from a memory allocator up to a virtual machine, plus a [book](https://hackingsage.github.io/cloud-from-scratch/) that shows each one going wrong before it works.
**2 of 8 done:** a memory allocator in C that replaces `malloc` in programs that don't know about it, and a [debugger](https://hackingsage.github.io/cloud-from-scratch/debug/control.html) in Rust that finds the line which overwrites a variable. Next: an async runtime.

- **Runs real programs**: 823 of Python's own tests, Git and SQLite pass with it, without changing a line of them. [How](https://hackingsage.github.io/cloud-from-scratch/alloc/real-programs.html).
- **A heap for every thread**: no lock in the usual case, and blocks that another thread frees go home over an atomic list. With one lock instead, 16 threads were over 60 times slower than one. [How](https://hackingsage.github.io/cloud-from-scratch/alloc/threads.html).
- **Tests that are tested**: eleven mistakes are planted on purpose, such as a race or a missing fork handler, and the tests catch each one. [How](https://hackingsage.github.io/cloud-from-scratch/alloc/proof.html#who-tests-the-tests).
- **Measured against glibc, jemalloc and mimalloc**: with mixed sizes and 16 threads it is three times as fast as glibc and just ahead of mimalloc; with large blocks it is 3 to 6 times slower than jemalloc and mimalloc. [All numbers](https://hackingsage.github.io/cloud-from-scratch/alloc/proof.html#how-fast-is-it).

---

### Selected work

| Project | What it is | Stack |
|---|---|---|
| [ArulOS](https://github.com/hackingsage/ArulOS) | Bootable 32-bit x86 OS: kernel, shell, filesystem, drivers | C, x86 assembly, QEMU |
| [Quant Trading Simulator](https://github.com/hackingsage/Quant-Trading-Simulator) | Price-time-priority matching engine, synthetic market data, Black-Scholes market maker | C++, Node.js, React |
| [mfa-gate](https://github.com/hackingsage/mfa-gate) | Login service with password + TOTP 2FA (RFC 6238), standard library only | Go |
| [Enclave](https://github.com/hackingsage/Agentic-AI-TEE) | AI agent platform where inference and tools run inside a Trusted Execution Environment | Python, Next.js |
| [Async Rust services](https://github.com/hackingsage/mini-rust-projects) | Production-style backend services: job queue, async workers | Rust, Axum, Tokio |
| [Deep Research Agent](https://github.com/hackingsage/Deep-Research-Agent) | Multi-step research agent with persistent vector memory | Python, LangGraph, Qdrant |
| [CareerFlow AI](https://github.com/hackingsage/CV-JOB-TRACKER) | Job-application platform: Go API, Python analysis service, React UI | Go, Python, PostgreSQL |
| [Flagsmith Lens](https://github.com/hackingsage/flagsmith-lens) | VS Code extension to view and flip Flagsmith feature flags in place | TypeScript |

<details>
<summary>More: allocators, ML from scratch, tooling</summary>

- [Dynamic Memory Allocation](https://github.com/hackingsage/Dynamic_Memory_Allocation): `malloc`/`free` implemented on raw system calls (C)
- [Neural Network library](https://github.com/hackingsage/Neural-Network-lib): backprop and optimizers from scratch (NumPy)
- [Schrödinger PINN](https://github.com/hackingsage/Schrodinger-PINN): physics-informed neural network for the Schrödinger equation
- [AI Code Reviewer](https://github.com/hackingsage/AI-Code-Reviewer): static analysis first, LLM suggestions second (VS Code)
- [CSES](https://github.com/hackingsage/CSES): solutions to the CSES problem set (C++)

</details>

---

### Toolbox

**Languages:** Rust · C · C++ · Go · Python · TypeScript · x86 assembly
**Systems:** SIMD (AVX2/VNNI) · Vulkan compute · memory allocators · OS internals · concurrency
**Backend & infra:** HTTP/SSE · PostgreSQL · Docker · GitHub Actions
**ML:** transformer inference · quantization · LLM agents · RAG · PyTorch
