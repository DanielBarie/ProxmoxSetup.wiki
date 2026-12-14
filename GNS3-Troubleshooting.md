# GNS3 troubleshooting and appliances

Image uploads, appliance placement and guest images.

# GNS3 related stuff
## Uploading large images via SSH
  - ssh into gns3 vm
  - wget the image to `/opt/gns3/images/<subdir according to image type` e.g. `/opt/gns3/images/QEMU` for .qcow2
  - saves so much time :)

## Random communications errors between devices
- Watch out: Run all your appliances on the same VM/Server. Don't mix. 
- Take special care with the docker containers (e.g. webterm). They default to the local VM and won't be able to communicate with appliances running on another VM
- Example: Running a DHCP Server (Mikrotik CHR) on a remote VM, adding an instance of webterm set to DHCP. Webterm won't get a lease. You won't even see DHCP packets on a link when capturing.
 ![Screenshot with appliances on different VMs](https://github.com/DanielBarie/ProxmoxSetup/blob/main/gns3_dockerlocal_othersremote.png "Appliances on different hosts won't communicate.") 
                                                
## Go big or go bust
Get some real guests going
### Ubuntu 20.04 LTS
- The Ubuntu template supplied with the GUI is an old one (v18 LTS). To use a newer one: https://www.gns3.com/marketplace/appliances/ubuntu-cloud-guest
- Be patient when logging in with ubuntu/ubuntu. It will take a while to complete the cloud init for setting username/password.
                                                
           

---
[Wiki home](Home) · [Terraform troubleshooting](Terraform-Troubleshooting) · [VM troubleshooting](VM-Troubleshooting)


- [GNS3 rootless Docker – appliance compatibility and acceptance tests](GNS3-Rootless-Docker)
