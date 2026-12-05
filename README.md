# Pocket Satcom Acquisition and Trust Lab

![Pocket Satcom Acquisition and Trust Lab](assets/social/github-social-card-satcom-fec-trust-lab.png)

[![CI](https://github.com/sylvesterkaczmarek/satcom-fec-trust-lab/actions/workflows/host-replay.yml/badge.svg?branch=main)](https://github.com/sylvesterkaczmarek/satcom-fec-trust-lab/actions/workflows/host-replay.yml)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=c%2B%2B&logoColor=white)
![Arm NEON / SME2](https://img.shields.io/badge/Arm-NEON%20%2F%20SME2-0091BD?logo=arm&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
[![Arm Developer Publication](https://img.shields.io/badge/Arm%20Developer-Publication-0091BD?logo=arm&logoColor=white)](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/accelerating-digital-signal-processing-with-arm-sme2-for-satellite-signal-acquisition)
[![Arm Newsroom](https://img.shields.io/badge/Arm%20Newsroom-Top%20Innovations%20%7C%20Nov%202026-0091BD?logo=arm&logoColor=white)](https://newsroom.arm.com/blog/top-arm-based-innovations-in-november-2026)

An open-source C++17 research implementation for satellite signal acquisition,
combining validated Arm NEON and SME2 acceleration, reproducible performance
benchmarks, end-to-end signal decoding, and inspectable trust diagnostics.

The core workload searches for known signal preambles across timing and
carrier-frequency hypotheses. Three implementations are provided: a portable
scalar reference, an optimised Arm NEON kernel, and an SME2 kernel using ZA-backed
vector operations. Accelerated results are verified against the scalar reference.

All public captures are deterministic synthetic fixtures. This is not a live
receiver or an operational satellite waveform implementation.

**Published on Arm Developer · November 2026**

[**Accelerating digital signal processing with Arm SME2 for satellite signal acquisition**](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/accelerating-digital-signal-processing-with-arm-sme2-for-satellite-signal-acquisition)

Research by **Sylvester Kaczmarek, Arm Ambassador**. This repository provides
the open-source implementation, reproducible experiments, correctness
verification, and benchmark evidence accompanying the publication.

**Featured by the Arm Editorial Team** among the [top Arm-based innovations of November 2026](https://newsroom.arm.com/blog/top-arm-based-innovations-in-november-2026), published on 1 December 2026.

## Research highlights

- **2.14–2.42× SME2 speedup over NEON** across five Arm-measured vivo X300
  runs of the medium fixed synthetic workload. The search evaluates a 128-sample
  preamble across 4,096 timing offsets and nine CFO hypotheses (36,864 candidate
  correlations). Median per-capture latency fell from **3.591 ms with NEON**
  to **1.580 ms with SME2**, as reported in the
  [published Arm article](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/accelerating-digital-signal-processing-with-arm-sme2-for-satellite-signal-acquisition).
- **Three validated acquisition paths:** portable scalar reference, Arm NEON,
  and ZA-backed Arm SME2, with accelerated results checked against the scalar
  reference before benchmark timings are accepted.
- **End-to-end synthetic IQ → CRC-8 replay:** acquisition, carrier-frequency
  and phase correction, demodulation, frame synchronization, decoding, and
  inspectable trust diagnostics.

For portable ground-station development and satellite commissioning, lower
acquisition latency can return a result sooner or permit a wider timing/CFO
search within the same processing budget. Live-RF operation and mission-specific
waveforms remain future work.

## Quick start

Requirements: CMake 3.22+, a C++17 compiler, Python 3, Bash, Make, and `jq`.

```sh
make build
make replay
make compare-trust
make check-acquisition
make test
```

`make replay` processes checked-in float32 IQ through acquisition, CFO/phase
correction, BPSK demodulation, frame sync, scalar Viterbi decoding, CRC-8, and
trust scoring. The expected payload is `SATCOM DEMO OK`.

To install the supported host CLIs (`replay_demo`, `acquisition_demo`, and
`benchmark_acquisition`) under a local prefix:

```sh
make install PREFIX="$HOME/.local"
```

For the complete clean-checkout correctness workflow:

```sh
make verify
```

### Input and fixture validation

IQ files must contain complete interleaved float32 I/Q pairs with finite
components. Truncated captures and NaN or infinity values are rejected before
signal processing. These input checks preserve the sample values in valid
captures.

Fixture metadata must use finite JSON numbers, integer-valued sizes and valid
acquisition ranges. Replay searches the frequencies listed in `cfo_hypotheses_hz`.
If the field is absent, it uses the default five frequencies. Invalid metadata
causes an error when supplied explicitly. An invalid auto-discovered sidecar
leaves the default settings intact.

## Problem and scope

For received IQ `r`, known preamble `p`, timing hypothesis `tau`, CFO
hypothesis `f`, sample rate `Fs`, and preamble length `L`, acquisition computes:

```text
C(tau, f) = sum(n=0..L-1) r[tau+n] * conj(p[n]) * exp(-j 2 pi f n / Fs)
S(tau, f) = |C(tau, f)|^2
```

The highest score selects timing and CFO. Acquisition reports the raw runner-up.
Replay compares the winner with the strongest distinct peak before demodulation.
At the same timing, frequencies less than `Fs / L` from the winner belong to
the same peak for this check.

Implemented acquisition paths:

| Path | Implementation | Availability behavior |
| --- | --- | --- |
| `reference` | Scalar float64 correlation oracle | Portable |
| `neon` | Float32 NEON complex multiply-accumulate over timing tiles | Runs only when the NEON kernel is compiled |
| `sme2` | Float32 ZA VGx4 `FMLA`/`FMLS` across timing tiles | Runs only when SME2 compilation and runtime checks pass |

An unavailable accelerated path reports `unavailable`; it never executes
scalar code under an accelerated label. Reference, NEON, and SME2 use the same
candidate grid. Accelerated results must pass candidate-identity and numerical
tolerance checks against the scalar oracle before benchmark timing is valid.

## Architecture

```mermaid
flowchart LR
    IQ["Complex IQ window"] --> FE["DC removal and RMS normalization"]
    FE --> ACQ["Preamble correlation over timing and CFO"]
    ACQ --> EST["Timing, CFO, phase, peak separation"]
    EST --> DEMOD["Aligned BPSK soft decisions"]
    DEMOD --> SYNC["Secondary frame-sync check"]
    SYNC --> FEC["Scalar Viterbi recurrence and traceback"]
    FEC --> CRC["CRC-8"]
    ACQ --> TRUST["Trust diagnostics"]
    DEMOD --> TRUST
    SYNC --> TRUST
    CRC --> TRUST
```

IQ acquisition is the primary synchronization mechanism. The later 16-bit
frame-sync check confirms alignment after demodulation; it is not labeled as
IQ acquisition.

The replay defaults to the scalar Viterbi decoder. An optional NEON path
accelerates branch-metric preparation only; add-compare-select and traceback
remain scalar. No accelerated LDPC implementation is claimed.

## Reproduce by platform

### Ordinary desktop

Portable builds execute scalar acquisition and the complete replay. On non-Arm
hosts, NEON and SME2 checks report unavailable without failing the portable
workflow.

```sh
make verify
```

This checks fixture hashes, strict warnings, source-specific compile flags,
CTest, Python regressions, replay/trust/FEC validation, and ASan/UBSan.

### Arm64 with NEON

```sh
bash scripts/check_acquisition_neon.sh --require-neon
bash scripts/verify_acquisition_neon.sh
```

These commands require native Arm64 NEON execution. The verifier also inspects
the NEON object for vector load/deinterleave and floating-point arithmetic, and
checks that the scalar oracle does not contain the equivalent vector kernel.

### SME2-capable Arm device

```sh
bash scripts/check_sme2_acquisition.sh --require-sme2
bash scripts/verify_sme2_acquisition_assembly.sh
```

The first command requires real SME2 execution. The second requires emitted
streaming-mode boundaries, vector IQ load/deinterleave, ZA transfers, and VGx4
ZA `FMLA`/`FMLS`; a feature macro alone is insufficient.

### Android target

The Android surface is an `arm64-v8a` command-line acquisition benchmark for
`adb shell`, not an APK or Android application. Without a phone, the NDK build
and object evidence can be checked with:

```sh
bash scripts/verify_android_benchmark_build.sh --sme2 auto
```

Device execution additionally requires an authorized Arm64 phone visible to
ADB. The exact build, push, runtime-gating, and result-retrieval procedure is in
[docs/android_benchmark.md](docs/android_benchmark.md). Arm published the vivo
X300 acquisition timings in the [companion article](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/accelerating-digital-signal-processing-with-arm-sme2-for-satellite-signal-acquisition).

## Replay and trust cases

The checked replay fixtures exercise distinct outcomes:

| Case | Acquisition | Decode/CRC | Trust outcome |
| --- | --- | --- | --- |
| healthy | correct, separated peak | expected payload, CRC pass | high-confidence |
| impaired | correct, weaker evidence | expected payload, CRC pass | guarded |
| ambiguous | correct, competing peak | expected payload, CRC pass | guarded |
| failed | accepted | corrupted frame, CRC failure | low-confidence |
| no-signal | rejected | demodulation not attempted | low-confidence |

Trust inputs include normalized acquisition peak, separation from a competing
peak, residual uncertainty, soft-decision strength, frame sync, and CRC state.
Frame-sync margin and demodulator clipping contribute only when measured. The score and bands
are deterministic demo heuristics, not calibrated probabilities or operational
assurance levels. See [docs/trust_monitors.md](docs/trust_monitors.md).

## Performance evidence

Tracked reports are versioned by benchmarked source commit under
[`benchmarks/results/`](benchmarks/results/README.md). The current
[`b6ed1ec`](benchmarks/results/b6ed1ec/README.md) report contains five
clean-tree processes on an Apple M5 Pro (`Mac17,9`) using Apple Clang 21.0.0.
All implementations passed the scalar correctness gate before timing.

Per-capture latency below is the median of five process-level medians. The
final column is the range of independently measured NEON-latency/SME2-latency
ratios across those processes.

| Workload | Reference ms | NEON ms | SME2 ms | SME2 vs NEON range |
| --- | ---: | ---: | ---: | ---: |
| small | 0.234944 | 0.036515 | 0.020136 | 1.772-1.895x |
| medium | 3.414089 | 0.499691 | 0.227356 | 2.169-2.203x |
| large | 50.140583 | 7.084411 | 3.044657 | 2.282-2.330x |
| very-large | 300.094875 | 41.319896 | 17.915806 | 2.268-2.375x |

This result supports a lower SME2 latency than NEON for these fixed
direct-correlation workloads on this host. It is not a cross-device or general
SME2 speedup claim. The earlier
[`a83cd53`](benchmarks/results/a83cd53/README.md) result remains unchanged as
historical evidence for its earlier kernels.

The fixed benchmark reports steady-state, per-capture, and setup-inclusive
timing. Consecutive timing grids let the current SME2 kernel read interleaved IQ
directly; arbitrary timing grids require an explicitly reported and timed
packing step. Fixed-grid SME2 temporary storage ranges from 40,960 bytes for
`small` to 6,553,600 bytes for `very-large`; reference and NEON have no
corresponding dynamic workspace. Results are local process timing: CPU
affinity, frequency, and thermal state are not controlled, and energy is not
measured.

Run a non-authoritative local smoke benchmark with:

```sh
bash scripts/benchmark_acquisition.sh \
  --workload small \
  --warmup-rounds 1 \
  --samples 3 \
  --min-sample-ms 5 \
  --json build/acquisition-smoke.json
```

See [docs/benchmarking.md](docs/benchmarking.md) for the fixed workload and
fairness contract. CI timing is used only as a smoke check.

## What this project proves

- A deterministic synthetic IQ frame can be acquired over timing and CFO,
  aligned, demodulated, convolutionally decoded, and CRC checked end to end.
- Scalar, NEON, and genuine ZA-backed SME2 acquisition kernels can be checked
  for candidate identity and bounded numerical agreement.
- Accelerated translation units can be isolated and verified at object-code
  level without relabeling fallback code.
- Healthy, impaired, ambiguous, CRC-failed, and no-signal inputs produce
  inspectable and reproducible trust diagnostics.

## What it does not prove

- Live RF reception, tracking loops, or compatibility with a deployed air
  interface.
- Mission-specific or PhiSat-2 operational behavior.
- Calibrated acquisition probability, trust probability, or security/anomaly
  detection performance.
- Full Viterbi, full FEC, or LDPC acceleration with SME2.
- An Android application or end-to-end mobile replay. Arm's published vivo X300
  acquisition timings are external measurements; raw Android device reports
  are not tracked in this repository.
- General NEON/SME2 speedups beyond the fixed acquisition workloads and the
  recorded Apple M5 Pro or Arm-published vivo X300 measurements. Power, energy,
  and thermal behaviour were not measured.
- Optimality of direct correlation for long windows, long preambles, or dense
  CFO grids; FFT/filter-bank and hierarchical alternatives are not implemented.

## Repository map

- `src/acquisition/`: acquisition plan, scalar oracle, NEON, SME2, and dispatch
- `src/demo/`: IQ-to-payload replay orchestration
- `src/dsp/`: normalization, BPSK soft decisions, and secondary frame sync
- `src/fec/`: scalar convolutional decoder and supporting FEC utilities
- `src/trust/`: trust features, score breakdown, and status flags
- `tools/`: supported host CLIs and correctness executables
- `experiments/viterbi_branch_metrics/`: historical non-primary FEC experiment
- `data/synthetic/`: deterministic IQ fixtures and ground-truth metadata
- `benchmarks/results/`: tracked local acquisition timing evidence
- `tests/`: Python regressions and structured golden-output subsets

## Technical documentation

- [Acquisition design](docs/acquisition_design.md)
- [SME2 kernel design](docs/sme2_acquisition.md)
- [Benchmark methodology](docs/benchmarking.md)
- [Reproducibility](docs/reproducibility.md)
- [Architecture](docs/architecture.md)
- [Implementation status](docs/simd_status.md)
- [Technical review guide](docs/technical_review.md)
- [Android native benchmark](docs/android_benchmark.md)
- [Data sources and licensing](docs/data_sources_and_licensing.md)

## Cite this repository

If you use or adapt this repository, please cite:

> Kaczmarek, S. (2026). *Pocket Satcom Acquisition and Trust Lab*. GitHub. https://github.com/sylvesterkaczmarek/satcom-fec-trust-lab

```bibtex
@software{Kaczmarek_2026_Pocket_Satcom_Acquisition_Trust_Lab,
  author = {Sylvester Kaczmarek},
  title  = {{Pocket Satcom Acquisition and Trust Lab}},
  year   = {2026},
  url    = {https://github.com/sylvesterkaczmarek/satcom-fec-trust-lab}
}
```

## License

MIT. See [LICENSE](LICENSE).

© **Sylvester Kaczmarek** · [https://www.sylvesterkaczmarek.com](https://www.sylvesterkaczmarek.com)
