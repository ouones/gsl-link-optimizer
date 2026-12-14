---
name: gsl-link-optimizer
description: Optimize a two-hop trans-Pacific or GSL relay-to-landing proxy link (e.g., realm relay to sing-box/Shadowsocks landing). Activate ONLY when the user provides SSH access to BOTH servers (relay and landing). Runs pre-optimization baseline, 4-layer tuning (kernel, route initcwnd, NIC RPS/RFS, proxy apps), before/after throughput comparison, and loaded-latency plus UDP jitter/loss verification.
---

# GSL Two-Hop Link Optimizer

End-to-end tuning workflow for a two-server proxy chain (`Relay` -> `Landing`, such as JP relay forwarding to US landing over a GSL or high-BDP trans-Pacific path).

Consult [`references/TUNING-MATRIX.md`](references/TUNING-MATRIX.md) for exact sysctl templates, BDP/memory sizing formulas, KVM vs. LXC capability limits, and proxy-specific tuning parameters.

## Hard Guardrails

- **Dual-SSH Gate**: Activate and execute ONLY after verifying SSH access to **both** the relay server and the landing server. If either server's SSH credentials, host, or port are missing or unreachable, stop immediately and ask the user for access to both machines before making any changes.
- **No Unverified Tuning**: Record the before-optimization baseline before modifying any system or proxy file.
- **Respect Container Boundaries**: Detect KVM vs. LXC/OpenVZ first. Never attempt to bypass read-only `/proc/sys` or restricted netlink permissions inside unprivileged containers; report container limits transparently.
- **Backup & Validate Before Restart**: Back up every edited config (`*.bak`), run config syntax validation (e.g., `sing-box check`), and confirm service restart permission if the user has not already approved a brief disconnect.
- **Skip Counterproductive Tweaks**: Avoid third-party custom kernels, MPTCP on single-path servers, or oversized buffers that risk OOM on low-RAM VPSes.

---

## Step 0: Dual-SSH Preflight & Environment Audit

Verify SSH connectivity to both servers and identify each host's role (`Relay` vs. `Landing`) and virtualization boundary.

Collect on **both** servers:
1. OS, kernel version, virtualization (`systemd-detect-virt` / `lscpu`), CPU count, RAM/Swap.
2. Primary interface, MTU, active `qdisc`, `ethtool -l` channel count, `rps_cpus`, default route (`ip route show`).
3. Current sysctl values (`tcp_congestion_control`, `default_qdisc`, `rmem_max`, `wmem_max`, `tcp_rmem`, `tcp_wmem`, `tcp_slow_start_after_idle`, `tcp_mtu_probing`, `tcp_fastopen`, `tcp_notsent_lowat`) and `/proc/sys` writability (`mount | grep /proc/sys`).
4. Active relay/landing processes (`realm`, `sing-box`, `xray`, `shadowsocks`, etc.), their systemd units, and masked configs.

**Completion criterion**: Both SSH sessions succeed, both roles and virtualization limits (KVM vs. LXC) are recorded, and any service-restart approval is confirmed.

---

## Step 1: Capture Pre-Optimization Baseline

Measure the live link between Relay and Landing **before** applying changes:

1. **Latency & Quick Path Check**: Run `ping -c 20 -i 0.2` between Relay and Landing to establish idle RTT, jitter, and loss. Run a short 10-packet `mtr` (`-4 -n -r -c 10`) from whichever side supports raw sockets to confirm the route uses the expected trans-Pacific / GSL path without abnormal detours.
2. **Throughput & First-Second Ramp-Up**: Run `iperf3` in the primary user-download direction (`Landing -> Relay`, using `-R` from Relay):
   - 1-stream for 6–10s: record **0.00–1.00s ramp-up**, steady-state bitrate, and retransmits.
   - 4-stream (`-P 4`) for 6–10s: record **0.00–1.00s ramp-up**, steady-state aggregate bitrate, and retransmits.
   - Clean up the temporary `iperf3` server immediately after testing.
3. **Bottleneck Diagnosis**:
   - Compare single-stream ceiling against `tcp_rmem` on the receiver (`effective_win / RTT`). If single-stream flatlines with 0 retransmits while 4-stream scales linearly, note the receiver window cap (common on LXC relays).
   - Check all four layers in [`references/TUNING-MATRIX.md`](references/TUNING-MATRIX.md) so no layer is missed in Step 2.

**Completion criterion**: Baseline RTT, 1-stream/4-stream first-second ramp-up, steady-state throughput, retransmits, and 4-layer audit findings are logged.

---

## Step 2: Execute 4-Layer Optimization (All Applicable Layers Together)

Apply all applicable layers from [`references/TUNING-MATRIX.md`](references/TUNING-MATRIX.md) in one cohesive pass, skipping only what the host's virtualization restricts:

1. **Layer 1 — Kernel TCP/UDP Stack**:
   - Load and persist `tcp_bbr` and `sch_fq` (`/etc/modules-load.d/`).
   - Write persistent sysctl config (`/etc/sysctl.d/99-gsl-proxy-tuning.conf`) sized to the host's RAM and measured RTT (BDP-matched `rmem_max`/`wmem_max`/`tcp_rmem`/`tcp_wmem`, `tcp_slow_start_after_idle=0`, `tcp_notsent_lowat=131072`, `tcp_mtu_probing=1`, `tcp_fastopen=3`, queue/port/keepalive tuning).
   - Apply `sysctl --system` and switch the live NIC immediately with `tc qdisc replace dev <iface> root fq`.
2. **Layer 2 — Route Initial Window**:
   - Raise default route `initcwnd 32 initrwnd 32` to cut 1–2 RTTs on short connections and first-screen/video startup.
   - Persist via `/etc/network/if-up.d/` or networkd/systemd hook (test writability on LXC; skip cleanly if netlink denies it).
3. **Layer 3 — NIC Multi-Core Interrupt Balancing (RPS/RFS)**:
   - On multi-vCPU hosts with a single NIC queue (`Combined: 1`), enable RPS (`rps_cpus` bitmask for all vCPUs) and RFS (`rps_sock_flow_entries`, `rps_flow_cnt`), and persist across reboots.
4. **Layer 4 — Relay & Landing Proxy Tuning**:
   - Back up configs first.
   - **Relay (e.g., `realm`)**: Keep `zero_copy = true`, enable `fast_open = true`, tune `tcp_timeout = 15`, increase splice pipe capacity (`-p 64`, i.e., 256 KB) via systemd drop-in.
   - **Landing (e.g., `sing-box` Shadowsocks)**: Lower log level `info -> warn`, enable `tcp_fast_open: true` and `udp_fragment: true` (verify with `sing-box check`), remove unnecessary `sniff` rules on pure direct-out landing nodes, set systemd drop-in (`Nice=-10`, `OOMScoreAdjust=-500`, `GOGC=200`, `GOMEMLIMIT` at ~70% RAM).
   - Restart services and verify both are `active`, listening on expected ports, and forwarding cleanly with zero config errors.

**Completion criterion**: Every applicable layer is active, persisted across reboots, and both proxy services pass health and end-to-end TCP forwarding checks.

---

## Step 3: Post-Optimization Benchmark, Loaded-Latency & UDP Jitter Verification

1. **Before/After Throughput Benchmark**: Re-run the exact same `iperf3` 1-stream and 4-stream tests from Step 1 (capturing 0.00–1.00s ramp-up, steady-state throughput, and retransmits).
2. **Under-Load Latency / Bufferbloat Test** (validates BBR + FQ + `tcp_notsent_lowat` under real load):
   - While running a 15s 4-stream `iperf3 -R -P 4 -t 15` download, simultaneously run `ping -c 60 -i 0.2` between Relay and Landing.
   - Compare **idle RTT** vs. **loaded avg / P95 / max RTT and jitter** (see [`references/TUNING-MATRIX.md`](references/TUNING-MATRIX.md) for commands and thresholds).
3. **UDP Business-Rate Jitter & Packet Loss Test (30s)** (LXC-safe, immune to ICMP rate-limiting, directly reflects QUIC/HTTP3/voice/gaming):
   - Run `iperf3 -c <landing_ip> -u -b 50M -R -t 30` (adjust `-b` to 50M–100M based on link capacity) and record exact **Jitter (ms)** and **Lost/Total (%)**.
   - Terminate the temporary `iperf3` server immediately after testing.
4. **Conditional Long MTR (On-Demand Troubleshooting Only)**:
   - Do **not** spend 3 minutes on idle MTR by default. Run a 1–3 minute MTR (`-c 60` to `-c 180`) only if the tests above show abnormal loss (>0.5%) or latency spikes, or if the user explicitly requests a long MTR.

**Completion criterion**: Post-optimization throughput, idle-vs-loaded latency inflation, and 30s UDP jitter/loss metrics are recorded, and no temporary test processes remain.

---

## Step 4: Deliver Final Report

Present a concise, decision-oriented report containing:
1. **Before vs. After Table**: 1-stream & 4-stream first-second ramp-up, steady-state throughput, and retransmits.
2. **4-Layer Change Summary**: What changed on Relay and Landing, and how persistence is guaranteed.
3. **Stability & Quality Verification**: Idle vs. under-load RTT inflation (avg / P95 / max / jitter) and 30s UDP jitter & packet-loss results (plus long MTR hop table only if triggered).
4. **Observed Hardware/Container Boundaries**: Any unmodifiable ceiling (e.g., LXC read-only `tcp_rmem`, upstream ISP peering quirks) and clear next-step options if the user wants to push further.
