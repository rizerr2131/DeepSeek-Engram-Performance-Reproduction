# Project Plan

## Objective

Implement a credible performance-focused reproduction of a target path from the DeepSeek Engram paper, with enough rigor that benchmark and optimization claims are defensible.

## Project Loop

The working loop for this project is:

design -> implement -> benchmark -> profile -> patch -> repeat

## Scope

The final public artifact should include:

- a correct reference implementation
- a benchmark harness with reproducible measurements
- at least one optimized kernel path
- a concise performance summary backed by measured results

## Technical Goals

### Functional

- reproduce the target operation with a correct reference path
- expose a simple callable API
- validate outputs against a trusted baseline across multiple shapes

### Performance

- compare against a naive PyTorch baseline
- report latency and throughput
- estimate effective bandwidth when relevant
- collect profiling evidence to justify optimization work

## Milestones

### M0: Project Skeleton

- repository structure in place
- project documentation established
- first implementation target identified

### M1: Reference Implementation

- reference PyTorch path exists
- correctness checks exist
- API is stable enough for benchmarking

### M2: Benchmark Harness

- warmup and timed iterations separated
- fixed seeds used where relevant
- multiple shapes covered
- results exportable to CSV or JSON

### M3: First Optimized Kernel

- Triton or CUDA path implemented
- outputs match the reference path
- optimized path compared directly against baseline

### M4: Optimization Passes

- multiple profiling-driven iterations recorded
- benchmark deltas captured after meaningful changes
- tradeoffs documented

### M5: Packaging

- README tells a clear systems story
- performance summary is present
- limitations and future work are explicit

## Working Standards

- benchmark claims should be reproducible
- comparisons should be fair and shape-aware
- correctness checks should precede optimization claims
- profiling should inform bottleneck claims

## Open Decisions

- which exact operator or subpath to implement first
- whether the first optimized path should be Triton or CUDA
- which hardware target will anchor benchmark claims
