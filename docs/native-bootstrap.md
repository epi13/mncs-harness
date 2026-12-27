# Gen-10 Native MNCS Harness Bootstrap and Integrated Qualification

`mncs-harness` is implemented in pure MNCS (`src/harness/*.mncs`, `tests/native/*.mncs`, `mncs/harness_*.mncs`, and pressure reproducers) with zero maintained host-language source files.

## Native Modules

- `src/harness/routing.mncs` (`mncs.harness.routing.v1`) — policy-aware work routing, lane selection, toolchain pin compatibility, observation freshness, emulation gating, and evidence-honest acceptance (remote silent local fallback is `FAIL`; model output never self-promotes without a deterministic verifier).
- `src/harness/scenario.mncs` (`mncs.harness.scenario.v1`) — verification scenario representation, dependency-aware incremental test selection, cross-backend semantic equivalence (`MNCSVM01` bytecode vs transitional C11 ELF vs remote heterogeneous worker), diagnostic classification, and Gen-10 compiler generation qualification.
- `src/harness/qualification.mncs` (`mncs.harness.qualification.v1`) — reusable **7-repository Gen-10 integrated qualification campaign** composing `mncs-stdlib`, `mncs-vm`, `mncs-platform`, `mncs-environment`, `mncs-forge`, `mncs-fabric`, and `mncs-harness`, plus native CLI command parsing (`route`, `plan`, `qualify`, `verify`, `fabric`, `pins`, `status`, `pressures`) and standalone `harness_run_integrated_qualification` entry point.

## Standalone Bootstrap & Measurements

- **VM artifact**: `sha256:7cc9919f4009afabb3f2f13190b77c6d98f39d49714e5389f737ef066b59ae31` (12.983 s MNCS → VM artifact across 31 modules / 7 repositories).
- **Transitional standalone ELF** (`mncs.harness.qualification.v1::harness_run_integrated_qualification` via Gen-10 → transitional C11 → `gcc -O2 -lm`, 49.863 s):
  - Footprint: **725,616 bytes** (~708.6 KiB)
  - Peak RSS: **4,020 KiB** (~3.9 MiB)
  - End-to-end 7-repository qualification latency (under `env -i PATH=/nonexistent`, real `/proc/meminfo` & clock observations): **1.34 ms/call** (**746.9 calls/s**)

## Reusable Gen-10 Qualification & Known Ecosystem Pressures

Run all 3 native Harness suites via `MNCS_COMPILER_GENERATION=10 mncs-test gen9`:
- `tests/native/routing_acceptance_tests.mncs`
- `tests/native/scenario_compiler_tests.mncs`
- `tests/native/integrated_7repo_qualification_tests.mncs`

Tracked Gen-10 pressures (verified, not hidden):
1. `mncs-language` / `mncs-compiler` / `mncs-platform`: native TCP/TLS socket, Unix domain socket, durable file I/O, and event-loop capability bindings required to replace the live `mncs-fabric-controller.service` (`0.2.0a31`) network daemon.
2. `mncs-compiler`: non-zero `f64` source literal trap (`P-VM-GEN10-FLOAT-LIT.md`), incidental 16-field/16-param parser bound (`decl.mncs:2617`), and direct native machine-code emission to retire the transitional C11/GCC bootstrap step.
