# MNCS Harness

> **Gen-10 Native Convergence**: `mncs-harness` is implemented in pure MNCS (`src/harness/*.mncs`, `tests/native/*.mncs`, and `mncs/harness_*.mncs`) with zero maintained host-language source files. See [`docs/native-bootstrap.md`](docs/native-bootstrap.md) and [`evidence/gen10-native-harness-convergence-20261227.json`](evidence/gen10-native-harness-convergence-20261227.json).

<!-- MNCS:generated:begin -->
## Project entry

MNCS Harness is a policy-aware operator harness for routing work across configured models, executing narrowly scoped tools, and accepting or escalating results for a particular deployment.

```bash
bin/mncs-harness integrated-7repo-qualification-tests --step-budget 128000000 --format json
```

```bash
bin/mncs-harness routing-acceptance-tests --step-budget 128000000 --format json
```

```bash
bin/mncs-harness scenario-compiler-tests --step-budget 128000000 --format json
```

```bash
bin/mncs-harness accept --args tests/silent-fallback.json
```

```bash
bin/mncs-harness harness-atlas --backend mncs-research-bytecode --output-dir target/results/harness-atlas
```

```bash
bin/mncs-harness harness-eligibility --backend mncs-research-bytecode --output-dir target/results/harness-eligibility
```

```bash
bin/mncs-harness harness-fabric --backend mncs-research-bytecode --output-dir target/results/harness-fabric
```

```bash
bin/mncs-harness harness-freshness --backend mncs-research-bytecode --output-dir target/results/harness-freshness
```

```bash
bin/mncs-harness harness-pins --backend mncs-research-bytecode --output-dir target/results/harness-pins
```

```bash
bin/mncs-harness harness-policy --backend mncs-research-bytecode --output-dir target/results/harness-policy
```

```bash
bin/mncs-harness harness-readiness --backend mncs-research-bytecode --output-dir target/results/harness-readiness
```

```bash
bin/mncs-harness harness-routing --backend mncs-research-bytecode --output-dir target/results/harness-routing
```

```bash
bin/mncs-harness harness-verdict --backend mncs-research-bytecode --output-dir target/results/harness-verdict
```

Declared capabilities (declarations do not establish execution health):

- `experiment-stack/1` — record-schema (experimental)
- `routing-acceptance/0.1` — native-policy (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

## Running Harness

[Native verification on main](https://github.com/epi13/mncs-harness/actions/workflows/mncs-family.yml)
runs the same native launcher on Linux and Windows. The workflow records
test verdicts, per-case observations and the silent-fallback decision.
Its additional Fabric main check is advisory. A green run establishes
fixture behavior only. It cannot establish physical remote execution.

Install Gen-10 on PATH. Use sibling Test, Stdlib, Fabric, Forge, Environment,
Platform and VM checkouts named as in the pinned CI workflow. On Windows
prefix commands with `mncs-gen10.exe run-launcher`.

| Route | Native input |
|---|---|
| route | Typed RouteRequest with policy, target, freshness and pin observations |
| accept | Six typed arguments, illustrated by [the fallback fixture](tests/silent-fallback.json) |
| qualify | Typed arguments to `harness_run_integrated_qualification` |

Use `--args FILE` for typed calls. The three suites cover routing,
compiler scenarios, integrated execution and refusal of silent fallback.
The nine corpora exercise the standalone policy kernels. The six eval
cases in the routing corpus supply measured flags in classifier order
(code, edit, execution, high risk, image, complexity). CI compares each
role with the corresponding entry in `evals/tasks.jsonl`. These tests
cover classification after extraction, not free-text parsing.

The prior Python operator, inventory refresh service, and historical
Fabric package checks depended on the retired host implementation.
The pinned source integration exercises the native worker model. It
does not dispatch jobs or update controller state.

## License

Apache License 2.0.
