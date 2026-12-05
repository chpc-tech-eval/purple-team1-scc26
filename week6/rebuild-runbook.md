# Week 6 — Reproducibility teardown + rebuild runbook

Operational companion to [`week6/README.md`](README.md). It sequences the full
destroy-and-rebuild of the Purple Team 1 cluster and maps every step to the
authoritative Week-1/Week-2 sections (we rebuild from **documentation, not
memory**). It does **not** replace those docs — follow the referenced section at
each step.

> **This is the one sanctioned teardown of the live production cluster.** It is an
> explicit, instructor-framed exception to the standing "keep everything on the
> servers" rule, and it is gated: the pre-flight below MUST be fully satisfied and
> the captain MUST give an explicit go **before any `terraform destroy`**. The
> cluster currently serves the live Student Platform (redesigned frontend image
> `sha-031bfb5b243e`) and 30+ days of Postgres data — a destroy without verified
> off-cluster backups is unrecoverable.

---

## 0. Pre-flight gates — ALL must be ticked before destroy

| # | Gate | Source | Status |
|---|------|--------|--------|
| 0.1 | **Freeze the baseline.** Record the exact accepted `dev` commit and a clean tree (`git rev-parse HEAD`, `git status --porcelain` empty). | week6 README "Freeze the candidate baseline" | `dev @ 90381ed9c86c` (2026-12-04) |
| 0.2 | **Back up recovery material OFF Git and OFF the cluster** (never commit): Terraform state/backend; OpenStack application credentials (`clouds.yaml`); SSH + WireGuard private keys (`~/.config/scc26-secrets/`); **Sealed Secrets** controller sealing key *or* the private re-seal source; Cinder credential source; Student Platform + ACP data (Postgres dumps); paper/poster figures. | week6 README "Back up recovery material" | ☐ |
| 0.3 | **Record immutable images + Week-5 run IDs** before teardown (image digests, `evidence/runs/*`). | week6 README | ✅ [`week6/images-and-runs.md`](images-and-runs.md) |
| 0.4 | **Choose the Sealed Secrets recovery path** (instructor-approved): **(a) DR restore** — back up/restore the controller sealing key so existing `SealedSecret`s still decrypt; or **(b) fresh re-seal** — accept a new key, fetch the new public cert, re-seal from protected private source. Record which. | week6 README "Sealed Secrets choice"; week2 §12 | ☐ (needs instructor) |
| 0.5 | **Instructor sign-off** on RC branch (only if asked), backup policy, and the SealedSecrets path. | week6 README | ☐ |
| 0.6 | **Explicit captain go.** No destroy proceeds until 0.1–0.5 are done and the captain authorizes it in writing. | standing rule | ☐ |

> **Decision — 2026-12-05 (captain).** The destructive teardown/rebuild in §1–§2
> is **documented but NOT executed in this assessment window.** Reasons: (a) the
> instructor-dependent gates 0.4–0.5 (Sealed-Secrets recovery path + sign-off)
> are unresolved and we are not escalating to the instructor; (b) gate 0.2 requires
> moving private keys and credentials off-cluster, which the team performs directly
> (not via an automated agent); (c) assessment is GitHub repo activity, and a
> destroy of the live platform (30+ days of data) is irreversible for no graded
> gain. **Reproducibility is therefore shipped as documentation** — this runbook +
> [`week6/images-and-runs.md`](images-and-runs.md) + [`docs/reproducibility-rebuild.md`](../docs/reproducibility-rebuild.md)
> — and the Week-7 release note records the same. Gates 0.2 / 0.4 / 0.5 / 0.6 stay
> open by design: if a real teardown is later authorized, satisfy them first and
> follow §1 onward unchanged.

---

## 1. Teardown (only after §0 passes)

```text
RUN ON: WORKSTATION
1. terraform plan -destroy        # review every line carefully
2. terraform destroy              # execute the reviewed plan
3. prove resources are gone       # openstack server/network/volume list — expect empty
```
Reference the Week-1 Terraform ownership notes (week1 §6–9) so you know exactly
what is in scope for destruction.

---

## 2. Rebuild order (map to Week-1/2 sections)

Rebuild in this exact order; validate each stage before the next. Time each major
stage and **log every undocumented manual intervention** — each one becomes a
Week-7 fix (§ below).

| Stage | What | Authoritative steps |
|------|------|---------------------|
| 1 | `terraform apply` from clean desired state | week1 Part C §7–9 |
| 2 | Independently verify OpenStack; no-change plan | week1 §10–11 |
| 3 | Prove edge reachable; build private Ansible inventory | week1 Part D §12–15 |
| 4 | Ansible base bootstrap (all five hosts) | week1 Part E §16–19 |
| 5 | Edge private-access path (WireGuard/DNS/firewall); prove WG before closing bootstrap SSH | week1 Part F §20–22 |
| 6 | HAProxy — stable Kubernetes API LB | week1 Part G §23–24 |
| 7 | Kubernetes host prerequisites | week2 Part A §1–3 |
| 8 | `kubeadm` bootstrap + join workers | week2 Part B §4–6 |
| 9 | Cilium (instructor-pinned baseline) | week2 Part C §7–9 |
| 10 | Argo CD + Sealed Secrets controller **(+ chosen recovery path from §0.4)** | week2 Part D §10–12 |
| 11 | Cinder CSI persistence (write → recreate → read) | week2 Part E §13–16 |
| 12 | Traefik / cert-manager / DNS / TLS | week2 Part F §17–18 |
| 13 | Monitoring + security services (Prometheus/Grafana, Wazuh, Suricata) | `gitops/applications/monitoring.yaml`; week3 observability/security |
| 14 | Student Project Platform (redesigned frontend, image `sha-031bfb5b243e`) | `gitops/resources/student-platform/` |
| 15 | ACP / Hermes | `gitops/resources/agent-control-plane/` |
| 16 | Week-5 project workload | week5 runbook |

---

## 3. Minimum conformance test after rebuild

(Verbatim from week6 README — every line must pass.)

```text
OpenStack topology matches documented design
WireGuard/private admin path works
Kubernetes API + nodes + Cilium healthy
Cinder can provision a fresh PVC
Argo reconciles team repo/dev
Prometheus has live targets
Wazuh/Suricata path passes a benign smoke test
Student Platform login and DB persistence work
ACP diagnostic reaches approved model and persists history
Week-5 project MVP produces at least one accepted run
```

Verify the Student Platform exactly as in
[`docs/`](../docs) / the platform verify path: from `k8s-cp-01`, Argo
`Synced/Healthy`, correct image digest on the pods, `/` renders the sign-in page
with the CSP header, and `/metrics` scrapes.

---

## 4. After rebuild → Week 7

Every undocumented manual step recorded in §2 is a defect. For each, open a
Week-7 issue and convert it to automation, documentation, an explicit
prerequisite, or a tracked known-limitation (week7 README §1). Produce **one
final accepted project run** after the rebuild for the paper's Results.
