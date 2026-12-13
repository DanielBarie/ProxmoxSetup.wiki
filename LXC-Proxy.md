# LXC proxy

Alpine-based proxy experiment.
Not used in production (i.e. real lab sessions).

# Setting Up Container Based (LXC) Proxy
These are generic non-Proxmox:
  - https://blog.bj13.us/2016/04/08/roll-your-own-http-proxy-with-squid-alpine-and-lxc.html
  - https://archives.flockport.com/new-micro-containers-based-on-alpine-linux/

 This one is for Proxmox (much better..):
  - https://pve.proxmox.com/pve-docs/chapter-pct.html

## Alpine Linux Base Image
  - `apk add squid`
  - `apk add dansguardian`
  - `apk add nano`
  - `apk add mc`
  - `apk add openrc --no-cache`
  - Configuration roughly according to https://wiki.ubuntuusers.de/Inhaltsfilter/
  - And https://wiki.alpinelinux.org/wiki/Setting_up_Explicit_Squid_Proxy
  
  

  

---
[Wiki home](Home) · [MikroTik CHR](MikroTik-CHR) · [Docker host and IPsec VPN](Docker-and-VPN) · [GitLab lab instructions](GitLab) · [DNS and dnsmasq](DNS-dnsmasq) · [SSH two-factor authentication](SSH-TOTP)
