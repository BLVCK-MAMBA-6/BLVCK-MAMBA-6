<p align="center">
  <img src="./risograph-poster.svg" alt="Adeyemo Favour — I build LLM agents and the Python backends behind them, then test whether they behave." width="100%" />
</p>

<p align="center">
  <a href="https://adeyemo-favour.netlify.app/">Portfolio</a> ·
  <a href="https://linkedin.com/in/adeyemo-favour-6b7641275">LinkedIn</a> ·
  <a href="https://x.com/bear_stack_dev">X</a> ·
  <a href="mailto:adeyemokunle248@gmail.com">Email</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/merged_PRs-12-22C55E?style=flat-square" alt="12 merged PRs" />
  <img src="https://img.shields.io/badge/upstream_projects-9-0D1117?style=flat-square" alt="9 upstream projects" />
</p>

<p align="center">
  <img src="./conquest-oliver.gif" width="360" alt="Conquest Oliver animation" />
</p>

---

## Open source

12 merged pull requests across 9 projects.

### Systems, performance and testing

| Project | What I did | PRs |
|---|---|---|
| [**kividb**](https://github.com/kividbio/kividb) <br> Redis/Valkey alternative in Rust | Cut memory use for BullMQ-style workloads. Lazy allocation saved 51.2 MB across 200k jobs, and a chunk-slab allocator saved another 11.2 MB across 200k hashes. Added regression tests and a permanent memory benchmark. | [#1002](https://github.com/kividbio/kividb/pull/1002) · [#1007](https://github.com/kividbio/kividb/pull/1007) · [#1067](https://github.com/kividbio/kividb/pull/1067) |
| [**WebAssembly spec**](https://github.com/WebAssembly/spec) <br> The official WebAssembly specification | Wrote a sanity-check suite that tests the spec's numeric conversion rules across every Wasm version (1.0, 2.0, 3.0, latest): 768 cases, plus a CI step. The maintainer asked for the all-versions coverage and approved it. | [#2358](https://github.com/WebAssembly/spec/pull/2358) |
| [**smite**](https://github.com/lnfuzz/smite) <br> Snapshot fuzzer for Lightning Network nodes | Built coverage-guided truncation so the fuzzer can shrink test programs while keeping coverage. The maintainer validated it on LDK fuzzing. | [#317](https://github.com/lnfuzz/smite/pull/317) |

### AI and agents

| Project | What I did | PRs |
|---|---|---|
| [**ianvs**](https://github.com/kubeedge/ianvs) <br> KubeEdge's AI benchmarking framework | Got the broken LLM-agent benchmark running again: fixed dataset loading, added a small dataset, and documented a reproducible CPU/GPU setup. | [#1015](https://github.com/kubeedge/ianvs/pull/1015) |
| [**langroid**](https://github.com/langroid/langroid) <br> Multi-agent LLM framework | Added a FastEmbed sparse-embedding backend for Qdrant, scoped down at the maintainer's request. | [#1257](https://github.com/langroid/langroid/pull/1257) |
| [**code-graph-rag**](https://github.com/vitali87/code-graph-rag) <br> RAG over codebases using knowledge graphs | Fixed an orchestrator prompt that hard-coded "Memgraph" no matter which backend was in use. Documented the capture setting MCP flow tools need. | [#1849](https://github.com/vitali87/code-graph-rag/pull/1849) · [#2983](https://github.com/vitali87/code-graph-rag/pull/2983) |

### Docs and developer experience

| Project | What I did | PRs |
|---|---|---|
| [**krux**](https://github.com/selfcustody/krux) <br> Bitcoin signing-device firmware | Rewrote the installer guide for v0.0.24: offline flashing, microSD updates, fresh screenshots. | [#970](https://github.com/selfcustody/krux/pull/970) |
| [**meshery**](https://github.com/meshery/meshery) <br> Cloud native manager | Documented importing Kustomize packages. | [#22317](https://github.com/meshery/meshery/pull/22317) |
| [**pytorch-forecasting**](https://github.com/sktime/pytorch-forecasting) <br> Time series forecasting | Switched the recommended developer setup from conda to uv/venv. | [#2365](https://github.com/sktime/pytorch-forecasting/pull/2365) |

---

## Featured projects

| Project | What it is | Result |
|---|---|---|
| [**constraint-drift-eval**](https://github.com/jotman/constraint-drift-eval) | Tests whether an LLM agent still obeys filesystem restrictions when tasks are delegated or framed as urgent. Built on Inspect AI. | Pilot of 144 episodes: 13.2% included forbidden requests, and the simulated gate recorded zero breaches. |
| [**issr-foa-pipeline**](https://github.com/jotman/issr-foa-pipeline) | Turns Grants.gov and NSF funding notices into clean JSON/CSV with evidence-backed topic tags. No LLM, runs locally. | 121 tests, CI on Ubuntu and Windows, offline benchmark. |
| [**sandboxed-tool-executor**](https://github.com/jotman/sandboxed-tool-executor) | Runs untrusted AI-generated code in an isolated runtime: cgroup limits, network air-gap, hard timeouts. | 7 layers of runtime isolation. |
| [**tiny-inference-server**](https://github.com/jotman/tiny-inference-server) | LLM serving from scratch: KV caching, batching, speculative decoding, FastAPI. | ~3x faster generation with KV caching. |

---

## Now

- **Technical Lead, AISOC**: workshops, community initiatives, knowledge transfer
- **B.Sc. Computer Science, University of Ibadan**: graduating 2027
- Open-source contributor (see above)

## Before

- **AI Engineer, Gesture AI**: computer vision and edge-model optimization (nail segmentation)
- **AI Engineer, Octave**: LLM agents and FastAPI services

## Stack

**Python** · **PyTorch** · **FastAPI** · **LangChain / LangGraph** · **MCP** · **Rust (learning in public)** · **PostgreSQL / Supabase** · **Docker / Kubernetes**

---

*Open to mentorship and internship programs in 2027.*

<p align="center">
  <img src="https://count.getloli.com/@:BLVCK-MAMBA-6?theme=rule34" alt="Anime girls counter" />
</p>
