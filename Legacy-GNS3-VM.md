# Legacy GNS3 appliance

Historical approaches, appliance setup and lessons learned; not the preferred desktop setup.

# VM setup history
This section is sort of a documentation along the way.  
- First, we tried running GNS3 VM (Compute) images. These were accessed from GUI components installed on the local Windows PCs. We thus failed to achieve one of our main goals (not to install software on the pool PCs). Another issue was the permanent danger of incompatible versions of GUI and VM. Not great. So the Web GUI of the VM was the next logical step. Well, not quite ready, yet.
- I like Ubuntu and there's good documentation for installing GNS3 in a Ubuntu environment. So we chose to have a full desktop environment with GUI and compute (quem) installed in Ubuntu VMs. RDP / VNC won't work as intended. Not such a good idea.
- So much pain later: Debian manual install is a pain. But it finally works (pretty much as intended).
- 
## The GNS3 VM
  - GNS3 provides a KVM image, this is what Proxmox is made for: https://github.com/GNS3/gns3-gui/releases
  - This will give us a Web-UI included with the VM or a way of connecting to the VM via the Windows GUI.
  - Create a nice place to store original images for VMs: `zfs create storage-hdd/originale`
  - Download this to some nice place: `wget https://github.com/GNS3/gns3-gui/releases/download/v2.2.26/GNS3.VM.KVM.2.2.26.zip`
  - Unzip, you'll end up with three files: Two qcow2 disk images and a bash script.
  - Create VM in Proxmox GUI (mostly leaving defaults untouched EXCEPT FOR CPU TYPE which must be set to HOST (else you'd have to disable KVM in the GNS3 VM itself).
  - Note VM number.
  - Import Disks into VM: 
    - `qm importdisk <VM number> GNS3\ VM-disk001.qcow2 storage-ssd-vmdata`
    - `qm importdisk <VM number> GNS3\ VM-disk002.qcow2 storage-ssd-vmdata`
  - Attach these disks to the SATA controller
  - Set boot order to start from the fist disk (Options, Boot Order).
  - Set network interface to be on vmbr1
  - Disable firewall on network interface (checkbox)!
  - Start quemu guest extensions (in GNS VM):
  ```
  sudo apt-get update
  sudo apt-get install qemu-guest-agent
  sudo systemctl start qemu-guest-agent
  ```
  if systemctl doesn't work, do `service qemu-guest-agent start`
  - Set locale `sudo dpkg-reconfigure locales`
  - To fix annoying keyboard: `sudo dpkg-reconfigure keyboard-configuration`, happily overriding previously set defaults. 
  - install useful software: `sudo apt-get install mc nano`
  - set user name / password for web ui in `~/.config/GNS3/<version number>/gns3_server.conf`:
    - `auth = true`
    - `user = <user name>`
    - `password = <password>`
  - reboot: `sudo reboot`
  
  ### Orchestrate Multiple Instances of the GNS3 VM
  We'd love to have multiple instances of the GNS3 VM running at the same time so each student will be able to use a personalized instance. 
  - Create a Master VM with all appliances (Webterm, Kali, CHR,...) installed.
  - Convert it to template (GUI) 
  - Clone it (CLI): `qm clone <id to be cloned> <id of clone>` 
  
  Now, how do we keep these apart and serve a particular instance each time to each student?
  There's some options:
  - Cloud Init for setting IP Adresses. Won't do that because we'd have to install the cloud init stuff on the GNS3 VM. (Can be done, no worries.)
  - Setting IP Adresses via DHCP. When cloning a VM, PVE will randomly assign a MAC address to the clone. So we need to fix that to be able to assign a certain IP to the instance via DHCP.
  
 We'll go for setting IPs via DHCP. Just because I haven't had the time yet to implement cloud init.
 Update: Let's try terraforming...
#### Setting IPs via DHCP.
- Set a known MAC: `qm set <ID> -net0 virtio=xx:xx:xx:xx:xx:xx,bridge=vmbr1`
#### Cloud Init
- What a wonderful idea to be implemented featuring:
  - Individual account settings (username/password) for each VM
  - IP address setting for each VM
  - Generation of ssh keys for each VM
  - Setting locale and keyboard (maybe already set in the template that was used for cloning)
- See below for using it with a complete Ubuntu VM.
  
 
### Made a mistake setting the boot order?
  - For whatever reason you'll end up being unable to shut down the VM (stuck in PXE)
  - `fuser /var/lock/qemu-server/lock-<VM number>.conf`
  - `kill <PID holding the lock>`
  - `qm stop <VM ID>`
  
### Can't connect to a remote instance of GNS3 
- Check if there's a version mismatch between GUI/Controller and the remote VM. The error message is really, really well hidden. Guys, can't you make this a pop up? 
 ![Screenshot with small error message top right](https://github.com/DanielBarie/ProxmoxSetup/blob/main/gns_version_mismatch.png "Error Message") 

---
[Wiki home](Home) · [Legacy Ubuntu GNS3 desktop](Legacy-Ubuntu-GNS3)
