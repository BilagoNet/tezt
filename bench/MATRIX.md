# tezt benchmark matrix

Produced by the [Benchmarks workflow](../.github/workflows/bench.yml) across the
OS x Python matrix. Every cell runs the same generated suite under tezt and pytest,
with tezt's collection cache disabled so it's a fair parse-vs-import comparison.
Times are wall-clock medians; `speedup` is versus single-process pytest in the
same phase.

## macos-latest / py3.12

- python: `3.12.10`
- platform: `Darwin 25.6.0 (arm64)`
- cpu cores: 5

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 14 ms | 262.2x |
| collect | pytest collect | 3556 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 147 ms | 26.2x |
| full run | pytest | 3854 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 4414 ms | 0.9x |

## macos-latest / py3.13

- python: `3.13.17`
- platform: `Darwin 25.6.0 (arm64)`
- cpu cores: 5

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 24 ms | 122.4x |
| collect | pytest collect | 2912 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 133 ms | 26.8x |
| full run | pytest | 3566 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 4581 ms | 0.8x |

## macos-latest / py3.9

- python: `3.9.13`
- platform: `Darwin 25.6.0 (arm64)`
- cpu cores: 5

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 18 ms | 235.9x |
| collect | pytest collect | 4180 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 160 ms | 31.9x |
| full run | pytest | 5109 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 5773 ms | 0.9x |

## ubuntu-latest / py3.10

- python: `3.10.22`
- platform: `Linux 7.0.0-1020-azure (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 15 ms | 251.6x |
| collect | pytest collect | 3870 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 211 ms | 24.4x |
| full run | pytest | 5145 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 8327 ms | 0.6x |

## ubuntu-latest / py3.11

- python: `3.11.18`
- platform: `Linux 7.0.0-1020-azure (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 30 ms | 188.1x |
| collect | pytest collect | 5634 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 347 ms | 21.5x |
| full run | pytest | 7442 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 12913 ms | 0.6x |

## ubuntu-latest / py3.12

- python: `3.12.16`
- platform: `Linux 7.0.0-1020-azure (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 28 ms | 207.0x |
| collect | pytest collect | 5802 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 470 ms | 16.2x |
| full run | pytest | 7624 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 13647 ms | 0.6x |

## ubuntu-latest / py3.13

- python: `3.13.18`
- platform: `Linux 7.0.0-1020-azure (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 22 ms | 206.4x |
| collect | pytest collect | 4624 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 358 ms | 16.2x |
| full run | pytest | 5814 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 10089 ms | 0.6x |

## ubuntu-latest / py3.14

- python: `3.14.10`
- platform: `Linux 7.0.0-1018-aws (x86_64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 16 ms | 248.7x |
| collect | pytest collect | 3935 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 318 ms | 15.3x |
| full run | pytest | 4879 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 7843 ms | 0.6x |

## windows-latest / py3.10

- python: `3.10.11`
- platform: `Windows 10 (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 30 ms | 163.7x |
| collect | pytest collect | 4891 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 359 ms | 19.3x |
| full run | pytest | 6926 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 12186 ms | 0.6x |

## windows-latest / py3.11

- python: `3.11.9`
- platform: `Windows 10 (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 27 ms | 144.9x |
| collect | pytest collect | 3897 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 288 ms | 18.3x |
| full run | pytest | 5265 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 8562 ms | 0.6x |

## windows-latest / py3.12

- python: `3.12.10`
- platform: `Windows 2025Server (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 25 ms | 164.3x |
| collect | pytest collect | 4040 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 411 ms | 13.8x |
| full run | pytest | 5681 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 9179 ms | 0.6x |

## windows-latest / py3.13

- python: `3.13.17`
- platform: `Windows 2025Server (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 39 ms | 153.7x |
| collect | pytest collect | 6065 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 602 ms | 14.9x |
| full run | pytest | 8999 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 14409 ms | 0.6x |

## windows-latest / py3.9

- python: `3.9.13`
- platform: `Windows 10 (AMD64)`
- cpu cores: 4

**4000 tests** (median of 5 runs, jobs 4):

| phase | runner | median | speedup vs pytest |
|---|---|--:|--:|
| collect | tezt collect | 38 ms | 140.3x |
| collect | pytest collect | 5325 ms | 1.0x (baseline) |
| full run | tezt -j 4 | 450 ms | 18.7x |
| full run | pytest | 8402 ms | 1.0x (baseline) |
| full run | pytest -n 4 (xdist) | 13878 ms | 0.6x |
