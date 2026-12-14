# Tuning Reference Matrix

Reference material for [`SKILL.md`](../SKILL.md). Consult during Step 1 and Step 2 to pick safe, evidence-backed values for each host.

## 1. Virtualization Capability Matrix

| Capability | Full KVM / Bare Metal | Unprivileged LXC / Container |
| --- | --- | --- |
| Load `tcp_bbr` / `sch_fq` | Full control | Host-controlled (check `tcp_congestion_control`) |
| Write `/proc/sys/net/*` | Full control | Often mounted `ro` — verify with `mount \| grep /proc/sys` |
| `tc qdisc replace` | Full control | Often `noqueue` / host-managed |
| `ip route change ... initcwnd` | Full control | Test once; skip cleanly on `Operation not permitted` |
| `mtr` (ICMP raw socket) | Works | May fail (`Invalid argument`); run `mtr` from KVM side + `ping` from LXC |
| User-space proxy tuning (`realm`, `sing-box`) | Full control | Full control (note `Nice=-10` may be ignored by LXC) |

## 2. BDP & Buffer Sizing (Memory-Safe)

Compute Bandwidth-Delay Product: `BDP (bytes) = Bandwidth (bps) * RTT (s) / 8`.  
Target `tcp_rmem` / `tcp_wmem` max at `2x–3x BDP`, capped for RAM safety:

| Host RAM | Recommended Max (`rmem_max` / `wmem_max` / `tcp_rmem` max / `tcp_wmem` max) |
| --- | --- |
| `<= 512 MB` | `8 MB` (`8388608`) or `16 MB` (`16777216`) |
| `1 GB – 2 GB` | `32 MB` (`33554432`) — supports >3 Gbps single-flow at 80–100ms RTT safely |
| `>= 4 GB` | `64 MB` (`67108864`) |

Keep default initial `tcp_rmem` (`4096 131072 <max>`) and `tcp_wmem` (`4096 65536 <max>`) modest so idle connections do not waste memory.

## 3. Layer 1 — Persistent Kernel Template (KVM, 2 GB RAM Example)

`/etc/modules-load.d/99-network-tuning.conf`:
```text
tcp_bbr
sch_fq
```

`/etc/sysctl.d/99-gsl-proxy-tuning.conf`:
```ini
# Congestion control & pacing
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr

# High-BDP buffers (adjust max per Section 2)
net.core.rmem_max = 33554432
net.core.wmem_max = 33554432
net.core.rmem_default = 262144
net.core.wmem_default = 262144
net.core.optmem_max = 262144
net.ipv4.tcp_rmem = 4096 131072 33554432
net.ipv4.tcp_wmem = 4096 65536 33554432
net.ipv4.udp_rmem_min = 16384
net.ipv4.udp_wmem_min = 16384
net.ipv4.tcp_moderate_rcvbuf = 1
net.ipv4.tcp_window_scaling = 1

# Burst responsiveness & low latency
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_notsent_lowat = 131072
net.ipv4.tcp_mtu_probing = 1
net.ipv4.tcp_fastopen = 3
net.ipv4.tcp_no_metrics_save = 1
net.ipv4.tcp_sack = 1
net.ipv4.tcp_timestamps = 1

# Concurrency, queues & connection recycling
net.core.netdev_max_backlog = 16384
net.core.somaxconn = 8192
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.tcp_max_tw_buckets = 65536
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_keepalive_time = 600
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 5
net.ipv4.ip_local_port_range = 10240 65535
net.core.rps_sock_flow_entries = 32768
```

## 4. Layer 2 & 3 — Route `initcwnd` + FQ + RPS/RFS Persistence

For `ifupdown` (`/etc/network/if-up.d/99-gsl-nic-tuning`, `chmod +x`):
```sh
#!/bin/sh
[ "$IFACE" = "lo" ] && exit 0
command -v tc >/dev/null 2>&1 && tc qdisc replace dev "$IFACE" root fq 2>/dev/null || true
if [ "$IFACE" = "<PRIMARY_IFACE>" ]; then
  # Replace <DEFAULT_ROUTE_PREFIX> with exact output of `ip route show default`
  ip route change <DEFAULT_ROUTE_PREFIX> initcwnd 32 initrwnd 32 2>/dev/null || true
  # Compute RPS hex mask for N vCPUs: (1 << N) - 1, e.g. 2 vCPUs -> 3, 4 vCPUs -> f
  [ -w /sys/class/net/$IFACE/queues/rx-0/rps_cpus ] && echo <RPS_MASK> > /sys/class/net/$IFACE/queues/rx-0/rps_cpus 2>/dev/null || true
  [ -w /sys/class/net/$IFACE/queues/rx-0/rps_flow_cnt ] && echo 4096 > /sys/class/net/$IFACE/queues/rx-0/rps_flow_cnt 2>/dev/null || true
fi
```

If the host uses `systemd-networkd` or `NetworkManager` instead of `ifupdown`, persist with a `network-online.target` oneshot systemd unit.

## 5. Layer 4 — Application Tuning Patterns

### Relay (`realm`)
In `config.toml` under `[network]`:
```toml
no_tcp = false
use_udp = true
zero_copy = true
fast_open = true
tcp_timeout = 15
udp_timeout = 60
tcp_keepalive = 15
tcp_keepalive_probe = 3
```
Systemd drop-in (`/etc/systemd/system/realm.service.d/10-tuning.conf`):
```ini
[Service]
Nice=-10
OOMScoreAdjust=-500
ExecStart=
ExecStart=/path/to/realm -p 64 -c /path/to/config.toml
```
(`-p 64` sets splice pipe capacity to `64 * 4096 = 262144` bytes = 256 KB.)

### Landing (`sing-box` Shadowsocks)
- Set `"log": { "level": "warn" }` to stop per-connection disk I/O.
- On pure direct-out landing servers with no domain-based routing/blocking rules, remove `"action": "sniff"` to avoid unnecessary first-packet inspection delay.
- On the Shadowsocks inbound, enable `"tcp_fast_open": true` and `"udp_fragment": true`, then validate with `sing-box check`.
- Systemd drop-in (`/etc/systemd/system/sing-box.service.d/10-tuning.conf`):
```ini
[Service]
Nice=-10
OOMScoreAdjust=-500
Environment="GOGC=200"
Environment="GOMEMLIMIT=1400MiB"
```
(Scale `GOMEMLIMIT` to ~70% of total RAM.)

## 6. Verification Commands & Pass Thresholds

### Under-Load Latency / Bufferbloat Test (Run on Relay while Landing serves `iperf3 -s -D`)
```sh
iperf3 -c <LANDING_IP> -p 5201 -R -P 4 -t 15 >/dev/null 2>&1 &
sleep 2
ping -c 60 -i 0.2 <LANDING_IP> | awk '
  /time=/ {
    sub(/.*time=/, ""); sub(/ ms.*/, "");
    vals[++n] = $1; sum += $1;
  }
  END {
    if (n == 0) { print "no samples"; exit 1 }
    # sort vals for P95
    for (i = 1; i <= n; i++)
      for (j = i + 1; j <= n; j++)
        if (vals[i] > vals[j]) { t = vals[i]; vals[i] = vals[j]; vals[j] = t }
    p95 = vals[int(n * 0.95) > 0 ? int(n * 0.95) : 1];
    printf "loaded samples=%d avg=%.2fms min=%.2fms p95=%.2fms max=%.2fms\n", n, sum/n, vals[1], p95, vals[n];
  }'
wait
```
**Healthy target**: Loaded `avg - idle_avg < 15ms` and `P95 - idle_avg < 25ms`. Larger spikes indicate bufferbloat or upstream congestion.

### 30s UDP Jitter & Loss Test (QUIC / Voice / Gaming Fidelity)
```sh
iperf3 -c <LANDING_IP> -p 5201 -u -b 50M -R -t 30
```
**Healthy target**: `Jitter < 2.0 ms`, `Lost/Total < 0.5%`. (Note: If the Relay is a low-CPU container, `-b 50M` is safer than saturating 100% of link bandwidth with UDP.)

## 7. Intentionally Avoided Tweaks

- **Third-party / unofficial kernels (BBRv3 mods, LotServer)**: Unnecessary on clean 0%-loss GSL paths and introduces stability/security risk.
- **MPTCP on single-NIC/single-path servers**: Zero throughput gain; middleboxes frequently drop MPTCP options.
- **Forcing `nf_conntrack` tuning when unused**: If `lsmod | grep conntrack` is empty, leave it unloaded — no conntrack overhead is the fastest state.
- **Single-target latency bias**: Client URL-test latency (`gstatic.com` vs `cp.cloudflare.com`) includes Landing-to-Target ISP peering; verify Relay <-> Landing RTT directly before blaming the trans-Pacific link.
