# openwrt-turris-omnia-orange-france

Example configuration for Turris Omnia 9 (OpenWrt) for Orange France FTTH.

This guide provides a working OpenWrt configuration for the Turris Omnia router on Orange France FTTH. It uses DHCP over VLAN 832 instead of PPPoE, mimicking a Livebox 3 to authenticate with Orange's network.

> **⚠️ Read "QoS / VLAN PCP tagging" below before going live.** If you skip it, the WAN comes up
> fine and the **router** will test at full speed, but every **LAN client** will be throttled to
> ~250 Mbps down / ~6 Mbps up. The fix is: **keep `egress_qos_mapping 0:6`, install the nft rules,
> and set `flow_offloading '0'`**. Do **not** change `0:6` to `0:0` (that breaks boot DHCP).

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
   - Replace `11:22:33:AA:BB:CC` with your **Livebox's MAC address** (on the `wan` interface)
   - Update `clientid` to `01` + MAC without colons (e.g., MAC `aa:bb:cc:dd:ee:ff` → `01aabbccddeeff`)
   - Update sendopts `61:` with the same clientid value

3. **Generate XAUTH values** (DHCP option 90 / DHCPv6 option 11)
   - Visit: `https://jsfiddle.net/kgersen/3mnsc6wy/`
   - Enter your Orange credentials (identifiant/mot de passe)
   - Copy the generated hex values for options 90 (DHCPv4) and 11 (DHCPv6) — they are identical

4. **Install the QoS / PCP fix (do NOT skip)** — see [QoS / VLAN PCP tagging](#qos--vlan-pcp-tagging-critical-for-full-lan-speed)
   - Keep `egress_qos_mapping` as `1:0 0:6 6:6` (do **not** change `0:6`)
   - Copy [`etc/nftables.d/nft-prio6-rules.include`](etc/nftables.d/nft-prio6-rules.include) to `/etc/nftables.d/`
   - Add the firewall include from [`etc/config/firewall-orange-qos.include`](etc/config/firewall-orange-qos.include)
   - **Disable flow offloading**: `uci set firewall.@defaults[0].flow_offloading='0' && uci commit firewall`
   - `fw4 reload`

5. **Apply and reboot (the only real test)**
   ```bash
   reboot
   ```

6. **Verify connectivity**
   ```bash
   ping -c 4 8.8.8.8
   ping6 -c 4 ipv6.google.com
   ```

---

## QoS / VLAN PCP tagging (CRITICAL for full LAN speed)

### The symptom

DHCP comes up fine, and the **router's own** speed test is good — but every **LAN PC** is throttled
to ~250 Mbps down / **~6 Mbps up**. PPPoE is unaffected. (If the nft rules below are not installed
at all, the router itself is slow too.)

### Root cause

Orange's BNG **rate-limits any upstream DATA frame carrying 802.1p PCP6** (or a non-zero DSCP) to
~6 Mbps. PCP6 is reserved for **control-plane** traffic only (DHCPv4 UDP/67, DHCPv6 UDP/547, ARP,
IGMP, ICMPv6 NS/NA/RS); every data frame must leave the WAN at **PCP0**.

A correct setup has **two cooperating pieces**:

1. **`egress_qos_mapping`** on the `eth2.832` device: `1:0 0:6 6:6` (`skb->priority` → VLAN PCP).
2. **nft `mangle_postrouting` rules**: set `skb->priority` to `6` for control frames, `1` for data.

```
control (DHCP/ARP/ICMPv6)   -> nft sets priority 6  -> '6:6' -> PCP6
data                        -> nft sets priority 1  -> '1:0' -> PCP0
```

This only works **if forwarded traffic goes through netfilter**. On the Turris Omnia,
`flow_offloading` (ON by default) sends established **forwarded** flows through a fast path that
**bypasses netfilter**, so they keep `skb->priority = 0`, and the `0:6` mapping tags them **PCP6 →
throttled**. The router's own traffic still goes through netfilter → PCP0, hence the classic
"router fast, LAN slow" split.

Two failure modes, both producing the ~6 Mbps cap:
- **No nft rules + `0:6`** → all traffic (router + LAN) tagged PCP6 → everything throttled.
- **nft rules + `0:6` + flow_offloading ON** → router fine, LAN throttled (offload bypass). **← the Omnia case**

### The fix (reboot-safe): keep `0:6`, disable `flow_offloading`

Three parts, **all required**:

**Part 1 — egress mapping** ([`etc/config/network`](etc/config/network)) — **keep `0:6`**:
```
list egress_qos_mapping '1:0'   # nft-marked data -> PCP0
list egress_qos_mapping '0:6'   # default & control plane -> PCP6 (REQUIRED for boot DHCP)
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
> In an `inet` (fw4) table, match ICMPv6 with `ip6 nexthdr ipv6-icmp`, **not** `ip protocol icmpv6`.

**Part 3 — load the nft rules + disable flow offloading**:
```bash
# load the nft rules (see etc/config/firewall-orange-qos.include)
fw4 reload

# CRITICAL on the Omnia: disable flow offloading so forwarded traffic goes through the nft rules
uci set firewall.@defaults[0].flow_offloading='0'
uci commit firewall
```
(equivalent file edit in `/etc/config/firewall`, `config defaults`: `option flow_offloading '0'`)

Then **reboot** and verify — that is the only real test that the config survives.

Result on the Omnia (Cortex-A9, software-routed): **~580/400 on the LAN** — CPU-bound, but beats
PPPoE's ~490/400. See [Optional: reach ~940](#optional-keep-flow_offloading-on-and-reach-940-a-moving-part) if you need more.

### Do NOT change `0:6` to `0:0`

At boot, the nft rules are not loaded yet, so boot-time DHCP **must** leave at PCP6 — and `0:6` is
what guarantees that. With `0:0`, boot DHCP leaves at PCP0 and **Orange rejects it** → no connection
after reboot. A live `/sbin/ip link set eth2.832 type vlan egress 0:0 1:0 6:6` *appears* to work
only because the lease was already established; it **never survives a reboot**.

### Optional: keep `flow_offloading` ON and reach ~940 (a moving part)

Disabling flow offloading caps the Omnia at ~580 (CPU-bound). If you want full line rate (~940),
keep offload **ON**, keep `0:6` (so boot DHCP is PCP6 and boots fine), and **flip the egress to
`0:0` only after `wan` is up** — automating the live change with a hotplug:

```sh
# /etc/hotplug.d/iface/10-orange-egress   (runs after DHCP succeeds at boot)
[ "$INTERFACE" = wan ] && [ "$ACTION" = ifup ] && \
  /sbin/ip link set eth2.832 type vlan egress 0:0 1:0 6:6
```

Boot: DHCP at PCP6 (`0:6`) → lease OK → hotplug flips to `0:0` → offloaded data at PCP0 → ~940.
Reboot-safe. **Tradeoff:** if the flip ever fails to run, the LAN falls back to throttled until you
re-run it (noticeable, one-line-fixable). This is **not** used in the default config.

### Alternative: netdev-egress marking — offload stays ON, no flip, no throttle failure mode

Tested on another platform (Ubiquiti EdgeRouter X / MT7621, OpenWrt 25.12.5, software **and
hardware** flow offloading enabled), this variant inverts the logic instead of flipping it at
runtime:

- `egress_qos_mapping` carries **no `0:6` entry** (only `1:1 … 7:7`): unmapped priority-0 frames
  leave at **PCP0**, so offloaded LAN data complies with "data = PCP0" without ever traversing a
  netfilter chain — nothing to bypass, nothing to flip.
- Control-plane packets are raised to priority 6 by a **`netdev`/egress** table
  ([`etc/nftables.d/orange-p6-netdev.nft`](etc/nftables.d/orange-p6-netdev.nft)). The egress hook
  sits at `dev_queue_xmit`, so it sees AF_PACKET frames (udhcpc's first DISCOVER) **and** is not
  bypassed by flow offloading. Control-plane traffic is CPU-originated and never offloaded, so it
  is always marked — including **DHCP renewals**, which the flip variant above sends at PCP0.

Why not just drop the table into an fw4 include: **don't** — a netdev chain can only be created
while its device exists. At boot, fw4 (S19) runs before netifd (S20) has created `eth2.832`, and
`nft -f` is transactional: the failing include aborts the **entire** firewall load and the router
runs with no firewall until something reloads it. The table must live outside fw4:

- [`etc/hotplug.d/net/05-orange-p6`](etc/hotplug.d/net/05-orange-p6) loads it the moment the
  kernel registers the VLAN device (deterministic boot ordering);
- [`etc/hotplug.d/firewall/05-orange-p6`](etc/hotplug.d/firewall/05-orange-p6) reloads it after
  every fw4 reload (fw4 starts with `flush ruleset`, which destroys foreign tables too);
- an optional `*/5min` cron line (in the file header) self-heals any missed event.

Measured on the ER-X with this setup: DHCPv4/v6 captured at `p 6`, 8000+ data frames captured at
`p 0`, no Orange throttle, and the WAN comes back at the **first** DISCOVER after reboot. Numbers
are platform-dependent (the MT7621 needs hardware offload where the Omnia is fine in software) —
the point is the failure modes, not the speed: worst case here is a lost first DISCOVER retried
3 s later, versus a silent fallback to ~6 Mbps if the egress flip is ever missed.

**Requires kernel ≥ 5.16** for the netdev egress hook (OpenWrt ≥ 24.10; 23.05 ships 5.15).

### Why PPPoE is unaffected

PPPoE uses `eth2.835`, which has **no `egress_qos_mapping`** → all traffic leaves PCP0 → never
throttled. That is the entire reason "PPPoE just works" and DHCP "doesn't".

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
- MAC address: **Replace** `11:22:33:AA:BB:CC` with your **Livebox's MAC address** (not your router's). On an 8021q VLAN device, the `macaddr` on the `wan` **interface** sets the DHCP client-id's MAC but **not** the on-wire L2 MAC (the wire keeps the router's real MAC). That is fine — Orange authenticates via option 90, not the L2 MAC. (Putting `macaddr` on the `eth2.832` **device** instead would also set the on-wire MAC, but it is not required and forces a re-DHCP.)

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
If you see a non-trivial number of `p 6` on TCP/data frames → data is tagged PCP6 → you have
flow_offloading ON (or the nft rules missing). See the QoS fix.

### Check the live egress map
```bash
# iproute2 (full) shows only non-default entries:
/sbin/ip -d link show eth2.832 | grep egress          # healthy: egress-qos-map { 0:6 6:6 }
# /proc view shows the full table:
grep -i egress /proc/net/vlan/eth2.832                 # healthy: 0:6 1:0 6:6   (KEEP 0:6, do not use 0:0)
```

### Check that the nft rules are loaded
```bash
nft list chain inet fw4 mangle_postrouting | grep "priority set"
# expect: meta priority set 0:1  and several 0:6 lines
```

### Check flow offloading (must be 0)
```bash
uci -q get firewall.@defaults[0].flow_offloading        # MUST be 0; if 1, LAN data is throttled
```

### Quick live test of the router's own upload (sanity)
```bash
dd if=/dev/zero bs=1M count=40 2>/dev/null | \
  curl -s -o /dev/null -w 'upload=%{speed_upload} B/s\n' --max-time 25 \
  -X POST --data-binary @- https://speed.cloudflare.com/__up
# expect tens of MB/s, NOT ~600000 B/s
```

### Common mistakes
- **Changing `egress_qos_mapping '0:6'` to `'0:0'`** → breaks boot DHCP (Orange rejects it). Keep `0:6`.
- **Leaving `flow_offloading '1'`** → offloaded LAN data bypasses the nft rules → throttled to ~6 Mbps. Set it to `0`.
- `option macaddr` on the **interface** vs the **device** — on an 8021q device only the former is in effect for the DHCP client-id; the on-wire L2 MAC stays the router's real MAC (fine; Orange auths via option 90).
- `ip protocol icmpv6` in an inet table → invalid; use `ip6 nexthdr ipv6-icmp`.
- `/etc/init.d/network reload` to change the egress map sometimes drops the DHCP lease. The **reboot is the only real test**.

### Optional: WAN liveness keepalive (only if the session drops under load)
`fe80::ba0:bab` is the **link-local address of Orange's gateway** on your WAN link — the next-hop
(the device whose MAC `e4:81:84…` shows up in captures, and the `via fe80::ba0:bab` in your IPv6
default route). It is *not* your home LAN; `fe80::/10` just means "this cable segment only".

If you ever see the DHCP session get dropped ("blasted") under sustained heavy upload, some setups
add a keepalive — an ARP (v4) and an ICMPv6 neighbor-solicitation to `fe80::ba0:bab` roughly every
120 s — so the BNG keeps visibility of the router. A manual one-off check:
```bash
ping6 -I eth2.832 fe80::ba0:bab
```
You most likely **do not need this** — if your WAN has been stable, skip it.

---

## PPPoE vs DHCP

On the **same line**, with this config:
| Mode | Router test | LAN PC test |
|---|---|---|
| PPPoE (VLAN 835) | ~630/256 | ~490/400 |
| DHCP (VLAN 832), `flow_offloading=0` + `0:6` + nft **[default]** | ~850/350 | **~580/400** |
| DHCP, `flow_offloading=1` + hotplug flip to `0:0` **[optional]** | ~840/380 | ~940/410 |

The default DHCP config (offload off) is reboot-safe and beats PPPoE. The optional flip reaches
line rate but adds a moving part. PPPoE "working better" is only a symptom of a broken PCP config.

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
