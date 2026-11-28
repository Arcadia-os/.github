# Arcadia OS

Verifiable compute operating system and Solana settlement layer combining Linux KVM/microVM isolation with an on-chain compute marketplace.

## How It Fits Together

- **[arcadia](https://github.com/Arcadia-os/arcadia)** — Core OS and hypervisor layer: KVM microVM orchestration, cgroup resource limits, eBPF/XDP networking, enclave/TEE modules, and Debian/Sway ISO build tooling.
- **[arcadia-cli](https://github.com/Arcadia-os/arcadia-cli)** — Node CLI, local panel, Tauri v2 desktop shell (`panel-tauri`), and `orchestrator-bridge` (Axum HTTP ingress on `:8080` + gRPC client + Solana settlement client).
- **[amm](https://github.com/Arcadia-os/amm)** — Marketplace and execution layer: Solana Anchor program (`arcadia_amm`) for job escrow/settlement and `arcadia-worker` (gRPC chunk receiver on `:50051` + KVM runner + deterministic local ZK prover).
- **[arcadia-console](https://github.com/Arcadia-os/arcadia-console)** — Browser control plane (React/Vite) for dispatching compute jobs, inspecting telemetry, and viewing receipts.

## Execution & Settlement Flow

1. **Submit:** `arcadia-console` sends `POST /api/v1/jobs/submit` (`job_id`, `workload_type`, `payload` with `rootfs_cid`, `task`, `vcpus`, `memory_mib`) to `orchestrator-bridge` (`:8080`).
2. **Route & Execute:** `orchestrator-bridge` splits/routes chunks over gRPC (`arcadia.WorkerNode/ReceiveChunk` on `:50051`, defined in `proto/arcadia.proto`) to `arcadia-worker` and isolated KVM/namespace execution.
3. **Settle & Report:** `arcadia-worker` produces execution proofs/results while `orchestrator-bridge` derives `ComputeJob` PDAs and settles against `arcadia_amm` on Solana Devnet/Localnet, returning `job_pda`, `escrow_verified`, `solana_slot`, and `tx_signature` to the console.

## Current Status & Boundaries

- **Working today:** Multi-crate Rust workspaces, `orchestrator-bridge` HTTP/gRPC routing, `arcadia_amm` Anchor program and tests, and `arcadia-console` live + fallback demo mode.
- **Hardware & environment notes:** Hardware confidential compute (`core/src/tee/`) runs in software-mock attestation mode on hosts without AMD SEV-SNP or Intel TDX. Default endpoints target local ports and Solana Devnet.

## Quickstart

```bash
git clone https://github.com/Arcadia-os/arcadia.git
git clone https://github.com/Arcadia-os/arcadia-cli.git
git clone https://github.com/Arcadia-os/amm.git
git clone https://github.com/Arcadia-os/arcadia-console.git

cd arcadia-cli
./scripts/smoke-test.sh
./scripts/e2e-demo.sh
git -C /run/media/michael/WORKSPACE2/acadia-os/org-profile add profile/README.md && git -C /run/media/michael/WORKSPACE2/acadia-os/org-profile commit -m "docs: detail Arcadia-os architecture, repos, flow, and status" && git -C /run/media/michael/WORKSPACE2/acadia-os/org-profile push
