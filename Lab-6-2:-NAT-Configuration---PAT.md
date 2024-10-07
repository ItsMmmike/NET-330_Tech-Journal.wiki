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

### Commands used to configure PAT on a Cisco Router
1. Ensure that routing has been configured and the NAT "inside" + "outside" interfaces have been defined.

```bash
# 



```


===
## Deliverables:

### Deliverable 1:

![image](https://github.com/user-attachments/assets/3b6c6776-1f5e-4e6f-98f3-a7182f1e6820)

> Figure 1: Screenshot of the IP NAT Table on my Router 1 CLI Interface showing the internal PCs successfully connecting to the web server (20.0.0.2) using a single IP via PAT.
