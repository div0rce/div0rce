# Moustafa Nasr

Systems engineer, firmware to low-latency C++. I publish the measurements and tests behind the numbers.

I'm a senior in the Rutgers Honors College finishing a dual B.S. in Electrical & Computer Engineering and Computer Science (May 2027). I build systems software at different layers of the stack, and I care most about being able to show that it works: a benchmark with its conditions, a second implementation to test against, and the results that did not go my way.

## Projects

| Project | What it is | Evidence |
|---|---|---|
| [Quant Systems Lab](https://github.com/div0rce/quant-systems-lab) | Deterministic C++20 exchange simulator: matching engine, binary TCP gateway, UDP market-data feed, and a log whose replay rebuilds byte-identical state. | 90.6 ns per order-book operation (in-process benchmark, Apple M2, GCC 16). Checked on every pull request against an independent OCaml engine across 64 seeds. |
| [Quiver](https://github.com/div0rce/quiver) | Dependency-free C++23 SIMD kernels for columnar analytics, with runtime dispatch across scalar, AVX2, AVX-512 and NEON. | 5.0 to 7.4x on bitmap selection over compiler-autovectorized code (Apple M2, NEON). Results with 5% or more variation are thrown out. |
| [ESP32 Firmware Platform](https://github.com/div0rce/esp32-firmware-platform) | ESP-IDF firmware for an ESP32-S3 sensor node with two execution backends, FreeRTOS tasks or a cooperative loop, built on shared sensor, fault and telemetry modules behind a HAL generated from a YAML schema. | 53 host unit tests run without a board, using a fake HAL. An 11-path fault-injection matrix maps each fault to its evidence. |
| [Sentinel](https://github.com/div0rce/sentinel) | Document question answering and field extraction (FastAPI, Postgres + pgvector) that cites a retrieved passage or refuses, with an append-only audit log. | Backend tests run in CI against a live Postgres + pgvector container. Synthetic data only. |
| [Afterclass](https://github.com/div0rce/afterclass) | Multi-tenant campus games platform: Next.js client, Fastify REST and WebSocket API, Postgres event store, Redis. | About 1,400 test cases, including browser tests against the production Docker images. |
| [Cherry](https://github.com/div0rce/cherry) | Card-recommendation engine and points ledger in Next.js, TypeScript and Postgres. | 106 guardrail checks run on every pull request. |

## How I work

- **Numbers come with their conditions.** Machine, compiler, baseline, and what the benchmark leaves out.
- **I test against something independent.** A second engine in another language, a fake HAL, a differential fuzzer.
- **Negative results stay in the repo.** Where hand-written SIMD lost to the compiler, Quiver uses the compiler's code and says so.
- **Limits are stated up front.** These are personal projects, and each README says what it does not do.

## Looking for

New-grad roles starting June 2027 in embedded software, systems, low-latency C++, or AI infrastructure. Based in New Jersey.

## Contact

- LinkedIn: [linkedin.com/in/mn801](https://www.linkedin.com/in/mn801)
- Site: [div0rce.github.io](https://div0rce.github.io)
