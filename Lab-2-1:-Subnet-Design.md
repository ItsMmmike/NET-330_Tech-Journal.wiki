# Subnet Design Lab

## Purpose:
In this lab, we use VLSM to design and build a network in Packet Tracer to meet the specifications for a given school environment.

## Materials:
* Cisco Packet Tracer

## Objective:

For this lab assignment, I used VLSM to create the following Subnet Table as shown below:


VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address
-- | -- | -- | -- | -- | --
200 | StuWireless | 900 | 10.6.0.0 | /22 | 10.6.0.1
210 | FSWireless | 650 | 10.6.4.0 | /22 | 10.6.4.1
110 | Student | 450 | 10.6.8.0 | /23 | 10.6.8.1
1 | Management | 250 | 10.6.10.0 | /24 | 10.6.10.1
100 | FacStaff | 200 | 10.6.11.0 | /24 | 10.6.11.1
130 | StuLab1 | 35 | 10.6.12.0 | /26 | 10.6.12.1
140 | StuLab2 | 35 | 10.6.12.64 | /26 | 10.6.12.65

The completed network should look similar to below:

(Screenshot)


===
## Working Notes/Documentation:
* Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
* Commands to create VLANS on switch
* Setting access and trunk ports on switch
* Configure interfaces in "ranges"