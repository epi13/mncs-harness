# MNCS agent execution contract (harness)

This repository routes model/tool work; it does not set semantics. The
authority boundary (see `docs/IDENTITY.md`) is load-bearing:

- **MNCS Control MCP** constrains where remote/operator actions may occur.
- **MNCS Harness** decides how work is routed, governed, approved, accepted.
- **MNCS Fabric** executes approved work on enrolled workers.
- **MNCS Commons** remembers durable structured knowledge and coordination.
- **MNCS Forge** evaluates development workflows, evidence, and gaps.

This file adopts the ecosystem agent contract bound in mncs-actions
(`AGENTS.md` there) with the language mirror in mncs-language. It is
checked through the native suites and policy corpora. Contract drift is a defect.

## 1. MNCS-language is the implementation default

Maintain routing, acceptance and qualification in `src/harness/`. The
standalone policy kernels in `mncs/` have executable cases in `corpora/`.
Use Stdlib for shared functionality. Route missing capabilities to the
owning repository and record language gaps in `docs/language-pressure.md`.

## 2. Pressure routing

Unresolved needs become development-pressure evidence with an explicit owner
(same authority vocabulary as the mncs-actions contract: pressure semantics
MNCDS, rights mncs-rights-provenance, coordination MNCS-Commons, language
capability mncs-language, assurance mncs-forge, transport the routing
repository). Fix upstream, re-run that repository's suite, then resume here.

## 3. Routing and acceptance must be evidence-honest

- A request sent to Fabric is not execution. Acceptance decisions must trace
  to execution receipts identifying host, target, and native versus emulated
  execution. A remote request that silently fell back locally is a failure.
- Deterministic verifiers decide pass/fail; model output never promotes
  itself. `PASS`, `FAIL`, and `UNKNOWN` stay distinct.
- Scheduling is capability-based (`os.*`, `arch.*`, `execution.*`,
  `accelerator.*`); worker names are deployment details.

## 4. Badges derive from evidence

This repository currently carries no MNCS conformance badge in `README.md`;
do not add a decorative one. When a badge is added it must render the
current evidence-driven verdict (mncs-actions family workflow), never a
hand-edited claim, and must not overstate compile versus execution or
emulated versus physical proof.
