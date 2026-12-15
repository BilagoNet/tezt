# tezt benchmark matrix

Produced by the [Benchmarks workflow](../.github/workflows/bench.yml) across the
OS x Python matrix. Every cell runs the same generated suite under tezt and pytest,
with tezt's collection cache disabled so it's a fair parse-vs-import comparison.
Times are wall-clock medians; `speedup` is versus single-process pytest in the
same phase.

## macos-latest / py3.10

- python: `3.10.11`
- platform: `Darwin 25.6.0 (arm64)`
- cpu cores: 3

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 77 ms | 63.1x |
| collect | pytest collect | 4854 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 241 ms | 23.2x |
| full run | pytest | 5574 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 11275 ms | 0.5x |

## macos-latest / py3.11

- python: `3.11.9`
- platform: `Darwin 25.6.0 (arm64)`
- cpu cores: 3

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 66 ms | 110.5x |
| collect | pytest collect | 7267 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 259 ms | 28.3x |
| full run | pytest | 7321 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 12408 ms | 0.6x |

## ubuntu-latest / py3.10

- python: `3.10.22`
- platform: `Linux 7.0.0-1020-azure (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 24 ms | 227.7x |
| collect | pytest collect | 5405 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 311 ms | 22.7x |
| full run | pytest | 7073 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 12620 ms | 0.6x |

## ubuntu-latest / py3.11

- python: `3.11.18`
- platform: `Linux 7.0.0-1020-azure (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 21 ms | 195.7x |
| collect | pytest collect | 4070 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 247 ms | 20.5x |
| full run | pytest | 5072 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 8518 ms | 0.6x |

## ubuntu-latest / py3.12

- python: `3.12.16`
- platform: `Linux 7.0.0-1020-azure (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 22 ms | 207.1x |
| collect | pytest collect | 4541 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 343 ms | 16.1x |
| full run | pytest | 5541 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 9532 ms | 0.6x |

## ubuntu-latest / py3.13

- python: `3.13.18`
- platform: `Linux 7.0.0-1020-azure (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 22 ms | 248.5x |
| collect | pytest collect | 5356 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 410 ms | 16.5x |
| full run | pytest | 6760 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 11871 ms | 0.6x |

## ubuntu-latest / py3.14

- python: `3.14.10`
- platform: `Linux 7.0.0-1020-azure (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 29 ms | 213.4x |
| collect | pytest collect | 6172 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 569 ms | 14.1x |
| full run | pytest | 8038 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 14212 ms | 0.6x |

## windows-latest / py3.10

- python: `3.10.11`
- platform: `Windows 10 (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 32 ms | 156.2x |
| collect | pytest collect | 4991 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 412 ms | 17.5x |
| full run | pytest | 7233 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 11944 ms | 0.6x |

## windows-latest / py3.11

- python: `3.11.9`
- platform: `Windows 10 (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 20 ms | 158.4x |
| collect | pytest collect | 3189 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 239 ms | 18.1x |
| full run | pytest | 4321 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 7671 ms | 0.6x |

## windows-latest / py3.12

- python: `3.12.10`
- platform: `Windows 2025Server (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 27 ms | 160.4x |
| collect | pytest collect | 4407 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 448 ms | 13.8x |
| full run | pytest | 6166 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 10197 ms | 0.6x |

## windows-latest / py3.13

- python: `3.13.17`
- platform: `Windows 2025Server (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 24 ms | 165.1x |
| collect | pytest collect | 3947 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 413 ms | 13.3x |
| full run | pytest | 5488 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 8892 ms | 0.6x |

## windows-latest / py3.9

- python: `3.9.13`
- platform: `Windows 10 (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 30 ms | 142.3x |
| collect | pytest collect | 4327 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 348 ms | 19.1x |
| full run | pytest | 6638 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 10483 ms | 0.6x |
