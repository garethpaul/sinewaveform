# Bounded Amplitude Behavior Implementation Plan

Status: Completed

1. Reproduce the verification gap with hostile mutations of the amplitude clamp.
2. Add hosted UIKit fixtures that observe the clamp with out-of-range and
   non-finite inputs.
3. Add source contracts and hostile fixture-removal mutations for the new
   fixtures.
4. Run portable verification and record the hosted execution boundary.

## Problem

`updateWithLevel(_:)` clamps the caller-provided level and `idleAmplitude`
through the shared finite-input normalization path before assigning
`_amplitude`. Every part of that clamp was pinned only as source text, and the
one hosted fixture that observed `amplitude` used in-range levels (0.25 and
0.75) for which the clamped and unclamped expressions return the same value.

A mutation that leaves the clamp byte-identical and then overwrites its result
(`_amplitude = max(level, idleAmplitude)` appended after the clamped
assignment) therefore passed both `make check` and the existing hosted fixture.
The shipped code is correct; this was a verification gap, not a live defect.

## Verification Evidence

- The portable waveform contract catches deleting, renaming, or commenting the
  clamp, because it pins the clamp text. It does not catch an appended
  overwrite: all six asserted amplitude literals stay byte-identical, and
  `make check` exits 0.
- The pre-existing hosted fixture does not discriminate the overwrite either:
  for level 0.25 with idle amplitude 0.01, the clamped and overwritten
  expressions both yield 0.25.
- The new fixtures discriminate on levels above the unit interval, infinite
  levels, NaN levels, out-of-range idle amplitude, and NaN idle amplitude. The
  appended-overwrite mutation yields 2.0, infinity, NaN, 5.0, and 0.0 where the
  clamped path yields 1.0, 1.0, 0.01, 1.0, and 0.01.
- Portable `make check` passed from the checkout: 147 Make authority cases,
  package and waveform contracts, and all contract-checker suites including the
  nine added hostile fixture-removal and input-weakening mutations.
- Local `swiftc` and `xcodebuild` are unavailable, so the executable math tests
  and the UIKit render tests were skipped locally and are verified by the hosted
  `macos-15` Check job, which is the authoritative execution boundary for the
  new fixtures. The Linux contract job skips them by design.

## Ceiling

- The new fixtures close the appended-overwrite class for the `updateWithLevel`
  amplitude clamp only, and only where XCTest actually executes.
- The `draw(_:)` call-site clamps for density, frequency, and line widths remain
  pinned by source text and forbidden-pattern contracts. Those contracts are
  text-shape specific: a semantically equivalent overwrite written with
  different text is not rejected. Closing that class needs hosted pixel
  fixtures and is left as follow-up.
