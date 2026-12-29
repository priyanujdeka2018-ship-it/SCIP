---
name: verify
description: Launch the SCIP FastAPI backend and drive it over HTTP to verify backend changes.
---
# Verify the SCIP backend

Setup (keep the venv and any workbooks outside the repo):

    python3 -m venv <scratch>/venv && <scratch>/venv/bin/pip install -r go-live-rc1/requirements.txt

Launch from `go-live-rc1/Backend` (modules import each other by bare name):

    SCIP_ENV=local SCIP_AUTH_MODE=local_dev SCIP_LOCAL_DEV_BYPASS=true \
    SCIP_SOURCE_ROOT=<dir with R-series workbooks, may be empty> \
    <scratch>/venv/bin/uvicorn main:app --host 127.0.0.1 --port 8101

Identity headers in local_dev: `x-scip-role`, `x-scip-actor-id`, `x-scip-collector-id`.
Local curl needs `--noproxy '*'` (quote the star).

Worth driving:
- `/command-centres`, `/forecast/month-end`, `/action-queues`, `/workflows`, and `/bootstrap`
  (`SCIP_ENABLE_BOOTSTRAP_ROUTE=true`) as `cco_gm_agm`, `collector_rm` and `board_cxo`; denials differ by role.
- `SCIP_ENABLE_GZIP=true`: compare `Accept-Encoding: gzip` with `identity`.
- `SCIP_AUTH_MODE=jwt`: everything but public paths is 401 without a token.
- `SCIP_CONCURRENT_BOOT=true SCIP_RSERIES_BOOTSTRAP=true` with no Drive folder set: `warmup_failed` envelope.
- A source root of non-xlsx files named `Rnn_*.xlsx`: how load errors surface.

Gotchas:
- An empty source root still returns 200s with null or blocked figures. It does not prove figures.
- An exception in any handler comes back as 401 `authentication_failed` (`auth.py` `rbac_middleware`).
