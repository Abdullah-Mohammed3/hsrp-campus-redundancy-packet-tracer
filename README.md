# HSRP Gateway Redundancy and Load Sharing (Packet Tracer)

## Objective

Use two multilayer switches as the default gateway for four VLANs. Test what happens to traffic from PC1 to SRV1 when I turn off MLS1 and turn it back on.

## Topology

![Campus network topology](images/01-network-topology.png)

- 2 x Routers (R1 and R2)
- 2 x Multilayer Switches (MLS1 and MLS2)
- 3 x Access Switches (SW1, SW2 and SW3)
- 9 x PCs and 1 x Server (SRV1)

Each access switch connects to both multilayer switches. PC1 connects to SW1 in VLAN 10 and SRV1 connects to SW3 in VLAN 40.

## Port Assignment

| Connected To | MLS1 | MLS2 | Link Type |
|---|---|---|---|
| SW1 | Fa0/1 | Fa0/2 | Trunk |
| SW2 | Fa0/3 | Fa0/4 | Trunk |
| SW3 | Fa0/5 | Fa0/6 | Trunk |
| Other multilayer switch | Fa0/10 and Fa0/11 | Fa0/10 and Fa0/11 | LACP trunk (Po5) |
| R1 / R2 | G0/1 to R1 | G0/1 to R2 | Routed |

## VLAN Addressing

| VLAN | Network | MLS1 SVI | MLS2 SVI | Default Gateway |
|---|---|---|---|---|
| 10 | 192.168.10.0/26 | 192.168.10.61 | 192.168.10.62 | 192.168.10.1 |
| 20 | 192.168.20.0/27 | 192.168.20.29 | 192.168.20.30 | 192.168.20.1 |
| 30 | 192.168.30.0/28 | 192.168.30.13 | 192.168.30.14 | 192.168.30.1 |
| 40 | 192.168.40.0/29 | 192.168.40.5 | 192.168.40.6 | 192.168.40.1 |

## What I Configured

1. Enabled IP routing and configured the SVIs on both multilayer switches.
2. Bundled Fa0/10 and Fa0/11 into a Layer 2 EtherChannel using LACP.
3. Used the VLAN ID as the HSRP group number and the first usable IP as the virtual IP.
4. Set the priority to 110 on the preferred switch and kept the default priority of 100 on the other switch.
5. Enabled `preempt` on both switches and matched the Rapid PVST+ root bridge with the active gateway for each VLAN.

## Why

- **Virtual IP** — PC1 uses `192.168.10.1` as its gateway even when the active switch changes.
- **Load sharing** — MLS1 forwards traffic for VLANs 10 and 20. MLS2 does the same for VLANs 30 and 40.
- **Preemption** — When MLS1 comes back up, its higher priority lets it take back VLANs 10 and 20 automatically.

## Results

I checked `show standby brief` on [MLS1](images/02-mls1-hsrp.png) and [MLS2](images/03-mls2-hsrp.png).

| VLAN | Active | Standby | STP Root |
|---|---|---|---|
| 10 | MLS1 | MLS2 | MLS1 |
| 20 | MLS1 | MLS2 | MLS1 |
| 30 | MLS2 | MLS1 | MLS2 |
| 40 | MLS2 | MLS1 | MLS2 |

From PC1, the first ping to SRV1 timed out and the next three got replies. The first hop was `192.168.10.61` (MLS1).

![Ping and traceroute from PC1 to SRV1](images/04-inter-vlan-connectivity.png)

## Tests

### 1. MLS1 Failure

I started `ping -t 192.168.40.2` on PC1 and turned off MLS1.

![MLS1 powered off](images/05-mls1-failure.png)

MLS2 took over VLANs 10 and 20 and stayed active for VLANs 30 and 40.

![MLS2 active for all four VLANs](images/06-hsrp-failover.png)

I saw [five consecutive timeouts](images/07-failover-ping.png) before the replies came back. I ran `tracert` again and the first hop changed to `192.168.10.62` (MLS2).

![First hop through MLS2](images/08-failover-traceroute.png)

### 2. MLS1 Recovery

I turned MLS1 back on while running the continuous ping. I saw [six consecutive timeouts](images/11-recovery-ping.png) before SRV1 replied again.

[MLS1](images/09-mls1-recovery.png) became active again for VLANs 10 and 20. [MLS2](images/10-mls2-recovery.png) stayed active for VLANs 30 and 40.

![First hop back through MLS1](images/12-recovery-traceroute.png)

| Test | PC1 Default Gateway | First Hop | Destination |
|---|---|---|---|
| Normal | 192.168.10.1 | 192.168.10.61 | 192.168.40.2 |
| MLS1 down | 192.168.10.1 | 192.168.10.62 | 192.168.40.2 |
| MLS1 back up | 192.168.10.1 | 192.168.10.61 | 192.168.40.2 |

## Troubleshooting

I got a duplicate IP warning for `192.168.30.1` on VLAN 30. The source MAC was `0000.0C07.AC00`.

The last two digits pointed to HSRP group 0. I had left out the group number on one switch. I removed the virtual IP from group 0 and configured it under group 30. I checked both switches again and saw MLS2 as active and MLS1 as standby.

The saved MLS2 config still has `standby 0 preempt` under VLAN 40, with no virtual IP for group 0. This setting is not needed and can be removed.

## Verification Commands

- `show standby brief`
- `show spanning-tree vlan 10`
- `show etherchannel summary`
- `show interfaces trunk`
- `ping -t 192.168.40.2`
- `tracert 192.168.40.2`

## Device Configs

- [MLS1](config/MLS1.txt)
- [MLS2](config/MLS2.txt)
- [R1](config/R1.txt)
- [R2](config/R2.txt)

## What I Learned

- The first hop in traceroute changed twice, but I never changed the default gateway on PC1.
- The standby switch can take over when the active switch fails. Preemption lets the preferred switch take the role back when it returns.
- I tested a full switch failure using traffic between VLANs 10 and 40. Both VLANs are directly connected to each multilayer switch, so this test does not verify the OSPF path through R1 or R2.
- I did not configure HSRP interface tracking or test losing only the routed uplink. That is a separate test.

## Tools

- Cisco Packet Tracer
- [Packet Tracer Lab File](HSRP.pkt)
