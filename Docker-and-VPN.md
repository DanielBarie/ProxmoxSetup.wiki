# Docker host and IPsec VPN

Container-based VPN, troubleshooting and wishlist. Replace all example credentials and verify exposure and access controls.

# DockerRunner VM for running containers
## VPN Server Container
Since the virtualization host is most probably not in a firewalled lab 
but accessible from within a larger part of the network we need some way of protecting the
GNS3 VMs (or else...).
So we make a Debian VM for running Docker which in turn will run a container 
providing the VPN server (and whatnot else...).
- `apt-get install unattended-upgrades`
- `apt-get install docker-compose`
See https://github.com/hwdsl2/docker-ipsec-vpn-server for the container instructions.
- have a nice `env` file:
  ```
  VPN_IPSEC_PSK=<lab psk>
  VPN_USER=<lab user>
  VPN_PASSWORD=<lab password>  
  # private dns so we may access gitlab server etc...
  VPN_DNS_SRV1=172.16.2.10
  # backup dns if our (private) dns fails
  VPN_DNS_SRV2=9.9.9.9
  ```
- start container:
  ```
  docker run \
    --name ipsec-vpn-server \
    --env-file ./vpn.env \
    --restart=always \
    -v ikev2-vpn-data:/etc/ipsec.d \
    -p 500:500/udp \
    -p 4500:4500/udp \
    -d --privileged \
    hwdsl2/ipsec-vpn-server
  ```
- We need to make some modifications to that baseline config to let the clients see our internal servers/VMs:
  - Take only a part of 172.16.0.0/16 subnet as being private (because of VPN dial-in IPs, special to my place, you might have to adapt this).
    - get shell to change `run.sh` inside container:  `docker exec -it ipsec-vpn-server env TERM=xterm bash -l`
      ``` 
      #virtual-private=%v4:10.0.0.0/8,%v4:192.168.0.0/16,%v4:172.16.0.0/12,%v4:!$L2TP_NET,%v4:!$XAUTH_NET
      virtual-private=%v4:10.0.0.0/8,%v4:192.168.0.0/16,%v4:172.16.0.0/13,%v4:!$L2TP_NET,%v4:!$XAUTH_NET 
      ```
- re-start container: `docker restart ipsec-vpn-server`
### Troubleshooting the VPN
You may run into issues with Windows being unable to connect to the VPN server despite having set up forwarding of ports upd:500 and udp:4500 on the Proxmox host:
- Check if packets arrive on the VM running the docker container: `tcpdump -i any port 500` and `tcpdump -i any port 4500`
- If these show packets and there's no connection from Windows: https://github.com/hwdsl2/setup-ipsec-vpn/blob/master/docs/clients.md#windows-error-809
- Or better: Switch to  IKEv2: https://github.com/hwdsl2/docker-ipsec-vpn-server#configure-and-use-ikev2-vpn
  - Downside: Needs Admin Elevation on Windows for certificate import (but so does fixing the double NAT issue for the traditional VPN).
  - Change Server Address: 
    - get shell inside container: `docker exec -it ipsec-vpn-server env TERM=xterm bash -l`
    - get helper script: `wget https://get.vpnsetup.net/ikev2 -O /opt/src/ikev2.sh`
    - getting helper script doesn't work because of name resolution issues: add another DNS to `/etc/resolv.conf`:
      - `vi /etc/resolv.conf` (no nano installed, no apk for installing it without DNS...)
      - `a`, insert new line for new name server
      - `ESC`,`:wq`
      - while we're at it: `apk nano`
    - make helper script executable: `chmod a+x ikev2.sh`
    - run it: `./ikev2.sh`, change to _private_ ip of the server running the VMs (PVE). (Port forwarding for VPN to the VM running the docker container needs to be implemented as per above).
      
### Wishlist
- IKEv2 for better handling of double NAT (works if required, see above).
- Bind mount of env file (no need to re-create the container after changing it)
- Use Dockerfile to build it ourselves:
  - include nano
  - change run.sh:
    - set public IP to our (very specific) private IP of the server running PVE (change `public_ip=${VPN_PUBLIC_IP:-''}`, not just if auo discovery fails)
    - change also needs to be made to ikev2setup.sh
    - change `virtual-private` according to our needs  
- Multiple user support with separate subnets for each
  

---
[Wiki home](Home) · [MikroTik CHR](MikroTik-CHR) · [LXC proxy](LXC-Proxy) · [GitLab lab instructions](GitLab) · [DNS and dnsmasq](DNS-dnsmasq) · [SSH two-factor authentication](SSH-TOTP)
