# Lab: Static Routing and Destination NAT (Topics 4 and 6)

## Before you start
- The full lab (management, interfaces, zones, source NAT, security policy) is complete and Win can reach the internet.
- Save a snapshot: **Device > Setup > Operations > Save named configuration snapshot**.
- Replace 192.168.1.x with your own cloud network. Pick an **unused** address for eth1/1.

## Topology change
Winserver moves from sw1 to its own **DMZ** interface on the firewall.

```
 Win e0 --- e0/1 [ sw1 ] e0/3 --- eth1/2 [ PaloAlto ] eth1/1 --- Net (internet)
                                          [          ] eth1/3 --- e0 Winserver (DMZ)
                                          [          ] mgmt   --- Net (management)
```

| Device | Interface | IP address | Gateway | Zone |
|---|---|---|---|---|
| PaloAlto | ethernet1/1 | 192.168.1.60/24 | 192.168.1.1 | outside |
| PaloAlto | ethernet1/2 | 10.10.10.1/24 | none | inside |
| PaloAlto | ethernet1/3 | 10.20.20.1/24 | none | dmz |
| Winserver | e0 | 10.20.20.20/24 | 10.20.20.1 | dmz |
| sw1 | Vlan1 | 10.10.10.2/24 | 10.10.10.1 | inside |
| sw1 | Loopback0 | 172.16.50.1/24 | none | behind sw1 |

---

# Part A: Virtual router and static routing

## A1. Understand the virtual router
The virtual router holds the firewall's routing table. An interface must belong to a virtual router to route traffic. Connected networks are added automatically. Other networks need static or dynamic routes.

## A2. Check the virtual router
**Network > Virtual Routers > default > Router Settings > General**
- Confirm ethernet1/1 and ethernet1/2 are listed.

> If advanced routing is enabled, use **Network > Routing > Logical Routers**.

## A3. Change eth1/1 to a static address
**Network > Interfaces > Ethernet > ethernet1/1 > IPv4**
1. Type: **Static**
2. Add `192.168.1.60/24`

This removes the DHCP default route, so internet access stops until A4 is done.

## A4. Add the default route
**Virtual Routers > default > Static Routes > IPv4 > Add**

| Setting | Value |
|---|---|
| Name | `default-route` |
| Destination | 0.0.0.0/0 |
| Interface | ethernet1/1 |
| Next Hop | IP Address: 192.168.1.1 |
| Metric | 10 |

Click **Commit**.

## A5. Create a network behind sw1
On sw1:

```
enable
configure terminal
interface vlan 1
 ip address 10.10.10.2 255.255.255.0
 no shutdown
interface loopback 0
 ip address 172.16.50.1 255.255.255.0
exit
ip route 0.0.0.0 0.0.0.0 10.10.10.1
end
write memory
```

## A6. Add a static route to that network

| Setting | Value |
|---|---|
| Name | `to-sw1-lan` |
| Destination | 172.16.50.0/24 |
| Interface | ethernet1/2 |
| Next Hop | IP Address: 10.10.10.2 |

Click **Commit**.

## A7. Verify
On the firewall CLI:

```
show routing route
test routing fib-lookup virtual-router default ip 8.8.8.8
test routing fib-lookup virtual-router default ip 172.16.50.1
ping source 10.10.10.1 host 172.16.50.1
ping source 192.168.1.60 host 8.8.8.8
```

In the route table, **A** means active, **C** connected and **S** static.

From Win: `ping 8.8.8.8`

## A8. Practice fault
1. Change the next hop of `to-sw1-lan` to 10.10.10.99 and commit.
2. Ping 172.16.50.1 again. It should fail.
3. Check the route table, correct the next hop and commit.

---

# Part B: Destination NAT

Destination NAT lets a user on the outside reach a DMZ server using the firewall's outside address.

## B1. Move Winserver
1. Shut down the firewall (`request shutdown system`) and stop it.
2. Stop Winserver and delete its link to sw1.
3. Connect **Winserver e0** to **PaloAlto eth1/3**.
4. Start both.

## B2. Configure ethernet1/3

| Setting | Value |
|---|---|
| Interface Type | Layer3 |
| Virtual Router | default |
| Security Zone | New Zone: `dmz` |
| IPv4 | 10.20.20.1/24 |
| Management Profile | `allow-ping` |

Click **Commit**.

## B3. Prepare Winserver
Set IP `10.20.20.20`, mask `255.255.255.0`, gateway `10.20.20.1`.

In PowerShell (as Administrator):

```
Install-WindowsFeature -Name Web-Server -IncludeManagementTools
```

Open `http://localhost` on Winserver. The IIS page should appear.

## B4. Allow inside users to reach the DMZ
**Policies > Security > Add**

| Setting | Value |
|---|---|
| Name | `inside-to-dmz` |
| Source Zone | inside |
| Destination Zone | dmz |
| Destination Address | 10.20.20.20 |
| Application | web-browsing, ping |
| Service | application-default |
| Action | Allow |

## B5. Create the destination NAT rule
**Policies > NAT > Add**

| Tab | Setting | Value |
|---|---|---|
| General | Name | `publish-web` |
| Original Packet | Source Zone | outside |
| Original Packet | Destination Zone | **outside** |
| Original Packet | Destination Interface | ethernet1/1 |
| Original Packet | Service | service-http |
| Original Packet | Destination Address | 192.168.1.60 |
| Translated Packet | Destination Translation Type | Static IP |
| Translated Packet | Translated Address | 10.20.20.20 |

## B6. Create the security rule for published traffic
**Policies > Security > Add**

| Setting | Value |
|---|---|
| Name | `outside-to-web` |
| Source Zone | outside |
| Destination Zone | **dmz** |
| Destination Address | **192.168.1.60** |
| Application | web-browsing |
| Service | application-default |
| Action | Allow |
| Log | At Session End |

Click **Commit**.

> Key rule: the security policy uses the **pre-NAT IP address** and the **post-NAT zone**.

## B7. Test
From a PC on the outside network (usually your own laptop, if it shares the cloud network), browse to `http://192.168.1.60`.

On the firewall CLI (192.168.1.100 is an example client address):

```
test nat-policy-match from outside to outside source 192.168.1.100 destination 192.168.1.60 destination-port 80 protocol 6
test security-policy-match from outside to dmz source 192.168.1.100 destination 192.168.1.60 destination-port 80 protocol 6
show session all filter destination 192.168.1.60
```

In **Monitor > Logs > Traffic**, enable the NAT destination IP column. It should show 10.20.20.20.

---

# Troubleshooting

| Problem | Check |
|---|---|
| No internet after A3 | Default route, next hop, eth1/1 address |
| 172.16.50.1 unreachable | sw1 Vlan1 is up, static route next hop |
| Web page not loading from outside | NAT zones, security rule zone and address, IIS running, Winserver gateway |
| Session shows `incomplete` | Server not replying: check its gateway and Windows Firewall |
| Client cannot reach 192.168.1.60 at all | Cloud type must be reachable from the client; NAT-type clouds block inbound connections |
