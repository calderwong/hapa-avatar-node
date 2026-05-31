# Hapa Avatar Node Agent Guide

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

## Verification

```bash
python -m compileall hapa_avatar_node
python -m hapa_avatar_node self-test
```

The cheap compile check is safe. Full generation self-test requires a reachable upstream media node and token.
