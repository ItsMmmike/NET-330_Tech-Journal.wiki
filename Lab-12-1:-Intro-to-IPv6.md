# Intro to IPv6

## Purpose:
* In this lab, we learn how to configure IPv6 within a small enterprise network environment such that several company networks are able to ping each other using their assigned IPv6 addresses.

## Materials:
* Cisco Packet Tracer
* Packet Tracer Starter File

## Objective:
* The completed lab should look similar to below:

(Screenshot)

* Additionally, the following network table was used to help configure this environment:

Router | Interface | IPv6 Network Prefix
-- | -- | --
VTEL ISP | Fa0/0 | 1800:2200:185::/64
Champlain College | Fa0/1 (to internal) | 2620:E4:C000::/64
Middlebury College | Fa0/1 (to internal) | 2001:1890:139D::/64


===
## Working Notes/Documentation:

### Configuring IPv6 Networking for Champlain/Middlebury Routers
* Repeat the following commands for each Router:

```bash
# Configuring IPv6 Network Prefix for the Router's Internal Networks
ena
conf t
ipv6 general-prefix <prefix-name (ex. "champ-pre")> <prefix-ID (ex. "x:x:x:x::/64")>

# Enable IPv6 Local Routing
ena
conf t
ipv6 unicast-routing

# Configure Interface w/ new IPv6 Network Prefix
int fa0/1
ipv6 address x:x:x:x::1/64
no shut

```

### Configuring IPv6 Network Host/PC using SLAAC
* On each Workstation, enable Automatic IPv6 Configuration
  * This will allow the system to obtain the necessary IPv6 Network Prefix from the Default Gateway as well as assign its own IPv6 address via SLAAC

![image](https://github.com/user-attachments/assets/56d7de4d-bb40-4e85-8641-1554107b21ad)

![image](https://github.com/user-attachments/assets/a3406d96-e6eb-4194-bd70-42678dc625f9)

===
## Deliverables: