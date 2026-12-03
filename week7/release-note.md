# Release note — Purple Team 1 (SCC26) — DRAFT

Draft scaffold for the Week-7 final `dev` → `main` release (week7 README §5).
Values marked **{finalize}** are filled at release time (after the Week-6 rebuild
and the final accepted run); do not invent numbers — populate only from accepted
run manifests, logs and telemetry.

## Release identity
- **Final Git SHA:** {finalize — `git rev-parse` of the released `dev` tip} (current `dev` tip: `90381ed9c86c`, 2026-12-04)
- **Release PR:** {finalize — the reviewed `dev` → `main` PR number}
- **Date / exercise:** {finalize}

## Architecture summary
- **Cloud:** Sebowa OpenStack project (`3ncryp3d`) — five VMs: `edge-01` (private-access/WireGuard + ingress entry), `api-lb-01` (HAProxy, K8s API LB), `k8s-cp-01` (control plane), `k8s-worker-01/02`. Networks `3ncryp3d-k8s` (cluster) + `3ncryp3d-mgmt` (management).
- **Substrate:** Terraform-declared infra; Ansible OS convergence; `kubeadm` Kubernetes; **Cilium** CNI.
- **Platform services:** Argo CD GitOps + Sealed Secrets; Cinder CSI persistence; Traefik + cert-manager (private `pt1-internal-ca`, internal domain `pt1.internal`).
- **Observability/security:** Prometheus + Grafana; Wazuh; Suricata.
- **Workloads:** Student Project Platform (Astro static frontend + Express API + Postgres); Agent Control Plane / Hermes + approved model serving; Week-5 project workload.

## Pinned images (immutable digests)
- **Student Platform:** `ghcr.io/saxs-14/scc26-student-platform:sha-031bfb5b243e@sha256:3565c565a6d3d4713225b3403057666ee48fd2537df44726fecc001c5f9db015` (5-screen frontend redesign, #151/#152 — live).
- **Model image / ACP:** {finalize — digests from the model-image / acp workflows at release}.

## Component versions (frozen baseline — see issue #29)
- Terraform 1.16.5, OpenStack provider 3.4.0, ansible-core 2.21.4, kubeseal 0.40.0.
- Kubernetes / containerd / Cilium: {finalize — confirm against the instructor-frozen baseline once #29 is answered}.

## Evidence / reproducibility
- Reproducibility guide: [`docs/reproducibility-rebuild.md`](../docs/reproducibility-rebuild.md).
- Week-6 teardown + rebuild runbook: [`week6/rebuild-runbook.md`](../week6/rebuild-runbook.md).
- Accepted run manifests: `evidence/runs/*` (Week-5 run IDs: {finalize}).
- Secret scan: gitleaks clean across history (Week-7 hygiene).

## Known limitations / deferred items
- **#103** — Week-5 Rules of Engagement / scenario / peer range / schedule: awaiting instructor; offensive half of Week 5 deferred until received.
- **#55** — public domain/TLS: running private `pt1-internal-ca` pending an instructor-approved public domain.
- **#79** — GHCR org package permission: worked around with a `saxs-14` `write:packages` PAT (repo secret `GHCR_TOKEN`); token rotation required on expiry.
- {finalize — any manual interventions surfaced by the rebuild, each tracked as a Week-7 issue/fix}.

## Sign-off
- CI green (ansible-lint, gitleaks, terraform, yamllint, platform test + image build): {finalize}
- Minimum conformance test passed after rebuild: {finalize}
- Final accepted project run produced post-rebuild: {finalize}
