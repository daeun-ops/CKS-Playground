## Official Docs & Exam Search Keywords
> In the real exam, bookmarks are disabled—memorize the search keywords to jump straight to the YAML templates on `kubernetes.io/docs`.

| Topic | Official Docs | Exam Search Keyword |
| :--- | :--- | :--- |
| **NetworkPolicy** | [Concepts: Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) | `network policies` |
| **Ingress TLS** | [Concepts: Ingress TLS](https://kubernetes.io/docs/concepts/services-networking/ingress/#tls) | `ingress` (click **TLS** in TOC) |
| **API Server Flags** | [Reference: kube-apiserver](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/) | `kube-apiserver` |
| **Kubelet Config** | [Reference: KubeletConfiguration](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/) | `kubelet configuration` |
| **Binary Checksum** | [Tasks: Install kubectl on Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) | `install kubectl linux` |

---

<br>

## Core Concepts (30-Min Quick Review)

1. **NetworkPolicy (Whitelist Isolation)**
   - **Isolation Trigger** Without a `NetworkPolicy`, all traffic is allowed. Once *any* policy selects a pod, all non-whitelisted traffic is immediately denied.
   - **Egress & DNS** Restricting `Egress` blocks queries to `kube-dns` (CoreDNS). Always allow **UDP port 53** when defining egress rules.
   - **AND vs OR Selectors** Grouping `namespaceSelector` and `podSelector` under a single `- from:` item creates an **AND** condition (must match both). Putting them under separate `-` bullets creates an **OR** condition (matches either).
   - **Metadata Endpoint Protection** Block cloud instance metadata (`169.254.169.254/32`) from pods using `ipBlock.cidr: 0.0.0.0/0` with `except: ["169.254.169.254/32"]`.

2. **CIS Benchmark & `kube-bench`**
   - **`kube-bench`** Automated scanner that audits cluster components against CIS Kubernetes Benchmarks and outputs exact remediation steps.
   - **Static Pod Safety** `kube-apiserver.yaml` lives in `/etc/kubernetes/manifests/` and restarts automatically on save. Always back it up to `/tmp/` before editing (`cp /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/`).

3. **Ingress TLS**
   - Workflow Prepare cert/key (`tls.crt`, `tls.key`) → create a `tls` secret in the **same namespace** as the Ingress (`k create secret tls ...`) → attach `secretName` and `hosts` under `spec.tls`.

4. **Binary Integrity Verification (`sha256sum`)**
   - Verify core binaries (`kubectl`, `kubeadm`) against official SHA256 checksums to ensure they haven't been replaced with tampered executables.

---
<br>

## Video Resources (YouTube Search Keywords)
- **NetworkPolicy** `TechWorld with Nana Kubernetes Network Policies Tutorial` (visual breakdown of Ingress/Egress & AND/OR selectors)
- **CIS Benchmark** `KodeKloud CKS CIS Benchmark kube-bench` (hands-on walkthrough of scanning & patching `kube-apiserver.yaml`)
- **Ingress TLS** `That DevOps Guy Kubernetes Ingress TLS` (end-to-end self-signed cert + TLS secret + Ingress setup)

---
<br>

## Study Routine 
1. **First 30m (Prep)** Open the 5 official doc links above to memorize YAML locations and watch the NetworkPolicy & `kube-bench` videos at 1.5x–2x speed.
2. **Next 60m (Killercoda Lab)** Launch a Killercoda CKS session, clone `CKS-Playground`, and drill the `skeletons/` YAMLs plus mock questions `Q02`, `Q10`, `Q13`, and `Q15` from `practice.md` before the 1hr session expires.

