# openwrt-turris-omnia-orange-france

Example configuration for Turris Omnia 9 (OpenWrt) for Orange France FTTH.

This guide provides a working OpenWrt configuration for the Turris Omnia router on Orange France FTTH. It uses DHCP over VLAN 832 instead of PPPoE, mimicking a Livebox 3 to authenticate with Orange's network.

> **⚠️ Read "QoS / VLAN PCP tagging" below before going live.** If you skip it, the WAN comes up
> fine and the **router** will test at full speed, but every **LAN client** will be throttled to
> ~250 Mbps down / ~6 Mbps up. This is fixed by **two config pieces that must be installed
> together** (the `egress_qos_mapping` + the nft control-plane rules).

## Overview

- LAN bridge with ports lan0-lan4
- WAN interface on VLAN 832 with DHCP client for Livebox 3 compatibility
- IPv6 (DHCPv6) enabled, /56 prefix requested
- Backup PPPoE configuration (disabled) for VLAN 835
- Automatic AUTH (option 90 / option 11) renewal
- **802.1p PCP tagging of control-plane traffic only** (required for full LAN speed)

## Quick Setup

1. **Find your Livebox's MAC address**
   - Check the label/sticker on your Orange Livebox 3
   - It's usually labeled as "MAC address" or "Address" in format `XX:XX:XX:XX:XX:XX`

2. **Edit the network configuration**
   - Copy [`etc/config/network`](etc/config/network) to your router's `/etc/config/network`
   - Replace `11:22:33:AA:BB:CC` with your **Livebox's MAC address** (on the `eth2.832` device
     and the `wan` interface)
   - Update `clientid` to `01` + MAC without colons (e.g., MAC `aa:bb:cc:dd:ee:ff` → `01aabbccddeeff`)
   - Update sendopts `61:` with the same clientid value

3. **Generate XAUTH values** (DHCP option 90 / DHCPv6 option 11)
   - Visit: `https://jsfiddle.net/kgersen/3mnsc6wy/`
   - Enter your Orange credentials (identifiant/mot de passe)
   - Copy the generated hex values for options 90 (DHCPv4) and 11 (DHCPv6) — they are identical

4. **Install the QoS / PCP fix (do NOT skip)** — see [QoS / VLAN PCP tagging](#qos--vlan-pcp-tagging-critical-for-full-speed)
   - Copy [`etc/nftables.d/nft-prio6-rules.include`](etc/nftables.d/nft-prio6-rules.include) to `/etc/nftables.d/`
   - Add the firewall include from [`etc/config/firewall-orange-qos.include`](etc/config/firewall-orange-qos.include)
   - `fw4 reload`

5. **Apply the configuration**
   ```bash
   /etc/init.d/network restart
   ```

6. **Verify connectivity**
   ```bash
   ping -c 4 8.8.8.8
   ping6 -c 4 ipv6.google.com
   ```

---

## QoS / VLAN PCP tagging (CRITICAL for full speed)

### The symptom

After replacing the Livebox, everything *looks* fine: the router's own speed test reports full
speed (e.g. 800–940 Mbps down / 380–410 Mbps up), LAN clients get a public IPv4 and a `/56`.

But **speed tests from a LAN PC** are catastrophic: ~250 Mbps down, **~6 Mbps up**.

PPPoE on VLAN 835 does **not** have this problem — only the DHCP/VLAN-832 path is affected. This
makes people wrongly blame the fiber, the DHCP options, the MAC, or Orange's provisioning. None of
those are the cause.

### Root cause

Orange's BNG **rate-limits any upstream DATA frame that carries 802.1p priority 6 (PCP6)** — or
any non-zero DSCP — to about **6 Mbps**. PCP6 is reserved for Orange **control-plane** traffic
only (DHCPv4 UDP/67, DHCPv6 UDP/547, ARP, IGMP, ICMPv6 NS/NA/RS). Every data frame must leave the
WAN at **PCP0**.

A correct setup has **two cooperating pieces**:

1. **`egress_qos_mapping`** on the `eth2.832` device: maps `skb->priority` → VLAN PCP.
2. **nft `mangle_postrouting` rules**: set `skb->priority` to `6` for control frames, `1` for data.

```
traffic type                    skb->priority   egress map   -> VLAN PCP
control (DHCP/ARP/ICMPv6)   =>   6            -> 6:6        -> PCP6   (correct)
data, going through netfilter=>  1            -> 1:0        -> PCP0   (correct)
data, flow-OFFLOADED (fast path)=> 0          -> 0:0        -> PCP0   (correct)
```

**Two ways it goes wrong, both producing the ~6 Mbps cap:**

- **(A) Missing nft rules + `egress_qos_mapping '0:6'`.** With no nft rules, every packet keeps
  `skb->priority = 0`, and `0:6` tags *all* traffic (data included) as PCP6 → throttled.
- **(B) nft rules present + `'0:6'` + flow offloading ON.** The sneaky case on the Turris Omnia.
  `flow_offloading` sends established **forwarded** (LAN→WAN) flows through a fast path that
  **bypasses netfilter**, so their `skb->priority` stays `0`, and `0:6` tags them PCP6 → **LAN
  clients are throttled, but the router itself is fine** (its own traffic goes through netfilter
  → priority 1 → PCP0). This is the classic "router fast, LAN slow" discrepancy.

> This repository previously shipped the buggy `'0:6'` value. It is now `'0:0'`.

### The fix (3 parts)

**Part 1 — egress mapping on the `eth2.832` device** ([`etc/config/network`](etc/config/network)):
```
config device
        option name 'eth2.832'
        option type '8021q'
        option ifname 'eth2'
        option vid '832'
        option macaddr '11:22:33:AA:BB:CC'   # your Livebox MAC, on the DEVICE
        list egress_qos_mapping '1:0'   # nft-marked data -> PCP0
        list egress_qos_mapping '0:0'   # default / offloaded data -> PCP0   [was '0:6']
        list egress_qos_mapping '6:6'   # control plane -> PCP6
```

**Part 2 — nft control-plane marking** ([`etc/nftables.d/nft-prio6-rules.include`](etc/nftables.d/nft-prio6-rules.include)):
```
oifname "eth2.832" counter meta priority set 0:1
oifname "eth2.832" ip protocol icmp counter meta priority set 0:6
oifname "eth2.832" ip protocol igmp counter meta priority set 0:6
oifname "eth2.832" udp dport 67 counter meta priority set 0:6
oifname "eth2.832" udp dport 547 counter meta priority set 0:6
oifname "eth2.832" ip6 nexthdr ipv6-icmp counter meta priority set 0:6
```
> Note: in an `inet` (fw4) table, match ICMPv6 with `ip6 nexthdr ipv6-icmp`, **not**
> `ip protocol icmpv6` (the latter appears in some guides and is silently invalid).

**Part 3 — load the nft rules via fw4** ([`etc/config/firewall-orange-qos.include`](etc/config/firewall-orange-qos.include)):
```
config include
        option path '/etc/nftables.d/nft-prio6-rules.include'
        option type 'nftables'
        option position 'chain-append'
        option chain 'mangle_postrouting'
```

Apply: `fw4 reload`. **Do not disable flow offloading** — with `0:0` in the egress map, offloaded
data correctly becomes PCP0, and you keep the throughput benefit.

### Why PPPoE is unaffected

PPPoE uses `eth2.835`, which has **no `egress_qos_mapping`** → all traffic leaves PCP0 → never
throttled. PPPoE frames also are not flow-offloaded. That is the entire reason "PPPoE just works"
and DHCP "doesn't" — it is purely the VLAN-832 egress tagging, not the line, the fiber, the DHCP
options, or Orange's provisioning.

---

## Network Configuration

The [`etc/config/network`](etc/config/network) file contains a working configuration for Orange France FTTH using DHCP over VLAN 832 (instead of PPPoE). It includes:
- LAN bridge with ports lan0-lan4
- WAN interface on VLAN 832 with DHCP client for Livebox 3 compatibility
- IPv6 (DHCPv6) enabled
- Backup PPPoE configuration (disabled) for VLAN 835

### DHCPv4 (WAN) Details
- Uses VLAN 832 on eth2
- Vendor class: `sagem`
- User class: `FSVDSL_livebox.Internet.softathome.Livebox3`
- Client ID: `01` + MAC without colons (must match the `macaddr` value)
- Custom DHCP options for Orange Livebox 3 authentication
- MAC address: **Replace** `11:22:33:AA:BB:CC` with your **Livebox's MAC address** (not your router's). It must be set on the `eth2.832` **device** (for the on-wire L2 MAC) and on the `wan` interface (for the DHCP client-id).

#### DHCP Option Hex Decoding
The `sendopts` values contain hex-encoded data:
- Option 12 (Hostname): `6c697665626f78` → "livebox"
- Option 60 (Vendor Class): `736167656d` → "sagem"
- Option 77 (User Class): `2b46535644534c5f6c697665626f782e496e7465726e65742e736f66746174686f6d652e4c697665626f7833` → "+FSVDSL_livebox.Internet.softathome.Livebox3"
- Option 90: `XAUTH` (special marker for Orange authentication)

### DHCPv6 (WAN6) Details
- Uses VLAN 832 on eth2
- Client ID: `00030001A23456781926` (static example)
- Requested prefix: auto
- Custom option 11 (RFC 3315) for XAUTH authentication
- Custom option 15 for user class
- Custom option 16 for vendor class
- Custom option 17 for IVPv6 request

#### DHCPv6 Option Hex Decoding
The `sendopts` values contain hex-encoded data:
- Option 11: `XAUTH` (special marker for Orange authentication)
- Option 15 (User Class): `FSVDSL_livebox.Internet.softathome.Livebox3`
- Option 16 (Vendor Class): Enterprise number 1038 (0x040e) + "sagem"
  - `0000040e` = enterprise 1038, `0005736167656d` = "sagem"
- Option 17 (Vendor Info): Enterprise number 1368 (0x0558) + "IPV6_REQUESTED"
  - `00000558` = enterprise 1368, `0006` = length, `495056365f524551554553544544` = "IPV6_REQUESTED"

### PPPoE Backup (Disabled)
- VLAN 835 on eth2 (backup configuration)
- MAC address: **Replace** `11:22:33:AA:BB:CC` with your **Livebox's MAC address** (same as WAN section)
- Username/password placeholders: `fti/replace_with_login` and `replace_with_password`
- PPPoE needs no PCP tagging and is never throttled by Orange (see QoS section).

### XAUTH Generation
The XAUTH values are generated using the JSFiddle tool referenced in the network file:
`https://jsfiddle.net/kgersen/3mnsc6wy/`

Enter your Orange credentials to generate the hex-encoded XAUTH values for both DHCPv4 (option 90) and DHCPv6 (option 11). Option 90 and option 11 use **identical bytes**.

## Automatic AUTH Renewal

**Important:** Orange France rejects AUTH strings that have been used for more than 5-8 weeks. This configuration includes automatic AUTH renewal to prevent connectivity issues.

### How It Works
The AUTH string (used in DHCP options 90 and 11) is dynamically generated with a random salt each time the renewal script runs. This ensures a fresh AUTH string is always used.

### Files
- [`etc/config/orange-auth`](etc/config/orange-auth) - Your Orange credentials (FTI login/password)
- [`etc/config/orange-gen-auth.sh`](etc/config/orange-gen-auth.sh) - AUTH string generator (creates dynamic XAUTH)
- [`etc/config/orange-auth-init.sh`](etc/config/orange-auth-init.sh) - Init script (runs at boot)
- [`etc/config/97-orange-config`](etc/config/97-orange-config) - Hotplug script (renews on wan ifdown)
- [`etc/config/99-wan6-delay`](etc/config/99-wan6-delay) - Delays wan6 to ensure wan is ready

### Installation
```bash
# Copy all config files to your router
cp etc/config/* /etc/config/

# Enable AUTH renewal on boot
ln -s /etc/config/orange-auth-init.sh /etc/init.d/orange-auth
/etc/init.d/orange-auth enable

# Enable hotplug renewal (when wan goes down/up)
ln -s /etc/config/97-orange-config /etc/hotplug.d/iface/97-orange-config

# Enable wan6 delay (prevents wan6 failure)
ln -s /etc/config/99-wan6-delay /etc/hotplug.d/iface/99-wan6-delay

# Restart network
/etc/init.d/network restart
```

### Manual Renewal
```bash
/etc/config/orange-gen-auth.sh
/etc/init.d/network restart
```

The AUTH will automatically renew:
- On router boot
- When the WAN interface goes down (ifdown event)
- Manually by running the generator script

---

## Troubleshooting

All commands run on the router (`ssh root@192.168.1.1`). None change state except where noted.

### "Router speed test is great, LAN clients are slow (~6 Mbps up)"
This is the PCP-on-data throttle (see above). Verify with a capture:
```bash
# Tally the VLAN PCP of upstream DATA frames. Healthy = almost all "p 0".
tcpdump -e -nn -i eth2 -c 40 'vlan and tcp' | grep -o 'p [0-9]' | sort | uniq -c
```
If you see a non-trivial number of `p 6` on TCP/data frames → data is tagged PCP6 → fix the
egress map + install the nft rules.

### Check the live egress map
```bash
# iproute2 (full) shows only non-default entries:
/sbin/ip -d link show eth2.832 | grep egress          # healthy: egress-qos-map { 6:6 }
# /proc view shows the full table:
grep -i egress /proc/net/vlan/eth2.832                 # healthy: 0:0 1:0 6:6   (NOT 0:6)
```

### Check that the nft rules are loaded
```bash
nft list chain inet fw4 mangle_postrouting | grep "priority set"
# expect: meta priority set 0:1  and several 0:6 lines
```

### Check flow offloading
```bash
uci -q get firewall.@defaults[0].flow_offloading        # 1 = on (fine, do NOT disable)
```

### Quick live test of the router's own upload (sanity)
```bash
dd if=/dev/zero bs=1M count=40 2>/dev/null | \
  curl -s -o /dev/null -w 'upload=%{speed_upload} B/s\n' --max-time 25 \
  -X POST --data-binary @- https://speed.cloudflare.com/__up
# expect tens of MB/s, NOT ~600000 B/s
```

### Apply the egress fix WITHOUT a restart (live, no flap)
If you only need to flip the map on a running box:
```bash
/sbin/ip link set eth2.832 type vlan egress 0:0 1:0 6:6
```
Then make it permanent by editing `0:6` → `0:0` in `/etc/config/network`.
(`ip` in PATH is BusyBox; the full iproute2 lives at `/sbin/ip`.)

### Common mistakes
- `egress_qos_mapping '0:6'` → throttles all data. Use `'0:0'`.
- `option macaddr` on the **interface** instead of the **device** → wire keeps the real MAC.
- `ip protocol icmpv6` in an inet table → invalid; use `ip6 nexthdr ipv6-icmp`.
- `/etc/init.d/network reload` to change the egress map sometimes drops the DHCP lease. Prefer the
  live `ip link set … egress` + edit the file, then reboot when convenient.

---

## PPPoE vs DHCP

On the **same line**, with this config:
| Mode | Router test | LAN PC test |
|---|---|---|
| PPPoE (VLAN 835) | ~630/256 | ~490/400 |
| DHCP (VLAN 832, **with the QoS fix**) | ~840/380 | **~940/410** |

DHCP/IPoE with correct PCP tagging is the faster path. PPPoE "working better" is a symptom of the
missing/broken PCP config, not a property of the line.

### Fallback to PPPoE (always available)
```bash
uci set network.wan_pppoe.disabled='0'; uci commit network; ifup wan_pppoe   # and optionally: ifdown wan
```

---

## Source

- https://lafibre.info/remplacer-livebox/remplacement-de-la-livebox-par-un-routeur-openwrt-18-dhcp-v4v6-tv
- https://lafibre.info/remplacer-livebox/durcissement-du-controle-de-loption-9011-et-de-la-conformite-protocolaire/ (Orange network engineer's explanation of PCP/DSCP throttling and the option 90/11 CHAP auth)
- https://lafibre.info/orange-debit/5g-home-debit-limite-a-5-mbs-avec-les-flux-dscp-0x08/ (the ~5–6 Mbps DSCP throttle)
- https://jsfiddle.net/kgersen/3mnsc6wy/ (option 90/11 generator)
- https://www.rfc-editor.org/rfc/rfc3118 (RFC 3118 - DHCP Authentication)
