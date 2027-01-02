<p align="center">
  <img src="./about-banner.gif" alt="Adeyemo Favour — I build LLM agents and the Python backends behind them, then test whether they behave." width="100%" />
</p>

<p align="center">
  <a href="https://adeyemo-favour.netlify.app/">Portfolio</a> ·
  <a href="https://linkedin.com/in/adeyemo-favour-6b7641275">LinkedIn</a> ·
  <a href="https://x.com/bear_stack_dev">X</a> ·
  <a href="mailto:adeyemokunle248@gmail.com">Email</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/merged_PRs-21-22C55E?style=flat-square" alt="21 merged PRs" />
  <img src="https://img.shields.io/badge/upstream_projects-14-0D1117?style=flat-square" alt="14 upstream projects" />
</p>

<p align="center">
  <img src="./conquest-oliver.gif" width="360" alt="Conquest Oliver animation" />
</p>

---

## Open source

21 merged pull requests across 14 projects.

### Systems, correctness and testing

| Project | What I did | PRs |
|---|---|---|
| [**kividb**](https://github.com/kividbio/kividb) <br> Redis/Valkey alternative in Rust | Cut memory use for BullMQ-style workloads. Lazy allocation saved 51.2 MB across 200k jobs, and a chunk-slab allocator saved another 11.2 MB across 200k hashes. Added regression tests and a permanent memory benchmark. | [#1002](https://github.com/kividbio/kividb/pull/1002) · [#1007](https://github.com/kividbio/kividb/pull/1007) · [#1067](https://github.com/kividbio/kividb/pull/1067) |
| [**WebAssembly spec**](https://github.com/WebAssembly/spec) <br> The official WebAssembly specification | Wrote a sanity-check suite that tests the spec's numeric conversion rules across every Wasm version (1.0, 2.0, 3.0, latest): 768 cases, plus a CI step. The maintainer asked for the all-versions coverage and approved it. A follow-up fixed test-runner failure handling and restored a skipped test file. | [#2358](https://github.com/WebAssembly/spec/pull/2358) · [#2365](https://github.com/WebAssembly/spec/pull/2365) |
| [**smite**](https://github.com/lnfuzz/smite) <br> Snapshot fuzzer for Lightning Network nodes | Built coverage-guided truncation so the fuzzer can shrink test programs while keeping coverage; the maintainer validated it on LDK fuzzing. Later fixed the channel-announcement generator, which emitted node keys in an order targets reject early. | [#317](https://github.com/lnfuzz/smite/pull/317) · [#326](https://github.com/lnfuzz/smite/pull/326) |
| [**next_gen_prototype**](https://github.com/open-rmf/next_gen_prototype) <br> Open-RMF's next-generation robot planning prototype (Rust, ROS 2) | Merged duplicated planning and execution registry code into one shared Rust crate, with shared plan reconstruction and active-plan lookup. Planning and execution stay separate registries. Registry tests pass in CI. | [#115](https://github.com/open-rmf/next_gen_prototype/pull/115) |
| [**visdom**](https://github.com/fossasia/visdom) <br> FOSSASIA's ML experiment visualization tool | Fixed silent integer overflow in `quiver()` when custom grids are combined with integer displacements. Added overflow-safe arithmetic for signed, unsigned and mixed integer inputs, plus regression tests for boundaries, cancellation and masks. | [#2173](https://github.com/fossasia/visdom/pull/2173) |

### AI and agents

| Project | What I did | PRs |
|---|---|---|
| [**ianvs**](https://github.com/kubeedge/ianvs) <br> KubeEdge's AI benchmarking framework | Got the broken LLM-agent benchmark running again (dataset loading, a small dataset, reproducible CPU/GPU setup). Then restored the LLM compression benchmark end to end: quantized-model loading, throughput, latency and memory reporting, verified on three models. Built on fixtures from an earlier contributor's PR, credited as co-author. | [#1015](https://github.com/kubeedge/ianvs/pull/1015) · [#1036](https://github.com/kubeedge/ianvs/pull/1036) |
| [**langroid**](https://github.com/langroid/langroid) <br> Multi-agent LLM framework | Added a FastEmbed sparse-embedding backend for Qdrant, scoped down at the maintainer's request. | [#1257](https://github.com/langroid/langroid/pull/1257) |
| [**code-graph-rag**](https://github.com/vitali87/code-graph-rag) <br> RAG over codebases using knowledge graphs | Fixed an orchestrator prompt that hard-coded "Memgraph" no matter which backend was in use. Documented the capture setting MCP flow tools need. | [#1849](https://github.com/vitali87/code-graph-rag/pull/1849) · [#2983](https://github.com/vitali87/code-graph-rag/pull/2983) |
| [**SkillBot**](https://github.com/AOSSIE-Org/SkillBot) <br> Discord assistant that answers developer questions | Fixed conversation context so the LLM sees the most recent thread messages instead of the oldest. Added offline regression tests. | [#75](https://github.com/AOSSIE-Org/SkillBot/pull/75) |
| [**transcription_engine**](https://github.com/genesis-kb/transcription_engine) <br> Audio and video transcription for Bitcoin content | Stopped malformed model output from being saved as a completed transcript. Bad output now triggers the existing retries, and exhausted retries skip the database write. Added regression tests. | [#81](https://github.com/genesis-kb/transcription_engine/pull/81) |

### Docs and developer tooling

| Project | What I did | PRs |
|---|---|---|
| [**webkit-container-sdk**](https://github.com/Igalia/webkit-container-sdk) <br> Igalia's WebKit development containers | Fixed the container updater recreating containers with an unpublished image version instead of the one it had actually pulled. It now aborts on failure instead of reporting success. | [#296](https://github.com/Igalia/webkit-container-sdk/pull/296) |
| [**krux**](https://github.com/selfcustody/krux) <br> Bitcoin signing-device firmware | Rewrote the installer guide for v0.0.24: offline flashing, microSD updates, fresh screenshots. | [#970](https://github.com/selfcustody/krux/pull/970) |
| [**meshery**](https://github.com/meshery/meshery) <br> Cloud native manager | Documented importing Kustomize packages. Added an architecture page on Meshery's NATS-based events and notifications. | [#22317](https://github.com/meshery/meshery/pull/22317) · [#22439](https://github.com/meshery/meshery/pull/22439) |
| [**pytorch-forecasting**](https://github.com/sktime/pytorch-forecasting) <br> Time series forecasting | Switched the recommended developer setup from conda to uv/venv. | [#2365](https://github.com/sktime/pytorch-forecasting/pull/2365) |

---

## Featured projects

| Project | What it is | Result |
|---|---|---|
| [**constraint-drift-eval**](https://github.com/BLVCK-MAMBA-6/constraint-drift-eval) | Tests whether an LLM agent still obeys filesystem restrictions when tasks are delegated or framed as urgent. Built on Inspect AI. | Pilot of 144 episodes: 13.2% included forbidden requests, and the simulated gate recorded zero breaches. |
| [**issr-foa-pipeline**](https://github.com/BLVCK-MAMBA-6/issr-foa-pipeline) | Turns Grants.gov and NSF funding notices into clean JSON/CSV with evidence-backed topic tags. No LLM, runs locally. | 121 tests, CI on Ubuntu and Windows, offline benchmark. |
| [**sandboxed-tool-executor**](https://github.com/BLVCK-MAMBA-6/sandboxed-tool-executor) | Runs untrusted AI-generated code in an isolated runtime: cgroup limits, network air-gap, hard timeouts. | 7 layers of runtime isolation. |
| [**mini-fleet**](https://github.com/BLVCK-MAMBA-6/mini-fleet) | ROS 2 multi-robot fleet simulation: 3 independent robots, intelligent dispatch, cooperative waypoint scheduling, collision-aware traffic coordination, and live web dashboard. | Successfully coordinated 3 robots executing concurrent deliveries with automatic yielding and shared corridor scheduling. |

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

*Open to mentorship and internship programs.*

<p align="center">
  <img src="https://count.getloli.com/@:BLVCK-MAMBA-6?theme=rule34" alt="Anime girls counter" />
</p>
