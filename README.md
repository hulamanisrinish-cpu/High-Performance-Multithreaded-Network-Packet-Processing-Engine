<div align="center">

# PacketEngine

### High-Performance Multithreaded Network Packet Processing Engine

**A Modern C++17 data plane: bounded backpressure, a worker-thread pool, cache-line-padded telemetry and a live browser dashboard — plus an automated Python benchmark suite.**

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://en.cppreference.com/w/cpp/17)
[![CMake](https://img.shields.io/badge/CMake-3.14%2B-064F8C?logo=cmake&logoColor=white)](https://cmake.org/)
[![GoogleTest](https://img.shields.io/badge/GoogleTest-21%20test%20cases-4285F4?logo=google&logoColor=white)](tests/)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20POSIX-lightgrey)](#limitations)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/hulamanisrinish-cpu/High-Performance-Multithreaded-Network-Packet-Processing-Engine/actions/workflows/ci.yml/badge.svg)](https://github.com/hulamanisrinish-cpu/High-Performance-Multithreaded-Network-Packet-Processing-Engine/actions/workflows/ci.yml)

<img src="screenshots/dashboard-overview.png" alt="Live telemetry dashboard served by the engine at http://localhost:8080" width="100%">

*The embedded telemetry dashboard, captured from the engine running locally under live UDP traffic.*

</div>

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Capabilities](#capabilities)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Dashboard](#dashboard)
- [Traffic Model and Input Data](#traffic-model-and-input-data)
- [Processing Methodology](#processing-methodology)
- [Performance Analysis Workflow](#performance-analysis-workflow)
- [Statistical Methods](#statistical-methods)
- [Key Findings](#key-findings)
- [Installation](#installation)
- [Execution](#execution)
- [Testing](#testing)
- [Repository Structure](#repository-structure)
- [Dependencies](#dependencies)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)
- [Credits and Attribution](#credits-and-attribution)
- [Licence](#licence)

---

## Overview

PacketEngine is a self-contained C++17 network data-plane that models what an edge router, a deep-packet-inspection probe or a market-data feed handler does with traffic arriving faster than a single thread can process it:

1. **Ingest** packets from a POSIX socket — either non-blocking UDP datagrams or framed TCP streams.
2. **Absorb bursts** through a bounded multi-producer / multi-consumer queue that applies explicit backpressure instead of growing memory without limit.
3. **Fan out** the work to a fixed pool of worker threads that validate, classify and checksum every frame.
4. **Measure** throughput, queue dwell time, per-worker distribution and p50/p95/p99 tail latency from cache-line-padded atomic counters.
5. **Expose** that state over HTTP, so a browser dashboard shows the engine's behaviour while it runs.

Everything needed to reproduce the behaviour is in this repository: the engine, a traffic generator, 21 GoogleTest cases, an automated benchmark runner and the plotting scripts that turn its CSV output into charts.

> **Repository migration note.** The engine implementation, tests, documentation set and benchmark report in this repository were originally authored by **Dhruv** and published under the MIT Licence. This repository is a migration of that work into a portfolio presentation — README, architecture diagram, dashboard screenshots, repository configuration and licence/attribution audit. The analytical code was preserved rather than rewritten. See [Credits and Attribution](#credits-and-attribution).

---

## Problem Statement

A naive packet processor is written as a loop that reads a socket and processes each packet inline. That design fails in three predictable ways under load:

| Failure mode | What happens | How this project addresses it |
| :--- | :--- | :--- |
| **Head-of-line blocking** | Reception stalls while the previous packet is still being processed, so the kernel receive buffer overflows and silently discards traffic. | Reception and processing are decoupled by a bounded queue: receiver threads only enqueue. |
| **Unbounded memory growth** | Queuing without a capacity limit converts a traffic burst into an out-of-memory condition, and latency grows without bound. | The queue is bounded; overflow is counted as a drop, which is observable rather than invisible. |
| **Thread-per-packet cost** | Thread creation and context switching dominate the cost of the work itself at high packet rates. | A fixed `WorkerThreadPool` is started once and reused, keeping data in cache. |
| **Unmeasurable behaviour** | Without latency distribution and drop counters, no statement about tail behaviour can be made. | Atomic counters, a bounded latency reservoir and a live dashboard make the tail visible. |

The project exists to make those trade-offs concrete and measurable — with instrumentation honest enough to show the cost of each choice.

---

## Objectives

- Implement a packet ingestion path over UDP and TCP with explicit framing, without third-party networking libraries.
- Demonstrate bounded-queue backpressure and report drops rather than hiding them.
- Use a fixed worker pool with cache-conscious data transfer (move semantics, not copies).
- Keep the telemetry path off the critical section: cache-line-padded atomics, no locks on the hot path.
- Provide tail-latency statistics (p50/p95/p99), not just averages.
- Make the running system observable in a browser with a dependency-free dashboard.
- Provide repeatable benchmarks across worker count, queue capacity, payload size, offered rate and transport.
- Verify the concurrency code with unit tests and sanitizer builds in CI.

---

## Capabilities

**Ingestion**
- Non-blocking UDP datagram receiver with tunable `SO_RCVBUF`, `SO_REUSEADDR` and `SO_REUSEPORT`.
- TCP stream receiver implementing a 36-byte binary wire header with a synchronisation magic, so message boundaries survive stream fragmentation.
- Shared abstract `PacketReceiver` interface so both transports feed the same pipeline.

**Concurrency**
- `ThreadSafeQueue<T>`: bounded MPMC ring queue guarded by `std::mutex` plus two condition variables with predicate loops (spurious-wakeup safe), and a `shutdown()` that wakes blocked consumers.
- `WorkerThreadPool`: N consumers started once; exceptions are isolated inside the worker boundary.
- Move semantics for payload transfer — a queue push/pop is a pointer swap, not a deep copy.

**Processing**
- `PacketValidator`: length bounds, non-zero ports, protocol and checksum checks.
- `PacketClassifier`: 5-tuple and QoS evaluation into `DATA`, `HIGH_PRIORITY`, `CONTROL`, `ACK` categories.
- `PacketProcessor`: deterministic CRC32 / payload-hash workload with measured compute time.

**Observability**
- `MetricsCollector`: `alignas(64)` atomic counters with `std::memory_order_relaxed` to avoid false sharing between worker threads.
- Bounded latency reservoir (default 100,000 samples) used for p50/p95/p99, with average, min and max.
- Per-worker packet distribution, queue occupancy and average queue dwell time.
- JSON metrics snapshot (`--metrics-output`) and a periodic console summary.

**Dashboard and automation**
- Embedded HTTP server on port 8080 serving a zero-dependency HTML/Canvas dashboard (`web/index.html`) and a JSON endpoint (`/api/metrics`).
- `scripts/run_benchmark.py` drives five experiment families end to end and writes CSV/JSON.
- `scripts/analyze_results.py` renders a Markdown report; `scripts/plot_results.py` produces Matplotlib charts.
- Multi-stage `Dockerfile`, `docker-compose.yml` and a GitHub Actions matrix (GCC + Clang, Release + Debug, ASan + TSan).

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| Language | C++17 (`std::thread`, `std::atomic`, `std::condition_variable`, `std::optional`, move semantics) |
| Networking | POSIX sockets (`sys/socket.h`, `poll`, `recvfrom`, framing over `recv`) |
| Build system | CMake 3.14+, Ninja or Make |
| Tests | GoogleTest v1.14.0 via CMake `FetchContent`, CTest runner |
| Sanitizers | AddressSanitizer, ThreadSanitizer, UndefinedBehaviorSanitizer (CMake options) |
| Telemetry UI | Vanilla HTML, CSS and Canvas 2D — no front-end framework or CDN dependency |
| Analysis | Python 3 standard library (`csv`, `json`, `subprocess`, `argparse`) + Matplotlib for plots |
| Packaging | Multi-stage Dockerfile, docker-compose |
| CI | GitHub Actions: compiler matrix, sanitizer jobs, benchmark smoke test |

---

## Architecture

<img src="docs/architecture.png" alt="Architecture: traffic generator to receivers, bounded queue, worker pool, metrics collector, dashboard and Python analysis" width="100%">

<details>
<summary>Editable Mermaid source — <a href="docs/architecture.mmd">docs/architecture.mmd</a></summary>

```mermaid
flowchart TB

  subgraph SRC["Traffic source"]
    GEN["packet_generator (CLI)<br/>UDP datagrams / framed TCP<br/>rate, size, burst options"]
  end

  subgraph ING["Ingestion layer (POSIX sockets)"]
    UDP["UDPReceiver<br/>non-blocking recvfrom, SO_RCVBUF"]
    TCP["TCPReceiver<br/>36-byte wire header framing"]
  end

  Q["ThreadSafeQueue&lt;Packet&gt;<br/>bounded MPMC queue<br/>backpressure + drop counter"]

  subgraph POOL["WorkerThreadPool (N consumer threads)"]
    direction LR
    VAL["PacketValidator<br/>length, ports, checksum"]
    CLS["PacketClassifier<br/>5-tuple / QoS category"]
    PROC["PacketProcessor<br/>CRC32 + payload hash"]
    VAL --> CLS --> PROC
  end

  MET["MetricsCollector<br/>cache-line padded atomics<br/>reservoir latency percentiles"]

  subgraph OUT["Observability outputs"]
    LOG["Logger<br/>console telemetry"]
    JSON["JSON metrics snapshot<br/>--metrics-output"]
    WEB["WebDashboardServer<br/>HTTP :8080 + web/index.html"]
  end

  subgraph AUT["Python automation"]
    RUN["scripts/run_benchmark.py"]
    ANA["scripts/analyze_results.py"]
    PLOT["scripts/plot_results.py"]
    RUN --> ANA --> PLOT
  end

  GEN -->|"UDP / TCP loopback"| UDP
  GEN -->|"UDP / TCP loopback"| TCP
  UDP --> Q
  TCP --> Q
  Q -->|"dequeue (move)"| POOL
  POOL --> MET
  MET --> LOG
  MET --> JSON
  MET --> WEB
  RUN -.->|"spawns"| GEN
  RUN -.->|"reads"| JSON
```
</details>

Data flow in one line:

```
packet_generator → [UDPReceiver | TCPReceiver] → ThreadSafeQueue<Packet>
                → WorkerThreadPool → PacketValidator → PacketClassifier
                → PacketProcessor → MetricsCollector → [console | JSON | :8080 dashboard]
```

Each box in that chain maps to a concrete translation unit under `src/` with a matching header under `include/` — see [Repository Structure](#repository-structure).

---

## Dashboard

The dashboard is served by the engine itself (`WebDashboardServer`, default `http://localhost:8080`) and polls `/api/metrics` twice per second. Screenshots below were taken from a running instance in this repository under live UDP traffic.

**Dashboard overview** — throughput, bandwidth, processed totals, drop rate, live chart, latency percentiles, worker distribution and queue occupancy on one screen.

<img src="screenshots/dashboard-overview.png" alt="Dashboard overview" width="100%">

**KPI row** — ingestion throughput, wire bandwidth, total processed with valid/corrupt split, and dropped-packet count with drop rate.

<img src="screenshots/dashboard-kpis.png" alt="KPI cards" width="100%">

**Analytical visualisation** — 30-second rolling throughput chart plus average, p50, p95 and p99 latency meters.

<img src="screenshots/dashboard-analysis.png" alt="Throughput chart and latency percentiles" width="88%">

**Drill-down** — per-worker packet distribution, bounded-queue occupancy with backpressure colouring, average queue dwell and compute time, and the QoS category split.

<img src="screenshots/dashboard-details.png" alt="Worker distribution, queue meter and QoS breakdown" width="88%">

> Values shown are from a single run on the capture machine (WSL2 Ubuntu, 4 workers) and will differ on your hardware.

---

## Traffic Model and Input Data

This project does **not** consume an external dataset. Input is synthetic traffic generated on demand:

- `packet_generator` emits either UDP datagrams or framed TCP streams to a target address and port.
- Options: `--count`, `--size` (payload bytes), `--rate` (packets/second, `0` = as fast as possible), `--duration`, `--threads`, `--burst` / `--burst-size`.
- Every frame carries the project's own 36-byte wire header (magic `0x504B5445`, 64-bit packet id, timestamps, 5-tuple, 16-bit payload length) followed by a synthetic payload.
- Payload bytes are generated from a seeded `std::mt19937_64`, so a run is reproducible for a fixed seed.

Because the generator runs on loopback in the same machine, results describe this data plane's software cost, not wire speed of a physical NIC.

---

## Processing Methodology

For every frame, the pipeline performs the same deterministic steps:

1. **Receive** — `recvfrom` (UDP) or buffered `recv` with incremental framing (TCP). The 36-byte header is parsed; incomplete fragments stay in the stream buffer.
2. **Enqueue** — the packet is moved into the bounded queue. If the queue is full, the receiver records a **drop** and continues; it never blocks waiting for capacity.
3. **Validate** — length bounds, non-zero source/destination ports, protocol sanity and checksum verification.
4. **Classify** — 5-tuple and priority flags map the frame to `DATA`, `HIGH_PRIORITY`, `CONTROL` or `ACK`.
5. **Process** — CRC32 plus a bitwise payload hash over the frame body; compute time is measured per packet.
6. **Record** — atomic counters, queue-dwell and compute-time accumulators, per-worker counters and a latency sample.
7. **Export** — periodic console summary, optional JSON snapshot, and the dashboard's `/api/metrics` payload.

Queue dwell time is the interval between enqueue and dequeue; it is the metric that reveals queue build-up before packets are actually dropped.

---

## Performance Analysis Workflow

There is **no SQL database and no Jupyter/Pandas analysis** in this repository. The analytical layer is a Python benchmark suite that drives the compiled engine and reduces its JSON output:

```
results/benchmark_results.csv  →  results/BENCHMARK_REPORT.md  →  results/plots/*.png
        (run_benchmark.py)          (analyze_results.py)           (plot_results.py)
```

| Experiment | Sweep | What it measures |
| :--- | :--- | :--- |
| **A — Worker scaling** | 1, 2, 4, 8 worker threads | Throughput, speed-up and latency percentiles per concurrency level |
| **B — Queue capacity** | 100, 1,000, 10,000 slots | Drop count, drop rate and p95 latency under backpressure |
| **C — Payload size** | 64, 128, 512, 1,024, 4,096 bytes | Packet rate vs bandwidth trade-off |
| **D — Offered rate** | 1k, 5k, 10k, 50k pps | Achieved rate and tail latency under controlled arrival |
| **E — Transport** | UDP vs framed TCP | Ingestion cost of datagram vs stream framing |

`scripts/run_benchmark.py --quick` runs the same suite with a lower packet count for CI smoke checks.

---

## Statistical Methods

- **Tail latencies (p50/p95/p99)** — computed over a bounded reservoir of latency samples (default capacity 100,000). Because the reservoir is capped, percentiles describe the sampled population rather than every packet ever processed; on long runs it is an approximation, which is called out in [Limitations](#limitations).
- **Average / min / max latency** — maintained from exact atomic sums and atomic min/max updates, so they are not sample-dependent.
- **Throughput** — `total_processed / elapsed_seconds`; **bandwidth** — `total_bytes_received × 8 / elapsed / 10⁶` Mbps.
- **Speed-up** — `throughput(N workers) / throughput(1 worker)`, compared against linear ideal scaling in the plots.
- **Drop rate** — `dropped / (received + dropped)`.
- **Queue dwell** — mean of the per-packet enqueue→dequeue interval.

Aggregation is done in `analyze_results.py` / `plot_results.py` with plain CSV parsing; no statistical inference (confidence intervals, hypothesis tests) is performed.

---

## Key Findings

Two independent sources of evidence are reported separately, because they come from different machines.

### 1. Inherited benchmark report (`results/BENCHMARK_REPORT.md`)

Produced by the automated suite on the original author's machine. Reproduced here without modification:

- **Worker scaling:** throughput rose from **15,910 pps** (1 worker) to **31,566 pps** (8 workers) — a **1.98×** speed-up, i.e. sub-linear scaling.
- **Latency fell** as concurrency rose: average latency dropped from **230,569 µs** at 1 worker to **71,104 µs** at 8 workers in that run.
- **Queue capacity mattered:** at 100 slots, **73.31%** of packets were dropped; at 10,000 slots, **48.70%** — the offered load exceeded capacity in both cases.
- **Payload size trade-off:** small frames reached the highest packet rate (**45,826 pps** at 64 B), while 4,096 B frames reached the highest bandwidth (**265.49 Mbps**) at a much lower rate (**8,102 pps**).
- **Transport gap:** the same run recorded **22,807 pps** on UDP and **0 pps** on framed TCP — the TCP path produced no processed packets in that automated experiment, so those numbers are not evidence of TCP performance.

### 2. Verification run in this repository (capture machine)

The engine was built and executed to capture the screenshots above: 4 workers, 10,000-slot queue, 512-byte payloads, 20,000 pps offered over UDP on loopback (WSL2 Ubuntu on Windows).

- Sustained **≈19.4k packets/sec** and **≈85.7 Mbps** — close to the offered rate, i.e. the pipeline kept up at this load.
- **p50 ≈ 1.57 ms**, **p99 ≈ 18.4 ms**, **0 drops** at steady state on a clean start.
- Per-worker counts were evenly distributed (≈25% each across 4 workers).
- At a higher offered rate (30,000 pps, 4 generator threads) the queue saturated at 98% occupancy and drops appeared — the backpressure path behaves as designed.

Absolute numbers depend on CPU class, kernel, loopback stack and whether the machine is virtualised; treat them as relative signals, not product specifications.

---

## Installation

### Prerequisites

- Linux or another POSIX environment (the socket layer uses `unistd.h`, `sys/socket.h`, `poll`). On Windows, build inside WSL — this is how the current Linux build was verified.
- CMake ≥ 3.14 and a C++17 compiler (GCC 9+, Clang 10+).
- Git (GoogleTest is fetched at configure time by `FetchContent`).
- Python 3 and Matplotlib only for the benchmark/plot scripts.

```bash
# Debian / Ubuntu
sudo apt-get update
sudo apt-get install -y build-essential cmake git ninja-build python3 python3-pip
pip3 install -r requirements.txt
```

### Build

```bash
git clone https://github.com/hulamanisrinish-cpu/High-Performance-Multithreaded-Network-Packet-Processing-Engine.git
cd High-Performance-Multithreaded-Network-Packet-Processing-Engine

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=ON
cmake --build build -j
```

Artifacts: `build/packet_engine` (server) and `build/packet_generator` (traffic generator).

### Docker

```bash
docker build -t packet_engine .
docker compose up
```

---

## Execution

### 1. Start the engine

```bash
./build/packet_engine --protocol udp --ip 0.0.0.0 --port 9000 \
  --workers 4 --queue-size 10000 --web-port 8080 --log-level INFO
```

The dashboard is at **http://localhost:8080**; the JSON feed is at `/api/metrics`, with `/api/health` for liveness.

Key flags:

| Flag | Purpose |
| :--- | :--- |
| `--protocol <udp\|tcp\|both>` | Transport to ingest (default `udp`) |
| `--workers <n>` | Worker threads in the pool (default 4) |
| `--queue-size <n>` | Bounded queue capacity (default 10,000) |
| `--web-port <n>` / `--no-web` | Dashboard port, or disable the HTTP server |
| `--compute-iters <n>` | Per-packet compute iterations (default 50) |
| `--duration <s>` | Run for a fixed time (`0` = until interrupted) |
| `--metrics-output <path>` | Write a JSON snapshot on shutdown |
| `--config <path>` | Load `config/config.json` style configuration |
| `--log-level <DEBUG\|INFO\|WARN\|ERROR>` | Console verbosity |

### 2. Generate traffic

```bash
# 100,000 UDP packets of 512 B at 25,000 pps
./build/packet_generator --protocol udp --ip 127.0.0.1 --port 9000 \
  --count 100000 --rate 25000 --size 512

# Sustained 20,000 pps for 5 minutes from 2 threads
./build/packet_generator --protocol udp --ip 127.0.0.1 --port 9000 \
  --duration 300 --rate 20000 --threads 2 --size 512
```

### 3. Run the benchmark suite

```bash
python3 scripts/run_benchmark.py            # full suite (several minutes)
python3 scripts/run_benchmark.py --quick    # CI smoke run
python3 scripts/analyze_results.py          # writes results/BENCHMARK_REPORT.md
python3 scripts/plot_results.py             # writes results/plots/*.png
```

### 4. Configuration file

`config/config.json` mirrors the CLI defaults (`server`, `processing`, `logging` blocks) and is loaded with `--config config/config.json`.

---

## Testing

```bash
ctest --test-dir build --output-on-failure
```

The suite contains **21 GoogleTest cases** in 8 files:

| Suite | Cases | Focus |
| :--- | :--- | :--- |
| `PacketTest` | 4 | Creation, IP conversion, serialisation round-trip, corrupted-frame rejection |
| `ThreadSafeQueueTest` | 4 | Basic ops, bounded `try_push`, 100k-item MPMC integrity, shutdown wake-up |
| `PacketValidatorTest` | 5 | Valid frame, ports, protocol, payload bounds, checksum bit-flip |
| `PacketClassifierTest` | 1 | QoS / control / ACK classification rules |
| `PacketProcessorTest` | 2 | Hash and latency measurement, invalid-packet status |
| `MetricsCollectorTest` | 3 | Counters, concurrent updates, JSON field integrity |
| `WorkerThreadPoolTest` | 1 | Full drain without loss |
| `IntegrationTest` | 1 | End-to-end UDP loopback ingestion |

Sanitizer builds:

```bash
cmake -S . -B build-asan -DCMAKE_BUILD_TYPE=Debug -DENABLE_ASAN=ON -DBUILD_TESTS=ON
cmake --build build-asan -j && ctest --test-dir build-asan --output-on-failure

cmake -S . -B build-tsan -DCMAKE_BUILD_TYPE=Debug -DENABLE_TSAN=ON -DBUILD_TESTS=ON
cmake --build build-tsan -j && ctest --test-dir build-tsan --output-on-failure
```

CI (`.github/workflows/ci.yml`) runs the suite on GCC and Clang in Release and Debug, plus dedicated ASan and TSan jobs and a benchmark smoke test.

---

## Repository Structure

```
.
├── CMakeLists.txt                  # Build: core library, server, generator, sanitizer options
├── Dockerfile                      # Multi-stage Ubuntu builder → runtime image
├── docker-compose.yml              # Container orchestration (UDP/TCP 9000, dashboard 9002)
├── requirements.txt                # Python dependency for plotting scripts
├── config/config.json              # Runtime configuration template
├── include/                        # Public headers (one per subsystem)
│   ├── packet.hpp                  # Wire header + packet model
│   ├── thread_safe_queue.hpp       # Bounded MPMC queue template
│   ├── socket_utils.hpp            # RAII socket handle + socket option helpers
│   ├── packet_receiver.hpp         # Abstract receiver interface
│   ├── udp_receiver.hpp            # UDP datagram receiver
│   ├── tcp_receiver.hpp            # Framed TCP stream receiver
│   ├── worker_thread_pool.hpp      # Consumer thread pool
│   ├── packet_validator.hpp        # Validation rules
│   ├── packet_classifier.hpp       # 5-tuple / QoS classification
│   ├── packet_processor.hpp        # CRC32 + payload hash workload
│   ├── metrics_collector.hpp       # Padded atomics, reservoir percentiles
│   ├── logger.hpp                  # Thread-safe logging
│   └── web_dashboard_server.hpp    # Embedded HTTP telemetry server
├── src/                            # Implementation of every header above + main.cpp
├── tools/packet_generator.cpp      # Multi-threaded traffic generator CLI
├── tests/                          # 21 GoogleTest cases + CTest integration
├── scripts/
│   ├── run_benchmark.py            # Experiments A–E driver
│   ├── analyze_results.py          # Markdown report generator
│   └── plot_results.py             # Matplotlib charts
├── docs/
│   ├── ARCHITECTURE.md             # Subsystem design deep dive
│   ├── DESIGN_DECISIONS.md         # Concurrency rationale and trade-offs
│   ├── BENCHMARKS.md               # Benchmark methodology
│   ├── TESTING.md                  # Test inventory and sanitizer workflow
│   ├── DEBUGGING.md                # GDB / ASan / TSan / Valgrind workflows
│   ├── INTERVIEW_QA.md             # Systems-engineering Q&A
│   ├── architecture.mmd            # Editable Mermaid source
│   └── architecture.png            # Rendered architecture diagram
├── screenshots/                    # Dashboard captures from a running instance
├── results/
│   ├── BENCHMARK_REPORT.md         # Inherited benchmark results (attributed)
│   └── plots/                      # Generated charts (git-ignored)
└── web/index.html                  # Dashboard UI (vanilla HTML/CSS/Canvas)
```

---

## Dependencies

| Dependency | Version | Needed for |
| :--- | :--- | :--- |
| C++17 compiler | GCC 9+ / Clang 10+ | Engine, generator, tests |
| CMake | ≥ 3.14 | Configure and build |
| Git | any | GoogleTest fetch via `FetchContent` |
| GoogleTest | v1.14.0 (pinned in `tests/CMakeLists.txt`) | Unit and integration tests |
| Python | 3.8+ | Benchmark runner, analysis, plotting |
| Matplotlib | ≥ 3.7 (`requirements.txt`) | Chart generation |
| Docker | optional | Container build/run |

No package manager, vendored library or network dependency is required at runtime for the engine itself.

---

## Limitations

- **POSIX only.** The socket layer targets Linux/POSIX; there is no Windows socket backend, so Windows users must build under WSL.
- **Synthetic traffic, loopback only.** The generator runs on the same host. Results reflect software cost, not NIC or switch behaviour, and no capture of real production traffic is involved.
- **Custom wire format.** The 36-byte header is the project's own framing; this is not a raw IPv4/TCP stack parser and does not implement IP fragmentation, TCP retransmission or congestion control.
- **Sampled percentiles.** Tail latencies come from a bounded reservoir (100k samples), so on long runs p50/p95/p99 are approximations; average/min/max remain exact.
- **TCP path unverified in the benchmark report.** Experiment E recorded 0 pps for framed TCP, so no performance claim for TCP is made here. The receiver exists and is unit-tested at the framing level.
- **Sub-linear scaling.** The inherited report shows 1.98× speed-up from 1→8 workers; the queue mutex and the logger/metrics path are the likely bottlenecks, not the workers themselves.
- **Dashboard is polling, not streaming.** `/api/metrics` is fetched every 500 ms; the chart keeps a 40-point client-side window.
- **Single-process telemetry.** Metrics live in memory; there is no Prometheus endpoint, persistent time-series store or multi-instance aggregation.

---

## Future Enhancements

- Kernel-bypass ingestion (AF_XDP / DPDK) for line-rate experiments, with the existing pipeline kept as the baseline.
- Lock-free ring buffer to replace the mutex-guarded queue, benchmarked against the current implementation.
- Prometheus/OpenTelemetry exporter alongside the JSON endpoint, plus a WebSocket push instead of polling.
- Exact streaming percentiles (t-digest or HDR histogram) to remove the reservoir-sampling caveat.
- Batched dequeue and NUMA-aware worker pinning.
- Repair and re-benchmark the framed-TCP path so Experiment E reports a real comparison.
- ARM64 CI and a reproducible container-based benchmark harness for comparable numbers across machines.

---

## Credits and Attribution

**Original implementation:** the engine (`include/`, `src/`, `tools/`), the test suite (`tests/`), the technical documentation in `docs/`, the benchmark scripts (`scripts/`), the dashboard UI (`web/index.html`), the benchmark report and the MIT licence text were authored by **Dhruv** and are used here under the terms of the MIT Licence. The copyright notice in [`LICENSE`](LICENSE) is retained unmodified, as the licence requires.

**Migration and presentation work in this repository:**

- README rewritten for portfolio presentation (structure, badges, tables, honest scope and limitations).
- Architecture diagram authored as Mermaid source and rendered to `docs/architecture.png`.
- Dashboard screenshots captured from a locally built and running instance of the engine.
- Repository configuration: `.gitignore` hygiene, `requirements.txt`, `CONTRIBUTING.md`, `CHANGELOG.md`, CI install path.
- Cleanup: removed the original author's absolute local filesystem path from the dashboard server's HTML search list, and removed generated/local artifacts (Clangd cache, stray metrics JSON, build tree).
- Verification: Linux build and live run performed to confirm the migrated code executes as documented.

No authorship of the inherited implementation is claimed, and no upstream contributor or copyright notice has been removed.

---

## Licence

Distributed under the **MIT Licence**. See [`LICENSE`](LICENSE) for the full text and the retained copyright notice.

MIT permits redistribution and modification provided the copyright notice and permission notice are included in all copies or substantial portions of the software. This repository keeps the original notice intact and documents the inherited and added work above.
