# Arul Tripathi

**Systems engineer.** I build software from first principles (inference engines, operating systems,
backend services) and I measure what I build.

[📖 Inference From Scratch (book)](https://hackingsage.github.io/inference-engine/) ·
[LinkedIn](https://linkedin.com/in/arul-tripathi) ·
Codeforces 1700+

---

### ⭐ Flagship: [Inference From Scratch](https://github.com/hackingsage/inference-engine)

An LLM inference stack built from zero, plus a [35-chapter book](https://hackingsage.github.io/inference-engine/) that teaches every line of it.
**Rust** engine · **Go** OpenAI-compatible gateway · **Python** agent · **Vulkan** GPU backend

- **3× faster decode on a laptop CPU**: hand-written AVX2 / AVX-VNNI int8 kernels for GGUF Q8_0, Q4_K and Q6_K (bit-identical to llama.cpp's reference), measured against the memory roofline.
- **Continuous batching over a paged KV cache** with vLLM-style prefix sharing: median time-to-first-token at 8 concurrent users went from 11.5 s to 3.0 s.
- **Whole forward pass on an Intel Arc iGPU** in Vulkan compute shaders; logits match an exact CPU reference to ~5e-6.
- **Constrained JSON decoding**, native tool calling, an eval suite, MCP client and load tester, all tested in CI on Linux and Windows.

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
