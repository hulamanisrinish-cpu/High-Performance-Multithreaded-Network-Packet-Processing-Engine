# Contributing

Thanks for taking an interest in PacketEngine. This document describes how to propose changes and what a reviewable change looks like in this repository.

## Getting set up

```bash
git clone https://github.com/hulamanisrinish-cpu/High-Performance-Multithreaded-Network-Packet-Processing-Engine.git
cd High-Performance-Multithreaded-Network-Packet-Processing-Engine

# Linux / WSL / macOS (POSIX sockets are required)
sudo apt-get install -y build-essential cmake git ninja-build python3 python3-pip
pip3 install -r requirements.txt

cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON
cmake --build build -j
ctest --test-dir build --output-on-failure
```

The engine targets POSIX. Windows contributors should build inside WSL.

## Before opening a pull request

1. **Build and test.** `cmake --build build -j && ctest --test-dir build --output-on-failure` must pass.
2. **Run the sanitizers** for anything touching concurrency, ownership or the hot path:
   ```bash
   cmake -S . -B build-asan -DCMAKE_BUILD_TYPE=Debug -DENABLE_ASAN=ON -DBUILD_TESTS=ON
   cmake --build build-asan -j && ctest --test-dir build-asan --output-on-failure

   cmake -S . -B build-tsan -DCMAKE_BUILD_TYPE=Debug -DENABLE_TSAN=ON -DBUILD_TESTS=ON
   cmake --build build-tsan -j && ctest --test-dir build-tsan --output-on-failure
   ```
3. **Add a test** for new behaviour. The suite uses GoogleTest (v1.14.0, fetched by `tests/CMakeLists.txt`) and `gtest_discover_tests`, so a new `TEST(...)` case is picked up automatically.
4. **Performance claims need numbers.** If a change affects throughput or latency, include the before/after measurement, the command used and the hardware it ran on. Do not describe a change as faster without a measurement.

## Style

- C++17, no compiler extensions (`CMAKE_CXX_EXTENSIONS OFF`).
- The build enables `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wsign-conversion` and related warnings; keep the build warning-free.
- Match the existing structure: one header per subsystem in `include/`, implementation in `src/`, namespace `packet_engine`.
- Keep the telemetry path allocation-free and lock-free where it already is; justify any new lock on the packet hot path.
- Comments explain *why*, not what the next line does.

## Commit messages

Use an imperative summary line, then a short body describing the reason for the change:

```
Add bounded retry to TCP framing parser

Partial frames larger than the stream buffer were discarded on read.
The parser now keeps them buffered and retries on the next read.
```

## Reporting issues

Include:

- commit or version,
- OS, compiler and CMake versions,
- the exact commands run,
- relevant log output (`--log-level DEBUG`),
- for performance reports: CPU model, worker count, queue size, payload size and offered rate.

## Scope and licence

By contributing you agree that your contribution is licensed under the repository's [MIT Licence](LICENSE). Contributions must not remove or alter the upstream copyright notice, and must not introduce credentials, machine-specific absolute paths or generated build artifacts.

Behaviour changes to the wire format must update `docs/ARCHITECTURE.md` and the framing tests in the same change.
