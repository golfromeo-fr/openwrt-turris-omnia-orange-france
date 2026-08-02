# Changes — 2026-08-02

Summary of the DHCP/LAN-speed investigation and fix applied on 2026-08-02.

## Problem

After replacing the Livebox with the Turris Omnia on **DHCP (VLAN 832)**, the connection was
throttled to **~250 Mbps down / ~6 Mbps up — on the router AND on every LAN client alike.**
(PPPoE on VLAN 835 was unaffected and ran at full speed.)

This evolved in two stages during the investigation:
1. **Initially** (no nft rules + `egress_qos_mapping '0:6'`): ALL upstream traffic was tagged
   PCP6, so **both** the router and the LAN were throttled to ~6 Mbps up (router-side upload
   test measured ~5 Mbps).
2. **After the nft control-plane rules were added**: the router's own traffic recovered (it goes
   through netfilter → PCP0 → ~840/380), but **LAN clients stayed throttled** — because
   `flow_offloading` sends forwarded flows through a fast path that bypasses netfilter, leaving
   them tagged PCP6.

That "router fast, LAN slow" gap was the clue that pointed at flow offloading + the `0:6` map.

## Root cause

Orange's BNG **rate-limits any upstream DATA frame carrying 802.1p PCP6** (or a non-zero DSCP) to
~6 Mbps. PCP6 is reserved for **control-plane** traffic only (DHCP/ARP/IGMP/ICMPv6); data must
leave the WAN at **PCP0**.

A correct setup needs **two cooperating pieces**: the `egress_qos_mapping` (`1:0 0:6 6:6`) that
maps `skb->priority` → VLAN PCP, and **nft `mangle_postrouting` rules** that set `skb->priority`
to `6` for control frames and `1` for data. This only works **if forwarded traffic goes through
netfilter** — and on the Omnia, `flow_offloading` (ON by default) bypasses netfilter for forwarded
flows, so they stay at priority 0 and the `0:6` mapping tags them PCP6.

PPPoE is immune because `eth2.835` has no `egress_qos_mapping` → everything leaves PCP0.

## Fix (reboot-safe): keep `0:6` + nft rules + `flow_offloading '0'`

1. **egress mapping** on `eth2.832` device: **keep `1:0 0:6 6:6`** (do NOT change to `0:0`).
2. **nft control-plane marking** — new file `etc/nftables.d/nft-prio6-rules.include`, loaded via a
   firewall include into `mangle_postrouting`.
3. **`flow_offloading '0'`** in `/etc/config/firewall` (`config defaults`) — so forwarded LAN data
   goes through the nft rules instead of the offload fast-path.

With offload OFF, all forwarded traffic goes through nft → data PCP0, control PCP6. And `0:6`
guarantees **boot-time DHCP** leaves at PCP6 (before the nft rules load).

### Why `0:6` must NOT become `0:0`
At boot, before the nft rules load, DHCP must leave at PCP6; `0:6` guarantees that. With `0:0`,
boot DHCP leaves at PCP0 and **Orange rejects it** → no connection after reboot. (We learned this
the hard way: a live `ip link set … egress 0:0` *appears* to work only because the lease was
already up; it never survives a reboot. **The reboot is the only real test.**)

## Result (reboot-safe)

LAN PC speed test after reboot: **~580 Mbps down / ~400 Mbps up** (was 250/6). Beats PPPoE
(~490/400). Throughput is CPU-bound on the Omnia (Cortex-A9) because flow offloading is off.

## Optional: reach ~940 with a hotplug flip (not used by default)

To get full line rate (~940) instead of the ~580 CPU-bound figure: keep `flow_offloading '1'`,
keep `0:6` (boot DHCP stays PCP6), and flip the egress to `0:0` only after `wan` comes up:
```sh
# /etc/hotplug.d/iface/10-orange-egress
[ "$INTERFACE" = wan ] && [ "$ACTION" = ifup ] && \
  /sbin/ip link set eth2.832 type vlan egress 0:0 1:0 6:6
```
Boot: DHCP at PCP6 (`0:6`) → lease OK → flip to `0:0` → offloaded data at PCP0 → ~940/410.
Tradeoff: if the flip fails to run, the LAN falls back to throttled until re-run. Not enabled here.

## Verification (run on the router, after a reboot)

```bash
# egress map: must contain 0:6 (NOT 0:0)
grep -i egress /proc/net/vlan/eth2.832          # expect: 0:6 1:0 6:6

# flow offloading: must be 0
uci -q get firewall.@defaults[0].flow_offloading # expect: 0

# nft rules loaded
nft list chain inet fw4 mangle_postrouting | grep "priority set"

# upstream DATA frames must be PCP0 (no p 6)
tcpdump -e -nn -i eth2 -c 40 'vlan and tcp' | grep -o 'p [0-9]' | sort | uniq -c
```

## Files changed in this repo

| File | Change |
|---|---|
| `etc/config/network` | `egress_qos_mapping` kept as `1:0 0:6 6:6` (reverted an earlier wrong `0:0`); comments corrected. Livebox MAC stays on the `wan` interface (on-wire L2 MAC remains the router's real MAC — Orange auths via option 90). |
| `etc/nftables.d/nft-prio6-rules.include` | **New** — nft rules marking control-plane traffic to PCP6; comment notes `flow_offloading` must be `0`. |
| `etc/config/firewall-orange-qos.include` | **New** — fw4 include block to load the nft rules into `mangle_postrouting`. |
| `README.md` | Added: "QoS / VLAN PCP tagging" (root cause + the `0:6`+nft+offload-off fix + the optional ~940 flip), "Troubleshooting", "PPPoE vs DHCP". Warns **not** to change `0:6`→`0:0`. Original content preserved. |

## Sources

- https://lafibre.info/remplacer-livebox/durcissement-du-controle-de-loption-9011-et-de-la-conformite-protocolaire/ (PCP/DSCP throttling + option 90/11 CHAP, by an Orange network engineer)
- https://lafibre.info/orange-debit/5g-home-debit-limite-a-5-mbs-avec-les-flux-dscp-0x08/ (~5–6 Mbps DSCP throttle)
- https://lafibre.info/remplacer-livebox/remplacement-de-la-livebox-par-un-routeur-openwrt-18-dhcp-v4v6-tv/ (ubune's OpenWrt guide: the `0:6 1:0 6:6` egress + nft mangle approach, and the "disable offloading" advice)
