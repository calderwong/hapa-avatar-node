# Hapa Avatar Node

<!-- HAPA_ECOSYSTEM_CONTEXT_START -->
## Hapa ecosystem context

Unless this repository explicitly declares a narrower, evidence-backed maturity for a particular capability, treat its Hapa-facing work as **First Pass / Prototype Stage**. Interfaces and workflows may change. There is no general promise of stability, compatibility, uptime, production support, or fitness for a particular use. A label such as **Core** describes current ecosystem importance, not production readiness; a declared release, verified state, MVP, scaffold, or archive status applies only to the named surface and supporting evidence.

Use Hapa as an artist kit. Apps and nodes are work surfaces or specialized paints; Cards and Decks are reusable swatches, recipes, constraints, and remembered techniques; agents are paintbrushes that apply and combine them; Hapa protocols keep the canvas attributable, bounded, and reversible. Start from the closest existing app, Card, agent pattern, or protocol as a **jump-off point**, adapt that pre-existing wisdom to the new problem, verify the result, and preserve source ownership, custody, licenses, attribution, and lineage.

Calder welcomes **for-profit and nonprofit teams and organizations** to suggest a clearly attributed ecosystem presence, service integration, public-interest pilot, connector, Card/Deck, agent route, or future decentralized-commerce experiment. This is an open invitation to explore, not a promise of partnership, acceptance, compatibility, decentralization, funding, commerce capability, or commercial outcome. Canonical guidance: `$HAPA_FRONT_DOOR_ROOT/docs/ECOSYSTEM_STAGE_AND_PARTICIPATION.md` ([public copy](https://github.com/calderwong/hapa/blob/main/docs/ECOSYSTEM_STAGE_AND_PARTICIPATION.md)).
<!-- HAPA_ECOSYSTEM_CONTEXT_END -->

[Interface coverage and verification](docs/FEATURE_PARITY.md)

Hapa Avatar Node is a local-first Python/FastAPI service for expanding a single avatar seed into a Hapa avatar/phamiliar lineage: a base image, visual variants, pose derivatives, lineage metadata, and index-card bundle data.

Truth status: this README separates verified repository facts from inferred ecosystem role. The code was inspected on 2026-05-21. Runtime health was not claimed until a smoke command is run in the local environment.

**Ecosystem context for direct arrivals:** The avatar node is one piece of the creative pipeline. For the full constellation map, practical quickstart, architecture, and glossary, start at the **Hapa front door**:

- `$HAPA_DESKTOP_ROOT/hapa/README.md`
- `docs/NEW_AGENT_QUICKSTART.md` (recommended)
- `docs/ECOSYSTEM_ARCHITECTURE.md`, `docs/GLOSSARY.md`, `docs/BLACK_HORIZON_FLEET_OPERATOR_GUIDE.md`

## Verified repository facts

- Language/runtime: Python package under `hapa_avatar_node/`.
- Web/API framework: FastAPI plus Uvicorn (`requirements.txt`).
- Default bind address: `127.0.0.1` via `HAPA_AVATAR_NODE_HOST`.
- Default port in code: `8732` via `HAPA_AVATAR_NODE_PORT`.
- Default upstream Z-Image/media endpoint: `http://127.0.0.1:8726`.
- Local auth: bearer token generated or read from `.node_token`; `/health` is public, capability and `/v1/*` endpoints require bearer auth.
- Runtime marker: `artifacts/runtime/hapa_avatar_node_runtime.json` is written when the FastAPI lifespan starts.
- Output root: `media/avatars/<avatar_name>/`.
- Primary generated artifacts: image files, `lineage.json`, and `index.card.yaml`.
- Cheap verification command: `python -m compileall hapa_avatar_node`.
- Self-test command exists, but full generation requires an upstream media/Z-Image token and reachable upstream service.

## Inferred Hapa ecosystem role

Inside the Hapa node ecosystem, this repo is the Avatar / Phamiliar embodiment node. It sits between the media-generation layer and the Hapa card/identity layers:

- accepts avatar seed data and prompt intent;
- delegates image generation to the upstream Hapa Media/Z-Image node;
- records lineage/provenance for generated avatar assets;
- emits card-compatible metadata for downstream library, registry, forge, or wiki surfaces.

Related wiki anchors:

- `../Hapa_Worldbuilding_Wiki/Nodes/Existing/hapa-avatar-node.md`
- `../Hapa_Worldbuilding_Wiki/Nodes/Proposed/Media-Generation-Node.md`
- `../Hapa_Worldbuilding_Wiki/Nodes/Proposed/Phamiliars-Companion-Node.md`
- `../Hapa_Worldbuilding_Wiki/Nodes/Proposed/Name-Card-Identity-Node.md`
- `../Hapa_Worldbuilding_Wiki/Cards/Index of Cards.md`

## Install

```bash
cd ${HAPA_NODE_ROOT}
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Configuration

```bash
# Local service
export HAPA_AVATAR_NODE_HOST=127.0.0.1
export HAPA_AVATAR_NODE_PORT=8732
export HAPA_AVATAR_NODE_TOKEN=<local-avatar-node-token>   # optional; generated into .node_token if unset

# Upstream Hapa Media / Z-Image node
export HAPA_AVATAR_UPSTREAM_BASE_URL=http://127.0.0.1:8726
export HAPA_AVATAR_UPSTREAM_TOKEN=<upstream-media-node-token>

# Compatibility env names accepted by config.py
export HAPA_MEDIA_HUB_BASE_URL=http://127.0.0.1:8726
export HAPA_MEDIA_HUB_TOKEN=<upstream-media-node-token>
export HAPA_MEDIA_NODE_BASE_URL=http://127.0.0.1:8726
export HAPA_MEDIA_NODE_TOKEN=<upstream-media-node-token>
```

Security notes:

- The service is loopback-only by default.
- `/health` is unauthenticated by design.
- `/capabilities`, `/expand/avatar`, `/v1/expand/avatar`, `/status/{job_id}`, `/v1/status/{job_id}`, `/preview/{avatar_name}`, `/v1/preview/{avatar_name}`, `/export/{avatar_name}`, and `/v1/export/{avatar_name}` require `Authorization: Bearer <token>`.
- Query-token auth is disabled by default and only enabled if `HAPA_AVATAR_ALLOW_QUERY_TOKEN` or `HAPA_AVATAR_NODE_ALLOW_QUERY_TOKEN` is truthy.
- Do not commit `.node_token`, generated media, or runtime artifacts.

## Run

Start the local API server:

```bash
source .venv/bin/activate
python -m hapa_avatar_node serve
```

Check the public health endpoint from another shell:

```bash
curl http://127.0.0.1:8732/health
```

Use the CLI against the running server:

```bash
python -m hapa_avatar_node --pretty health
python -m hapa_avatar_node --pretty --token "$(cat .node_token)" capabilities
```

## API surface

Public:

- `GET /` redirects to FastAPI docs.
- `GET /health` returns service name, version, host, port, and upstream base URL.

Authenticated:

- `GET /capabilities` reports node endpoints and attempts to read upstream capabilities.
- `POST /expand/avatar` and `POST /v1/expand/avatar` start lineage expansion.
- `GET /status/{job_id}` and `GET /v1/status/{job_id}` read async job state.
- `GET /preview/{avatar_name}` and `GET /v1/preview/{avatar_name}` read generated lineage/card metadata.
- `POST /export/{avatar_name}` and `POST /v1/export/{avatar_name}` currently return the same payload as preview.

Example expansion request:

```bash
TOKEN="$(cat .node_token)"
curl -sS \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "avatar_name": "aethel",
    "base_prompt": "avatar portrait, full body, clean background, cinematic lighting",
    "model": "z-image-turbo",
    "steps": 2,
    "width": 512,
    "height": 512,
    "async_mode": true
  }' \
  http://127.0.0.1:8732/v1/expand/avatar
```

## CLI commands

```bash
python -m hapa_avatar_node serve [--reload]
python -m hapa_avatar_node health
python -m hapa_avatar_node capabilities
python -m hapa_avatar_node expand <avatar_name> [--base-prompt "..."] [--async]
python -m hapa_avatar_node run-lineage <avatar_name> --base-prompt "..."
python -m hapa_avatar_node preview <avatar_name>
python -m hapa_avatar_node self-test [--full]
```

`self-test` writes `artifacts/self_test/avatar_self_test_<run_id>.json`. The cheap/non-image verification path is `python -m compileall hapa_avatar_node`; the generation self-test needs the upstream token and service.

## Inputs and outputs

Inputs accepted by the API/model layer:

- `avatar_name` (required)
- one of `base_prompt`, `base_image_asset_id`, or `base_image_base64`
- model/generation controls: `model`, `negative_prompt`, `steps`, `seed`, `width`, `height`, `quantize`, `guidance`, `low_ram`, `image_strength`
- optional custom `variants` and `poses`
- `async_mode`, `timeout_seconds`, `poll_interval_seconds`

Default lineage shape from code:

- 7 style variants when `variants` is omitted;
- 9 poses per variant when `poses` is omitted;
- base plus variant plus pose metadata in `lineage.json`;
- card bundle data in `index.card.yaml` (currently written as JSON-formatted text at that path).

Output layout:

```text
media/avatars/<avatar_name>/
  base.<png|jpg|webp|img>
  variant_<variant_id>_<slug>.<ext>
  variant_<variant_id>_p_<pose_id>_<pose_slug>.<ext>
  lineage.json
  index.card.yaml
```

## Local documentation map

- `avatar_lineage_node_surface_spec.md` — broader UI/node surface concept.
- `zimage_lineage_pipeline.md` — pipeline intent for avatar-to-phamiliar expansion.
- `hapa_card_prompting_protocol.md` — prompt quality guidance for card imagery.
- `hapa_protocol_zimage_prompts.md` — Z-Image prompt patterns for Hapa UI/card imagery.
- `GRAVITY_PROTOCOL_README.md` — Gravity UI protocol background.
- `CAMPFIRE.md` — operator-facing node handoff and current truth map.

## License and attribution

Project-level license: MIT, copyright Hapa.ai / Calder Wong.

Contributors may also opt into Bananas work-contribution tracking for attribution. Bananas is an attribution/accounting layer for recognizing contributions; it does not replace the MIT license grant unless a separate written agreement says otherwise.

Third-party dependencies keep their own licenses. Do not remove upstream notices from vendored or installed packages.


<!-- HAPA-README-QUALITY-PASS-2026-05-22 -->

## Hapa ecosystem context

<p>
  <img src="docs/assets/hapa-ecosystem-context/overview.jpg" alt="Hapa ecosystem context visual showing modular nodes, human and AI-agent interfaces, Hapa Cards, avatar-agents, Second Brain, and wiki enrichment loop" width="100%">
</p>

### Shared ecosystem pattern

Hapa is built as a constellation of modular nodes. Each node owns a focused capability, but participates in a shared protocol for provenance, handoff, cards, memory, and operations.

Every node is designed for both human operators and AI agents. The target contract is three surfaces: a UI for direct human review/control, an API for node-to-node and agent calls, and a CLI for scripted runs, audits, and handoffs. Individual repos may be at different maturity levels, but the public contract is that humans and agents can inspect, operate, and verify the node.

Hapa nodes power AI agents and avatar-agents that build new nodes and enhance existing ones. As work moves through the ecosystem, it is mined for utility, wisdom, and repeatable logic, then distilled into Hapa Cards: portable packets of skills, context, memories, and operational patterns.

Humans and AIs use Hapa Cards to discuss, ideate, prototype, and deploy increasingly complex workflows through a playable, card-collecting mechanic. Collaboration history, skills, work artifacts, and canonical decisions are stored in [hapa-second-brain](https://github.com/calderwong/hapa-second-brain), enriched into [Hapa Worldbuilding Wiki](https://github.com/calderwong/hapa-worldbuilding-wiki) entries, and converted back into cards. Avatar-agents can also be combined or specialized into purpose-built identities with their own storage, lore, canon, card decks, skills, and protocols.

### Purpose

Avatar/phamiliar lineage prototype for generating, tracking, and exporting character/avatar variants and metadata.

### Current status

- Status: **prototype avatar/media node**.
- Local source root: `${HAPA_NODE_ROOT}`.
- This README is intended to be useful to both human operators and future agents: it should explain what the node is for, what it consumes, what it emits, how it connects to other Hapa nodes, and what should stay out of git.

### Inputs

- Avatar specs, lineage prompts, pose/variant requests, source images or generated media

### Outputs

- Avatar images, metadata manifests, preview/export artifacts, and bridgeable forge records

### Interfaces

- Pipeline specs, generated media folders, metadata manifests, potential API/preview endpoints

### Related Hapa nodes

- [Hapa AG / Dev Proto](https://github.com/calderwong/hapa-dev-proto-private) — Primary local-first app; many nodes feed it cards, assets, chat, debug, or projection data.
- [Hapa Worldbuilding Wiki](https://github.com/calderwong/hapa-worldbuilding-wiki) — Canonical Markdown graph for lore, nodes, names, cards, systems, and provenance.
- [Overwatch](https://github.com/calderwong/overwatch) — Operations map: inventory, source index, task inbox, protocols, and runbooks.
- [Hapa Telemetry Node](https://github.com/calderwong/hapa-telemetry-node) — Discovery/monitoring hub for node health, capabilities, launchers, and relationships.
- [Hapa Keys Node](https://github.com/calderwong/hapa-keys-node) — Local key vault used by authenticated nodes and tools.
- [Hapa Lore Node](https://github.com/calderwong/hapa-lore-node) — Chronicle/canon service for daily progress, lore, and searchable wisdom.
- [Hapa Anvil Node](https://github.com/calderwong/hapa-anvil-node) — Card standardization/evaluation/forge node for turning raw card ideas into usable artifacts.
- [Hapa Janus World Node](https://github.com/calderwong/hapa-janus-world-node) — World-state truth kernel and event tape for Janus/desktop simulation work.
- [Hapa MLX Station](https://github.com/calderwong/hapa-mlx-station) — Apple Silicon media-generation station that produces visual/audio assets for cards, wiki, and production runs.
- [Hapa Lance Node](https://github.com/calderwong/hapa-lance-node) — Local indexing/projection layer for cards, wiki chunks, embeddings, and multimodal records.

### Operating contract

- Treat generated media, local databases, model weights, dependency folders, build outputs, app bundles, and secrets as runtime artifacts unless this README explicitly says otherwise.
- Prefer loopback/local operation first; expose network services only with explicit auth and operator intent.
- When this node produces artifacts for another node, record enough provenance for the receiving node or wiki page to recover the source path, command, prompt, or API request.
- Keep `README.md`, `LICENSE`, `NOTICE.md` where applicable, and repo-local screenshots current as the node evolves.

<!-- HAPA_NODE_ATLAS_DEMO:START -->
## See It In Action

<a href="https://calderwong.github.io/hapa-node-atlas/">
  <img src="https://calderwong.github.io/hapa-node-atlas/assets/atalas-hero-loop-poster.jpg" alt="Hapa Node Atlas live demo" width="360">
</a>

[Open the Hapa Node Atlas demo](https://calderwong.github.io/hapa-node-atlas/)
<!-- HAPA_NODE_ATLAS_DEMO:END -->

See the [source documentation index](docs/INDEX.md) for interfaces and ownership.
