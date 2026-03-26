# DeepSeek Engram Performance Reproduction

This repository is a performance-oriented implementation project based on the DeepSeek Engram paper path. The goal is to build a credible, reproducible engineering artifact rather than a loose set of experiments.

The intended outcome is:

- a correct reference implementation
- a benchmark harness with reproducible measurements
- at least one optimized kernel path
- a concise writeup that explains the performance story with numbers

## Why This Project

The project is meant to demonstrate systems-facing engineering work:

- turning a paper into an executable implementation plan
- building correctness checks before optimization claims
- benchmarking with controlled methodology
- using profiling results to drive kernel-level iteration

## Planned Deliverables

- reference PyTorch implementation
- correctness tests across multiple shapes
- benchmark harness with warmup and timed runs separated
- optimized Triton or CUDA path
- summarized results and profiling-backed tradeoff notes

## Repository Status

Current state: planning and repo setup.

The public repo is intentionally curated. It contains the project brief and polished implementation plan. Working notes, scratch logs, and local source material stay out of version control until they are worth publishing.

## Public Documentation

- [Project Plan](/home/muhamuham/projects/gpu/deepseek-engram-paper-perf-impl/docs/PROJECT_PLAN.md)

## Execution Standard

Any performance claim in this repository should eventually be backed by:

- a clearly identified baseline
- reproducible benchmark settings
- correctness validation
- profiler evidence where optimization decisions matter

## Near-Term Work

1. Identify the first concrete operator or subpath to reproduce.
2. Implement a reference baseline.
3. Add correctness and benchmarking infrastructure.
4. Iterate on an optimized kernel path.

## Notes

This repo is being shaped as a hiring-facing artifact. The bias is toward signal density: fewer files, clearer claims, and enough documentation to show judgment without dumping every intermediate note.

