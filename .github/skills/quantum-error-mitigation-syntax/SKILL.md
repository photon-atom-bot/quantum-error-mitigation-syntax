---
name: quantum-error-mitigation-syntax
description: Use when changing or reviewing this repository’s consumer-side Q# error-mitigation syntax-check workflow, documentation, or reusable-validator/package integration.
---

# Quantum error-mitigation syntax consumer

Use this skill for work in `photon-atom-bot/quantum-error-mitigation-syntax`. The README describes this repository as an individual consumer of the owner’s reusable validator. It identifies upstream `WINDOWS-AI-QUANTUM-AGENT/AZURE/mitigation/ErrorMitigation.qs` at commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`, and describes a planned isolated QDK load/compile check for syntax. Treat those as documented intent, not proof that the current workflow or validator behaves that way.

## Workflow

1. Read `README.md` and the relevant files under `.github/workflows/` before editing. Keep changes within this consumer’s workflow and documentation unless the task explicitly expands scope.
2. For integration changes, verify the upstream file/revision and reusable-validator/package reference against the repository’s current documentation and the validator’s published documentation. Do not guess package exports, workflow inputs, reusable workflow identifiers, or the meaning of the mentioned 15 IDs. The README calls the `@main` reference provisional; do not silently present it as a stable release.
3. Make the smallest change that preserves the documented scope: syntax validation in an isolated project, not execution of the Q# operations. Keep the caller manually triggered (`workflow_dispatch`) unless a requested change explicitly calls for different triggers.
4. Verify statically first: review the diff, check YAML/workflow structure with available tooling, and check documentation references for consistency. Run only a documented Q# syntax/load/compile check when the required QDK environment and exact procedure are available; do not invent a command. Do not dispatch Actions or initiate quantum workloads without an explicit request.
5. Report what files and references were checked, the exact static or syntax checks actually run and their results, and anything not verified. Distinguish local checks from a completed Actions run.

## Boundaries and safety

- A syntax-only check does not establish runtime correctness, quantum results, mitigation effectiveness, Azure Quantum compatibility, or QPU/hardware behavior. Never claim those outcomes from compilation or static inspection.
- Do not broaden the work into a source-code audit or change the upstream Q# implementation unless specifically requested.
- For benchmark or performance work, do not launch expensive, repeated, cloud-backed, or hardware-affecting workloads unless explicitly asked. Prefer inspection or a clearly bounded static plan, and state when no benchmark was run.
- Do not claim tests, workflow results, or package capabilities without direct evidence; call out unavailable toolchains, provisional references, and unverified workflow status.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
