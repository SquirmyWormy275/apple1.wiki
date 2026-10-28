<!-- Published from repository source 47e302586e3428c023e2603d5c75f835d34f6f5b; edit the canonical repository page. -->

# How the software fits together

The key design choice is to check execution independently of model-generated
claims. Model output is a proposal; the virtual world and experiment evaluator
produce the result that can be inspected.

```text
Experiment settings + model identity + seed
                    |
                    v
          Model proposes commands
                    |
                    v
          Parser checks the response
                    |
                    v
       Bounded virtual Apple-1 executes
                    |
                    v
     Family evaluator checks the outcome
                    |
                    v
  Transcripts + checkpoints + evidence records
                    |
                    v
          META/1 and verified exports
```

## Follow the implementation

| Layer | Responsibility | Read the code |
|---|---|---|
| Model adapters | Bound requests and support local, fixed-response, and replay providers | [models.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/models.py), [provider_factory.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/provider_factory.py) |
| Virtual world | Enforce the modeled memory and execution interface | [world.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/world.py) |
| Experiment logic | Define family objectives and deterministic evaluations | [family_runner.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/family_runner.py), [experiments.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/experiments.py) |
| Runtime and campaigns | Identify runs, preserve snapshots, checkpoint progress, and resume | [runtime.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/runtime.py), [campaign.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/campaign.py) |
| Evidence and export | Persist claim relationships and verify bundled files | [meta_store.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/meta_store.py), [bundle.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/bundle.py) |
| Operator application | Select models, manage workers, check resources, and inspect results | [application.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/application.py), [deployment.py](https://github.com/SquirmyWormy275/apple1/blob/main/neural1/deployment.py) |

The execution harness builds on [Py65](https://github.com/mnaberez/py65).
The project adds its constrained world, experiment controls, application,
evidence system, and lesson tooling. It does not claim electrical or
cycle-accurate emulation of the Replica.

## Why one shared runtime?

All five experiment families use common model records, snapshots, manifests,
and evidence conventions. That makes comparisons and recovery easier to inspect
than maintaining unrelated implementations for each experiment.
The [shared-runtime decision](https://github.com/SquirmyWormy275/apple1/blob/main/docs/neural1/decisions/ADR-0001-shared-virtual-runtime.md)
records the rationale.

For a deeper review, use the [system overview](https://github.com/SquirmyWormy275/apple1/blob/main/docs/neural1/architecture/system-overview.md),
[repository architecture](https://github.com/SquirmyWormy275/apple1/blob/main/docs/repository/architecture.md), and
[engineering highlights](https://github.com/SquirmyWormy275/apple1/wiki/Project-Highlights). For the commissioned Pi's actual
storage and startup behavior, use the
[deployment closeout](https://github.com/SquirmyWormy275/apple1/blob/main/docs/neural1/operations/pi-closeout-2026-09-10.md).

[Wiki home](https://github.com/SquirmyWormy275/apple1/wiki/Home) · [Previous: what is NEURAL1?](https://github.com/SquirmyWormy275/apple1/wiki/What-is-NEURAL1) · [Next: experiments](https://github.com/SquirmyWormy275/apple1/wiki/Experiments-and-Discoveries)
