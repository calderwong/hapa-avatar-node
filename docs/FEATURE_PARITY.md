# Avatar lineage interfaces

Use `python -m hapa_avatar_node` before the commands below. The [service](../hapa_avatar_node/app.py) links to API documentation. The [CLI](../hapa_avatar_node/cli.py) and a connected registry are the operator routes. This distribution has no dedicated lineage editor.

| Capability | API | CLI | UI | Data source | Auth | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Discover availability | `GET /health`, `GET /capabilities` | `health`, `capabilities` | API docs | Service and upstream media capabilities | Health is public. Capabilities require a local bearer. | Compare local readiness with the upstream result before starting work. | partial |
| Expand a seed | `POST /v1/expand/avatar` | `expand NAME` | Agent Registry can initiate expansion | Authorized seed and media service | Bearer and separate upstream access | Use [self-test](../hapa_avatar_node/self_test.py) for fixtures. Full inference needs models, approval and storage. | partial |
| Follow a job | `GET /v1/status/{job_id}` | No separate status command | Registry can poll linked jobs | In-process job state | Bearer | Retain the returned ID. A pending job cannot certify assets. | partial |
| Read a result | `GET /v1/preview/{avatar_name}`, `POST /v1/export/{avatar_name}` | `preview NAME` | Registry Preview or Export | Saved lineage and Card metadata | Bearer | Compare returned references. Export currently returns the preview payload and does not prove delivery. | partial |
