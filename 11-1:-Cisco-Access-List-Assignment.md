# Lab-Title

## Purpose:
(info here)

## Materials:
(materials-here)

## Objective:
(brief lab details here)
(Screenshot)

===
## Working Notes/Documentation:

### General ACL Configuration Info
* To create a new ACL, enter global `Config Mode' then use the `ip access-list` command to create the necessary Access Control Lists (*See sections below for ACL Types)
* To assign the ACL, enter `Interface Config Mode` then run the `ip access-group` command apply the selected Access Control List (**You must also specify whether the rule applies to traffic entering `IN` or leaving `OUT` a given interface)

### Other ACL Notes
* Rules apply in order from top to bottom (also if you need reorder, you must delete and recreate the ACL as the order cannot be changed when the list is created)
* There is also a hidden "Deny All" rule applied to each ACL list --> if this is not desired, you must apply a "permit any" rule to the end of your list if necessary

### Configuring Standard ACLs on a Cisco Router
(info here)

### Configuring Extended ACLs on a Cisco Router


===
## Deliverables: