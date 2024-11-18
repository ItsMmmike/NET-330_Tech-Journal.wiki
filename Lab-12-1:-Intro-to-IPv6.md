# Lab-Title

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
ipv6 address <prefix-name> ::1/64
no shut

```

### Configuring IPv6 Network Host/PC using SLAAC
```bash
# 
```

===
## Deliverables: