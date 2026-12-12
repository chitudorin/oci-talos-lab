# oci-talos-lab

A hands-on, learning-by-doing platform engineering lab: build a **production-grade Talos Linux Kubernetes cluster** on **Oracle Cloud (OCI PAYG — $0/mo ARM64)** using **Terraform**, **Cilium (eBPF + Gateway API + Hubble)**, **FluxCD (GitOps + SOPS/age)**, **Grafana Stack (Prometheus + Loki + Alloy)**, and **Ghost CMS**.

---

## Target Starting Architecture ($0.00/mo on OCI PAYG)

| Layer | Spec | Monthly Cost |
| :--- | :--- | :--- |
| **Control Plane (×3)** | `VM.Standard.A1.Flex` — 1 OCPU, 4 GB RAM, 50 GB boot (spread across 3 Fault Domains) | $0.00 |
| **Worker Pool (×1, scalable)** | `VM.Standard.A1.Flex` — 1 OCPU, 12 GB RAM, 50 GB boot (`var.worker_count = 1`) | $0.00 |
| **Load Balancers** | OCI Flexible Network Load Balancers (L4 TCP) for `:6443` and `:80/:443` | $0.00 |
| **Networking** | VCN, Public + Private Subnets, Internet/NAT/Service Gateways, least-privilege NSGs | $0.00 |
| **Object Storage** | 20 GB Always Free (S3-compatible) for Terraform remote state, Loki chunks & backups | $0.00 |

> **Scaling to HA Workers later:** Bump `worker_count = 2` in Terraform (~$8–$9/mo on PAYG).

---

## Learning Roadmap (2 Hours / Session)

Track progress across the **7 Milestones** and **27 Issues** (`#1`–`#27`):

| Phase | Milestone | Focus | Issues |
| :---: | :--- | :--- | :--- |
| **0** | Repo Hygiene & Git Workflow | Repo layout, `.gitignore`, Conventional Commits, `gitleaks`, PR CI | `#1` – `#3` |
| **1** | OCI Networking & Talos Image | VCN, CIDR, public/private subnets, IGW/NAT/Service GW, NSGs, Talos ARM64 VMDK | `#4` – `#10` |
| **2** | Talos Cluster Bring-Up | Free API NLB (`:6443`), `siderolabs/talos` Terraform, 4-node bootstrap | `#11` – `#13` |
| **3** | Cilium eBPF, Gateway API & HTTPS | CNI/eBPF/Hubble, Cilium install, public Ingress NLB, `cert-manager` + TLS | `#14` – `#17` |
| **4** | GitOps Foundation with FluxCD | Flux bootstrap, SOPS + `age` secrets, migrating infra to `HelmRelease` | `#18` – `#20` |
| **5** | Workloads & Observability | Storage, Ghost CMS + MySQL 8, `kube-prometheus-stack`, Loki + Alloy + alerts | `#21` – `#24` |
| **6** | Production Hardening, Chaos & HA | Cilium `NetworkPolicy`, PSS, automated backups + restore drill, chaos & scaling | `#25` – `#27` |

---

## Engineering & Mentor Workflow Rules

1. **Kanban Board Columns:** `Backlog` → `Ready` → `In Progress` → `In Review` → `Done`
2. **One issue at a time:** Move the next issue to **In Progress**, then cut a branch:
   ```bash
   git checkout -b feat/issue-6-vcn
   ```
3. **Micro-commits + Conventional Commits:** One logical change per commit, e.g.:
   - `chore(repo): scaffold infra, clusters, and docs directories`
   - `docs(net): document OCI VCN, subnet, and CIDR plan`
   - `feat(net): add OCI VCN and public subnet resources`
   - `fix(nlb): disable source IP preservation on API backend set`
4. **Never commit secrets:** This is a **public** repository. No `.tfvars` with secrets, no `.tfstate`, no `talosconfig`/`kubeconfig`, no `.pem` or `age` private keys.
5. **Open a PR per issue:** Include `Closes #<N>` in the PR body, move the card to **In Review**, and ping your mentor for code review before merging.
6. **Search first, peek second:** Every issue includes search prompts and official doc links—research before opening the collapsed `<details>` hint.
