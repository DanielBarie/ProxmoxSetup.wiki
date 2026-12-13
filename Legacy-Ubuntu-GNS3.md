# Legacy Ubuntu GNS3 desktop

Historical Ubuntu desktop experiments; retain for reference, not as current installation guidance.

## Setting up Ubuntu VM with GNS3 
  - get the image, move it to `/var/lib/vz/template/iso/`
  - This actually is the preferred way.
  - We'll work around the authentication issues and stuff
  - Configure VM:
    - System: 
      - Set QEMU Guest Agent checkbox 
    - Disk:
      - Create a disk (32GB should do)
      - Set storage location to ssd-storage-vmdata pool
      - Do you need a backup? 
    - CPU
      - Set CPU type to host
      - Let it have 2 cores
    - Memory:
      - 4 GB
    - Network
      - Attach to vmbr1
      - Uncheck Firewall
  - Run a VM installation with an Ubuntu image (e.g. 20.04 LTS)
    - Choose minimal install.
    - Add an admin user
    - Later, add student user 
  - Add Guest Extensions:
    ```
    sudo apt-get install qemu-guest-agent
    sudo systemctl start qemu-guest-agent
    ```
  - Add useful programs:
    ```sudo apt-get install mc nano```
  - (Add VNC Server: `sudo apt-get install vino`)
  - (Deactivate VNC Encryption. If not, lots of clients will not work. https://wiki.ubuntuusers.de/VNC/#Authentifizierungsproblem-vino-server
    - `sudo apt-get install dconf-editor`
    - Start dconf-editor, go to "org.gnome.desktop.remote-access" deactivate key "require-encryption")
  - Add Wireshark: `sudo apt-get install wireshark`, make sure you let normal users do packet captures.
  - Add GNS3 as per https://docs.gns3.com/docs/getting-started/installation/linux/
    - Choose to run appliances locally
    - No need to remove docker packages if you've chosen a minimal install.
    - Need to add (new) docker repo and install from it, though.
    - Add openssh: `sudo apt-get install openssh-server`
    - Add VNC viewer for use with GNS3 appliances (e.g. webterm): `sudo apt-get install tigervnc-viewer`
    - Allow remote VNC access: Einstellungen -> Freigabe -> Bildschirmfreigabe (anyway, won't work if user is not already logged in)
    - Add packages for appliances: `sudo apt -y install bridge-utils cpu-checker libvirt-clients libvirt-daemon qemu qemu-kvm`
    - Add student user to relevant groups:
      ```
      sudo usermod -aG ubridge student
      sudo usermod -aG libvirt student
      sudo usermod -aG kvm student
      sudo usermod -aG wireshark student
      sudo usermod -aG docker student  
      ```
    - Install xrdp: `sudo apt-get install xrdp`
      - Reduce bpp in /etc/xrdp.ini
      - Set Auto-Terminate for abandoned/idle sessions, edit `/etc/xrdp/sesman.ini`:
        ```
        KillDisconnected=true
  
        ;; DisconnectedTimeLimit (seconds) - wait before kill disconnected sessions
        ; Type: integer
        ; Default: 0
        ; if KillDisconnected is set to false, this value is ignored
        DisconnectedTimeLimit=0

        ;; IdleTimeLimit (seconds) - wait before disconnect idle sessions
        ; Type: integer
        ; Default: 0
        ; Set to 0 to disable idle disconnection.
        IdleTimeLimit=600
        ```
    - (If you insist on VNC: Activate auto-sign-in for student user (because of vnc issues). Beware: This will break xrdp access. )
    - (Maybe try fixing VNC login via: https://askubuntu.com/questions/1244827/cant-acces-to-xauthority-for-x11vnc-ubuntu-20-04)
    - Prevent Machine Shutdown and Reboot by unprivileged student user:
      - Edit `/etc/polkit-1/localauthority/50-local.d/restrict-login-powermgmt.pkla`
      - Add content to above file:
        ```
        [Disable lightdm PowerMgmt]
        Identity=unix-user:*
        Action= org.freedesktop.login1.power-off;org.freedesktop.login1.power-off-multiple-sessions
        ResultAny=no
        ResultInactive=no
        ResultActive=no 
        [Disable lightdm reboot]
        Identity=unix-user:*
        Action= org.freedesktop.login1.reboot;org.freedesktop.login1.reboot-multiple-sessions
        ResultAny=no
        ResultInactive=no
        ResultActive=no  
        ```
    - Get rid of that stupid color profile authorization warning:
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
    - No Login via RDP? (Stuck after xrdp green login screen without any error message)
      - `netstat -tlnp`, does xrdp listen on port 3389?
      - probably only on tcp6 3389? I have no words for this... 
        ```
        (Es konnten nicht alle Prozesse identifiziert werden; Informationen über
        nicht-eigene Processe werden nicht angezeigt; Root kann sie anzeigen.)
        Aktive Internetverbindungen (Nur Server)
        Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
        tcp        0      0 127.0.0.1:631           0.0.0.0:*               LISTEN      -
        tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      -
        tcp        0      0 192.168.122.1:53        0.0.0.0:*               LISTEN      -
        tcp        0      0 127.0.0.53:53           0.0.0.0:*               LISTEN      -
        tcp6       0      0 ::1:631                 :::*                    LISTEN      -
        tcp6       0      0 :::22                   :::*                    LISTEN      -
        tcp6       0      0 :::3389                 :::*                    LISTEN      -
        tcp6       0      0 ::1:3350                :::*                    LISTEN      -
        ```
      - change `/etc/xrdp/xrdp.ini`
        ```
        ;port 3390
        ;need to change this to be
        port=tcp://:3389
        ```
  - Cloud init?
    - Doc: https://pve.proxmox.com/wiki/Cloud-Init_FAQ
    - In the VM: `sudo apt-get install cloud-init`
    - Hardware Tab of the VM: Add Cloud Init Drive.   
      ![Screenshot for adding Cloud Init Drive](https://github.com/DanielBarie/ProxmoxSetup/blob/main/pve_add_cloudinit_drive.png)
  - Whatever way of setup was chosen (Cloud Init or not): 
    - Convert the VM to template. 
    - Clone it (linked clone!)
    - Use the clones and set individual network parameters: 
      - `qm set <id of clone> --ipconfig0 ip=172.16.12.xx/23,gw=172.16.31.254`
      - Set individual host names.

---
[Wiki home](Home) · [Legacy GNS3 appliance](Legacy-GNS3-VM)
