# gk-tests — agent guide

The test platform: **cross-repo test suites**, and nothing else. The selector and guards
live in `gk-core/scripts`.
**Public.**

Workspace rules: `../AGENTS.md`. Docs: `../docs/`.

## Rules specific to this repo

- **A test that cannot reach the code it tests will rot, and then "green" means
  nothing.** Every suite here owns either a fixture or a **pinned** dependency on
  its subject, and the gate records the SHA it ran against.
- **Engine tests stay with their engine.** `gk-core` owns its own tests,
  `gk-fusion` its own, `gk-forge` its own. This repo is for suites that cross a
  repository boundary — **not** for gate definitions, which are gk-core's.
- **Verification is path-owned and scoped.** A change selects the smallest correct
  set of checks; the unfiltered suite is release-owned. Do not run everything "to
  be safe" — that burns minutes and is a choice of the wrong tool.
- **A guardrail validates the CONTRACT and closed enums, never a population
  count.** A test asserting "there are exactly N species" guards nothing: it fails
  when a species ships, and the "fix" is to bump the number.
- **In-memory store tests.** Disk only when the disk is the thing under test, and
  a failed temp-delete is a failure, never a swallowed exception.
- **A constraint is a claim until it is tested.** "This moves the goldens" and
  "this needs sign-off" both cost the owner a decision when assumed.

This repository has no suites yet: nothing so far spans two repositories.
