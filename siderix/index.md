---
title: Siderix
permalink: /siderix
layout: default
nav_order: 6
---

# Siderix
{: .no_toc }

---
## Table of Contents
{: .no_toc .text-delta }
1. TOC
{:toc}
---

## Software-to-Hardware Compilation

[Siderix](https://siderix.io) is a deterministic software-to-hardware compilation and co-verification framework that compiles standard software (such as Rust, C, C++, or Python—whether existing code or written with coding agents) directly into timing-closed, synthesizable Verilog RTL for FPGAs and ASICs without hand-written RTL.

![Siderix software-to-hardware workflow](/images/siderix/siderix-workflow.svg)

### How Siderix Compares with AI-Generated RTL and Traditional HLS

| Aspect | AI-Generated RTL | Traditional HLS | Siderix |
| :--- | :--- | :--- | :--- |
| **What you write** | A prompt; an LLM writes the Verilog | C/C++ in a synthesizable subset, plus pragmas | Ordinary software in Rust, C, C++, or Python |
| **How RTL is produced** | Probabilistic; varies from run to run | Deterministic compiler | Deterministic compiler |
| **Verification** | Generated RTL must be manually reviewed and verified | C/RTL co-simulation | Multi-level co-verification against the source program |
| **Dynamic memory & recursion** | Depends on what the model writes | Unsupported or heavily restricted | Supported by the hardware runtime |
| **Performance tuning** | Re-prompt and re-verify | Expert pragmas and directives | Set target and objectives; no code changes |

Visit [siderix.io](https://siderix.io) for more details on the compiler and demonstrations.

---

## SORU: Open-Source 5G O-RU on RFSoC

[SORU](https://github.com/siderix/soru) (*Siderix O-RU*) is an open-source **5G Open RAN (O-RAN) Split 7.2x Category-A Radio Unit** implemented on a single AMD Zynq UltraScale+ Gen-3 RFSoC board (**ZCU208**, **ZCU216**, or **RealDigital RFSoC 4x2**) and compiled end-to-end from standard Rust with [Siderix](https://siderix.io)—with zero hand-written RTL.

<p align="center">
  <img src="/images/siderix/soru_demo.jpg" alt="SORU over-the-air 5G demonstration setup on AMD ZCU208 RFSoC serving a commercial 5G smartphone" style="max-width: 100%; border-radius: 6px;">
  <br>
  <em>Over-the-air 5G standalone (SA) testbed: <strong>SORU</strong> on AMD ZCU208 RFSoC (CLK104 + XM655 + custom dual-chain sub-6 GHz RF frontends + n48 BPFs) connected over 25 GbE Open Fronthaul to an NVIDIA Jetson AGX Orin running unmodified OCUDU O-CU/O-DU and Open5GS, serving a commercial 5G smartphone.</em>
</p>

<p align="center">
  <a href="https://wqz.me/soru-video" target="_blank" rel="noopener noreferrer">
    <img src="/images/siderix/soru_youtube_light.png" alt="Watch the SORU demo video on YouTube" style="max-width: 100%; border-radius: 6px;">
  </a>
</p>

### Architecture Overview

Real-time Open Fronthaul C/U-plane termination (`ST0/ST1/ST3`), BRAM grant pacing, dynamic/static BFP9/BFP14/UNC16 IQ codecs, unified 4096-pt OFDM/PRACH transforms (122.88 MSPS, shared UL + PRACH backend), 3-set selectable channel FIR bank (`20/40/100 MHz`), and timed RF playout/capture execute inside the 108-module Siderix-compiled FPGA core (`rtl/core/`, 163,640 lines, identical across all three boards). Embedded Linux on the ARM PS handles the `ofh-ru` 25 GbE netdev/PHC kernel driver, NETCONF/YANG M-plane (`sysrepo`/`netopeer2`), telemetry, and ITU-T G.8275.1 IEEE 1588v2 PTP synchronization.

<p align="center">
  <img src="/images/siderix/soru_architecture.png" alt="SORU hardware and software architecture overview" style="max-width: 100%; border-radius: 6px;">
  <br>
  <em><strong>SORU architecture:</strong> Siderix-compiled FPGA core (<code>rtl/core/</code>) on the PL paired with embedded Linux M-plane and PTP synchronization on the PS.</em>
</p>

### Multi-Board Live Over-the-Air Setups

All three Gen-3 RFSoC boards run the exact same `rtl/core/` and have been demonstrated over the air serving a commercial 5G smartphone:

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 1rem; margin: 1rem 0;">
  <div style="text-align: center;">
    <img src="/images/siderix/demo_zcu216.jpg" alt="SORU on AMD ZCU216" style="width: 100%; border-radius: 6px;"><br>
    <strong>AMD ZCU216</strong> (<code>XCZU49DR</code>)<br>
    <small>Two-way live Zoom video call (ClockMatrix PTP)</small>
  </div>
  <div style="text-align: center;">
    <img src="/images/siderix/demo_rfsoc4x2_cm.jpg" alt="SORU on RFSoC 4x2 with ClockMatrix" style="width: 100%; border-radius: 6px;"><br>
    <strong>RFSoC 4x2 + ClockMatrix</strong> (<code>XCZU48DR</code>)<br>
    <small>External <code>8A34001-EVK</code> via PMOD1</small>
  </div>
  <div style="text-align: center;">
    <img src="/images/siderix/demo_rfsoc4x2_gpsdo.jpg" alt="SORU on RFSoC 4x2 with GPSDO" style="width: 100%; border-radius: 6px;"><br>
    <strong>RFSoC 4x2 + GPSDO</strong> (<code>XCZU48DR</code>)<br>
    <small>10 MHz + 1PPS GPSDO PTP server (<code>clockClass 6</code>)</small>
  </div>
</div>

### Conformance & Over-the-Air Highlights

Measured on AMD ZCU208 (Band `n48`/`n78`, 3550–3700 MHz, 30 kHz SCS, `7D1S2U` 5 ms TDD):

| Benchmark | Result | Condition |
| :--- | :--- | :--- |
| **O-RAN WG4 Conformance** | **39 / 39** applicable non-FDD entries PASS | LitePoint IQFR1-RU, 20 / 40 / 100 MHz (28/28 M-plane) |
| **DL 1024-QAM EVM (100 MHz)** | **1.00%** bare · **1.07–1.13%** RFE | Nominal `-12.2 dBFS` (3GPP limit 2.5%) |
| **UL Sensitivity Gain (RFE)** | **+13 to +15 dB** across 1024-QAM / 256-QAM / QPSK | Custom dual-chain sub-6 GHz RFE |
| **DL `T2a_min_up` Floor** | **73.5 μs** verified (100 μs advertised) | 100 MHz, 1500 B MTU multi-fragment reception |
| **UL / PRACH `Ta3` Mean** | **112.9–123.8 μs** UL · **111.8 μs** PRACH | Window 50–450 μs (>324 μs headroom) |
| **S-Plane PTP Lock** | **1.66 ns** RMS (4 ns peak) · **30 s** holdover | G.8275.1 LLS-C1, 42-min wander: +0.13 ppb |
| **Peak OTA Downlink** | **670.7 Mb/s** TCP · **687.3 Mb/s** UDP | 100 MHz 2T2R LOS, commercial 5G smartphone |
| **Peak OTA Uplink** | **106.2 Mb/s** TCP · **108.2 Mb/s** UDP | 100 MHz 1-layer UE ceiling (2.5× NLOS gain w/ 2T2R MRC) |
| **Core RTT / 4K Video** | **14.8–20.3 ms** mean RTT · **0 dropped frames** | 4K 60 fps streaming across 16,256 rendered frames |

### FPGA Utilization & Post-Route Timing (Vivado 2025.2)

Post-route signoff closes timing across the `245.76 MHz` radio, `390.625 MHz` 25GbE, and `100 MHz` PS clock domains with **zero failing endpoints, zero DRC errors, and zero unsafe CDCs**:

| Resource / Metric | O-RU Core (`rtl/core/`) | ZCU208 (Full) | ZCU216 (Full) | RFSoC 4x2 (Full) |
| :--- | :---: | :---: | :---: | :---: |
| **CLB LUTs** | **144,101** (33.9%) | **202,679** (47.7%) | **207,475** (48.8%) | **207,262** (48.7%) |
| **CLB Registers (FF)** | **179,832** (21.1%) | **267,377** (31.4%) | **270,977** (31.9%) | **270,898** (31.9%) |
| **BRAM (36 Kb eq.)** | **300.0** (27.8%) | **500.5** (46.3%) | **491.0** (45.5%) | **491.0** (45.5%) |
| **UltraRAM (URAM)** | **36** (45.0%) | **36** (45.0%) | **36** (45.0%) | **36** (45.0%) |
| **DSP48E2** | **184** (4.3%) | **705** (16.5%) | **710** (16.6%) | **710** (16.6%) |
| **WNS / WHS / WPWS** | — | `0.000` / `+0.004` / `+0.069 ns` | `+0.002` / `+0.007` / `+0.069 ns` | `+0.002` / `+0.006` / `+0.069 ns` |

### Sub-6 GHz RF Frontend PCB

For over-the-air testing, SORU pairs each RFSoC DAC/ADC channel with an open-source wideband (**0.05–6 GHz**) TDD RF frontend PCB developed under the NSF PAWR [Houdini SDR](https://houdini-sdr.org) platform (`4-layer RO4350B`, `45 × 72.7 mm`, Mini-Circuits `PHA-1H+` TX amp, `PSA2-6+` RX LNA, and `HMC536LP2E` SPDT T/R switch with fail-safe-to-RX control driven directly by FPGA GPIO).

<p align="center">
  <img src="/images/siderix/sub6_rfe_pcb.jpg" alt="Custom sub-6 GHz TDD RF frontend PCB (Ver. B)" style="max-width: 360px; width: 100%; border-radius: 6px;">
  <br>
  <em>Sub-6 GHz TDD RF frontend PCB (Ver. B) — open-source Altium/Gerber files at <a href="https://github.com/Houdini-sdr/pcb_sub6RFE_txrxboard">Houdini-sdr/pcb_sub6RFE_txrxboard</a>.</em>
</p>

### Prebuilt Board Packages & Resources

- **GitHub Repository:** [github.com/siderix/soru](https://github.com/siderix/soru)
- **Prebuilt Board Archives:** [GitHub Releases](https://github.com/siderix/soru/releases/latest) (ZCU208, ZCU216, RFSoC 4x2)
- **Paper:** W. Zhao and X. Zhang, *SORU: An Open-Source 5G O-RU Compiled with Siderix*, [arXiv:2612.09502](https://arxiv.org/abs/2612.09502) ([PDF](https://siderix.github.io/soru/soru-paper.pdf))
- **Demo Video:** [YouTube](https://wqz.me/soru-video)
- **Siderix Compiler:** [siderix.io](https://siderix.io)
