<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg"><img src="assets/banner-light.svg" alt="Moustafa Nasr. Systems engineer, firmware to low-latency C++. Electrical and Computer Engineering and Computer Science, Rutgers University, May 2027." width="100%"></picture>

I work from microcontroller firmware up to low-latency C++, and I keep the evidence next to the code. Four pieces of it:

<p>
<a href="https://github.com/div0rce/quant-systems-lab"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/storage-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/storage-light.svg"><img src="assets/storage-light.svg" alt="Dot plot from quant-systems-lab: median nanoseconds per command for four order-book storage layouts on five workloads. The contiguous layout is fastest on four of five, from 31.4 to 71.2 ns. The pooled allocator is slowest on all five." width="400" align="top"></picture></a>
<a href="https://github.com/div0rce/quiver"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/quiver-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/quiver-light.svg"><img src="assets/quiver-light.svg" alt="Range chart from quiver: speedup over compiler-autovectorized code on Apple M2. Bit-unpack 6.9 to 11.0x, select 5.0 to 7.4x, float sum and min 4.0 to 7.9x, narrow compare 1.1 to 2.9x, filter 1.6 to 1.8x, checked arithmetic 1.4 to 1.7x. One group is marked as a tie or a compiler win." width="400" align="top"></picture></a>
</p>

<p>
<a href="https://github.com/div0rce/esp32-firmware-platform"><img src="assets/esp32-scope.png" alt="Oscilloscope screen capture: periodic pulses on two channels at 50 ms per division, from the ESP32 firmware's trace pins." width="400" align="top"></a>
<a href="https://github.com/div0rce/afterclass"><img src="assets/afterclass-quad.png" alt="Screenshot of Quad, a shared pixel canvas with a color palette and a cooldown timer." width="400" align="top"></a>
</p>

<sub>Top: benchmark data committed in quant-systems-lab and quiver, redrawn. Bottom: a Rigol capture of the ESP32 firmware on a XIAO ESP32S3, and Quad from Afterclass on a local stack. Conditions and limits are in each README.</sub>

### Repos

- **[quant-systems-lab](https://github.com/div0rce/quant-systems-lab)**, C++20 and OCaml. Matching engine, binary TCP gateway and UDP feed whose log replays to byte-identical state. An independent OCaml engine has to agree with it on 64 seeded command streams in CI.
- **[quiver](https://github.com/div0rce/quiver)**, C++23. Columnar analytics kernels for AVX2, AVX-512 and NEON with run-time CPU dispatch and no dependencies. Benchmarked against the compiler's own autovectorizer, with the losses published. AVX-512 is tested under emulation, never timed.
- **[esp32-firmware-platform](https://github.com/div0rce/esp32-firmware-platform)**, C, ESP-IDF, FreeRTOS, Rust. ESP32-S3 sensor-node firmware with two backends on shared portable C modules. All hardware sits behind an 11-function HAL generated from YAML, so 53 unit tests run on the host against a fake.
- **[afterclass](https://github.com/div0rce/afterclass)**, TypeScript. Multi-tenant campus games: Next.js client, REST and WebSocket API, Redis fan-out, and an event-sourced store behind about 1,400 test cases.
- **[sentinel](https://github.com/div0rce/sentinel)**, Python. Document Q&A and field extraction that cites a retrieved passage or refuses, over an append-only audit log. Synthetic data only, and no accuracy number yet.
- **[cherry](https://github.com/div0rce/cherry)**, TypeScript. Card-recommendation engine and points ledger, kept deterministic across 900+ commits by 106 guardrail checks on every pull request.

### Now

- Shipping [Afterclass](https://github.com/div0rce/afterclass), the most recently active repo here.
- Building [UCompute](https://ucompute.org), an open-source, local-first AI inference project. Pre-release.
- Graduating from Rutgers in May 2027 and looking for a new-grad role from June 2027: embedded, systems, low-latency C++ or AI infrastructure.

The longer version, with the flame graph, the fault matrix and what each project does not do, is at **[div0rce.github.io](https://div0rce.github.io)**. I'm also on [LinkedIn](https://www.linkedin.com/in/mn801).
