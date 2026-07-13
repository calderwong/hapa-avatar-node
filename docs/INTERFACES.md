# Hapa Avatar Node Interface Contract

The node runs loopback-first at `http://127.0.0.1:8732`. `GET /health` is public; `/capabilities`, expand, status, preview, and export require `Authorization: Bearer <token>`. API discovery is available from FastAPI docs at `/docs`.

## CLI

Run `python3 -m hapa_avatar_node --help`. Supported commands are `serve`, `health`, `capabilities`, `preview`, `expand`, `run-lineage`, and `self-test`; `--base-url`, `--token`, and `--pretty` apply to remote calls.

## API and UI

The primary write is `POST /v1/expand/avatar`; view lineage through authenticated preview/export routes. The present UI surface is FastAPI documentation and preview/output routes, not a separate rich web workbench.

## Verification

Use `python3 -m compileall hapa_avatar_node` for the safe local check. `self-test --full` needs the configured upstream media service and may generate runtime artifacts.
