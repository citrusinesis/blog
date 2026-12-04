---
title: "Letting Untrusted Users and Agents Run Freely on Firecracker"
description: "Three topics from building a multi-tenant Firecracker sandbox at Asteromorph: booting arbitrary OCI images, pressure-aware virtio-balloon, and snapshot vsock isolation."
pubDate: 2026-12-04
---

Booting a single Firecracker microVM on a Linux host is relatively straightforward. Turning it into a multi-tenant sandbox that runs arbitrary container images, packs multiple VMs onto shared hosts, and clones them from snapshots brings up problems that never show up in single-VM setups.

The core architecture of the sandbox I built at Asteromorph is simple: when a request arrives, a host daemon boots a Firecracker microVM and talks to an in-guest agent over `vsock`[^vsock] to run user workloads.

Once I started adding support for arbitrary OCI images, higher per-host memory density, and fast snapshot cloning on top of that, three things stood out:

- Booting arbitrary OCI images without running a container runtime inside the VM
- A static `virtio-balloon`[^balloon] policy breaking down under real host memory contention
- Cloned VMs colliding with the live source VM's socket path during snapshot restore

## 1. Running Arbitrary OCI Images Without a Container Runtime Inside the VM

Existing Firecracker platforms generally run OCI images in one of three ways:

1. **Curated base images**: require users to build on top of a platform-owned base image (`FROM platform/base`). Simple to operate, but users cannot bring arbitrary images as-is.
2. **A container runtime inside the microVM**: boot a minimal guest OS with `containerd`/`runc` (`firecracker-containerd`, Kata) and run the OCI image inside it. Clean standards compliance, at the cost of extra boot latency and memory overhead.
3. **Direct OCI-to-rootfs + a thin runtime layer**: unpack the OCI image directly into a rootfs and inject a minimal init and guest agent (the Fly.io style).

Choosing the third path for fast boots and low overhead immediately raises the next question: **what should run as PID 1?**

Most teams taking the direct-rootfs route write a small static Go or Rust binary as PID 1, which avoids external init attack surface and makes `scratch` images easy to boot. I intentionally chose `s6-overlay`[^s6] instead. Writing PID 1 from scratch (zombie reaping, signal handling, and multi-service supervision) felt riskier than reusing a battle-tested init system, I wanted something lighter than `systemd`, and I wanted to share the same runtime layer and unified guest agent across both Docker and Firecracker backends.

The catch is that `s6-overlay` assumes a trusted image author extending behavior via hooks and environment variables. Dropping it onto an untrusted, arbitrary OCI base image immediately broke two things:

- **Filesystem assumptions did not hold.** If an init script starts with `#!/bin/sh`, distroless and `scratch` images fail before the agent starts. Even `/var` or `root` in `/etc/passwd` are absent on minimal bases.
- **Init extension points became an attack surface.** Passing client environment variables straight through lets a caller set `S6_RUNTIME_PROFILE`, `S6_RUNTIME_BUNDLEDIR`, or `S6_STAGE2_HOOK` to redirect the service database into the base image, running arbitrary base-image services as root instead of the guest agent. Leftover `/etc/cont-finish.d` shutdown hooks create the same issue.

### Keeping the base image out of the boot path

The design became much cleaner once I treated the base image purely as a user filesystem wrapped by the runtime layer:

```mermaid
flowchart LR
    Kernel["Kernel (init=/sandbox/preinit)"] --> Preinit["/sandbox/preinit"]
    Preinit --> S6["s6-overlay (S6_* stripped, hooks disabled)"]
    S6 --> Agent["Guest Agent (vsock / UDS)"]
    Agent --> Workload["User Workload (OCI Base Image)"]
```

- **Split into two layers**: a fixed runtime layer (`s6-overlay`, a unified guest agent speaking the same RPC over Unix sockets or `vsock`, and a standalone `preinit` binary) plus a thin per-image config layer setting numeric `0:0` and guaranteeing an empty `/var` so `scratch` can boot.
- **Standalone `preinit` binary**: booting with `init=/sandbox/preinit` instead of a flag-switched mode of the guest agent avoids fragile argument parsing across the kernel's `--` separator.
- **Close the privilege boundary**: pin `rc.init` inputs at build time, strip reserved `S6_*` variables from client env specs before launch, scrub `cont-finish.d` and `cont-profile.d`, run layer scripts with a bundled `/sandbox/sh`, and append busybox applets to the *end* of `PATH` so they never shadow base-image binaries.
- **Validate the tarball in CI**: inspect the packed init-layer tarball at build time so an upstream `s6-overlay` upgrade that reintroduces a neutered hook reader breaks the build immediately.

In hindsight, this was a fairly experimental choice aimed at handling arbitrary images across multiple backends, and there are still plenty of edge cases to watch out for. If you can control the runtime environment and base images to some extent, starting with a small static PID 1 binary is much simpler and safer.

## 2. Why a Naive `virtio-balloon` Policy Fails Under Real Contention

Static memory allocation ties up RAM in idle sandboxes and caps how many concurrent microVMs fit on a host. With Firecracker's `virtio-balloon`, the simplest first strategy is to leave a fixed amount of free memory inside each guest and reclaim the rest (I named this baseline policy `free_memory_target`).

The issue is that this approach only looks at the guest side:

- When the host has plenty of free RAM, inflating the balloon just to hold a fixed per-guest target evicts guest page cache and hurts latency unnecessarily.
- When the host actually runs low on memory, a fixed per-guest target does not react fast enough to prevent host OOMs.

### Moving to a host-pressure policy

I started by splitting balloon management into two parts: a **controller** that talks to Firecracker to read stats and apply balloon sizes, and a swappable **policy** that decides how much memory each VM should keep. That made it straightforward to compare the fixed-target baseline (`free_memory_target`) against a new policy (`demand_pressure_budget`) that looks at both the host and the guests.

The new policy follows four simple rules:

- **Leave guests alone when the host has headroom**: the baseline policy inflated the balloon even when the host had plenty of free RAM. The new policy stays out of the way as long as host `MemAvailable` is comfortably high.
- **Smooth out guest demand**: instead of reacting to brief usage spikes, it tracks each VM's recent memory usage with an EWMA[^ewma] to estimate what the guest actually needs.
- **Watch for guest distress and give memory back**: when host memory gets tight, it reclaims pages from idle VMs. If a guest starts swapping or hitting major page faults (reading evicted pages back from disk), the policy treats that as memory pressure and returns memory.
- **Avoid thrashing**: it uses separate thresholds for entering and leaving reclaim mode (hysteresis) and a short per-VM cooldown after each adjustment so the balloon does not oscillate.

### Testing it without real OOMs

Verifying this policy was the harder part. Tuning a reclaim and give-back loop against real host OOMs is slow and hard to reproduce in CI.

```mermaid
flowchart LR
    Meminfo["Host /proc/meminfo (or synthetic meminfo)"] --> Policy["Host/Guest Pressure Policy"]
    Stats["Guest Balloon Stats"] --> Policy
    Policy --> Controller["Balloon Controller (PATCH /balloon)"]
    Controller --> VM["Firecracker microVM"]
    VM --> Stats
```

Making the host `meminfo` path configurable in the controller, and feeding synthetic `/proc/meminfo` values (`512Mi -> 32Mi -> 512Mi`) in an end-to-end stress harness while sampling real Firecracker `/balloon/statistics`, made both behaviors repeatable to verify.

## 3. When a Cloned VM Collides With the Live Source VM

After taking a snapshot, keeping the source VM running, and cloning a new VM from it, the clone's guest agent either timed out on connect or failed to restore altogether.

The reason is that Firecracker saves the **source VM's host-side `vsock` socket path** inside the snapshot. When restoring a clone, Firecracker tries to bind the original path (`fc-<sourceID>.vsock`) instead of a new one. Connecting to the clone's own path times out, and if the source VM is still alive, restore fails with `Address in use`. Calling `PUT /vsock` to swap the path after restore is also rejected.

### Why unlinking and reusing the socket path is risky

The first workaround I tried was reading the source path from snapshot metadata, calling `unlink()` on the existing socket file, and letting the clone bind that same path. Because the already-connected source VM keeps its open file descriptor, simple restore tests pass.

In a multi-tenant setup, though, **unlinking and reusing the source path steals the live source VM's host endpoint.** If the daemon restarts and adopts running VMs, or reconnects to the source socket path, connections meant for the source VM can end up attached to the clone's guest agent.

```mermaid
flowchart LR
    S1["Live Source VM"] -.->|"old open fd"| P1["fc-source.vsock"]
    C1["Restored Clone VM"] -->|"binds after unlink()"| P1
    D1["Daemon Reconnect"] -->|"connects to wrong VM"| P1
```

### Separating paths with `vsock_override`

Firecracker v1.16 added `vsock_override.uds_path` to the snapshot load request, which lets restore bind directly to the clone's own socket path without touching the source socket. Paired with a regression test that keeps the source Unix socket open while restoring and talking to a clone, snapshot cloning stays isolated across tenants.

```mermaid
flowchart LR
    S2["Live Source VM"] <--> P2["fc-source.vsock"]
    C2["Restored Clone VM"] <-->|"vsock_override.uds_path"| P3["fc-clone.vsock"]
```

## Closing

Firecracker itself is small and predictable; most of the work in turning it into a multi-tenant sandbox ended up being around the edges rather than inside the hypervisor. There is still plenty left to clean up, and I plan to write up more of those as I run into them.

[^vsock]: Host-guest socket communication backed by a Unix domain socket (UDS) on the host side, without requiring a guest network stack. ([Firecracker vsock docs](https://github.com/firecracker-microvm/firecracker/blob/main/docs/vsock.md))
[^balloon]: A virtio device that lets the host dynamically reclaim and return unused guest memory pages. ([Firecracker Ballooning docs](https://github.com/firecracker-microvm/firecracker/blob/main/docs/ballooning.md))
[^s6]: A container-oriented packaging of the lightweight `s6` init and process supervision suite. ([s6-overlay](https://github.com/just-containers/s6-overlay))
[^ewma]: Exponentially Weighted Moving Average, which weights recent samples more heavily so demand estimates do not overreact to short spikes.
