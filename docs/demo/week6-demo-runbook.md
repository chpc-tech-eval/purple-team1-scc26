# Demo: Week-6 runbook (publication + reproducibility)

About 20–25 minutes, two presenters. Week 6 is **not** "show the cluster that has
survived since Week 2" — it is "demonstrate that the system can be reconstructed
from its declared sources and that every number we publish traces to a captured
artifact." Every command is read-only unless marked **RUN (writes)**.

Evidence index: [`evidence/runs/`](../../evidence/runs/README.md); run manifests:
`project/runs/<run-id>/`; paper/poster: [`paper/`](../../paper/README.md),
[`poster/`](../../poster/README.md); reproducibility: [`docs/reproducibility-rebuild.md`](../reproducibility-rebuild.md),
[`week6/rebuild-runbook.md`](../../week6/rebuild-runbook.md).

## Before you share your screen

- VPN up; log in as **yourself** (`ssh <name>@<host>`), not `rocky`.
- **Never show** tfvars, the private inventory, `~/.config/scc26-secrets/`, kubeconfigs, Grafana/Wazuh/platform passwords, or `kubectl get secret -o yaml`. Use host names, not addresses.
- Read times from the **server** clock (`date -u` on edge-01); it is NTP-synced.
- Have the GitHub repo and the **v1.0 release** page open in a browser over the VPN.

## 1. The claim (Phathutshedzo, ~2 min)

State it plainly: *"Nothing on our paper or poster is hand-typed. Every figure and
table is generated from committed run manifests, and the cluster itself is
described well enough to rebuild from Git, not memory."* Show the poster's
reproducibility strip (three QRs: Repository · Reproduce · Read the paper).

## 2. Regenerate the paper/poster numbers from Git (Phathutshedzo, ~6 min)

The headline. Regenerate every Week-5 figure and table from the committed run
directories and show the working tree does **not** change — i.e. what is committed
is exactly what the manifests produce.

```bash
# RUN ON: WORKSTATION (clean checkout of the released main)
git switch main && git pull --ff-only
git rev-parse --short HEAD                      # the released SHA
project/tools/w5paper.sh                         # regenerate from every committed run
git status --porcelain paper/figures/week5       # EXPECT: empty — bit-identical to committed
```

If `git status` prints nothing, the figures/tables on the paper and poster are
reproducible by construction. (The script first runs `w5run.py validate --stage
final` on each manifest, so a malformed run would stop here.)

## 3. Provenance of one run (Olerato, ~5 min)

```bash
# RUN ON: WORKSTATION
ls project/runs                                  # the accepted runs + _template + recertification
R=project/runs/20261116T112654Z-w5-phase1-httpsids
python project/tools/w5run.py validate $R/manifest.yaml --stage final && echo VALID
python project/tools/w5run.py metrics   $R/manifest.yaml          # the same numbers the table shows
```

Open `$R/manifest.yaml` (safe to show — commit SHA, image digests, UTC window and a
SHA-256 per evidence file; the writer refuses secrets). Pick one evidence file and
show its hash still matches:

```bash
# RUN ON: WORKSTATION
sha256sum $R/scenariob/suricata-eve.json         # compare to the sha256 in manifest.yaml -> evidence[]
```

Point out: raw logs stay on the hosts; Git keeps sanitised summaries plus a hash
per raw file, validated against schema `scc26-week5-run/1`.

## 4. What the evidence shows (Olerato, ~3 min)

Using the committed figures (or the poster): the two accepted runs
(`20261116T100522Z` dry-run, `20261116T112654Z` HTTP). Every deployed signature
fired; host (Wazuh) and network (Suricata) evidence correlate on one timeline;
Run 2 had **0 false negatives**; the only false positives were informational and
separable. Contain/recover were **not reached** — reported as such, never
estimated.

## 5. Rebuild from documentation, not memory (Phathutshedzo, ~5 min)

Walk, don't run: open [`week6/rebuild-runbook.md`](../../week6/rebuild-runbook.md).

- The teardown → rebuild sequence maps every step to the Week-1/Week-2 docs.
- Gate 0.3 record — [`week6/images-and-runs.md`](../../week6/images-and-runs.md): pinned image digests + run IDs, copied from the manifests.
- Pinned baseline (frozen, #29): **Kubernetes 1.36.4, containerd 2.3.4, Cilium 1.20.1** — show they live in `infrastructure/ansible/roles/*/defaults/main.yml`, so a rebuild reproduces them.
- **Honest statement:** the destructive teardown/rebuild is **documented, not executed** this window (runbook §0 decision) — the instructor-dependent gates (Sealed-Secrets recovery, sign-off) are unresolved and a live-data wipe is irreversible for no graded gain.

Then show the system is still live and healthy (read-only), to prove the described
state is the running state:

```bash
# RUN ON: k8s-cp-01
kubectl get nodes
kubectl -n student-platform get deploy,pod -o wide
kubectl -n student-platform get deploy platform -o jsonpath='{.spec.template.spec.containers[0].image}'; echo   # sha tag + digest
kubectl -n agent-control-plane get pods
```

## 6. The paper and poster (both, ~3 min)

Open the **v1.0 release** → the attached technical paper and poster PDFs. Scan the
poster's **Read the paper** QR live to land on `paper/main.pdf` on `main`. Note the
paper's limitations/failure section and the measurement lesson (Suricata stamps
alerts at flow start, 2–3 s early — we pad evidence windows by ≥10 s).

## 7. Handover test + Q&A (all, ~2 min)

A person outside the team should answer from the repo alone (week7 README):
what problem we solved, what infrastructure exists and why, how it is rebuilt,
where secrets live, which exact versions support the paper, what failed or is
incomplete (offensive Week-5 deferred pending RoE #103), and where a new
contributor starts ([`README.md`](../../README.md) → Start here).
