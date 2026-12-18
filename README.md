<div align="center">

# Israel Araújo

**AI & Full-Stack Software Engineer**

Production agent systems, eval harnesses, formal verification, and cloud infrastructure.

[Portfolio](https://portfolio.israeldeveloper.com.br) · [Resume (PDF)](https://github.com/IsraelAraujo70/curriculum) · [X (@calop1337)](https://x.com/calop1337) · [LinkedIn](https://www.linkedin.com/in/araisr/) · [Email](mailto:israelaraujodeoliveira@gmail.com)

</div>

## About

I'm an AI and full-stack software engineer with 3+ years of experience building production agent systems, LLM evaluation harnesses, event-driven cloud platforms, and developer infrastructure with **TypeScript, Node.js, Python, Rust, and AWS**.

My work sits where applied AI meets systems engineering: gVisor-sandboxed autonomous agents with credential-free token brokers, bounded LLM assistants backed by deterministic policy tables and live evals, Rust formal verification tooling, and high-throughput serverless platforms.

## Core stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,nodejs,bun,python,rust,aws,nextjs,postgres,terraform,docker&perline=10" alt="TypeScript, Node.js, Bun, Python, Rust, AWS, Next.js, PostgreSQL, Terraform, and Docker" />
</p>

**TypeScript · Node.js · Bun · Python · Rust · AWS · Claude Agent SDK · MCP · Terraform · Packer · Docker/gVisor · PostgreSQL · Redis · TLA+**

## Production experience

- **Moneria** — Built a headless Slack/Linear engineering agent (**Claude Agent SDK**, per-task **gVisor sandboxes**, credential-free host + token broker) and risk-tiered CI with automated AI code review and exploratory AI QA; replaced GitHub-hosted runners with ephemeral **AWS EC2 Spot** runners + weekly Packer AMIs (**68–84%** projected cost cut, queue wait `105s -> 1.9s`); migrated monorepo to **Bun/oxlint/tsgo** (`33m -> 7m` CI) and **10 TLA+ models** onto Rust `everystate` (`6.2x` faster than Java TLC).
- **ComicConnect / InsiderXL** — Built InsiderXL end-to-end as sole engineer (172k LOC TS monorepo, 163 Terraform resources, 15 DynamoDB tables, 7 Lambdas, 367 test suites), redesigned its AI assistant (**Jev**) with deterministic policy tables + zero-PII boundaries (**62.2% → 100%** live OpenRouter evals), and drove **30x+** auction latency gains & **-54%** Lambda compute under 1,000-participant load tests.
- **GarantiaBR** — Assumed technical leadership in 4 months; built a multi-tenant Python/AWS SaaS platform, a 10+ provider integration engine, and an LLM-assisted document extraction pipeline with schema validation and human-review fallbacks.

## Selected AI & systems projects

### [Hail](https://github.com/IsraelAraujo70/hail)

Native macOS voice-driven agentic web browser built in Rust/Metal/WKWebView (44k LOC, 386 tests, 24 releases) with local VAD, pluggable STT/LLM tool-calling (OpenRouter, Gemini Live, Claude Code, local GGUF), complex form dictation, isolated personas, and Keychain/Bitwarden 2FA.

`Rust` `Metal` `WKWebView` `Voice AI` `Tool Calling`

### [Anabasis](https://github.com/IsraelAraujo70/anabasis)

Declarative, language-agnostic black-box verification, model-guided concurrency fuzzing (`explore` with auto-shrinking), and in-process TLA+ trace conformance harness in safe Rust (`v2.2.1`, `#![forbid(unsafe_code)]`, zero-JVM `anabasis-everystate`, npm + GitHub Action). Includes a built-in HTTP chaos proxy & virtual clock, formal mutation scoring (`mutant-suite`), SHA-256 Proof-Carrying PR Bundles (`pr-proof`), dual-track offline HTML/MD replays, and a native 12-tool MCP server + repo-aware agent `setup`.

`Rust` `TLA+` `Fuzzing` `Chaos Testing` `MCP` `Formal Verification`

### [computer-use-linux (Fork)](https://github.com/IsraelAraujo70/computer-use-linux)

104 commits extending upstream with a native macOS background backend (`CGEventPostToPid` + AX accessibility tree, zero focus stealing) and a pre-registered 22-task agent benchmark lifting Hard pass rates **69% → 100%** (`2.29x`) and **75% → 100%** (`2.03x`), with ablation proving accessibility-tree grounding.

`Rust` `MCP` `macOS AX` `Agent Benchmarks`

### [Reason](https://reason.israeldeveloper.com.br) · [Source](https://github.com/IsraelAraujo70/notion-clone)

Collaborative block workspace where AI writes share the exact LWW operation log, authorization, sync, and undo path as human edits, with SSE approval previews, pgvector search, and an authenticated MCP server.

`Rust` `Axum` `Next.js` `TypeScript` `PostgreSQL` `pgvector` `MCP`

### [Loupe](https://loupe.israeldeveloper.com.br) · [Source](https://github.com/IsraelAraujo70/loupe)

Zero-backend native macOS/Linux desktop client built in Rust + GPUI uniting multi-org GitHub PR diffs, Actions job graphs/logs, Linear boards, and one-click AI agent review handoff.

`Rust` `GPUI` `GitHub` `Linear`

## Merged open source

- [`longbridge/gpui-kit#4121`](https://github.com/longbridge/gpui-kit/pull/4121) (Rust) — Expose diff source line text as accessibility value
- [`anomalyco/opencode#11971`](https://github.com/anomalyco/opencode/pull/11971) (TypeScript) — Native Wayland toggle on Linux desktop app
- [`NoeFabris/opencode-antigravity-auth#194`](https://github.com/NoeFabris/opencode-antigravity-auth/pull/194) (TypeScript) — Treat 'Resource has been exhausted' as temporary capacity error

## Contact

[Resume (PDF)](https://github.com/IsraelAraujo70/curriculum) · [Portfolio](https://portfolio.israeldeveloper.com.br) · [X (@calop1337)](https://x.com/calop1337) · [LinkedIn](https://www.linkedin.com/in/araisr/) · [Email](mailto:israelaraujodeoliveira@gmail.com)
