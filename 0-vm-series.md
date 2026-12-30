Let's configure your existing **Palo Alto VM-Series firewall in EVE-NG** from scratch. We will start with management access, then use the web GUI for the remaining configuration.

# **Lab 01 – Initial Firewall Setup and Management Configuration**



Beginner practical lab

VM-Series on EVE-NG



## **1. Lab topology**

**Your Windows PC**

Web browser / PuTTY

10.0.4.x (example)

**Palo Alto VM-Series**

Management interface (MGT)

# **10.0.4.210**

Example addressing only. Use an unused IP reachable from your PC.

## **2. Step 1 – Start the firewall**

1. Open EVE-NG.
2. Open your Palo Alto lab.
3. Right-click the VM-Series node.
4. Select Start.
5. Open the Console.
6. Wait for the firewall to finish booting.

Log in using:

```plaintext
Username: admin
Password: admin
```

On first login, the firewall may require you to change the default password.

## **3. Step 2 – Check the existing configuration**

Run:

```bash
show system info
```

Check the management interface:

```bash
show interface management
```

You should identify:

- PAN-OS version
- Firewall hostname
- Management IP
- Serial number
- Management interface status

## **4. Step 3 – Configure management IP**

For this example, we will use:

| Parameter     | Value         |
| ------------- | ------------- |
| Hostname      | PA-VM-LAB     |
| Management IP | 10.0.4.210    |
| Netmask       | 255.255.255.0 |
| Gateway       | 10.0.4.1      |
| DNS           | 8.8.8.8       |

**Important:** Confirm that `10.0.4.210` is unused and that `10.0.4.1` is actually the gateway on your management network before applying these values.

Enter configuration mode:

```bash
configure
```

Configure hostname:

```bash
set deviceconfig system hostname PA-VM-LAB
```

Configure static management IP:

```bash
set deviceconfig system type static

set deviceconfig system ip-address 10.0.4.210

set deviceconfig system netmask 255.255.255.0

set deviceconfig system default-gateway 10.0.4.1
```

Configure DNS:

```bash
set deviceconfig system dns-setting servers primary 8.8.8.8
```

Commit:

```bash
commit
```

Exit:

```bash
exit
```

These are the standard PAN-OS management configuration commands documented for VM-Series.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.paloaltonetworks.com\&sz=32)

docs.paloaltonetworks.com+1



## **5. Step 4 – Verify management connectivity**

Run:

```bash
show system info
```

Test gateway connectivity:

```bash
ping host 10.0.4.1
```

Test DNS resolution:

```bash
ping host updates.paloaltonetworks.com
```

The update server might not respond to ICMP, so check whether its hostname resolves.

## **6. Step 5 – Access the firewall GUI**

Open Chrome on your Windows machine:

**Palo Alto Web Interface**

# [**https://10.0.4.210**](https://10.0.4.210?utm_source=chatgpt.com)

&#x20;Copy URL

Log in with your administrator credentials.

You should now see the Palo Alto firewall dashboard.

## **7. Step 6 – Configure management services**

Navigate to:

**Device → Setup → Interfaces → Management**

Configure:

- HTTPS: Enabled
- SSH: Enabled
- HTTP: Disabled
- Telnet: Disabled
- Permitted IP addresses: Restrict to your administration PC's IP

Save and commit.

Palo Alto recommends restricting management access and avoiding plaintext HTTP and Telnet.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.paloaltonetworks.com\&sz=32)

docs.paloaltonetworks.com+1



## **8. Step 7 – Verify successful setup**

Run these commands:

```bash
show system info
show interface management
show jobs all
```

Expected result:

**Management interface**

Configured

**Hostname**

PA-VM-LAB

**Management IP**

10.0.4.210

**HTTPS access**

Working

**Configuration commit**

Successful

## **9. Lab completion checklist**

**Lab 01 progress**

## **0/9**

Firewall booted successfully

Changed default admin password

Configured hostname

Configured management IP and gateway

Configured DNS

Committed configuration

Verified management connectivity

Accessed web GUI

Restricted management services

## **Next lab**

**Lab 02 – Configure Ethernet Interfaces, Security Zones and Virtual Routers.**

Before proceeding, tell me one thing:

**Can you currently access your VM-Series web GUI, or are you still unable to reach its management IP?**

Official reference: [Palo Alto VM-Series initial configuration on KVM](https://docs.paloaltonetworks.com/vm-series/deployment/private-cloud/set-up-the-vm-series-firewall-on-kvm/install-the-vm-series-firewall-on-kvm/install-the-vm-series-firewall-using-virt-manager?utm_source=chatgpt.com).
