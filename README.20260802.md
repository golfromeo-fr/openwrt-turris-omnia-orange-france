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
Before the nft rules were in place, the symptom was "everything slow", which initially looked like
a fiber, DHCP-option, MAC, or Orange-provisioning issue — none of which were the cause.

## Root cause

Orange's BNG **rate-limits any upstream DATA frame carrying 802.1p priority 6 (PCP6)** — or a
non-zero DSCP — to ~6 Mbps. PCP6 must reach **control-plane traffic only** (DHCP/ARP/IGMP/ICMPv6);
every data frame must leave the WAN at **PCP0**.

The setup needs **two cooperating config pieces**:
1. `egress_qos_mapping` on `eth2.832` (`skb->priority` → VLAN PCP).
2. nft `mangle_postrouting` rules that set `skb->priority` to `6` for control frames and `1` for data.

Two failure modes, both producing the ~6 Mbps cap:
- **(A)** No nft rules + `egress_qos_mapping '0:6'` → all traffic (data included) tagged PCP6.
- **(B)** nft rules present + `'0:6'` + **flow offloading ON** → forwarded (LAN→WAN) flows take the
  fast path that **bypasses netfilter**, keep `skb->priority = 0`, and `0:6` tags them PCP6.
  The router's own traffic still goes through netfilter → PCP0, so it looks fine while LAN clients
  are throttled. **(This was our case.)**

PPPoE is immune because `eth2.835` has no `egress_qos_mapping` → everything leaves PCP0.

## Fix applied

1. **egress mapping** on `eth2.832` device: `list egress_qos_mapping '0:6'` → **`'0:0'`**.
2. **nft control-plane marking** — new file `etc/nftables.d/nft-prio6-rules.include`, loaded via a
   firewall include into `mangle_postrouting` (`meta priority set 0:1` for data, `0:6` for
   DHCP/IGMP/ICMPv6/ICMP).
3. **Livebox MAC** moved onto the `eth2.832` **device** (so the on-wire L2 MAC is the Livebox's,
   not the router's real MAC).
4. `flow_offloading` left **ON** (correct, now that data defaults to PCP0).

## Result

LAN PC speed test: **~940 Mbps down / ~410 Mbps up** (was 250/6) — full line rate.

## Verification (run on the router)

```bash
# egress map: must NOT contain 0:6
grep -i egress /proc/net/vlan/eth2.832          # expect: 0:0 1:0 6:6

# upstream DATA frames must be PCP0 (no p 6)
tcpdump -e -nn -i eth2 -c 40 'vlan and tcp' | grep -o 'p [0-9]' | sort | uniq -c

# nft rules loaded
nft list chain inet fw4 mangle_postrouting | grep "priority set"
```

## Files changed in this repo

| File | Change |
|---|---|
| `etc/config/network` | `egress_qos_mapping '0:6'` → `'0:0'` (the throttle fix); Livebox MAC added on the `eth2.832` device; explanatory comments merged. All other options/comments unchanged. |
| `etc/nftables.d/nft-prio6-rules.include` | **New** — nft rules marking control-plane traffic to PCP6. |
| `etc/config/firewall-orange-qos.include` | **New** — fw4 include block to load the nft rules into `mangle_postrouting`. |
| `README.md` | Added: "QoS / VLAN PCP tagging" (root cause + 3-part fix), "Troubleshooting", "PPPoE vs DHCP"; corrected the misleading `'0:6'`/"Background" guidance. Original content preserved. |

## Notes

- The fix was first applied **live** (`/sbin/ip link set eth2.832 type vlan egress 0:0 1:0 6:6`,
  no restart) and then made persistent in `/etc/config/network`.
- `ip` in PATH is BusyBox; the full iproute2 lives at `/sbin/ip`.
- Changing the egress map via `/etc/init.d/network reload` once dropped the DHCP lease; the live
  `ip link set … egress` + edit-the-file approach is safer.

## Sources

- https://lafibre.info/remplacer-livebox/durcissement-du-controle-de-loption-9011-et-de-la-conformite-protocolaire/ (PCP/DSCP throttling + option 90/11 CHAP, by an Orange network engineer)
- https://lafibre.info/orange-debit/5g-home-debit-limite-a-5-mbs-avec-les-flux-dscp-0x08/ (~5–6 Mbps DSCP throttle)
- https://lafibre.info/remplacer-livebox/remplacement-de-la-livebox-par-un-routeur-openwrt-18-dhcp-v4v6-tv/ (ubune's OpenWrt guide, source of the nft mangle approach)
