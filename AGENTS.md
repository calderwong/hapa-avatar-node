# Hapa Avatar Node Agent Guide

<!-- HAPA_ECOSYSTEM_AGENT_CONTEXT_START -->
## Ecosystem stage and claim discipline

- Treat this repository's Hapa-facing work as **First Pass / Prototype Stage** unless the owning docs explicitly declare a narrower, evidence-backed maturity for the capability in scope. Never imply a general stability, compatibility, availability, support, or production-readiness guarantee.
- `Core` means important to current ecosystem operation, not production-ready. Preserve explicit local states such as released, verified, MVP, scaffold, deprecated, or archive/reference, and keep each claim bounded to its evidence.
- Use Hapa as an artist kit: apps/nodes are work surfaces or specialized paints, Cards/Decks are reusable swatches and recipes, agents are paintbrushes, and protocols keep the canvas attributable and reversible. Begin from the nearest existing app, Card, agent pattern, or protocol as a jump-off point; inspect it, adapt it, verify it, and write useful evidence back.
- Preserve origin ownership, custody, authority, privacy, licenses, upstream attribution, and lineage. Hapa presence or integration never transfers upstream ownership.
- The open invite to for-profit and nonprofit teams is exploratory. Do not imply partnership, endorsement, acceptance, compatibility, decentralization, funding, nonprofit status, commerce capability, or commercial terms without separate evidence and explicit human approval.
- Canonical guidance: `$HAPA_FRONT_DOOR_ROOT/docs/ECOSYSTEM_STAGE_AND_PARTICIPATION.md` ([public copy](https://github.com/calderwong/hapa/blob/main/docs/ECOSYSTEM_STAGE_AND_PARTICIPATION.md)).
<!-- HAPA_ECOSYSTEM_AGENT_CONTEXT_END -->

## Node Role

`hapa-avatar-node` is the local Avatar / Phamiliar lineage node. It expands avatar seed prompts or images into generated avatar variants, pose derivatives, lineage metadata, and card-compatible export records.

## Source Of Truth

- `README.md` defines the verified API, CLI, upstream media dependency, output layout, and security notes.
- `hapa_avatar_node/` owns the FastAPI service, CLI, config, auth, jobs, upstream client, lineage, and export behavior.
- Local protocol docs such as `avatar_lineage_node_surface_spec.md`, `zimage_lineage_pipeline.md`, and `hapa_card_prompting_protocol.md` preserve design intent.
- `SECURITY.md` defines publication secret checks.

## Safe Edit Boundaries

- Keep the service loopback-first and bearer-token gated for capability and generation routes.
- Do not commit `.node_token`, upstream media tokens, generated avatar media, runtime JSON, self-test artifacts, or private seed images.
- Preserve lineage metadata and prompt provenance when moving generated assets to the vault.
- Keep upstream media-node failures explicit; do not silently mark generation as successful when the upstream call failed.
- Treat `media/avatars/` as runtime/vault content unless a sanitized tiny fixture is intentionally added.

## Hapa Connectivity

- Reads avatar names, seed prompts/images, generation parameters, and upstream media-node responses.
- Produces base images, variants, pose images, `lineage.json`, and card bundle metadata.
- Related nodes: `hapa-mlx-station`, `hapa-agent-registry-node`, `hapa-anvil-node`, `hapa-lance-node`, Hapa wiki, and Hapa avatar/Phamiliar docs.
- Generated media belongs in `hapa-vault` or Hypercore transfer batches with manifest pointers retained in source docs.

## Completion Commit Protocol

- A source or documentation task is not complete until its scoped changes have passed the required verification and are recorded in a focused commit.
- Before committing, inspect `git status` and the staged diff. Stage only intended source, documentation, tests, and approved fixtures; never sweep unrelated or pre-existing work into the commit.
- Never commit credentials, runtime state, local databases or logs, generated media or build outputs, private source payloads, or workstation-specific paths.
- Use a commit message that names the completed capability and verification. Preserve the repository's configured identity and never rewrite global Git identity.
- Push what you commit, at once. Code and documentation always sync to this repository's home on GitHub, public or private, and nobody asks Calder about it. Data that a running copy made follows `.hapa/sync.json`; without a rule it stays. Keys never go. Never force. The rule: [Code, documentation and data](https://github.com/calderwong/hapa/blob/main/docs/CODE_DOCS_AND_DATA.md).
- If verification fails or a safe focused commit cannot be created, the task is not done: leave the affected work uncommitted and report the blocker explicitly.

## Verification

```bash
python -m compileall hapa_avatar_node
python -m hapa_avatar_node self-test
```

The cheap compile check is safe. Full generation self-test requires a reachable upstream media node and token.


## New Application Build Gate

Whenever an agent picks up, resumes, or receives a handoff for a new application build task, it MUST complete this gate before implementation:

1. Re-read `$HAPA_FRONT_DOOR_ROOT/docs/HAPA_PROTOCOL_STANDARDS.md` on every pickup, resume, or handoff; a prior task review does not carry forward.
2. Confirm the intended app root and repository boundary. Every new standalone app MUST be initialized as its own Git repository before implementation files are created. If the app intentionally belongs in a monorepo, verify that the app path is tracked by that repository before implementation; do not create an accidental nested repository.
3. Inspect `git status --short --branch`, then establish or update the app README and `AGENTS.md` so Hapa standards remain visible inside the repository.
4. Record the standards review and verified repository root in the task, handoff, session note, or append-only board evidence.
