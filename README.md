# 12AC-5DC · 12 V AC to 5 V DC Power Supply

**English** · [简体中文](README.zh-CN.md)

[Schematic](#schematic) · [PCB](#four-layer-pcb) · [Test setup](#test-setup) · [Waveforms](#oscilloscope-waveforms) · [Simulation](#simulation) · [Results](#test-results) · [STM32 firmware](#stm32-firmware)

## Overview

- **Power stage** — A full-wave diode bridge and a π filter feed a non-isolated synchronous buck converter with an LC output filter.
- **Input and output** — With the AC source set to **12 V RMS at 50 Hz**, the prototype delivers approximately **5 V DC at 1 A** into the nominal **5 Ω** load.
- **Ripple** — Low-frequency output ripple is about **270 mV peak to peak**, with a dominant 100 Hz component.
- **Gate drive** — The half-bridge operates **open loop at a fixed duty cycle**.
  - An STM32F103C8T6 generates complementary 50 kHz PWM signals with approximately 200 ns of programmed dead time.
  - A UCC21520A drives both MOSFETs. A bootstrap circuit powers the high-side channel.
  - A B0509S-1WR3 provides an isolated 9 V supply for the gate driver.

### Design targets and prototype results

| Parameter | Model or target | Prototype | Basis |
|:---|:---|:---|:---|
| DC bus voltage | 14.166 V (simulated) | 15.609 V | Mean bus voltage |
| Output voltage | 5 V ±1% | **5.273 V** (+5.45%) | Mean voltage across the load |
| Output current | 1 A | **1.055 A** (est.) | Mean voltage and nominal resistance |
| Output power | 5 W | **5.56 W** (est.) | RMS voltage and nominal resistance |
| Inductor current ripple | 294 mApp (calculated) | ≈ 341 mApp | Current slope in the short capture |
| Total output ripple | ≤ 50 mVpp | 269.5 mVpp (low-frequency component only) | 100 rectifier cycles, aligned and averaged |

## Schematic

[View the full schematic (PDF)](PCB/SCH_Schematic1_2026-12-01.pdf)

The assembled board uses **11 Ω** gate resistors at R8 and R12. Each gate resistor has a parallel branch consisting of a **2 Ω** resistor and a diode in series (R9 with D4, R13 with D8). **C2 and C17 are unpopulated.**

![Schematic of the bridge rectifier, synchronous buck converter, gate driver and auxiliary supply](assets/readme/schematic.png)

## Four-layer PCB

The AC input, rectifier and bus filter are on the left. The half-bridge and gate driver occupy the center, with the output filter and load terminals on the right. The header along the bottom edge carries the control signals and the 5 V auxiliary supply.

| L1 · Top | L2 · Inner layer 1 |
|:---:|:---:|
| ![L1 component placement and top-layer routing](PCB/PCBFIG/L1.png) | ![L2 copper pours and return paths](PCB/PCBFIG/L2.png) |
| **L3 · Inner layer 2** | **L4 · Bottom** |
| ![L3 power and signal routing](PCB/PCBFIG/L3.png) | ![L4 bottom-layer routing](PCB/PCBFIG/L4.png) |

## Test setup

| Assembled PCB | Test connections | Complete test bench |
|:---:|:---:|:---:|
| ![Assembled power supply board](PCB/PCBFIG/pcb.jpg) | ![External inductor, power resistors and probes](PCB/PCBFIG/test_platform.jpg) | ![Power board, STM32, differential probes and current clamp](PCB/PCBFIG/test_platform_FULL.jpg) |

## Oscilloscope waveforms

For both captures, the source was set to **12 V RMS at 50 Hz** with a **5 Ω load** connected to the output. All three voltage channels use 50× differential probes.

| Channel | Signal | Probe location or current direction |
|---|---|---|
| **CH1 · Blue** | Switch-node voltage `v_SW` (V) | SW, the junction of Q1’s source and Q2’s drain, relative to `VBUS−` |
| **CH2 · Red** | Output inductor current `i_L` (A) | Clamp on the `L_OUT` branch. Positive current flows from SW through the inductor toward the output. |
| **CH3 · Green** | Buck input voltage `v_BUS` (V) | Across `PAI_C` at the output of the π filter, `VBUS+` relative to `VBUS−` |
| **CH4 · Orange** | Load voltage `v_OUT` (V) | Across `LOAD`, `VOUT+` relative to `VOUT−` |

The CH2 current clamp has a sensitivity of 0.1 V/A. With the oscilloscope probe factor set to 0.1×, multiply the displayed current by 100. The reported DC zero offset on this scale is about +1 mA.

### Long time base · 100 ms/div

The 1 s capture shows 100 Hz ripple on both the DC bus (green) and the load voltage (orange).

![Long time base showing the DC bus and output voltage ripple](data/2026-12-19/12RMS5R_0.png)

### Short time base · 5 µs/div

The inductor current (red) rises while the switch-node voltage (blue) is high and falls while it is low.

![Short time base showing the switch-node voltage and triangular inductor current](data/2026-12-19/12RMS5R_1.png)

## Simulation

| Bridge rectifier and π filter | Synchronous buck converter |
|:---:|:---:|
| ![Simulink model of the rectifier stage](assets/readme/sim-rectifier.png) | ![Simulink model of the synchronous buck converter](assets/readme/sim-buck.png) |

With a [40 Ω equivalent load](assets/readme/sim-rectifier-40ohm.png), the Simulink rectifier model produced a mean DC bus voltage of 14.166 V with 106 mVpp of steady-state ripple. The separate buck model used that mean voltage as a constant DC input and a 5 Ω load at the output.

| Parameter | Simulation | Prototype configuration |
|---|---|---|
| Rectifier filter inductor | 12.8 mH | 10 mH, measured DC resistance ≈ 0.5–0.6 Ω |
| DC bus capacitance | 2,200 µF | 2,200 µF |
| Output inductor | 220 µH | 220 µH |
| External output capacitor | 100 µF | 220 µF, with 10 µF and 100 nF in parallel on the PCB |
| High-side / low-side duty cycle | 35.30% / 62.70% | 35.347% / 62.708% |
| Dead time per transition | 200 ns | 194.44 ns |

## Test results

[Test notes (Chinese)](data/2026-12-19/实验说明.MD) · [Long-capture data](data/2026-12-19/analysis/long.csv) · [Short-capture data](data/2026-12-19/analysis/short.csv) · [Capture comparison](data/2026-12-19/analysis/comparison.csv)

### DC output and low-frequency ripple

The prototype uses a 10 mH filter inductor in place of the 12.8 mH inductor in the simulation. The lower inductance may contribute to higher bus ripple after rectification. With a fixed duty cycle, the buck converter passes some of that ripple through to the output.

| Parameter | 5 Ω · 1 s | 10 Ω · 0.5 s |
|---|---:|---:|
| Mean DC bus voltage | 15.609 V | 15.874 V |
| Mean output voltage | **5.273 V** | **5.420 V** |
| Deviation from 5 V | +5.45% | +8.40% |
| Mean load current (estimated) | 1.055 A | 0.542 A |
| Mean output power (estimated) | 5.56 W | 2.94 W |
| Low-frequency bus ripple | 730.5 mVpp | 388.9 mVpp |
| Low-frequency output ripple | 269.5 mVpp | 149.3 mVpp |

For a nominal load resistance `R`, the estimated mean current is `V_avg / R` and the estimated mean power is `V_rms² / R`. Both voltages are measured across the load.

### Switching characteristics

For each load, the figures below cover [49 complete switching cycles](data/2026-12-19/analysis/switching.png) from a 1 ms capture.

| Parameter | 5 Ω | 10 Ω | 2.5 Ω |
|---|---:|---:|---:|
| SW high time | 7.084 µs | 7.087 µs | 7.082 µs |
| SW duty cycle | 35.427% | 35.442% | 35.415% |
| Output ripple (phase-aligned average) | 65.2 mVpp | 67.1 mVpp | 63.9 mVpp |
| Inductor current ripple (estimated) | 341 mApp | 338 mApp | 364 mApp |
| Effective output inductance (estimated) | 202 µH | 212 µH | 183 µH |

## STM32 firmware

[Full project](PWM%20CODE/50khz_NON_ISOLATED/) · [PWM initialization and startup](PWM%20CODE/50khz_NON_ISOLATED/Core/Src/main.c) · [GPIO configuration and pin remapping](PWM%20CODE/50khz_NON_ISOLATED/Core/Src/stm32f1xx_hal_msp.c) · [CubeMX configuration](PWM%20CODE/50khz_NON_ISOLATED/50khz_NON_ISOLATED.ioc)

| MOSFET | STM32 pin | Timer channel | Driver input |
|---|---|---|---|
| High-side Q1 | PA8 | TIM1_CH1 | IN_A |
| Low-side Q2 | PA7 | TIM1_CH1N | IN_B |

The project includes [CMake build presets](PWM%20CODE/50khz_NON_ISOLATED/CMakePresets.json) and a [Keil MDK project](PWM%20CODE/50khz_NON_ISOLATED/MDK-ARM/50khz_NON_ISOLATED.uvprojx).
