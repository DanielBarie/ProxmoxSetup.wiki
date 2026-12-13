# Architecture and requirements

Project goals, constraints, architecture decisions and server hardware.

# Using Proxmox to serve GNS3 VMs for a Student Networking Lab.


Our goal is to set up lab environment for students to learn basic network / network management.
We need to do this efficiently because the number of students is quite large. Terraform will be used for duplicating a VM template.

There are some base assumptions:
- Max. number of concurrent students per lab session is approx. 25. (Has proven to work for up to 50 concurrent users after RAM upgrade to 1TB)

And some constraints:
- We work in a computing lab.
- No funding for continuous licensing fees (basically a one-shot lump sum of money that has/had to be spent immediately).
- Lab infrastructure (i.e. Windows Desktop PCs) can/may not be modified (no additional programs/apps).

# Decision based on constraints / available infrastructure
- No hardware-based solution (i.e. cobbling individual nodes (e.g. RasPi even if available)), too much of a hassle for a large number of students.
- Set up Virtualization Server: Proxmox, no licensing fees.
- Serve VMs to students, no installation of programs on local computing lab clients required, VMs can be reached via RDP.
- Run a simulation environment on the VMs (GNS3, several alternatives available which aren't nearly as feature-rich as GNS3).
- Provide a complete desktop environment to students (i.e. including Word Processor), so lab reports may be composed/submitted directly from VMs.
 

# Prerequisites
So I have this nice litte server...
```
lscpu                                                                                               
Architecture:                    x86_64                                                                                 
CPU op-mode(s):                  32-bit, 64-bit                                                                        
Byte Order:                      Little Endian                                                                         
Address sizes:                   43 bits physical, 48 bits virtual                                                      
CPU(s):                          96                                                                                     
On-line CPU(s) list:             0-95                                                                                   
Thread(s) per core:              2                                                                                      
Core(s) per socket:              24                                                                                     
Socket(s):                       2                                                                                      
NUMA node(s):                    2                                                                                      
Vendor ID:                       AuthenticAMD                                                                           
CPU family:                      23                                                                                     
Model:                           49                                                                                     
Model name:                      AMD EPYC 7352 24-Core Processor 
```

---
[Wiki home](Home) · [Proxmox host installation](Proxmox-Host)
