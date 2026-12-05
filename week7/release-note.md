# Release note — Purple Team 1 (SCC26)

Week-7 final `dev` → `main` release (week7 README §5).

**Scope of this release.** It ships the project as built and evidenced through
Week 5, plus the Week-6 reproducibility material. Per the captain decision of
2026-12-05 (see [`week6/rebuild-runbook.md`](../week6/rebuild-runbook.md) §0), the
destructive teardown/rebuild is **documented, not executed** in this window, so
all numbers below come from the **already-accepted Week-5 run manifests** — none
are post-rebuild, none are invented.

## Release identity
- **Final Git SHA:** the `dev` tip merged by the release PR below (pinned by that merge commit).
- **Release PR:** the reviewed `dev` → `main` PR (number recorded on merge).
- **Date:** 2026-12-05.
- **Exercise evidenced:** Week-5 Phase-1 detection/identification runs (defensive; the graded offensive half was deferred — see #103).

## Architecture summary
- **Cloud:** Sebowa OpenStack project — five VMs: `edge-01` (private-access/WireGuard + ingress entry, only floating IP), `api-lb-01` (HAProxy, K8s API LB), `k8s-cp-01` (control plane), `k8s-worker-01/02`. Cluster + management networks (logical/Terraform names only; no addresses in Git).
- **Substrate:** Terraform-declared infra; Ansible OS convergence; `kubeadm` Kubernetes; **Cilium** CNI.
- **Platform services:** Argo CD GitOps + Sealed Secrets; Cinder CSI persistence; Traefik + cert-manager (private `pt1-internal-ca`, internal domain `pt1.internal`).
- **Observability/security:** Prometheus + Grafana; Wazuh (host IDS); Suricata (network IDS).
- **Workloads:** Student Project Platform (frontend + Express API + Postgres); Agent Control Plane / Hermes + approved model serving; Week-5 detection workload.

## Accepted image digests
The evidence-run digests (what actually produced the Week-5 results) are recorded
in [`week6/images-and-runs.md`](../week6/images-and-runs.md), copied from the run
manifests. Headline entries:
- **Student Platform (evidence runs):** `ghcr.io/saxs-14/scc26-student-platform@sha256:7c936d7ad7fe3c9e45f02f8c42e04ee3f94dba7ad0fc30355eb5c9d72dea35dd`.
- **Student Platform (live now, post-runs redesign #151/#152):** `ghcr.io/saxs-14/scc26-student-platform:sha-031bfb5b243e@sha256:3565c565a6d3d4713225b3403057666ee48fd2537df44726fecc001c5f9db015`.
- **Agent Control Plane:** `ghcr.io/nyameko/agent-control-plane@sha256:b1289eab095fae443979d10ca1d5a27e8111a7689ddb346cb76ea7217e945bc4`; **Hermes:** `…agent-control-plane-hermes@sha256:73fbc34301e9cd700e6fbb5cb6ba1f46018e1a9c22a439fdda5f81c56433f9c5`.
- **Model serving:** `ghcr.io/saxs-14/scc26-model-server@sha256:1c05eb08dfc16bdb05e0eef5e3cef630259e9dadffe48ac1bcf93154145d394a`; **LiteLLM:** `…litellm-non_root@sha256:5bb1d45eefe9b8bdc8d1b34617b8112d03bfc78fc247bea62d7ebd89918c875c`.
- Full list (Postgres, Wazuh indexer/dashboard): `week6/images-and-runs.md`.

## Accepted experiment / run IDs
- `20261116T100522Z-w5-phase1-dryrun` (scan + SSH burst) and `20261116T112654Z-w5-phase1-httpsids` (HTTP signature set).
- Both pin frozen commit `bdb61ccfa71e6a8487bdbc0a2914b289acdabd67`; manifests under `project/runs/<run-id>/`.
- Paper/poster tables and figures regenerate from these manifests via `project/tools/w5paper.sh` (`w5figures.py`) — no hand-entered numbers.

## Component versions (instructor-frozen baseline — issue #29, confirmed)
- Terraform 1.16.5 (`required_version >= 1.9.0`), OpenStack provider 3.4.0, ansible-core 2.21.4 (+ ansible.posix 2.2.2, community.general 13.4.0), kubeseal CLI 0.40.0.
- **Kubernetes 1.36.4** (`kube_prereqs` / `kube_control_plane` role defaults; `kubeadm-init.yaml.j2`), **containerd 2.3.4** (`containerd` role), **Cilium 1.20.1** (`cilium_bootstrap` role + `gitops/resources/cilium/values.yaml`; cilium-cli v0.20.1).
- Argo CD v3.5.0, Sealed Secrets controller v0.39.1 (+ kubeseal CLI 0.40.0), Suricata 7.0.17, Wazuh 4.14.9.
- These match the instructor reference baseline recorded in **#29 (closed)**; the values are pinned in the Ansible roles above, so a rebuild reproduces them exactly.

## How to rebuild / how to clean up
- Teardown + rebuild procedure: [`week6/rebuild-runbook.md`](../week6/rebuild-runbook.md) (gate-by-gate; resource cleanup via the same declarative Terraform path, week7 README §6).
- Narrative reproducibility guide: [`docs/reproducibility-rebuild.md`](../docs/reproducibility-rebuild.md).
- Gate-0.3 artifact record (images + run IDs): [`week6/images-and-runs.md`](../week6/images-and-runs.md).

## Known limitations / deferred items
- **Reproducibility rebuild documented, not executed** this window (captain decision 2026-12-05, runbook §0). Procedure is complete and gated; a future authorized teardown follows it unchanged.
- **#103** — Week-5 Rules of Engagement / peer range / schedule: awaiting instructor; offensive half of Week 5 deferred.
- **#55** — public domain/TLS: running private `pt1-internal-ca` pending an instructor-approved public domain.
- **#79** — GHCR org package permission: worked around with a `saxs-14` `write:packages` PAT (repo secret `GHCR_TOKEN`); rotate on expiry.

## Sign-off
- **CI green** (ansible-lint, gitleaks secret-scan, terraform fmt/validate, yamllint, tooling unit tests, paper+poster compile, platform test + image build): ✅ on the release PR.
- **Secret scan:** gitleaks clean across history.
- **Conformance:** the live platform remained reachable via the documented verify path (from `k8s-cp-01`: Argo CD Synced/Healthy; platform responds) during the window; the minimum post-rebuild conformance test is N/A because no rebuild was executed.
- **Accepted project runs:** the two Week-5 runs above (pre-existing, not post-rebuild).
- **Captain approval:** Phathutshedzo Mamagau.
