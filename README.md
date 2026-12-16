# Cross-language cryptographic inventory benchmark

## 1. Purpose

This benchmark measures how much of a program's cryptography a source scan can recover. Six independently buildable projects exercise the same operations through different language constructs. Keep this reference outside every scan.

## 2. Construction and validation

The feasibility study exercised all 40 candidate cases in Java, Python, C, C++, Go and Rust. A second prototype ran seven representative cases at six levels in each language. All 252 prototype executions passed, including an in-memory TLS handshake with an explicitly verified hybrid group. The implementation uses synthetic data. Validation of the full matrix and isolated snapshots is in progress.

## 3. Expected scan results

For a fixed case, the target cryptographic operation and its parameters stay the same at every level. Count family recognition, parameter recovery and identification of a complete construction separately. A list of two algorithm names alone gives no evidence that a scanner recognized how they are combined. This page describes expected results. No external scan scores have been collected.
