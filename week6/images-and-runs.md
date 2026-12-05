# Week 6 — Gate 0.3: immutable images + accepted run IDs

Pre-teardown record of the exact artifacts behind the Week-5 evidence, so the
cluster can be rebuilt bit-for-bit (rebuild runbook gate **0.3**). This file is a
convenience index; the **authoritative** source is each run's committed
`manifest.yaml` (`spec.images`, `spec.git_sha`, `run_id`) — nothing here is
hand-authored data, it is copied from those manifests and must match them.

## Accepted Week-5 runs

| # | Run ID | Role | Frozen commit (`git_sha`) |
|---|--------|------|---------------------------|
| 1 | `20261116T100522Z-w5-phase1-dryrun`   | defend (dry-run: scan + SSH)   | `bdb61ccfa71e6a8487bdbc0a2914b289acdabd67` |
| 2 | `20261116T112654Z-w5-phase1-httpsids` | defend (HTTP signature set)    | `bdb61ccfa71e6a8487bdbc0a2914b289acdabd67` |

Each run pins its own commit in its manifest; both accepted runs were produced at
the same frozen `dev` commit above.

## Immutable image digests (identical across both runs)

Copied verbatim from `project/runs/<run>/manifest.yaml` → `spec.images`.

| Component | Image @ digest |
|-----------|----------------|
| student-platform | `ghcr.io/saxs-14/scc26-student-platform@sha256:7c936d7ad7fe3c9e45f02f8c42e04ee3f94dba7ad0fc30355eb5c9d72dea35dd` |
| student-platform-postgres | `docker.io/library/postgres@sha256:3645570cccdfa447589da9f57dd740faa29b30938e861289a5574b6ca6b03826` |
| agent-control-plane | `ghcr.io/nyameko/agent-control-plane@sha256:b1289eab095fae443979d10ca1d5a27e8111a7689ddb346cb76ea7217e945bc4` |
| agent-control-plane-hermes | `ghcr.io/nyameko/agent-control-plane-hermes@sha256:73fbc34301e9cd700e6fbb5cb6ba1f46018e1a9c22a439fdda5f81c56433f9c5` |
| agent-control-plane-postgres | `docker.io/library/postgres@sha256:a02db8cac496f15b094798a38254f14d6e00741f709360e5e00bb6668ea31636` |
| model-serving | `ghcr.io/saxs-14/scc26-model-server@sha256:1c05eb08dfc16bdb05e0eef5e3cef630259e9dadffe48ac1bcf93154145d394a` |
| model-serving-litellm | `ghcr.io/berriai/litellm-non_root@sha256:5bb1d45eefe9b8bdc8d1b34617b8112d03bfc78fc247bea62d7ebd89918c875c` |
| wazuh-dashboard | `docker.io/wazuh/wazuh-dashboard@sha256:e8e2340265feb6f61711d2ba460d04d2dea875ee46de26cd1832da2a3558a341` |
| wazuh-indexer | `docker.io/wazuh/wazuh-indexer@sha256:615465315b560d974100ea55bbe67efa72afc6490ef563d4d1bef127df0e98f6` |

> **Note — evidence digest vs. current live platform.** The `student-platform`
> digest above (`…7c936d7a…`) is what served the Week-5 runs. The platform image
> running **now** after the later 5-screen redesign (#151/#152) is a different
> digest (`sha-031bfb5b243e@sha256:3565c565…`, recorded in the Week-7 release
> note). They are intentionally distinct: this file pins what produced the
> evidence, not what is live today.

## How to re-verify this record

```bash
# RUN ON: WORKSTATION (repo checkout)
for r in project/runs/20261116T100522Z-w5-phase1-dryrun \
         project/runs/20261116T112654Z-w5-phase1-httpsids; do
  echo "== $r =="
  grep -E 'run_id|git_sha' "$r/manifest.yaml"
  sed -n '/images:/,/^[^ ]/p' "$r/manifest.yaml"
done
```

Evidence-file integrity (per-artifact SHA-256) lives in the same manifests under
`evidence:` and is validated against schema `scc26-week5-run/1` by
`project/tools/w5run.py`.
