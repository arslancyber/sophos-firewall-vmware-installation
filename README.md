# Sophos Firewall on VMware Workstation — Home Lab Installation

A complete installation of **Sophos Firewall (SFOS 22.0.3 MR-3)** as a virtual
machine in **VMware Workstation**, with a Windows 10 client placed behind the
firewall on a private virtual LAN. Screenshots are from the actual lab build
on 17 December 2026. The firewall serial number is hidden in the screenshots
before publishing.

By Muhammad Arslan — IT Trainee, Akhuwat University, Kasur

## What was built

| Item | Details |
|---|---|
| Firewall | Sophos Firewall, model SFVUNL (virtual appliance) |
| Firmware | SFOS 22.0.3 MR-3-Build576 |
| Host software | VMware Workstation |
| Firewall VM name | `sophos-setup` |
| WAN interface | PortB — DHCP address `192.168.38.135/24`, gateway `192.168.38.2` |
| LAN interface | `172.16.16.16` (Sophos default LAN address) |
| LAN virtual network | Custom **VMnet2** |
| Client VM | Windows 10 x64 — 4 GB RAM, 2 processors, 60 GB disk |
| Client network | Custom **VMnet2**, connected / connect at power on |
| Web admin | `https://172.16.16.16:4444` from the Windows client |
| Licence step | Claim firewall — 30-day Xstream Protection, Web Server Protection and Email Protection evaluation option selected |

## Lab topology

![Lab topology](screenshots/00-lab-topology.svg)

The Windows client sits on the private VMnet2 network, so its only path out
is through the Sophos LAN interface. The Sophos WAN interface (PortB) gets
its address by DHCP from the VMware NAT network. This is the same idea as a
real office setup — clients inside, firewall at the edge, internet outside —
built entirely inside one PC.

## Installation steps

### 1. Create the Sophos virtual machine in VMware

Create a new virtual machine in VMware Workstation for the Sophos Firewall
virtual appliance image and name it `sophos-setup`. A firewall needs at
least **two network adapters**:

- **Adapter 1 — LAN:** Custom virtual network **VMnet2**. This is the
  private inside network where client machines live.
- **Adapter 2 — WAN:** the VMware NAT network, so the firewall can reach
  the internet through the host.

Keeping LAN and WAN on separate virtual networks is the key point of the
lab: traffic from the client must pass through the firewall instead of
going straight to the host network.

### 2. Power on and check the console

Power on the `sophos-setup` VM. After the first boot, the Sophos console
shows the firmware version and the network settings. In this build the WAN
interface came up automatically by DHCP:

- **Firmware:** SFOS 22.0.3 MR-3-Build576
- **Interface:** PortB (Physical), zone **WAN**
- **IPv4/Netmask:** `192.168.38.135/255.255.255.0 (DHCP)`
- **IPv4 Gateway:** `192.168.38.2`

![Sophos console showing WAN DHCP address](screenshots/01-sophos-console-wan-dhcp.png)

A DHCP address on PortB confirms the WAN side is connected and the
firewall can reach the outside network.

### 3. Put the Windows client behind the firewall

Open the Windows 10 VM settings and set its network adapter to
**Custom: Specific virtual network → VMnet2**, with **Connected** and
**Connect at power on** ticked. The client hardware in this lab is 4 GB
RAM, 2 processors and a 60 GB disk.

![Windows 10 client network adapter set to VMnet2](screenshots/02-windows-client-vmnet2.png)

Now the Windows machine is on the same private network as the Sophos LAN
interface, and not directly on the host or NAT network.

### 4. Open the web admin and finish the first-time setup

From the Windows client, browse to the Sophos LAN address:

```text
https://172.16.16.16:4444
```

The browser shows a certificate warning because the firewall uses a
self-signed certificate in the lab — continue to the page and sign in with
the admin account created during setup. Complete the first-time setup
wizard: hostname, admin password, LAN/WAN interface settings, and time
zone. In this lab the firewall hostname was set to `Arslan-sophose`.

### 5. Claim the firewall and licence

Register/claim the firewall to the Sophos account. The claim dialog offers
two choices; the option selected here was:

> Claim with 30 days Xstream Protection, Web Server Protection and Email
> Protection evaluation license.

![Claim firewall dialog](screenshots/03-claim-firewall-licence.png)

The evaluation licence enables the protection features — intrusion
prevention, web and application control, email and web server protection —
for testing in the lab, instead of only the base firewall licence.

### 6. Verify in the Control center

After setup, the Sophos **Control center** confirms the firewall is running:

- **Model/firmware:** SFVUNL, SFOS 22.0.3 MR-3-Build576
- **Signed in as:** `admin@Arslan-sophose`
- **CPU:** 82% · **Memory:** 53% at the time of the screenshot
- **Uptime:** 10 minutes
- **Firewall health check:** 9 of 31 policies compliant (29%),
  22 noncompliant — 11/17 high, 9/11 medium, 2/3 low severity

![Sophos Control center after installation](screenshots/04-sophos-control-center.png)

## What the health check means

A fresh installation is not a finished, hardened firewall. The health
check shows **22 noncompliant policies**, which is expected before
hardening. The next configuration steps for this lab are:

1. Create LAN-to-WAN firewall rules with web and application control
   instead of allowing all traffic.
2. Turn on intrusion prevention (IPS) policies for client traffic.
3. Enable DNS protection and check the DNS settings handed to clients.
4. Restrict web admin access to the LAN only, and review admin accounts.
5. Set up backup of the firewall configuration.
6. Test from the Windows client: browsing, blocked categories, and the
   log viewer, to prove traffic really passes through the firewall.

## Notes

- **Why VMnet2 for the LAN:** a custom virtual network isolates the client
  and the firewall LAN from the host. If the client were left on NAT, it
  would bypass the firewall and the lab would prove nothing.
- **WAN by DHCP:** in a lab, DHCP from VMware NAT is the simplest WAN. In
  production the WAN would normally be a static public address from the
  ISP.
- **Serial number hidden:** the firewall serial/hostname is blacked out in
  the published screenshots. Never publish serial numbers, passwords or
  licence keys in a public repository.
- **Certificate warning:** expected with the self-signed lab certificate;
  a production firewall should use a proper certificate.

## Skills practised

`Sophos Firewall` `SFOS` `VMware Workstation` `Virtual networking (VMnet)`
`LAN / WAN design` `DHCP` `Firewall licensing` `Network security lab`

## About

Muhammad Arslan — IT Trainee at Akhuwat University, Kasur, working in
system and network administration, with a focus on cybersecurity and
firewalls.

- GitHub: https://github.com/arslanhnyr
- LinkedIn: https://www.linkedin.com/in/arslandecode
- Related project: [Windows 10 on VMware Workstation](https://github.com/arslanhnyr/windows-10-vmware-workstation-installation)
