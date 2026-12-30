# Full Lab: Palo Alto VM-Series on EVE-NG

## 1. Objective
Set up management access, interface management profiles, interfaces, zones, NAT and security policy so that the Windows machines reach the internet through the firewall.

## 2. Topology

```
 Winserver e0 --- e0/2 +-----+
                       | sw1 | e0/3 --- eth1/2 [ PaloAlto ] eth1/1 --- Net (internet)
 Win       e0 --- e0/1 +-----+                 [          ] mgmt   --- Net (management)
```

| Device | Interface | IP address | Gateway | Zone |
|---|---|---|---|---|
| PaloAlto | mgmt | 192.168.1.50/24 | 192.168.1.1 | none |
| PaloAlto | ethernet1/1 | DHCP | from DHCP | outside |
| PaloAlto | ethernet1/2 | 10.10.10.1/24 | none | inside |
| Win | e0 | 10.10.10.10/24 | 10.10.10.1 | inside |
| Winserver | e0 | 10.10.10.20/24 | 10.10.10.1 | inside |

> Replace the 192.168.1.x values with addresses from your management network.
> sw1 needs no configuration if all ports are in the default VLAN 1.

## 3. Start the lab
1. Start PaloAlto, sw1, Win and Winserver.
2. Wait 5-10 minutes for the firewall to boot.

## 4. Management IP (firewall console)
Log in with `admin` / `admin` on a new firewall and change the password. If already changed, use your own.

```
configure
set deviceconfig system type static
set deviceconfig system ip-address 192.168.1.50 netmask 255.255.255.0 default-gateway 192.168.1.1
set deviceconfig system dns-setting servers primary 8.8.8.8 secondary 1.1.1.1
set deviceconfig system hostname PA-LAB-FW01
commit
exit
```

Open `https://192.168.1.50` in a browser. If your web UI already works, keep your current management IP and skip this section.

## 5. Interface management profile
An interface management profile controls which services a **data interface** answers, such as ping, HTTPS or SSH. It is separate from the mgmt port settings.

1. Go to **Network > Network Profiles > Interface Mgmt**.
2. Click **Add**.
3. Name: `allow-ping`
4. Under Network Services, tick **Ping**.
5. Click **OK**.

> Do not enable HTTPS or SSH on the outside interface.

## 6. Configure ethernet1/1 (outside)
**Network > Interfaces > Ethernet > ethernet1/1**

| Tab | Setting | Value |
|---|---|---|
| Top | Interface Type | Layer3 |
| Config | Virtual Router | default |
| Config | Security Zone | New Zone: `outside` |
| IPv4 | Type | DHCP Client |
| IPv4 | Create default route | Enabled |

Leave Management Profile as **None**.

## 7. Configure ethernet1/2 (inside)
**Network > Interfaces > Ethernet > ethernet1/2**

| Tab | Setting | Value |
|---|---|---|
| Top | Interface Type | Layer3 |
| Config | Virtual Router | default |
| Config | Security Zone | New Zone: `inside` |
| IPv4 | Type | Static, add `10.10.10.1/24` |
| Advanced > Other Info | Management Profile | `allow-ping` |

> If you see Logical Router instead of Virtual Router, select your logical router.

## 8. NAT rule
**Policies > NAT > Add**

| Tab | Setting | Value |
|---|---|---|
| General | Name | `inside-to-internet` |
| Original Packet | Source Zone | inside |
| Original Packet | Destination Zone | outside |
| Original Packet | Source Address | 10.10.10.0/24 |
| Translated Packet | Translation Type | Dynamic IP and Port |
| Translated Packet | Address Type | Interface Address |
| Translated Packet | Interface | ethernet1/1 |

## 9. Security policy
**Policies > Security > Add**

| Tab | Setting | Value |
|---|---|---|
| General | Name | `allow-inside-out` |
| Source | Zone | inside |
| Source | Address | 10.10.10.0/24 |
| Destination | Zone | outside |
| Application | Applications | ping, dns, web-browsing, ssl |
| Service/URL Category | Service | application-default |
| Actions | Action | Allow |
| Actions | Log Setting | Log at Session End |

Click **Commit**.

## 10. Windows IP settings
Press **Win+R**, run `ncpa.cpl`, then open **Properties > Internet Protocol Version 4**.

| Setting | Win | Winserver |
|---|---|---|
| IP address | 10.10.10.10 | 10.10.10.20 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Default gateway | 10.10.10.1 | 10.10.10.1 |
| Preferred DNS | 8.8.8.8 | 8.8.8.8 |

## 11. Verification
On Win and Winserver:

```
ipconfig
ping 10.10.10.1
ping 8.8.8.8
nslookup google.com
```

On the firewall CLI:

```
show interface all
show routing route
show running nat-policy
show running security-policy
show session all filter source 10.10.10.10
```

> With advanced routing enabled, use `show advanced-routing route`.

In the web UI, check **Monitor > Logs > Traffic**.

## 12. Troubleshooting

| Problem | Check |
|---|---|
| Console not opening | HTML5 console or Client Pack, node is running |
| `allow-ping` not listed | Create it as in section 5 |
| Cannot ping 10.10.10.1 | Profile applied, commit done, Windows IP, cabling |
| eth1/1 has no IP | Cloud network type, DHCP Client, commit |
| Cannot ping 8.8.8.8 | Default route, NAT rule, security policy |
| IP works but names fail | DNS setting on Windows, `dns` in the policy |

## 13. Backup
**Device > Setup > Operations > Save named configuration snapshot**, then **Export named configuration snapshot**.
