# NAT Configuration - PAT

## Purpose:
In this lab, we use Packet Tracer in order to learn how to configure PAT such that many devices on a given network can communicate with a web server using a single public IP address.

## Materials:
* Cisco Packet Tracer
* Lab Packet Tracer File

## Objective:
The completed lab environment should look similar to below:

![image](https://github.com/user-attachments/assets/cdfb649f-d338-42b8-a7d4-b89f09af4ac2)


===
## Working Notes/Documentation:

### Configuring PAT on a Cisco Router
> Pre-Req: Ensure that routing has been configured and the NAT "inside" + "outside" interfaces have been defined. (**Additional config info --> [Here](https://github.com/ItsMmmike/NET-330_Tech-Journal/wiki/Lab-6-1:-NAT-Configuration---Static-NAT#setting-nat-interfaces))

```bash
# Creating an Address Pool containing the IP addresses that the internal clients can use
# (pool only contains 1 address)
R1(config)> ip nat pool <Pool-Name-Here> <Public-IP> <Public-IP-Again> netmask <Subnet-Mask-Here>

# Creating an access-list used to define which Internal IPs can use the specified Public IP Pool from above
R1(config)> access-list 1 permit <Internal-IP-Network-Address> <Reverse-Subnet-Mask-Notation>

# Assign the newly created Address Pool and Access List to the inside/internal interface using NAT 
# - (Note: Overload = Public IP can be used by up to 64,000 clients)
R1(config)> ip nat inside source list 1 pool <Pool-Name-Here> overload

```

### Verifying PAT via the NAT Table
In order to verify if PAT is working correctly, you can use the following command below to view the router's current NAT Table:
* `R1#show ip nat translations`

===
## Deliverables:

### Deliverable 1:

![image](https://github.com/user-attachments/assets/3b6c6776-1f5e-4e6f-98f3-a7182f1e6820)

> Figure 1: Screenshot of the IP NAT Table on my Router 1 CLI Interface showing the internal PCs successfully connecting to the web server (20.0.0.2) using a single IP via PAT.
