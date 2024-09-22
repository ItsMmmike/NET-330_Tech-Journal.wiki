# Small Enterprise Lab

## Purpose:
In this lab, I worked together with a group to learn how to configure VLANs, Trunking, and Routing on a small enterprise network environment consisting of

## Materials:
* x3 Cisco Switches (3750)
* x3 Power Cables
* x4 Ethernet Cables
* x1 Serial Cable (USB-A to RJ45)
* x2 Workstation Clients (with Kali installed)

## Objective:
For this Assignment, our group was responsible for configuring the "Yonder" Distribution Area Network. The completed setup should look and function similar to the diagram below:

![image](https://github.com/user-attachments/assets/2e37837d-80e6-4f8e-ae22-d2f13c46405c)

===
## Working Notes/Documentation:

> Info on how to remote to a Cisco Console can be found --> [Here](https://github.com/ItsMmmike/NET-330_Tech-Journal/wiki/Lab-1-1#connecting-to-a-router-terminal-using-putty)

### == Multilayer Switch Config ==

***

### Resetting a Cisco Switch's Configuration:
* In EXEC mode, run the following commands to reset the current switch configuration back to defaults
  * `#write erase`
  * `#reload`

### Configuring a Cisco Switch/Router's Hostname:
* `#hostname <new-hostname-here>`

### Enable Routing + Configure VLANs
* 

### Note-Title-Goes-Here
(info here)

### == Admin/Clinic Edge Switch Configs ==


## Additional Troubleshooting Notes:
** Make sure to use `switchport mode trunk` to enable your trunk ports on a Cisco Switch, otherwise VLAN networking will not work between either switches.