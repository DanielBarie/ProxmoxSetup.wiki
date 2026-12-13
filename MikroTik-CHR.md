# MikroTik CHR

Router and DHCP setup notes.

## Mikrotik CHR Setup
  - Get current image: `https://download.mikrotik.com/routeros/6.48.5/chr-6.48.5.img.zip`
  - Unzip
  - Convert to qcow2: `qemu-img convert -f raw -O qcow2 chr-6.48.5.img chr-6.48.5-disk-1.qcow2`
  - Import Image: `qm importdisk <VM ID> chr-6.48.5-disk-1.qcow2 storage-ssd-vmdata`
  - Set network interface to be on vmbr1
  - Disable firewall on network interface!
  - Secure it /set it up: (VM running containers will get a fixed dhcp lease)
  ```
  user set admin password=<password>
  ip service disable telnet,ftp,www,api,api-ssl,winbox
  tool mac-server set allowed-interface-list=none
  tool mac-server mac-winbox set allowed-interface-list=none
  tool mac-server ping set enabled=no
  tool bandwidth-server set enabled=no
  ip neighbor discovery-settings set discover-interface-list=none 
  ip dns set allow-remote-requests=no
  ip proxy set enabled=no
  ip socks set enabled=no
  ip upnp set enabled=no
  ip dns set servers=9.9.9.9,8.8.8.8
  ip address add address=172.16.0.1/13 interface=ether1
  ip dhcp-server network add address=172.16.0.0/13 dns-server=9.9.9.9
  ip dhcp-server network set gateway=172.23.255.254
  ip route add gateway=172.16.31.254
  ip pool add name=GNSVMPool range=172.16.10.1-172.16.10.250
  ip pool add name=KaliPool range=172.16.11.10-172.16.11.200
  ip pool add name=UtilServer range=172.16.2.10-172.16.2.200
  ip dhcp-server lease add mac-address=BA:C0:4C:1D:24:73 address=172.16.2.10
  ip dhcp-server add address-pool=GNSVMPool disabled=no name=dhcpS1 interface=ether1
  ```
  

---
[Wiki home](Home) · [LXC proxy](LXC-Proxy) · [Docker host and IPsec VPN](Docker-and-VPN) · [GitLab lab instructions](GitLab) · [DNS and dnsmasq](DNS-dnsmasq) · [SSH two-factor authentication](SSH-TOTP)
