# GNS3-Build-System für Proxmox

> Dokumentationsstand: 15. Dezember 2026 · Builder v5.2.2 (Patchstand) · Rootless-Release-Kandidat

## Ziel und Architektur

Das Build-System automatisiert die Erstellung von Debian-Desktop- und GNS3-Master-Templates für praktische Rechnernetzübungen auf Proxmox VE. Es trennt die Installation des Betriebssystems, die Einrichtung der Laborsoftware und die spätere Bereitstellung einzelner Studierenden-VMs. Dadurch lässt sich ein gemeinsames Basissystem für verschiedene GNS3-Versionen und Unterrichtsszenarien verwenden, ohne bei jedem Softwarewechsel Debian neu installieren zu müssen.

```mermaid
flowchart TD
    A[Linux / WSL Build-Controller] --> B[Python Build-Driver]
    B --> C[Packer und Debian-Preseed]
    B --> D[Proxmox API und SSH]
    C --> E[Debian Base-VM]
    D --> E
    E --> F[Ansible: Base-Provisionierung und Sealing]
    F --> G[Debian Base-Template]
    G --> H[Isolierter Full Clone]
    H --> I[Guest Agent: IP, Hostname und SSH-Identität]
    I --> J[Ansible: GNS3-Provisionierung]
    K[Versionierter Kompatibilitätskatalog] --> J
    J --> L[Manuelle Abnahme der Test-VM]
    L --> M[Sealing und Zugriffsbeschränkungen]
    M --> N[GNS3 Master-Template]
    N --> O[Terraform: individuelle Studi-VMs]
```

| Werkzeug | Aufgabe |
| --- | --- |
| Python / Bash | Orchestrierung, Build-Registry, Validierung, Recovery und Diagnose |
| Packer | Unbeaufsichtigte Debian-Installation auf Proxmox |
| Ansible | Einrichtung und Verifikation von Betriebssystem, Desktop, GNS3 und Docker |
| Proxmox API / SSH | VM-Lifecycle, Full Clones, ISO-Transfer und Template-Konvertierung |
| QEMU Guest Agent | Initialisierung isolierter Klone ohne Netzwerkzugriff im Gast |
| Terraform | Nachgelagerte Bereitstellung der Studierenden-VMs; nicht Bestandteil des Template-Builds |

## Voraussetzungen und Installation

Der Controller läuft unter Linux bzw. WSL. Das Projekt sollte im Linux-Dateisystem liegen, nicht unter `/mnt/c`. Benötigt werden Python, Ansible, Packer, SSH und die Werkzeuge zum Erstellen der temporären Installer-ISO. Auf Proxmox müssen geeignete VM- und Storage-Ressourcen, ein Debian-DVD-ISO, die benötigten API-Rechte sowie ein administrativer SSH-Zugang zur Verfügung stehen. Bei Extraktion des Installers auf Proxmox wird dort `xorriso` benötigt.

Das Build-System wird als Projektarchiv bzw. als Folge von Updates bereitgestellt. Nach dem Entpacken im Projektverzeichnis:

```bash
bash setup-build-controller.sh
source .controller/bin/activate
packer version
ansible-playbook --version
```

Sind die Systemwerkzeuge bereits vorhanden, genügt `bash setup-controller.sh` zur Einrichtung der Python-Umgebung. Der normale Einstiegspunkt ist `./build-template.sh`, der die lokale Controller-Umgebung berücksichtigt.

API-Zugangsdaten werden über `PKR_VAR_proxmox_username` und `PKR_VAR_proxmox_token` oder interaktive Eingabe bereitgestellt. Eine lokale Credentials-Datei muss ausschließlich für den Administrator lesbar sein (`0600`). Private SSH-Schlüssel, Tokens, Passwörter und produktive State-Dateien gehören nicht in öffentliche Repositories. Für passphrasengeschützte SSH-Schlüssel ist ein geeigneter SSH-Agent erforderlich. Der Proxmox-SSH-Zugriff muss nichtinteraktiv funktionieren.

Die folgenden Beispiele gehen von einem korrekt vertrauenswürdigen Proxmox-TLS-Zertifikat aus. Bei einem selbstsignierten Zertifikat kann im kontrollierten Labornetz `--insecure-tls` ergänzt werden; dabei entfällt die Zertifikatsprüfung.

## Build-Konfiguration

Gemeinsame Parameter werden in `configs/defaults.json` hinterlegt, individuelle Builds in `configs/<Name>.json`. Dazu gehören Proxmox-Endpunkt, Node, Storage, Bridge, Installations-ISO, Netzmaske, Gateway, DNS, CPU, RAM und Diskgröße. VM-ID, VM-Name und IP-Adresse sind je Build explizit festzulegen. Die IP muss administrativ exklusiv reserviert sein; ein nicht erreichbarer SSH-Port beweist nicht, dass die IP frei ist.

### Debian Base-Template

Beispiel `configs/debian13-base.json` (ID und IP sind fiktive Beispielwerte):

```json
{
  "profile": "base",
  "source": "iso",
  "vm_id": 9000,
  "vm_name": "debian13-base",
  "vm_ip": "192.0.2.10",
  "cores": 2,
  "memory": 8192
}
```

Die Debian-Installation erfolgt per Preseed. Packer verwendet das vorhandene Debian-DVD-ISO und ein temporäres Hilfs-ISO mit passendem Installer und Preseed-Daten. Das Hilfs-ISO wird nach erfolgreicher Installation und Prüfung seiner Referenzen entfernt. Cloud-Init ist für diesen Build-Pfad nicht erforderlich.

Das Base-Template enthält unter anderem Debian 13, XFCE, LightDM, XRDP, Firefox ESR, LibreOffice, den QEMU Guest Agent und den Benutzer `student`. Der administrative Gastzugriff erfolgt per SSH-Schlüssel. Das zufällig erzeugte Root-Passwort wird nicht gespeichert; das Student-Passwort wird beim ISO-Build festgelegt und von Klonen übernommen. Für XRDP wird die im Lab erprobte Farbtiefenbegrenzung `max_bpp=24` verwendet.

```bash
./build-template.sh --build debian13-base --test
# Base-VM prüfen, student abmelden
./build-template.sh --build debian13-base --finalize
```

### GNS3-Master-Template

Beispiel `configs/gns3-rootless.json`:

```json
{
  "profile": "gns3",
  "source": "clone",
  "base_config": "debian13-base",
  "vm_id": 9001,
  "vm_name": "gns3-rootless",
  "vm_ip": "192.0.2.11",
  "cores": 4,
  "memory": 8192,
  "compatibility_profile": "debian13-gns3-2.2.63-rootless",
  "appliance_set": "unterricht-2026-12",
  "ansible_vars": { "preload_appliances": true },
  "lifecycle": { "type": "temporary", "protect_from_destroy": false }
}
```

Die Beispieladressen stammen aus einem Dokumentationsnetz und müssen zusammen mit den VM-IDs und den Netzparametern in `defaults.json` an die eigene Umgebung angepasst werden. Der Full Clone verwendet dasselbe Base-Template, initial dieselbe Diskgröße und denselben Proxmox-Node.

```bash
./build-template.sh --build gns3-rootless --test
```

Der Klon wird vor dem ersten Start vom Netzwerk getrennt. Über den Guest Agent erhält er eine eigene Netzwerkkonfiguration, einen eigenen Hostnamen und eine neue Build-ID. Der öffentliche SSH-Hostkey wird über diesen vertrauenswürdigen Kanal übernommen. Erst nach bestätigter Initialisierung wird die Netzwerkkarte verbunden. Anschließend erfolgen die Ansible-Provisionierung und die Verifikation.

### Memory Ballooning

Ab v5.2.2 beträgt der standardmäßige Mindest-RAM für neue ISO- und Clone-Builds 50 % von `memory`. Alle Werte sind MiB. Bei `memory: 8192` werden somit 4096 MiB als Ballooning-Zielminimum konfiguriert. `balloon: 6144` überschreibt diesen Wert, `balloon: 0` deaktiviert Ballooning. Alte VM-Konfigurationen werden nicht automatisch verändert. Terraform muss die RAM- und Ballooning-Einstellungen seiner späteren Klone separat festlegen. Das Minimum ist keine Garantie für tatsächlich erzielbare Speicherersparnis.

## Software- und Kompatibilitätsmanagement

Der Referenzstand der Rootless-Tests ist:

| Komponente | Version |
| --- | --- |
| Debian | 13.8 |
| GNS3 GUI / Server | 2.2.63 |
| Docker Engine | 29.10.2 |
| uBridge | 1.3.3 |
| Dynamips | 0.2.26 (Builder-Pin) |
| VPCS | 0.8.5 (Builder-Pin) |

Seit v5 verwaltet ein Katalog die unterstützten Kombinationen:

```text
compatibility/
  gns3/<Version>/manifest.json
  gns3/<Version>/patches/
  appliances/<Appliance>-r<Revision>.json
  appliance-sets/<Set>.json
  profiles/<Profil>.json
```

Ein Profil verbindet GNS3-Version, Docker-Modus, Runtime und versionsspezifische Patchkette. Appliance-Revisionen enthalten Image-Digests, Definitionen und Feature-Anforderungen. Appliance-Sets wählen feste Revisionen für ein Unterrichtsszenario. Alte Revisionen bleiben erhalten; neue Softwarestände werden durch neue Einträge ergänzt, nicht durch Überschreiben bereits erprobter Kombinationen.

Der Resolver prüft widersprüchliche Versionen, erforderliche Features und Digest-Syntax vor der Provisionierung. Unbekannte Rootless-Versionen werden abgelehnt. Neue GNS3-2.2-Versionen benötigen geprüfte Manifeste und gegebenenfalls angepasste Patches; GNS3 3.x ist nicht durch den bisherigen Adapter abgedeckt. Alte v4-Konfigurationen bleiben grundsätzlich einlesbar. Rootful ist der bisherige Standardmodus; für Studi-VMs ist Rootless vorzuziehen.

Profile können als `untested`, `experimental`, `release-candidate`, `validated`, `deprecated` oder `incompatible` gekennzeichnet sein. Für nicht validierte neue GNS3-Profile ist nach tatsächlicher Abnahme zur Freigabe gegebenenfalls `--allow-unvalidated` erforderlich. Ein Lockfile ersetzt keine praktische Kompatibilitätsprüfung.

### Rootless Docker

GNS3 2.2.63 benötigt Anpassungen für den Rootless-Betrieb. Die geprüfte Patchkette besteht aus `prepare.py`, `direct-mounts.patch` und `appliance-compat.patch`. Sie wird nach der Installation des stock GNS3-Pakets angewandt. GNS3 und Docker laufen im Kontext von `student`; ein systemweiter Root-Docker-Daemon ist in diesem Profil nicht erforderlich. Der Rootless-Dienst läuft über systemd mit Linger, die Zuordnung der Sub-UIDs/GIDs wird geprüft. Das Kernelmodul `nf_tables` wird beim Setup geladen und für spätere Starts konfiguriert.

Der Launcher setzt dynamisch `DOCKER_HOST`, sorgt für die passende GNS3-Runtime-Konfiguration und nutzt die UID/GID-Abbildung von Container-root auf den Host-Benutzer zur Bereinigung der Projektdateien. uBridge verwendet die vorhandenen Host-Capabilities `cap_net_admin,cap_net_raw=ep`; weitere Host-Privilegien waren in der Testumgebung nicht nötig.

Webterm nutzt direkte Mounts für `/root` und `/etc/network`, einen zum gepinnten Image passenden Root-Seed, das Docker-Standard-seccomp-Profil und zusätzlich nur `NET_ADMIN`. Das privilegierte Containerprofil ist für Webterm deaktiviert. Die minimale Capability-Ausstattung anderer Appliances wurde noch nicht systematisch untersucht.

Bei `preload_appliances: true` werden die ausgewählten gelockten Images vorgeladen; `false` lädt nur das obligatorische Webterm-Image. Dieser Mechanismus ist bisher für Rootless verdrahtet. Die gelockten Tags sind keine unveränderliche Runtime-Sicherheitsgrenze, da student den eigenen Docker-Daemon kontrolliert.

### Appliance-Kompatibilität

Die folgenden Funktionen wurden in separaten Rootful-/Rootless-Testumgebungen mit der beschriebenen Patchkette untersucht. Das ist keine vollständige Produktfreigabe aller Funktionen im Master-Template.

| Appliance | Getesteter Funktionsumfang bzw. Besonderheit |
| --- | --- |
| FRRDocker / FRRDockerLite | IPv4/IPv6, statisches Routing, OSPF; Full zusätzlich BGP und IS-IS. IS-IS benötigt im Test MTU 1500 und deaktiviertes Hello-Padding. |
| Open vSwitch | Ethernet, VLAN, Trunk, Active-Backup-Failover im userspace `netdev`-Datapath; kein LACP-/Kernel-Datapath-Test. |
| OVS mit SNMP | SNMPv2c bei statischem Management mit angepasstem Startbefehl. |
| ipterm, Toolbox | IP-Diagnose; ipterm zusätzlich Traceroute und tcpdump. |
| Alpine, Ubuntu, Kali CLI | Basis-Netzwerk- und HTTP-Konnektivität. |
| DNS | DNS-Auflösung und NXDOMAIN. |
| AAA | RADIUS und TACACS+ mit `COMPAT_EXEC_ROOT=1` als Appliance-spezifischem Workaround. |
| Webterm | VNC, HTTP über GNS3-Links, Bookmark-Persistenz nach Stop/Start, Node-Löschung. Reload verliert `eth0`: Stop/Start verwenden. |
| Network Automation | SSH/Paramiko; im Test rund 14 Sekunden bis Netzwerkbereitschaft. |
| ntopng | Weboberfläche und Traffic-Counter mit getestetem `latest`-Digest statt nicht verfügbarem `stable`-Tag. |
| mcjoin | IGMP und gerouteter Multicast über FRR PIM-SM. |
| HAProxy | HTTP/TCP-Loadbalancing und Failover. |
| ONOS | OpenFlow 1.3, REST-Programmierung und Weiterleitung; Restart nicht getestet. |

Alpine und Network Automation verfügen im übernommenen Katalog noch nicht über zweifelsfrei bestätigte Registry-Digests und sind deshalb nicht Teil des automatischen Digest-Preloads. Die ausführlichen Versuchsberichte liegen im Build-Projekt unter `docs/rootless/`.

## Build-Lifecycle und Wiederaufnahme

| Kommando (nach `./build-template.sh`) | Zweck |
| --- | --- |
| `--list` | Lokale Konfigurationen und Build-Phasen anzeigen |
| `--build NAME --test` | Neue Test-VM erstellen und laufen lassen |
| `--build NAME --release` | Build mit anschließender Finalisierung |
| `--build NAME --finalize` | Vorhandene Test-VM versiegeln |
| `--build NAME --resume` | Fehlgeschlagene Clone-Initialisierung oder Provisionierung fortsetzen |
| `--build NAME --status --live` | Lokalen und tatsächlichen VM-Zustand prüfen |
| `--sync` / `--sync --apply` | Proxmox-Abgleich; mit `--apply` fehlende VMs archivieren |
| `--build NAME --deregister` | Verwaltung beenden, VM behalten |
| `--build NAME --destroy` | Eigene ausgeschaltete Test-VM nach Bestätigung löschen |
| `--build NAME --rebuild --test` | Eigene Test-VM kontrolliert ersetzen |
| `--build NAME --history` | Archivierte Build-Instanzen anzeigen |
| `--gc` / `--gc --apply` | Verwaiste Artefakte melden bzw. bestätigte Hilfs-ISOs bereinigen; keine VM-Löschung |
| `--build NAME --forget` | Legacy-Funktion zum Archivieren bei freier ID und bereinigter Hilfs-ISO |

Eine Build-Konfiguration ist wiederverwendbar, eine konkrete Instanz besitzt eine eigene UUID. Wird eine VM manuell in Proxmox gelöscht, erkennt der nächste Abgleich ihre Abwesenheit. Ein erneuter Build kann die alte Instanz archivieren und eine neue UUID vergeben. Bei API-Ausfällen wird die Abwesenheit nicht unterstellt.

Wird die VM-ID inzwischen anderweitig verwendet, entsteht ein Identitätskonflikt. Der Builder verwendet Beschreibung, Tags, Hardware-Fingerprint und, sofern verfügbar, den gepinnten SSH-Hostkey und die Build-ID im Gast. Fremde VMs werden nicht übernommen oder verändert. Fertige Templates und Base-Templates sind von `--destroy` ausgeschlossen. Sie können deregistriert und nach manueller Prüfung auf Proxmox gelöscht werden. Lokale Sperren sind keine clusterweiten Sperren; während Build-, Sealing- oder Löschvorgängen sind parallele externe Änderungen an der VM zu vermeiden. Eine Rest-Race-Condition zwischen letzter Identitätsprüfung und API-Aufruf bleibt bestehen.

Bei einem unterbrochenen Build:

```bash
./build-template.sh --build gns3-rootless --status --live
./build-template.sh --build gns3-rootless --resume
```

Resume nutzt die gespeicherte Konfiguration, die ursprüngliche UUID und die Kompatibilitäts-Lockdatei. Seit v5.2 können auch nachweislich eigene, isolierte Klone ohne vorhandenen SSH-Pin weiter initialisiert werden. Checkpoints, begrenzte Read-Retries, eine wiederholbare Gastkonfiguration und eine persistente Abschlussmarkierung unterstützen die Wiederaufnahme. Verändernde API-Operationen werden nicht blind wiederholt. Bei bereits initialisierten Klonen werden die Provisionierungs-Playbooks erneut ausgeführt. Änderungen an gelockten Kompatibilitätsdateien werden nicht stillschweigend übernommen. Unterbrochene ISO-Installationen sowie Klone ohne eindeutige Herkunft sind nicht automatisch wiederaufnehmbar.

## Sealing und Sicherheitskonzept

Nach manueller Abnahme alle Student-Sitzungen beenden. Für ein sauberes Master-Template:

```bash
./build-template.sh --build gns3-rootless --finalize --clear-projects
```

Bei einem noch nicht validierten Kompatibilitätsprofil muss die Freigabe nach praktischer Abnahme ggf. ausdrücklich mit `--allow-unvalidated` bestätigt werden.

Sealing prüft zunächst den Build und die Benutzersitzungen. GNS3 wird kontrolliert beendet, eindeutig zugeordnete Laufzeitressourcen werden über die Docker-API und anschließend auf Dateisystemebene bereinigt. Mit `--clear-projects` werden auch die vorgesehenen GNS3-Projekte einschließlich Dateien mit subordinate UID/GID entfernt. Ohne die Option bleiben persistente Projekte geschützt. Docker-Images, Webterm-Seed und globale Router-Images bleiben erhalten; fremde oder nicht eindeutig zuordenbare persistente Volumes werden nicht pauschal gelöscht. Browser-/Shell-Spuren und Maschinenidentitäten werden bereinigt, die VM wird heruntergefahren und in ein Template konvertiert.

Ab v5.2.1 werden beim Finalisieren eines GNS3-Templates zusätzlich folgende Zugriffe eingeschränkt:

| Zugriff | Regel |
| --- | --- |
| RDP-Anmeldung als student | Erlaubt |
| RDP-Zwischenablage in beide Richtungen | Gesperrt (`cliprdr=false`) |
| RDP-Datei- und Laufwerksumleitung | Gesperrt (`cliprdr=false`, `rdpdr=false`) |
| SSH als student | Nur Public-Key-Authentifizierung |
| Administrativer SSH-Zugang | Root per Schlüssel bleibt möglich |
| Student-sudo | Im Rootless-Profil nicht erlaubt |

Die lokale Zwischenablage innerhalb der VM bleibt nutzbar. Andere Netzwerkprotokolle werden durch diese Einstellungen nicht blockiert. Rootful-Docker-Gruppenmitgliedschaft ist praktisch root-äquivalent und kann diese Beschränkungen unterlaufen. Deshalb ist Rootless für Studierenden-VMs vorgesehen. Auch Rootless ersetzt keine externe VM- und Netzwerkisolation. Der Zugriff auf andere Studierenden-VMs, Hypervisor-/Managementdienste und nicht benötigte Campusnetze muss außerhalb der Gast-VM beschränkt werden. Instructor-Zugangsdaten und Bewertungsdaten gehören nicht in das Master-Image.

## Protokollierung und Fehlerdiagnose

```text
.build/<Name>/
  state.json
  build.log
  known_hosts
  resolved-lock.json
  observed-runtime.json
  inventory/
  history/<Build-UUID>/
```

`resolved-lock.json` dokumentiert die geplante Kombination einschließlich Versionen, Base-Herkunft, Patch- und Dateihashes sowie Appliance-Digests. `observed-runtime.json` hält nach erfolgreichem Build tatsächlich installierte Softwarestände fest. Die ursprüngliche Lockdatei wird bei Resume nicht verändert. Historische Instanzen werden archiviert. Nicht vollständig gepinnte Python-/APT-Abhängigkeiten sowie nicht archivierte Downloads begrenzen die langfristige Reproduzierbarkeit.

Seit v5.1.1 werden fehlgeschlagene Schritte und konkrete Fehlerursachen im State und Log festgehalten; v5.2 ergänzt Clone-Checkpoints. Bei einem Fehler zuerst `build.log` und `state.json` prüfen. Bei einem isolierten Klon die NIC nicht manuell verbinden und keinen neuen SSH-Pin mittels `ssh-keyscan` übernehmen.

| Symptom | Diagnose / Maßnahme |
| --- | --- |
| `legacy-unverified` | Alte v4-Test-VM über `--register-legacy`, ausgeschaltetes Template nach Herkunftsprüfung über `--attest-template` registrieren. |
| `identity-conflict` | Fremde VM nicht ändern; alten State ggf. deregistrieren und freie ID/IP wählen. |
| Guest Agent antwortet nicht | Auf Proxmox `qm agent <VMID> ping` und `qm guest exec <VMID> -- /bin/true` prüfen; im Gast Dienst und VirtIO-Kanal prüfen. |
| Rootless-Setup meldet `nf_tables` | Kernelmodul als root laden und dauerhaft konfigurieren; aktuellen Fix anwenden, dann Resume. |
| sudo-Verifikation scheitert trotz Ablehnung | `sudo -l -U student` kann bei ausdrücklich verweigertem Zugriff Exit-Code 0 liefern. Die Verifikation muss den eindeutigen Ablehnungstext auswerten. |
| Sealing scheitert | Bei laufender VM `journalctl -u lab-seal.service -b --no-pager` als Administrator prüfen; keine versiegelte VM unkontrolliert starten. |

## Updates, Migration und Abnahme

Updates werden als Patches auf den bestehenden Projektstand angewandt. Vorher laufende Builder beenden, eigene Konfigurationen und `.build/` sichern und einen Dry-Run ohne Fuzz durchführen:

```bash
patch --dry-run --forward --fuzz=0 -p1 < update.patch
patch --backup --forward --fuzz=0 -p1 < update.patch
python3 -m unittest discover -s tests -q
```

Bei Konflikten nicht erzwingen, sondern lokale Änderungen berücksichtigen. Keine zwei Controller-Kopien parallel mit demselben Proxmox-Bestand betreiben. Bestehende v4-Templates werden nach Identitätsprüfung registriert; eine Registrierung ist kein Software-Upgrade im Gast.

**Prüfstand:** Die Migration bestehender Builds, Erkennung manuell gelöschter VMs, Recovery eines isolierten Klons und der erfolgreiche Rootless-Build einschließlich automatischer Verifikation wurden im Lab praktisch durchgeführt. Dabei waren ein persistenter `nf_tables`-Fix und eine lokale Korrektur der sudo-Verifikation erforderlich. Der Ballooning-Patch, die finalen RDP-/SSH-Sperren, der komplette Sealing-Ablauf und die Abnahme eines regulären Terraform-Studi-Klons sind noch nicht als vollständig live validiert dokumentiert. Die zuletzt berichteten Offline-Tests des Ballooning-Patches umfassen 147 Tests; das ist keine Produktionsfreigabe.

Vor Veröffentlichung eines neuen Master-Templates sind mindestens der normale GNS3-GUI-Start, Webterm, die vorgesehenen Routing-/Switching-Appliances, Projektlöschung, Kaltstart, RDP-/SSH-Einschränkungen sowie der vollständige Terraform-Lifecycle eines isolierten Studi-Klons zu prüfen. Das vorherige Master-Template bleibt für einen Rollback erhalten.

Weitere technische Details im Build-Projekt: `README.md`, `USAGE.md`, `CHANGELOG.md`, `docs/V5.md` und `docs/rootless/`. Maßgeblich für konkrete Befehle und Parameter ist der tatsächlich installierte Patchstand.
