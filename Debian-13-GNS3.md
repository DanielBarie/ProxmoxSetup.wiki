# Debian 13 GNS3 desktop

The documented working desktop approach. The original notes also point to Ansible and Packer automation. Review SSH access and regenerate clone host keys.
Previously used Debian 12.

## Setting up Debian 13
Downside: No simultaneous sessions local/RDP for same user. Must log out locally to access via RDP.
There's some workarounds (https://c-nergy.be/blog/?p=16698). But we only need remote access anyway (serving VMs).
I'm not quite sure why one should insist on using Debian. The setup just sucks (vs. Ubuntu). Really gotta love Debian for making this work.
Update: There's an Ansible playbook for handling this.
Update: There's a complete setup with Packer going from zero to fully configured VM.
- Set up VM
  - Set CPU type to host
  - Set QEMU Guest Agent checkbox 
  - attach to vmbr1
- Install Debian
  - Go for expert install (whether graphical or not...): granular control over packages.
  - add student user
  - Packages:
    - openssh-server
    - Xfce
    - bridge-utils
    - cpu-checker
  - Add useful stuff
    - This is just for making our life as admin a little bit more convenient (timesyncd: VMs will lose time when suspended between labs, will re-sync only after after reboot. Periodically calling timesyncd with cron will fix this. We need a shell script for that to be baked into the VM image. qm set via qemu-guest-agent doesn't work because qm doesn't support the guest-set-time parameter of the guest utils.) 
    - get root (`su`) 
    - `apt-get install mc nano net-tools traceroute nmap whois dnsutils mtr psmisc systemd-timesyncd`
  - add non-free repo (dynamips)
    - edit `/etc/apt/sources.list` to include `non-free` (all sections)
    - `apt-get update`
    - `apt-get install dynamips`
  - install docker (https://docs.docker.com/engine/install/debian/#install-using-the-repository)
    -  be root
    - ```
      sudo install -m 0755 -d /etc/apt/keyrings
      curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
      chmod a+r /etc/apt/keyrings/docker.gpg
      echo \
      "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
      "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
      tee /etc/apt/sources.list.d/docker.list > /dev/null
      apt-get update
      apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
      ```
  - enable automatic security updates
    - get root
    - `apt-get install unattended-upgrades`
    - enable automatic reboot at night if required (do it. do it.)
      - edit /etc/apt/apt.conf.d/50unattended-upgrades:
        - uncomment `Unattended-Upgrade::Automatic-Reboot "false";` and set to true
        - uncomment `Unattended-Upgrade::Automatic-Reboot-WithUsers "true";`
        - uncomment `Unattended-Upgrade::Automatic-Reboot-Time "02:00";`
      - restart: `systemctl restart unattended-upgrades`
      - check for config errors: `journalctl -u unattended-upgrades -xn`
      - make it automatic:
        - `/usr/sbin/dpkg-reconfigure -plow unattended-upgrades`, say yes
  - Do that polkit stuff for color profile device
    - create file `sudo touch /etc/polkit-1/localauthority/50-local.d/52-allow-color-manager-create-device.pkla`
    - nano that file, content:
      ```
      [Allow Color Device]
      Identity=unix-user:*
      Action=org.freedesktop.color-manager.settings.modify.system;org.freedesktop.color-manager.create-device
      ResultAny=no
      ResultInactive=no
      ResultActive=yes

      [Allow Color Profile]
      Identity=unix-user:*
      Action=org.freedesktop.color-manager.settings.modify.system;org.freedesktop.color-manager.create-profile
      ResultAny=no
      ResultInactive=no
      ResultActive=yes
      ```
    - Restart polkit: `sudo systemctl restart polkit`
  - Add RDP
    - `apt-get install xrdp`
  - Install GNS3:
    - (need to modify qemu package name, https://www.gns3.com/community/featured/how-install-gns3-on-debian-12-bookworm)
    - need to add telnet. Hell, console connects just die without an error if telnet is not installed.
    - need to add tigervnc server
      - `sudo apt install -y python3-pip python3-pyqt5 python3-pyqt5.qtsvg python3-pyqt5.qtwebsockets qemu-system-x86 qemu-kvm qemu-utils libvirt-clients libvirt-daemon-system virtinst wireshark xtightvncviewer apt-transport-https ca-certificates curl gnupg2 software-properties-common telnet wget tigervnc-standalone-server tigervnc-viewer busybox-static`
      - with version 2.2.49 (at least somewhere between 2.2.42 and 2.2.49) we need to add `busybox-static` to that list (done above). This also holds true when upgrading GNS3 (e.g. from 2.2.42 to 2.2.49).
    - get (if not yet) root: `su`
    - This is a highly specific VM, we take care our broken packages ourselves, no virtual environment, please: `pip3 install gns3-server  gns3-gui --break-system-packages`
    - Upgrading is done with `pip3 install --upgrade gns3-server  gns3-gui --break-system-packages`
  - Install git:
    -   apt-get install git
  - compile and install ubridge
    - `apt-get install libpcap-dev`
    - `git clone https://github.com/GNS3/ubridge.git`
    - `cd ubridge`
    - `make`
    - `sudo su` (to get the path right (/usr/sbin))`
    - `make install`
  - Install VPCS:
    - GNS3 (2.2.42) is pretty picky regarding VPCS version. It must be greater than 0.6.something but smaller than 0.8.
    - Debian 12 will install 0.5.something which clearly doesn't match the cirteria
    - The GNS3 repo (https://github.com/GNS3/vpcs) has 0.8.2. TF?
    - Need to patch the source (as per https://github.com/GNS3/vpcs/issues/23 and https://github.com/GNS3/vpcs/issues/13)
    - Go to releases: https://github.com/GNS3/vpcs/releases
    - `wget https://github.com/GNS3/vpcs/archive/refs/tags/v0.6.1.tar.gz`
    - `tar xzvf v0.6.1.tar.gz`
    - `cd vpcs-0.6.1`
    - `cd src`
    - `rgetopt='int getopt(int argc, char *const *argv, const char *optstr);'`
    - `sed -i "s/^int getopt.*/$rgetopt/" getopt.h`
    - `sed -i vpcs.h -e 's#pcs vpc\[MAX_NUM_PTHS\];#extern pcs vpc\[MAX_NUM_PTHS\];#g'`
    - `sed -i vpcs.c -e '/^static const char \*ident/a \\npcs vpc[MAX_NUM_PTHS];'`
    - `unset rgetopt`
    - `./mk.sh`
    - install vpcs application `sudo cp vpcs /usr/bin`
  - auto-start virtual networking (kvm/libvirt)
    - be root
    - `virsh net-autostart default`
    - `virsh net-start default`
    - does it work?
      - `virsh net-list --all`, needs to show active...
      - `ifconfig`, needs to show something like
        ```
        virbr0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 192.168.122.1  netmask 255.255.255.0  broadcast 192.168.122.255
        ether 52:54:00:89:9b:bd  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        ```
  - Add student user to groups
    - `su`
    - `sudo su`
    - `usermod -aG libvirt student`
    - `usermod -aG kvm student`
    - `usermod -aG wireshark student`
    - `usermod -aG docker student` 
  - Start / prepare GNS3
    - Start Menu -> Education -> GNS3
    - Disable update checks: (please don't update during our labs)
      - Edit -> Preferences -> General -> Miscellaneous (remove checkmark)
    - Set VPCS path:
      - Edit -> Preferences -> VPCS -> path to compiled executable (i.e. ~/vpcs-0.6.1/src/vpcs)
 - Prevent Shutdown of VM (user rules, will not be overwritten)  
  - ```nano /etc/polkit-1/rules.d/10-admin-shutdown-reboot.rules```
  - insert
    ```
    polkit.addRule(function(action, subject) {
     if (action.id == "org.freedesktop.login1.power-off" ||
         action.id == "org.freedesktop.login1.power-off-ignore-inhibit" ||
         action.id == "org.freedesktop.login1.power-off-multiple-sessions" ||
         action.id == "org.freedesktop.login1.reboot" ||
         action.id == "org.freedesktop.login1.reboot-ignore-inhibit" ||
         action.id == "org.freedesktop.login1.reboot-multiple-sessions" ||
         action.id == "org.freedesktop.login1.set-reboot-parameter" ||
         action.id == "org.freedesktop.login1.set-reboot-to-firmware-setup" ||
         action.id == "org.freedesktop.login1.set-reboot-to-boot-loader-menu" ||
         action.id == "org.freedesktop.login1.set-reboot-to-boot-loader-entry" ||
         action.id == "org.freedesktop.login1.suspend" ||
         action.id == "org.freedesktop.login1.suspend-ignore-inhibit" ||
         action.id == "org.freedesktop.login1.suspend-multiple-sessions" ||
         action.id == "org.freedesktop.login1.hibernate" ||
         action.id == "org.freedesktop.login1.hibernate-ignore-inhibit" ||
         action.id == "org.freedesktop.login1.hibernate-multiple-sessions"
     ) {
         return polkit.Result.AUTH_ADMIN;
     }
    });
    ```
   - save
   - restart polkit: `service polkit restart`
     
 - Push SSH key (generated on local machine) to VM
   - mine is somewhere in my meta directory...
   - Generation via `ssh-keygen -o -a 100 -t ed25519`, save with approriate name (see below)
   - Push to VM template machine (172.16.10.249): `ssh-copy-id -i ~/.ssh/id_vmgns3stud student@172.16.10.249`
   - for future Ansible work...: (jaja, dangerous. same key for root and student user...)
     - in VM:
       - `nano /etc/ssh/sshd_config`
       - set `PermitRootLogin yes`
       - `systemctl reload sshd`
     - on local admin machine
       - `ssh-copy-id -i ~/.ssh/id_vmgns3stud root@172.16.10.249`
     - in VM:
       - `nano /etc/ssh/sshd_config`
       - set `PermitRootLogin prohibit-password`
       - `systemctl reload sshd`
   - Lazy, don't like typing, so we modify the local (admin computer) ssh config
     - `nano ~/.ssh/config/`
     - assuming all VMs will be in the 172.16.10.2xx-range, add to file:
       ```
       Host 172.16.10.2??
       User student
       IdentityFile ~/.ssh/id_vmgns3stud
       IdentitiesOnly yes
       ```
  - Give clones individual SSH host keys (else will be identical..., check with `ssh-keyscan host | ssh-keygen -lf -`)
    - delete host keys of template vm
    - TODO (run one-shot service at first vm clone startup which will generate new host keys)
  - Add Wireshark Packet Capture Reference File
  - Include local language for spellchecking in LibreOffice

---
[Wiki home](Home) · [Xubuntu student labs](Xubuntu-Student-Labs) · [Terraform provisioning](Terraform)
