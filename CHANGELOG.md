# Changelog

All notable changes to this repository are recorded here.
The project follows [Semantic Versioning](https://semver.org/).

## [Unreleased] — Repository migration and presentation pass

Presentation, documentation and repository-hygiene changes only. The analytical and
networking implementation (`include/`, `src/`, `tools/`, `tests/`, `scripts/`, `web/`)
was preserved as inherited.

### Added

- `README.md` rewritten: project overview, problem statement, objectives, capabilities,
  technology stack, architecture, dashboard gallery, traffic model, processing
  methodology, analysis workflow, statistical methods, key findings, installation,
  execution, testing, structure, dependencies, limitations, future work, credits, licence.
- `docs/architecture.mmd` — editable Mermaid architecture source.
- `docs/architecture.png` — rendered architecture diagram.
- `screenshots/dashboard-overview.png`, `dashboard-kpis.png`,
  `dashboard-analysis.png`, `dashboard-details.png` — captured from a locally built
  instance of the engine running under live UDP traffic.
- `CONTRIBUTING.md`, `CHANGELOG.md`, `requirements.txt`.
- Attribution section distinguishing inherited implementation from migration work.
- `.cache/` added to `.gitignore` (Clangd index directory).

### Changed

- CI installs Python dependencies from `requirements.txt` instead of ad-hoc packages.
- Repository topics and description updated for discoverability (GitHub settings).

### Removed

- `src/web_dashboard_server.cpp`: hardcoded absolute path to the original author's local
  checkout in the dashboard HTML search list.
- `.cache/clangd/` (editor index artifacts).
- Stray `test_metrics.json` metrics snapshot at the repository root.

### Verified

- Linux build (CMake, C++17) of `packet_engine` and `packet_generator` succeeded.
- Engine executed with the embedded dashboard; `/api/health` and `/api/metrics` served
  live values under generated UDP load, and dashboard captures were taken from that run.

## [1.0.0] — Initial release

- Multithreaded UDP and framed-TCP packet ingestion over POSIX sockets.
- Bounded MPMC queue with backpressure and drop accounting.
- Worker thread pool with validation, 5-tuple/QoS classification and CRC32 processing.
- Cache-line-padded atomic telemetry with p50/p95/p99 latency percentiles.
- Embedded HTTP telemetry dashboard and JSON metrics export.
- 21 GoogleTest unit and integration cases; ASan/TSan CMake options.
- Automated benchmark suite (Experiments A–E), Markdown report and Matplotlib plots.
- Docker multi-stage build, docker-compose, GitHub Actions CI.
