# GNS3 2.2.63 with rootless Docker on disposable student VMs

**Release status — prototype tested, master image pending.** Stock rootful and patched rootless lab VMs passed the webterm workflow using Stop → Start. Separate appliance tests verified the shared ownership fix. The system-wide build and the combined configuration still need a classroom clone test. Record those results at the end of this page before publishing an image.

Each student receives a separate VM for one lab. The student runs GNS3 and Docker without VM root or sudo. The platform deletes the VM after the lab. Rootless Docker reduces the Docker daemon's privileges inside the VM. Anyone with access to its socket controls that account's containers and can access its files. The VM and externally enforced network policy separate students. Keep instructor keys, registry credentials and grading data out of the image.

This document references classroom orchestration which is not yet documented in the wiki.

## 1. Prepare the candidate

**Image administrator**

1. Copy the working master. Record its rollback ID and the candidate ID. Keep the existing system-wide installation method. Start with stock **gns3-server 2.2.63** and stop GNS3 before patching. No virtualenv is required.
2. Identify the server launched by the classroom GUI or service, its Python interpreter, account, configuration file, console binding, project path and resource path. Check the actual process command line and launcher script. A terminal's default Python can differ from the GUI's.
3. Compare against the reference stack below. Record deviations and test them on a clone.

| Component | Tested reference |
| --- | --- |
| OS | Debian 13.8 |
| Docker Engine | 29.10.2, API 1.57, minimum 1.40, GNS3 used 1.44 |
| uBridge | 1.3.3 with existing host capabilities `cap_net_admin,cap_net_raw=ep` |
| Console and links | TigerVNC, X11 Unix sockets, accessible `/dev/net/tun` |
| Build inputs | Python used by the server, GNU patch, the three files below |

Download and extract the [GNS3 2.2.63 rootless build bundle](https://raw.githubusercontent.com/wiki/DanielBarie/ProxmoxSetup/assets/gns3-rootless/gns3-rootless-build.zip) in a trusted build directory. Run the build from the directory containing `prototype/`. These files must stay together in the indicated order.

| File | Purpose |
| --- | --- |
| `prototype/prepare.py` | Select a local Unix socket through DOCKER_HOST and introduce the experimental webterm settings. |
| `prototype/evidence/direct-mounts.patch` | Mount webterm data directly, seed the profile and remove the experimental seccomp override. |
| `prototype/evidence/appliance-compat.patch` | Extend mapped ownership repair to all nodes and add the AAA startup option. |

**Apply all three before launching.** The intermediate experiment in prepare.py includes SYS_ADMIN and unconfined seccomp.

## 2. Patch the system installation

**Image administrator** — run this in the build after package installation and before first launch. Adjust the interpreter to match step 1. Use a clean build environment without user package overrides.
```bash
set -e
prototype_dir="$(pwd)/prototype"
gns3_python=/usr/bin/python3

package_parent="$("$gns3_python" - <<'PYTHON'
from importlib.metadata import distribution
from importlib.util import find_spec
from pathlib import Path

dist = distribution("gns3-server")
if dist.version != "2.2.63":
    raise SystemExit(f"Expected GNS3 2.2.63, found {dist.version}")
package = Path(dist.locate_file("gns3server")).resolve()
if not (package / "compute/docker/docker_vm.py").is_file():
    raise SystemExit(f"GNS3 Docker sources missing from {package}")
spec = find_spec("gns3server")
if spec is None or spec.origin is None or Path(spec.origin).resolve().parent != package:
    raise SystemExit("Launcher Python resolves a different GNS3 package")
print(package.parent)
PYTHON
)"

"$gns3_python" "$prototype_dir/prepare.py"
"$gns3_python" "$prototype_dir/prepare.py" --apply
for patch_file in direct-mounts.patch appliance-compat.patch; do
    patch --fuzz=0 --batch --forward --dry-run -d "$package_parent" -p1 \
        < "$prototype_dir/evidence/$patch_file"
    patch --fuzz=0 --batch --forward -d "$package_parent" -p1 \
        < "$prototype_dir/evidence/$patch_file"
done
```

Stop on a version mismatch, ambiguous import, failed anchor or rejected hunk. After a partial application, rebuild from stock. Keep the package administrator-owned. Verify the resulting files in the same build shell.

```bash
src="$package_parent/gns3server/compute/docker"
"$gns3_python" -m py_compile "$src/__init__.py" "$src/docker_vm.py"
sh -n "$src/resources/init.sh"
grep -n DOCKER_HOST "$src/__init__.py"
grep -nE 'GNS3_WEBTERM_DIRECT|mapped-root|CapAdd' "$src/docker_vm.py"
grep -nE 'GNS3_WEBTERM_DIRECT|COMPAT_EXEC_ROOT' "$src/resources/init.sh"
sha256sum "$src/__init__.py" "$src/docker_vm.py" "$src/resources/init.sh"
```

Record the hashes. Set a fresh, writable `resources_path` under the actual server's `[Server]` configuration so GNS3 copies the new Docker init script. Preserve existing course files. Compare the deployed init script with the packaged copy after first launch.

## 3. Provision and verify rootless Docker

**Image administrator** — provide Docker Engine and CLI, rootless extras, uidmap, and non-overlapping subordinate UID and GID ranges of at least 65,536 each for the lab user in `/etc/subuid` and `/etc/subgid`. Keep the account out of sudo and the rootful Docker group. Disable the system Docker service and socket on a dedicated rootless image after checking build dependencies. If startup before login is required, enable lingering for the lab account. See [Docker's rootless installation guide](https://docs.docker.com/engine/security/rootless/).

**Lab account** — use a real login session. On a systemd user installation, run `dockerd-rootless-setuptool.sh install` once if the service is absent. If the account is created at deployment, provision its daemon, images and seed there. Run the following in the same Bash session as step 4.

```bash
set -eu
test "$(id -u)" -ne 0
id
getcap "$(command -v ubridge)"
test -c /dev/net/tun && test -r /dev/net/tun && test -w /dev/net/tun || exit 1
systemctl --user enable --now docker.service
unset DOCKER_CONTEXT
export DOCKER_HOST="unix://${XDG_RUNTIME_DIR:-/run/user/$(id -u)}/docker.sock"
test -S "${DOCKER_HOST#unix://}"
docker version
docker info --format '{{json .SecurityOptions}}' | grep -w rootless
peer='python:3-alpine@sha256:bbd1ee7fbacaa4773bb3043ab007801c98685f4b0098083e75e85b5a155e49cb'
docker pull "$peer"
docker tag "$peer" local/gns3-http-peer:acceptance
docker run --rm --network none "$peer" sh -c 'cat /proc/1/uid_map; cat /proc/1/gid_map'
id -u
id -g
```

Read each mapping as inside ID, outside ID and count. The row beginning with 0 must map to the host UID and primary GID respectively. The prototype showed `0 1000 1` in both maps. **Stop if the mapping differs from the lab account.** Confirm it again inside a GNS3 node. The repair setting below uses container 0:0 so the lab account can delete project files.

## 4. Stage images and create the Firefox seed

Load course images into the lab user's rootless store. Record each template, tag, image ID and repository digest with `docker image inspect`. Compare with the reference images below. Verify any replacement image before release.

```bash
webterm_image='gns3/webterm@sha256:2f274da4d0aa4da62c25763dfa515c829105dbdfa1c34d8e9c5a1efd8f834aea'
docker pull "$webterm_image"
docker tag "$webterm_image" gns3/webterm:latest

export GNS3_WEBTERM_ROOT_SEED="$HOME/.local/share/gns3/webterm-2f274da4d0aa"
mkdir -p "$(dirname "$GNS3_WEBTERM_ROOT_SEED")"
mkdir -m 700 "$GNS3_WEBTERM_ROOT_SEED"
(
    seed_container="$(docker create --network none gns3/webterm:latest)"
    trap 'docker rm -v "$seed_container" >/dev/null' EXIT
    docker cp "$seed_container:/root/." "$GNS3_WEBTERM_ROOT_SEED/"
)

export GNS3_WEBTERM_PROFILE=capabilities
export GNS3_WEBTERM_DIRECT=1
test -n "$(ls -A "$GNS3_WEBTERM_ROOT_SEED")"
docker image inspect gns3/webterm:latest --format '{{.Id}} {{json .RepoDigests}}'
```

Use a new empty seed directory per image revision. The script deliberately fails if it already exists. The patch copies the seed only into empty project roots. Keep the template image name exactly `gns3/webterm:latest` and prevent the tag from drifting during import or startup.

## 5. Configure the classroom launcher

Install the following in the shell wrapper that starts the actual GNS3 server. If the GUI spawns it, launch the GUI with this environment. For a service, use an equivalent wrapper with the existing arguments. Replace the final executable path with the verified system launcher. Preserve the existing configuration and GUI connection settings.

```bash
#!/bin/bash
set -e
unset DOCKER_CONTEXT
export DOCKER_HOST="unix://${XDG_RUNTIME_DIR:-/run/user/$(id -u)}/docker.sock"
export GNS3_WEBTERM_HOST_IDS=mapped-root
export GNS3_WEBTERM_PROFILE=capabilities
export GNS3_WEBTERM_DIRECT=1
export GNS3_WEBTERM_ROOT_SEED="$HOME/.local/share/gns3/webterm-2f274da4d0aa"
test -r "$GNS3_WEBTERM_ROOT_SEED" && test -x "$GNS3_WEBTERM_ROOT_SEED" || exit 1
docker info --format '{{json .SecurityOptions}}' | grep -qw rootless || exit 1
exec /usr/bin/gns3server "$@"
```

Start Docker before the launcher and wait for daemon readiness. The manager and Docker CLI must reach the same socket. Use loopback for the API and consoles with a local GUI. For a remote GUI verify the approved transport for the API and each assigned console port. Avoid concurrent servers sharing port ranges.

## 6. Run webterm acceptance

Run the functional test first on a stock rootful reference when establishing a new baseline. Then cold-boot a disposable candidate clone through classroom provisioning and repeat as a student. Use the same images and isolated topology. Rootless configuration checks apply only to the candidate. Keep the reference VM separate. Use the reference daemon's own socket and load the same peer and webterm images there.

1. Before opening the project, record containers, volumes, listeners, X11 sockets, uBridge processes and interfaces using the snapshot commands below. Start GNS3 normally. Verify the server owner, imported package path, environment and copied init script. Confirm no access to the rootful Docker socket or sudo through the classroom account.
2. Create a fresh project with one VNC webterm and one `local/gns3-http-peer:acceptance` node. Connect their eth0 ports directly. Give the peer a shell start command `/bin/sh` and a console. Record project, link, node and container IDs, working directories and the assigned VNC port.
3. Save this webterm configuration in GNS3's persistent `/etc/network/interfaces` before starting. Use no gateway.

```text
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.0.2.2
    netmask 255.255.255.0
```

4. Start both nodes. In the **peer console** serve a unique marker and keep the request log visible.

```sh
ip link set eth0 up
ip addr add 192.0.2.3/24 dev eth0
mkdir -p /tmp/lab-http
cd /tmp/lab-http
echo "GNS3-$(date +%s)" | tee index.html
python -m http.server 8080 --bind 192.0.2.3
```

5. Open VNC. In webterm check `ip addr show eth0` and `ip route` for the expected address and no default route. On the VM inspect the webterm container. Substitute the recorded ID.

```bash
cid=REPLACE_WITH_WEBTERM_ID
docker inspect -f '{{.HostConfig.Privileged}} {{json .HostConfig.CapAdd}} {{json .HostConfig.SecurityOpt}} {{.HostConfig.UsernsMode}}' "$cid"
docker inspect -f '{{range .Mounts}}{{println .Source .Destination}}{{end}}' "$cid"
docker exec "$cid" sh -c 'cat /proc/1/uid_map /proc/1/gid_map; grep Seccomp /proc/1/status'
```

Expect privileged false, only NET_ADMIN added, default user namespace and seccomp, PID 1 seccomp mode 2, and direct project mounts at `/root` and `/etc/network`. This was the smallest tested passing webterm profile. Removing NET_ADMIN left eth0 down. Other appliances retain stock GNS3 flags, which can include privileged mode inside rootless Docker.

6. In Firefox open **http://192.0.2.3:8080/**. Match the marker and a peer HTTP 200 from 192.0.2.2. Suspend the link and request a fresh URL with `?offline=1`. Expect failure and no request at the peer. Resume and confirm recovery with another fresh URL.
7. Bookmark the page with a unique name. Close Firefox cleanly. Use GNS3 **Stop → Start** on webterm. Reopen VNC, verify the bookmark and address, and fetch a fresh URL. Save screenshots and peer logs. This checks persistence in the same container. Container recreation, extra volumes and migration of old projects remain unverified.
8. Separately test **Reload** and record eth0. Both reference runs lost eth0 despite a successful response. Recover with Stop → Start and document this workaround for students.
9. Record the running snapshot. Delete only webterm through GNS3. Confirm its container, node directory, VNC listener, X11 socket, uBridge process and TAP are gone. The peer must stay running. Delete the project through GNS3 and compare with the initial snapshot. Repeat after a mixed-appliance project. Require no HTTP 409, leftover project directories, containers or volumes. Capture failures before any manual cleanup.

```bash
docker ps -a --no-trunc
docker volume ls
ss -ltnp
ls -la /tmp/.X11-unix
pgrep -a ubridge || true
ip -brief link
```

## 7. Validate course appliances

Webterm is covered in step 6.

Create new nodes from the classroom templates. Use isolated links, disposable credentials and identifiable test data. Save configuration before Stop → Start. Run each assigned exercise through the normal console and record evidence for each row. These criteria reflect prototype coverage. Mark anything skipped explicitly.

| Appliance | Setup and pass criteria |
| --- | --- |
| FRRDocker | Put `FRR_PROFILE=full` and `TERM=xterm` on separate lines without a trailing comma. Enable the required daemons. Connect two routers with distinct loopbacks. Verify kernel static routing and IPv6 ping. Test OSPF and BGP separately with competing routes removed. Require a full OSPF neighbor, BGP learned prefix and traffic over each learned route. Set both MTUs to 1500 and disable hello padding for a level-1 IS-IS adjacency. Verify saved configuration after restart. |
| FRRDockerLite | Same formatting with `FRR_PROFILE=lite`. Check OSPF and OSPFv3 enabled, BGP and IS-IS disabled. Verify full IPv4 OSPF adjacency, learned route, traffic and saved configuration after restart. OSPFv3 adjacency needs a separate test if assigned. |
| Open vSwitch | Use stock userspace netdev bridges. Check same-VLAN forwarding and cross-VLAN isolation, then extend the VLAN across a two-switch 802.1Q trunk. Configure an active-backup bond, drop its active member at both ends and confirm traffic over the backup. LACP and kernel datapath remain untested. |
| Open vSwitch with SNMP | For static management set `MANAGEMENT_INTERFACE=1`, assign eth0 a management address and use the start command below to skip DHCP. Check UDP 161 and read sysDescr.0 from a manager with SNMPv2c before and after restart. |
| ipterm | Assign static IPv4. Ping and traceroute to a peer. Capture the echo request and reply with tcpdump inside the guest. |
| Toolbox | Configure IPv4, ping and fetch the peer HTTP marker. The tested image lacked traceroute and tcpdump. |
| Alpine Linux | Configure IPv4. Fetch a peer marker, then serve a marker with GNS3 BusyBox and retrieve it from a peer. Check networking after restart. |
| Ubuntu Docker Guest | Repeat the Alpine checks using GNS3 BusyBox for both client and server. |
| DNS | Configure a lab zone in dnsmasq. Query the server directly from a peer for a known A record and a missing name. Require the exact address and NXDOMAIN respectively. |
| AAA | Set `COMPAT_EXEC_ROOT=1` only in this node's environment to bypass redundant su when already container root. From a peer verify valid lab credentials succeed and invalid ones fail for both RADIUS and TACACS+. Repeat after restart. |
| Network Automation | Use an isolated SSH peer with disposable Ed25519 keys. Verify the peer host key with Paramiko, write and read back a test marker. Repeat after restart. Wait for eth0 readiness before connecting. Permission restoration took about 14 seconds in the lab. |
| ntopng | Use the tested latest digest because stable was unavailable. Set `--dns-mode 2 --interface eth0`. Verify the login page, sign in, generate ICMP and HTTP traffic and confirm increasing interface counters. Recheck UI after restart. Keep authentication enabled. Prototype counters were measured separately with login disabled. |
| mcjoin | Bind sender and receiver to eth0. Verify local multicast and IGMP membership. Repeat across two FRR PIM-SM routers with a static rendezvous point and separate subnets. Confirm PIM adjacency, group, multicast route and delivery of ten packets. |
| HAProxy | Persist HTTP and TCP frontends and two distinguishable backends in `/etc/haproxy/haproxy.cfg`. Use `check inter 500ms fall 2 rise 1`. Restart and verify both frontends alternate backends. Stop one backend, wait for health checks and verify service from the survivor. |
| ONOS | Set `ONOS_APPS=gui2,drivers,openflow`. Connect secure-mode OVS via OpenFlow 1.3 on TCP 6653. Verify switch discovery via authenticated REST on 8181. Require ping failure before installing bidirectional forwarding rules, then inspect OVS flows and verify ping. The isolated test used priority 45000. Restart remains unverified. |
| Kali Linux CLI | Assign static IPv4, ping the isolated peer and fetch its HTTP marker before and after restart. Check Python and Nmap availability. Coverage was limited to basic CLI operation. |

Start command for the static OVS SNMP template only

```sh
sh -c 'sed "/^\/sbin\/udhcpc /d" /bin/boot.sh > /tmp/round2-ovs-boot; exec sh /tmp/round2-ovs-boot'
```

## 8. Release or roll back

1. Reboot the clone. Confirm the normal login starts the daemon and launcher, images and seed are accessible, and a fresh project works without administrative intervention.
2. Verify the classroom network policy using approved test endpoints and platform logs. Check that permitted lab traffic works and unrelated student, management and campus destinations remain isolated. Check API and console reachability from the intended client only.
3. Delete the clone via classroom orchestration. Confirm the VM and its disposable storage are gone. Create a second clone and verify no previous project, bookmark, test key or marker appears. Delete the second clone.
4. Publish the clean candidate only after all required checks pass and any accepted limitations are recorded. If a required test fails, keep or restore the previous master in provisioning and replace affected disposable clones. Preserve sanitized failure evidence.
5. After a package reinstall, rebuild from stock and repeat verification. For a new GNS3 version review the manager, DockerVM and init script changes, rebase the three edits and repeat the baseline and clone tests. Do not simply change the version guard.

### Troubleshooting

| Symptom | First check |
| --- | --- |
| CLI works but GNS3 cannot find containers | Compare the server process environment, Docker context, socket owner and manager import path. |
| No eth0 on first start | Check uBridge logs, host visibility of the container PID, TUN access and existing uBridge capabilities. For a down interface inspect NET_ADMIN and the saved interface file. |
| Empty Firefox profile or unexpected privileges | Verify the exact tag, seed contents, launcher variables, direct mounts and fresh node creation. |
| HTTP 409 during deletion | Compare host file owners with UID and GID maps. Verify the final patch applies mapped-root repair to peers as well as webterm. |
| AAA exits during initialization | Check the node environment and deployed init script for COMPAT_EXEC_ROOT. |

### Copy this record for each build

| Field | Result |
| --- | --- |
| Operator, date, candidate, rollback ID, clone IDs | Pending |
| OS, Python, GNS3 path and hashes, Docker API, uBridge | Pending |
| Launcher, socket, UID/GID maps, image digests | Pending |
| Rootful baseline and candidate VNC, HTTP, link control | Pending |
| Bookmark, Stop → Start, Reload observation, cleanup | Pending |
| Appliance results per row and evidence links | Pending |
| Isolation, reboot, VM deletion and clean second clone | Pending |
| Exceptions, owner, release decision | Pending |

## Reference images

The build bundle linked in section 1 includes the three patch inputs. The following reference image digests are recorded in the supplied test documentation. The historical trial README and separate compatibility reports mentioned in the source are not included in this bundle; the results below and above are therefore limited to the supplied documentation. Publish only sanitized logs and screenshots.

- `adosztal/aaa@sha256:a26da0b608e49ff0e75d1ec3c470efd1010a8100385129ec06aa56c3423ba568`
- `adosztal/dns@sha256:b25e555b778b641631e3d146f61c83808e507f9cf35a6ec8511d8f7a6fad8e1a`
- `adosztal/net_toolbox@sha256:5c7999be58d568e9182440fff471fc24d1c59c8b7f66ccfa545b492681d5ffd3`
- `adosztal/network_automation@sha256:ebd79da9ff5ced04e0d673d1a2fdc187e2caefe1c50fa3b1fa9d1ea76a7ea951`
- `alpine@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc`
- `gns3/frr@sha256:d2a5e77507d47981ae10a29ca2e03b05053012a0a65e72ce21b9dc3ab7eca89b`
- `gns3/haproxy@sha256:79a49b799dbfa97c208e098b0c2e782916e86b3ac9bf4fcd343423f4f3a402bc`
- `gns3/ipterm@sha256:f8b434f1372f6bcebbd89f5f81cf3e1b58e6624e3d6b669636dce0377fa73df0`
- `gns3/kalilinux@sha256:83e30e789257ca0f3525701c29711559e394c6ea57a3f96e16c76b5b8d60f853`
- `gns3/openvswitch@sha256:e06fc817d0030753014aee0399ca229adfa56bbe477cc4081a5f42cbb003112d`
- `gns3/ovs-snmp@sha256:893e2ff57defa46ee648ccf4ab55e0950bd0db423b856091623b8f653588b44a`
- `gns3/ubuntu@sha256:e99a199b0669b28fe2efe4eb71c31760f7d3295bae835c14a0cc377a08f9d61b`
- `gns3/webterm@sha256:2f274da4d0aa4da62c25763dfa515c829105dbdfa1c34d8e9c5a1efd8f834aea`
- `ntop/ntopng@sha256:e59c282c4814fb655159f2d195045c122388f9da95cf9b344e58838d3ee14eec`
- `onosproject/onos@sha256:c3d8941030a6bc8a375a49270dc3179cf1f62840b5f037c2d5e09d6dfbe55937`
- `python:3-alpine@sha256:bbd1ee7fbacaa4773bb3043ab007801c98685f4b0098083e75e85b5a155e49cb`
- `troglobit/mcjoin@sha256:169a20de1685dba32018401dd01077d65c7433fb2339b4512faa07a8143a461e`

---

[Wiki home](Home) · [GNS3 troubleshooting and appliances](GNS3-Troubleshooting) · [Debian 12 GNS3 desktop](Debian-12-GNS3)
