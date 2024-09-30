# Small Enterprise Class Lab

## Purpose:
In this lab we use Packet Tracer to design and build a small enterprise network for a community healthcare facility

## Materials:
* Cisco Packet Tracer
* Packet Tracer Lab Starter File

## Objective:
For this lab assignment, I used VLSM to create the following Subnet Table as shown below:

VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address | DHCP Pool Range
-- | -- | -- | -- | -- | -- | --
10 | Clinic | 300 | 10.20.0.0 | /23 | 10.20.0.1 | 10.20.0.2 - 10.20.1.50
20 | Visitor | 300 | 10.20.2.0 | /23 | 10.20.2.1 | 10.20.2.2 - 10.20.3.50
30 | Office | 300 | 10.20.4.0 | /23 | 10.20.4.1 | 10.20.4.2 - 10.20.5.50
40 | Counseling | 150 | 10.20.6.0 | /24 | 10.20.6.1 | 10.20.6.2 - 10.20.6.160
1 | Default Subnet | 150 | 10.20.7.0 | /24 | 10.20.7.1 | 10.20.7.1 - 10.20.7.160

(brief lab details here)
(Screenshot)

===
## Working Notes/Documentation:

### Configuring the "Hospital-Router" - Border L3 Switch
===
### Setting Switch/Router Hostname
* `(config)# hostname Hospital-Router`

### Configure VLANs
* (config)# vlan 10
  * (config-vlan)# name Clinic
* (config)# vlan 20
  * (config-vlan)# name Visitor
* (config)# vlan 30
  * (config-vlan)# name Office
* (config)# vlan 40
  * (config-vlan)# name Counseling

<!--- (^^can this be format as a chart??) -->

### Enable Routing on L3 Switch
* `# ip routing`

### Setting up a Default Gateway IP for each VLAN Interface
* `ena` > `conf t` > `int vlan <vlan number>` > `ip address <IP_Address> <Subnet_Mask>`
* `ip helper-address <DHCP-Server-IP>`
* `no shut` <-- Very Important!!

### Configuring Trunk Ports
* `ena` > `conf t` > `int <int-name>` > `switchport trunk encapsulation dot1q` > `switchport mode trunk` > `no shut`

<!--- ^^Provide table of trunk ports used + assigned here??? -->


### Note-Title-Goes-Here
(info here)