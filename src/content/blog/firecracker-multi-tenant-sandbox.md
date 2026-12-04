---
title: "Letting Untrusted Users and Agents Run Freely on Firecracker"
description: "Three topics from building a multi-tenant Firecracker sandbox at Asteromorph: booting arbitrary OCI images, pressure-aware virtio-balloon, and snapshot vsock isolation."
pubDate: 2026-12-04
---

Booting a single Firecracker microVM on a Linux host is relatively straightforward. Turning it into a multi-tenant sandbox that runs arbitrary container images, packs multiple VMs onto shared hosts, and clones them from snapshots brings up problems that never show up in single-VM setups.

The core architecture of the sandbox I built at Asteromorph is simple: when a request arrives, a host daemon boots a Firecracker microVM and talks to an in-guest agent over `vsock`[^vsock] to run user workloads.

Once I started adding support for arbitrary OCI images, higher per-host memory density, and fast snapshot cloning on top of that, three things stood out:

- Booting arbitrary OCI images without running a container runtime inside the VM
- Factoring host available memory into the `virtio-balloon`[^balloon] policy and testing it
- Cloned VMs colliding with the live source VM's socket path during snapshot restore

## 1. Running Arbitrary OCI Images Without a Container Runtime Inside the VM

The three approaches I considered for running OCI images on Firecracker were:

1. **Curated base images**: require users to build on top of a platform-owned base image (`FROM platform/base`). Simple to operate, but users cannot bring arbitrary images as-is.
2. **Host `containerd` + in-guest agent/runtime**: the Kata Containers / `firecracker-containerd` model, where a host `containerd` shim delegates container execution to an in-guest agent (such as `kata-agent`) and runtime. Clean standards compliance, at the cost of a heavier guest stack and extra boot overhead.
3. **Direct OCI-to-rootfs + a thin runtime layer**: unpack the OCI image directly into a rootfs and inject a minimal init and guest agent (the Fly.io style).

Choosing the third path for fast boots and low overhead leaves an open question: **what should run as PID 1?**

Most direct-rootfs setups I have seen use a small static Go or Rust binary as PID 1, which avoids external init hooks and makes `scratch` images easy to boot. I intentionally chose `s6-overlay`[^s6] instead. Writing PID 1 from scratch (zombie reaping, signal handling, and managing multiple services) felt riskier than reusing an existing init system, I wanted something lighter than `systemd`, and I wanted to share the same runtime layer and unified guest agent across both Docker and Firecracker backends.

Because `s6-overlay` assumes a trusted image author extending behavior via hooks and environment variables, layering it onto an arbitrary OCI base image ran into two issues right away:

- **Basic filesystem assumptions do not hold**: if an init script starts with `#!/bin/sh`, distroless and `scratch` images fail before the agent starts. Even `/var` or `root` in `/etc/passwd` are absent on minimal bases.
- **Control-path integrity can be hijacked**: the guest VM is untrusted anyway, but the host still relies on the platform's own guest agent coming up and owning the `vsock` endpoint. Passing client environment variables straight through lets a caller set `S6_RUNTIME_PROFILE` or `S6_RUNTIME_BUNDLEDIR` to redirect the service database, or `S6_STAGE2_HOOK` to run a hook before services start, letting base-image code intercept boot instead of the guest agent. Leftover `/etc/cont-finish.d` shutdown hooks create the same issue.

### Keeping the base image out of the boot path

I treated the base image purely as a user filesystem wrapped by the runtime layer. User workloads run through the guest agent rather than executing the image's `ENTRYPOINT` directly.

```mermaid
flowchart LR
    Kernel["Kernel (init=/sandbox/preinit)"] --> Preinit["/sandbox/preinit"]
    Preinit --> S6["s6-overlay (S6_* stripped, hooks disabled)"]
    S6 --> Agent["Guest Agent (vsock / UDS)"]
    Agent --> Workload["User Workload (OCI Base Image)"]
```

- **Split into two layers**: a fixed runtime layer (`s6-overlay`, a unified guest agent speaking the same RPC over Unix sockets or `vsock`, and a standalone `preinit` binary) plus a thin per-image config layer setting numeric `0:0` for init boot and guaranteeing an empty `/var` so `scratch` can boot.
- **Standalone `preinit` binary**: on the Linux kernel command line, arguments after `--` are passed to init. Using `init=/sandbox/preinit` as its own binary instead of a flag-switched mode of the guest agent avoids fragile argument parsing across that separator.
- **Block init hooks and env overrides**: pin `rc.init` inputs at build time, strip reserved `S6_*` variables from client env specs before launch, scrub `cont-finish.d` and `cont-profile.d`, run layer scripts with a bundled `/sandbox/sh`, and append busybox applets to the *end* of `PATH` so they never shadow base-image binaries.
- **Validate the tarball in CI**: inspect the packed init-layer tarball at build time so an upstream `s6-overlay` upgrade that reintroduces a neutered hook reader breaks the build immediately.

In hindsight, this was a fairly experimental choice aimed at handling arbitrary images across multiple backends, and there are still plenty of edge cases to watch out for. If you can control the runtime environment and base images to some extent, starting with a small static PID 1 binary leaves far fewer boot hooks and config knobs to manage.

## 2. Factoring Host Memory Into the `virtio-balloon` Policy

Static memory allocation ties up RAM in idle sandboxes and caps how many concurrent microVMs fit on a host. With Firecracker's `virtio-balloon`, the simplest first strategy is to leave a fixed amount of free memory inside each guest and reclaim the rest. I named this baseline policy `free_memory_target`.

The issue is that this approach only looks at the guest side:

- When the host has plenty of free RAM, inflating the balloon just to hold a fixed per-guest target can evict guest page cache and hurt latency unnecessarily.
- When the host runs low on memory, the policy has no concept of a host-wide budget, so if a guest's own free memory has not changed, it has no reason to adjust the target.

### Moving to a host-pressure policy

I started by splitting balloon management into two parts: a **controller** that talks to Firecracker to read stats and apply balloon sizes, and a swappable **policy** that decides how much memory each VM should keep. That made it straightforward to compare the fixed-target baseline (`free_memory_target`) against a new policy (`demand_pressure_budget`) that looks at both the host and the guests.

The new policy follows four rules:

- **Skip reclaim when the host has headroom**: the baseline policy inflated the balloon even when the host had plenty of free RAM. The new policy does not reclaim from idle VMs while host `MemAvailable` is high.
- **Avoid reacting to brief spikes**: instead of chasing momentary usage jumps, it tracks each VM's recent memory usage with an EWMA[^ewma] to estimate what the guest actually needs.
- **Use guest pressure signals within a host budget**: when host memory gets tight, it reclaims pages from idle VMs. If a guest starts swapping or its major page fault count rises, the policy treats that delta as a secondary signal to return memory, while still capping give-back under a host-wide budget when the host itself is tight.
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

I made the host `meminfo` path configurable in the controller and fed synthetic `/proc/meminfo` values (`512Mi -> 32Mi -> 512Mi`) in an end-to-end stress harness. At each step, the harness checks whether Firecracker's requested `target_mib` and actual `actual_mib` from `/balloon/statistics` follow the reclaim and give-back phases. This tests the control logic repeatably, though verifying whether reclaim speed keeps up under real host pressure still requires separate testing.

## 3. When a Cloned VM Collides With the Live Source VM

After taking a snapshot, keeping the source VM running, and cloning a new VM from it, the clone either failed to restore or timed out waiting to reach the guest agent.

The reason is that Firecracker saves the **source VM's host-side `vsock` socket path** inside the snapshot. When restoring a clone, Firecracker tries to bind the original path (`fc-<sourceID>.vsock`) instead of a new one. Waiting for the clone's own socket path to appear times out, and if the source VM is still alive, restore fails with `Address in use`. Calling `PUT /vsock` to swap the path after restore is also rejected.

### Why unlinking and reusing the socket path is risky

The first workaround I tried was reading the source path from snapshot metadata, calling `unlink()` on the existing socket file, and letting the clone bind that same path. Because the source VM's existing connection keeps its open file descriptor, simple restore tests pass.

In a multi-tenant setup, though, **once you unlink and reuse the source path, any new host-to-guest `connect()` to the source socket path goes straight to the clone's guest agent.** The same thing happens if the daemon restarts and reconnects to running VMs.

```mermaid
flowchart LR
    OldConn["Existing Daemon Conn (open fd)"] <--> S1["Live Source VM"]
    NewConn["New connect() / Daemon Reconnect"] --> P1["fc-source.vsock (rebound after unlink)"]
    P1 <--> C1["Restored Clone VM"]
```

### Separating paths with `vsock_override`

Firecracker v1.16.0 added `vsock_override.uds_path` to the snapshot load request, and v1.16.1 fixed a bug where guest-to-host `vsock` connections timed out after snapshot restore. Passing the clone's own socket path at restore time binds directly to the new path without touching the source socket. Paired with a regression test that keeps the source Unix socket open while restoring and talking to a clone, the source and clone socket paths stay separate.

```mermaid
flowchart LR
    S2["Live Source VM"] <--> P2["fc-source.vsock"]
    C2["Restored Clone VM"] <-->|"vsock_override.uds_path"| P3["fc-clone.vsock"]
```

## Closing

None of these three issues showed up while booting a single VM, but all of them came up once I started running Firecracker as a multi-tenant sandbox. There is still plenty left to clean up, and I plan to write up more of those as I run into them.

[^vsock]: Host-guest socket communication backed by a Unix domain socket (UDS) on the host side, without requiring a guest network stack. ([Firecracker vsock docs](https://github.com/firecracker-microvm/firecracker/blob/main/docs/vsock.md))
[^balloon]: A virtio device that lets the guest driver reclaim and return memory pages between the guest and the host. ([Firecracker Ballooning docs](https://github.com/firecracker-microvm/firecracker/blob/main/docs/ballooning.md))
[^s6]: A container-oriented packaging of the lightweight `s6` init and process supervision suite. ([s6-overlay](https://github.com/just-containers/s6-overlay))
[^ewma]: Exponentially Weighted Moving Average, which weights recent samples more heavily so demand estimates do not overreact to short spikes.
