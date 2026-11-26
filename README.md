# Chronobook

> Status: concept repository - future work

Deterministic high-performance replay of historical market microstructure.

## Objective

Reconstruct order books and replay historical market events at controlled speeds so strategies face identical conditions.

## Proposed scope

- Ingest normalized order and trade events
- Reconstruct exchange state deterministically
- Control replay time and latency
- Measure strategy behaviour under realistic costs

## Technical direction

Seastar, Arrow, Parquet, and DPDK where measurement justifies it.

The technologies above are candidates, not commitments. Selection will follow evidence from the smallest useful prototype.

## Open questions

- What observable result would make the first prototype useful?
- Which assumptions need controlled experiments before implementation?
- What independent oracle can determine whether an experiment succeeded?
- What is the smallest reproducible dataset or workload?

## Repository status

This repository reserves the project identity and records the initial concept. It contains no production implementation, published roadmap, or stable API.
