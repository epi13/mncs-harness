# MNCS Fabric integration
> Historical operator documentation. The retired elh commands and systemd examples are unavailable. See the [native launcher](../README.md).

Fabric is optional. With the bundled configuration, the harness remains local
Ollama-only because `[fabric].enabled = false`. Enabling Fabric makes configured
model roles use the Fabric provider when possible; `fallback_to_local` controls
whether a provider or placement failure may return to local Ollama.

```text
                 mncs-harness
                         |
                  task/semantic router
                         |
                      model role
                         |
                narrow inference provider
                    /                 \
                   /                   \
          local Ollama          Fabric-backed Ollama
                                      |
                              PlacementRequest
                                      |
                                MNCS Fabric
                           /       |        \
                        local    Fedora    Windows
                         CPU      worker     GPU
                                      |
                              worker-local runtime
                                      |
                                model response
                                      |
                            local tools/verifier
                                      |
                                  escalation
```

The harness decides the task, semantic lane, model role, tools, permissions,
workspace, verification, and escalation. Persistent Fabric owns worker
membership/presence and factual fleet state. In embedded compatibility mode
Fabric also admits placement, transports a bounded invocation bundle, and returns
worker/placement/record/receipt evidence.
The worker-local provider runtime remains responsible for model loading, CUDA,
quantization, KV cache, and actual layer movement.

## Configuration

Service-mode consumers require a Fabric public contract that advertises
`persistent_fleet_read`. Fabric compatibility is three distinct identities:

```text
MIN_SUPPORTED_FABRIC          0.2.0a17  6285f7d3f49994e926aa0468a6cc2b644f9a3e85
EXPERIMENT_CERTIFIED_FABRIC   0.2.0a30  02fea5b5571e3b43a532d904f56468f99c75e482
                                      sha256:188d6b6a64d215871147c157b60a5d066776505b1c7d5d6d52434de45db9c940
FABRIC_MAIN_CANARY            main      forward-compatibility only
```

The package floor remains `0.2.0a17` or newer in the `0.2.x` line. Experiments
are certified against the exact `EXPERIMENT_CERTIFIED_FABRIC` commit, not a
floating `main` or a label such as `latest`. Version metadata cannot override
a missing required persistent-service capability. Persistent execution and
capability ingestion are selected
from public feature metadata rather than inferred from a package version. The
current contract retains provider-neutral worker capability observations,
ensures each explicitly supplied request bundle is staged after placement, and
separates short control waits from job-bounded execution responses. Install from a
released package:

```bash
python -m pip install -e '.[fabric]'
```

For sibling development checkouts, install Fabric first and then the harness:

```bash
python -m pip install -e ../mncs-fabric
python -m pip install -e .
```

Service mode primarily configures the persistent consumer endpoint:

```toml
[fabric]
enabled = true
controller_mode = "service"
controller_id = "mncs-harness"
service_socket = "~/.local/state/mncs-fabric/controller.sock"
service_timeout_seconds = 5.0
consumer_identity = "mncs-harness"
state_path = "~/.local/state/mncs-harness/fabric.jsonl"
fallback_to_local = true
refresh_on_startup = true
refresh_timeout_seconds = 5.0
provider_ollama_base_url = "http://127.0.0.1:11434"
provider_timeout_seconds = 600
job_timeout_overhead_seconds = 5

```

For explicit embedded or transitional compatibility, add the historical worker
tables and registry path under `controller_mode = "embedded"` or
`"transitional"`; those fields are rejected in service mode. Worker endpoint
and trust material belongs to Fabric in the persistent architecture.

```toml
[fabric]
controller_mode = "embedded"
registry_path = "~/.local/state/mncs-fabric/workers.json"

[fabric.workers.windows-gpu]
kind = "remote"
host = "operator-configured.example"
port = 9443
capabilities = ["python"]
ca_file = "/operator/path/ca.pem"
client_certificate = "/operator/path/client.pem"
client_key = "/operator/path/client.key"
trust_state = "/operator/path/trust.jsonl"
```

The provider timeout bounds worker-local Ollama. The Fabric job adds only
`job_timeout_overhead_seconds` for process completion. The network transport then
adds the worker's small execution-response overhead. Connection, refresh, TLS,
control, and idle waits remain governed by their short bounds; they are not widened
to the model timeout.

Remote workers must already be enrolled persistent/bounded Fabric services.
The TUI does not scan the LAN, start SSH sessions, launch arbitrary remote
processes, or expose a network Ollama listener. Missing certificates, keys, or
trust state produce an unavailable Fabric status; local fallback remains
possible when configured.

Model placement intent is configured per `[models.<role>]` entry and mapped to
Fabric's provider-neutral `PlacementRequest`:

```toml
[models.reviewer]
provider = "fabric"
execution_device = "accelerator"
accelerator_backend = "cuda"
offload = "sequential-cpu"
precision = "float16"
model_storage_bytes = 12000000000
estimated_workspace_bytes = 2000000000
minimum_host_memory_bytes = 16000000000
gpu_reserve_bytes = 1073741824
minimum_accelerator_working_bytes = 1000000000
runtime_supports_sequential_cpu_offload = true
required_capabilities = ["python"]
```

These are requirements, not hardware facts. Fabric may return `UNKNOWN` when
resource observations are stale, absent, or unverified. Sequential CPU offload
means the exact worker runtime has evidence for that capability and sufficient
resources; the provider runtime performs the layer movement. The harness never
reports that Fabric moved model layers.

## Startup, diagnostics, and fallback

Startup constructs the configured Fabric consumer session. Service mode connects
and reads the shared fleet without registering, refreshing, or ingesting worker
state. When the connected controller's public service status advertises
controller-managed execution and capability observations, service mode uses
those features; otherwise inventory probes and residency warming remain explicit
unsupported states. Embedded mode performs the historical bounded refreshes.
The TUI's **Fabric** view and **Doctor** panel distinguish controller
connection, fleet availability, execution transport, capability inventory, and
generation availability. Worker-initiated rendezvous is a separate planned
Fabric feature and is never inferred from a package version.

`elh ask` reads the persistent controller inventory and dispatches. Exact
`--worker` / `--model-name` pins do not refresh remote inventories or
reconcile fleet residency. `LocalAgent.run()` no longer calls
`refresh_fabric_inventory()` on a manual pin. Resident warming remains
`elh residency warm`, TUI refresh, and a scoped best-effort restore only
when inference used a non-resident model on that one worker.

Legacy `[router] enable_semantic_routing = true` with the Transformers
backend is ignored during normal execution. Only the explicit heuristic
compatibility backend may still annotate a lane.

Automatic and role-based placement use CURRENT capability inventory only.
UNKNOWN, unavailable workers, and STALE inventory fail closed for AUTO, ROLE,
worker-only, and model-only pins. Those still require Fabric to choose a
worker or a model. Only an explicit WORKER_MODEL pin (`--worker` plus
`--model-name`) may use STALE persistent inventory when the worker is
AVAILABLE and that exact model was previously observed.
The distributed capability graph projects CURRENT model facts only; a stale
worker may appear with `capability_inventory_status = STALE` and no model
entries.

Doctor, fleet role availability, and other batch diagnostics resolve every
configured role against one captured Fabric status. They do not call
`status()` once per role.

Exact-pin inference can be accepted as detached persistent Fabric work:

```bash
elh submit 'Reply with exactly: MARKER' --worker fabric-worker-01 --model-name granite3.3:2b --json
elh work status <work_id>
elh work result <work_id>
```

This uses Fabric `submit_execution` / `execution.status` / `execution.result`.
The initiating client may disconnect. Commons does not authorize execution.

Worker-local Ollama invocation emits `ELH_FABRIC_STAGE` lines
(`worker-started`, `provider-connecting`, `inference-started`,
`inference-completed`, `completed` / `failed`) so a still-running job is not an
empty `stdout=""`. `PYTHONUNBUFFERED=1` is set on those jobs.

`elh fabric refresh` records installed and currently loaded Ollama models from
the worker loopback API, including `/api/show` capabilities. A model appearing
in `ollama list` is not proof that it is loadable: use `elh residency warm
WORKER` or a small routed inference to verify the provider. HTTP 4xx/5xx bodies,
connection failures, and timeouts are retained as an unavailable observation;
the router will not select stale or unknown inventory. Persistent service
dispatch temporarily extends the short control-socket timeout for a bounded
job (never beyond the transport's 30-second ceiling), so cold model loads do
not get mislabeled as an immediate routing success.
When Ollama returns `HTTP 500: unable to load model` with a blob identity,
retain that diagnostic and have the operator verify disk/permissions and
re-pull the named model; Harness never deletes or silently replaces model
blobs.

Completed attempts show provider, worker, placement mode, precision, and Fabric
identities. They also record independent inference, workspace, and tool-execution
targets. The SQLite migration is additive and does not store prompt text by default.
Fabric's bounded execution record may retain the invocation output
needed for evidence; do not put secrets in model prompts or worker configuration.

When a model requests a tool, the remote model response returns to the local
harness. The local policy registry validates and executes the tool, and only the
next inference request may cross Fabric. Remote inference never grants a worker
access to the local workspace.

For an explicitly remote tool target, `FabricTargetToolExecutor` first applies the
same Harness command policy and approval decision. It currently accepts only Python
argv workloads through Fabric's worker-local `@python` alias. The consumer selects an
exact enrolled worker and an allowed workspace root; the adapter stages only that root
as an immutable content bundle, converts in-root absolute arguments to bundle-relative
paths, rejects POSIX and Windows drive/root/UNC/device forms plus mixed-separator
parent traversal, and requires a relative Python entry point to resolve inside the
selected bundle. Non-path CLI values such as URLs and `model:name` remain opaque. It then calls
`FabricClient.execute_target` with
the Harness consumer context and an identity-addressed record of the policy decision.

The adapter reads only public fleet and capability records. It does not receive worker
addresses, TLS material, registry paths, rendezvous sessions, or remote staging paths.
Fabric rechecks membership, presence, freshness, and runtime compatibility and returns
target admission and execution evidence. A denial, disconnect, or malformed result is
returned as a failed tool call; there is no controller-local or alternate-worker
fallback. The authorization identity is Harness provenance, not Fabric proof that a
semantic tool request was permitted. Automatic model-directed target choice and result
material import remain future policy work.

The immutable bundle and argv checks provide logical confinement, not an
operating-system sandbox. Current Fabric execution records separately report the
containment mode, provider, filesystem enforcement, and network enforcement.
Fabric-owned Fedora/Linux deployments may require bubblewrap and fail closed when it
is unavailable; `DECLARED_OFFLINE` execution then receives a network namespace.
An older or explicitly `compatibility-uncontained` worker still runs with the service
account's ambient filesystem/network authority. Harness must not infer containment
from bundle verification or a Fabric package version alone.

In `transitional` mode, persistent Fabric remains authoritative for membership,
presence, and fleet identity. Bounded execution and worker-local observations
come from the explicitly labeled embedded compatibility client and are reported
as `embedded-compatibility`; they do not overwrite persistent lifecycle facts.

See [DISTRIBUTED_CAPABILITY_FOUNDATION.md](DISTRIBUTED_CAPABILITY_FOUNDATION.md)
for inventory states, compatibility behavior, the capability graph, and target
separation.
See [COMMONS.md](COMMONS.md) for controller-local knowledge tools and evidence
translation.

## Tests and live smoke tests

The normal suite deliberately remains runnable without the optional Fabric
package. Fabric-only integration coverage is skipped when the dependency is not
installed, while disabled/unavailable behavior is still tested:

```bash
python -m unittest discover -s tests -v
```

With a sibling Fabric checkout installed, run the complete integration coverage:

```bash
PYTHONPATH=src:/path/to/mncs-fabric/src python -m pytest
```

The in-process test proves bounded bundle execution, loopback provider
invocation, placement admission, and returned Fabric evidence. A live test is
optional and must use already enrolled operator-configured workers and their
worker-local provider runtime. It must not change firewall, SSH trust, TLS,
drivers, or OS configuration. Report local/in-process and remote physical
evidence separately; no physical GPU or offload claim is made by the ordinary
suite.
# Persistent Fabric consumer boundary

Fabric is persistent infrastructure owned by `mncs-fabric-controller.service`.
MNCS Harness is an ordinary `FabricClient` consumer and never uses
`FabricAdminClient`. Service mode reads the shared consumer AF_UNIX socket and
closes only its own connection; Harness shutdown is not worker disconnect and
does not stop Fabric.

```toml
[fabric]
enabled = true
controller_mode = "service"
service_socket = "~/.local/state/mncs-fabric/controller.sock"
service_timeout_seconds = 5.0
consumer_identity = "mncs-harness"
```

`embedded` is an explicit compatibility mode that retains the historical
worker/registry setup. `transitional` remains an explicit compatibility mode for an
older Fabric contract and is clearly labeled in diagnostics/results.

Service mode reports the controller, fleet, execution, and inventory states
independently. A connected controller does not imply executable inference:
the static package contract is only a compatibility ceiling. Harness derives
inference dispatch, inventory, residency, and capability-ingestion support from the
live service projection and fails closed with `FABRIC_SERVICE_EXECUTION_UNSUPPORTED`
when a connected service does not advertise execution. A configured backend or
rendezvous worker can advertise those features without changing the Harness
routing/session boundary.
