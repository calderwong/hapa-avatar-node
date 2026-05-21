# CAMPFIRE: Hapa Avatar Node

Campfire purpose: keep the next operator grounded in what is verified, what is inferred, and what still needs a smoke test before this node is treated as live infrastructure.

## Claim

Hapa Avatar Node is the local Hapa avatar/phamiliar lineage-expansion node. It wraps a FastAPI service and CLI around an upstream Hapa Media/Z-Image generator, then writes avatar image derivatives plus lineage/card metadata into repository-local media folders.

## Knowns verified from repository inspection

- Source package: `hapa_avatar_node/`.
- Entrypoint: `python -m hapa_avatar_node` delegates to `hapa_avatar_node.cli:main`.
- API app: `hapa_avatar_node.app:app`.
- Version: `0.1.0` in `hapa_avatar_node/__init__.py`.
- Runtime defaults: `127.0.0.1:8732` from `config.py`.
- Upstream default: `http://127.0.0.1:8726`.
- Auth: bearer token for `/capabilities` and expansion/preview/export/status endpoints; `.node_token` is a local secret and should not be committed.
- Public endpoint: `GET /health`.
- Output root: `media/avatars/<avatar_name>/`.
- Metadata outputs: `lineage.json` and `index.card.yaml`.
- Cheap verification: `python -m compileall hapa_avatar_node`.

## Unknowns / do-not-overclaim zone

- Whether the upstream media/Z-Image service is currently running.
- Whether the upstream token in the operator environment is valid.
- Whether full lineage generation succeeds on this machine today; run `python -m hapa_avatar_node self-test` only when the upstream service and token are available.
- Whether downstream registry/forge/card-library ingestion is implemented outside this repo. This repo currently exports local metadata and preview payloads; it does not prove a complete downstream ingest loop by itself.

## Five-vector Truth pass

- Possibility: If Hapa Media/Z-Image is reachable and tokened, this node can generate base/variant/pose assets and local card metadata.
- Absolute: The repository contains FastAPI routes, CLI commands, auth checks, config defaults, and lineage-writing code.
- Relative: Runtime readiness is true only under the condition that dependencies are installed and the upstream service/token are present.
- Probability: Based on code coherence and existing virtualenv artifacts, cheap import/compile readiness is high; full generation readiness remains unmeasured until a smoke test hits the upstream.
- Impossibility: Without one of `base_prompt`, `base_image_asset_id`, or `base_image_base64`, `run_lineage` cannot start; without an upstream token, generation from prompt/asset cannot complete.

## Operator commands

Install:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Serve:

```bash
python -m hapa_avatar_node serve
```

Health:

```bash
curl http://127.0.0.1:8732/health
```

Authenticated capability check:

```bash
python -m hapa_avatar_node --pretty --token "$(cat .node_token)" capabilities
```

Cheap syntax verification:

```bash
python -m compileall hapa_avatar_node
```

Generation self-test, only after upstream is available:

```bash
export HAPA_AVATAR_UPSTREAM_BASE_URL=http://127.0.0.1:8726
export HAPA_AVATAR_UPSTREAM_TOKEN=<upstream-token>
python -m hapa_avatar_node --pretty self-test
```

## Data boundaries

Do not commit:

- `.node_token`
- `.venv/`
- generated `media/avatars/` assets
- generated `artifacts/` reports/runtime files

Do commit:

- source code
- docs
- lightweight specs/protocol docs
- `.gitignore`
- project license

## Wiki links

- [[Nodes/Existing/hapa-avatar-node]]
- [[Nodes/Proposed/Media-Generation-Node]]
- [[Nodes/Proposed/Phamiliars-Companion-Node]]
- [[Nodes/Proposed/Name-Card-Identity-Node]]
- [[Cards/Index of Cards]]

## Licensing / attribution

Project-level license is MIT under Hapa.ai / Calder Wong. Contributors may opt into Bananas work-contribution tracking for attribution; Bananas records/credits work and does not alter the MIT license grant unless separately agreed.

## Next sharpening test

Run a real smoke sequence with the upstream media node online:

1. start Hapa Media/Z-Image on its expected port;
2. export a valid upstream token;
3. start this node;
4. call `/health`, `/capabilities`, and a tiny async `/v1/expand/avatar` request;
5. verify that `media/avatars/<name>/lineage.json` and `index.card.yaml` are created and previewable.
