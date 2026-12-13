# Terraform provisioning

Role and API-token preparation, template cloning and provisioning. The documented broad permissions are historical; prefer scoped roles and tokens. Review terraform plan before apply.

## Prepare Terraforming
- Add Role for Terraform (may do pretty much anything...)
  ```
  pveum role add tf-role -privs \
  VM.Allocate VM.Clone \
  VM.Config.CDROM VM.Config.CPU \
  VM.Config.Cloudinit VM.Config.Disk \
  VM.Config.HWType VM.Config.Memory \
  VM.Config.Network VM.Config.Options \
  VM.Monitor VM.Audit VM.PowerMgmt \
  Datastore.AllocateSpace \
  Datastore.Audit \
  SDN.Use \
  Sys.Audit \
  Sys.Console \
  Sys.Modify \
  Pool.Allocate"
  ```
- Add user `tf-user`:
  ```
  pveum user add tf-user@pve
  ```
- Let newly created user have role:
  ```
  pveum aclmod / -user tf-user@pve -role tf-role
  ```
- create API token (so we may acces the server)
  ```
  pveum user token add tf-user@pve terraform-token --privsep=0
  ```
  Take care to save token ID and value.
- Sidenote: Install Terraform on local machine. Works well in WSL (https://techcommunity.microsoft.com/t5/azure-developer-community-blog/configuring-terraform-on-windows-10-linux-sub-system/ba-p/393845)
- Files required:
  - [main.tf](https://github.com/DanielBarie/ProxmoxSetup/blob/main/main.tf): Main terraform file.
  - [vars.tf](https://github.com/DanielBarie/ProxmoxSetup/blob/main/vars.tf): Variable declarations for main terraform file.
  - [terraform.tfvars](https://github.com/DanielBarie/ProxmoxSetup/blob/main/terraform.tfvars): Contains user id and secret, referenced from vars.tf
 

## Provisioning workflow
- make sure VM has a cloud init drive
- Create Clone of VM
- Convert to template
- wite terraform files (adjust names as per lab)
- `terraform init`
- `terraform plan`
- `terraform apply`
  

---
[Wiki home](Home) · [Debian 12 GNS3 desktop](Debian-12-GNS3) · [Xubuntu student labs](Xubuntu-Student-Labs)
