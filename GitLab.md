# GitLab lab instructions

GitLab deployment notes; review version-specific configuration.

# Gitlab Server for providing lab instructions
- First, my idea was setting it up in a Linux Container. First ideas rarely work.
  - According to https://about.gitlab.com/install/#debian
  - Set up Linux Container with Debian base image in Proxmox (I've used v11).
  - When installing the Gitlab package, I set `EXTERNAL_URL="http://versuchsanleitungen.labor"` 
  - Loads of errors during installation related to permissions. 
  - Me being me: I don't have the time to fix this. Let's try something else.
- There's a pre-packaged docker container ready for installation:
  - https://docs.gitlab.com/ee/install/docker.html
  - There already is a VM in Proxmox set up for running docker containers (dockerrunner, see above)
  - So let's give this a shot.
  - Little hiccup when installing docker-compose (somehow the new(er) packages of docker were uninstalled, old ones were installed) was fixed by re-installing docker according to https://docs.docker.com/engine/install/debian/
  - Decided that docker-compose was unnecessary.
  - We'd rather do it traditionally. So we create a bash file for starting the container:
    - `export GITLAB_HOME=/srv/gitlab`
    - `mkdir /srv/gitlab`
    - `nano run-docker-gitlab.sh` in some convenient place
      - re-map ssh port from standard 22 to 2224 since there's other services running on the host using 22
      - re-start container whenever it was stopped (don't want to do this manually just because the server rebooted when applying security updates)
      - map directories to previously created location at `/srv/gitlab`
      - increase (shm-size) space reserved for status information
      ```
       docker run --detach \
          --hostname versuchsanleitungen.labor \
          --publish 443:443 --publish 80:80 --publish 2224:22 \
          --name gitlab \
          --restart always \
          --volume $GITLAB_HOME/config:/etc/gitlab \
          --volume $GITLAB_HOME/logs:/var/log/gitlab \
          --volume $GITLAB_HOME/data:/var/opt/gitlab \
          --shm-size 256m \
            gitlab/gitlab-ee:latest         
         ```
    - `chmod a+x run-docker-gitlab.sh`
    - get it going: `./run-docker-gitlab.sh`
    - takes a while to start up
    - root (=admin) password may be found at `/srv/gitlab/config/inial_root_password` (see https://docs.gitlab.com/omnibus/installation/index.html#set-up-the-initial-password)
    - Do some setup work:
      - Restrict user sign-ups to local domain (dhge.de)
      - Add Terms of use: Make it clear that anything stored here will be deleted on a regular basis.
      - Disable statistics (Admin Area -> Settings -> Metrics and Profiling) to avoid running out of space.
    - set up email for notifications/sign-up confirmations: https://docs.gitlab.com/omnibus/settings/smtp.html
      - the local exchange server is pretty stupid. So this is easy:
      - `nano /srv/gitlab/config/gitlab.rb`
        ```
        gitlab_rails['smtp_enable'] = true
        gitlab_rails['smtp_address'] = "<look up mx record>"
        gitlab_rails['smtp_port'] = 25
        gitlab_rails['smtp_domain'] = "<real domain>"
        gitlab_rails['gitlab_email_enabled'] = true
        gitlab_rails['gitlab_email_from'] = 'labor_rechnernetze_noreply@<real domain>'
        gitlab_rails['gitlab_email_display_name'] = 'Gitlab Server Labor Rechnernetze'
        gitlab_rails['gitlab_email_reply_to'] = '<maybe your mail address>'
        ```
      - re-start container: `docker restart gitlab`
  

---
[Wiki home](Home) · [MikroTik CHR](MikroTik-CHR) · [LXC proxy](LXC-Proxy) · [Docker host and IPsec VPN](Docker-and-VPN) · [DNS and dnsmasq](DNS-dnsmasq) · [SSH two-factor authentication](SSH-TOTP)
