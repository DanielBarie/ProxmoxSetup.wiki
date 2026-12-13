# Terraform troubleshooting

Historical PVE 8 and provider compatibility issues; not a current compatibility matrix.

### Troubleshooting Terraforming
Fixed in above instructions for PVE8: After upgrading to PVE8, terraforming would start but never complete. Basically no disk IO -> nothing happening. All the while, Terraform was happily giving elapsed time statements. Some debugging of the telmate provider (https://registry.terraform.io/providers/Telmate/proxmox/latest/docs) gave ``` HTTP/1.1 403 Permission check failed (/sdn/zones/localnetwork/vmbr1, SDN.Use)```. So if that (new) permission isn't given, no terraforming will actually happen. See https://github.com/Telmate/terraform-provider-proxmox/issues/869 and https://github.com/allenporter/k8s-gitops/issues/1428  
Fixed by adding permission: `SDN.Use` (Datacenter -> Permissions -> Roles)

Fixed in above instructions for PVE8 (instructions don't apply to PVE7 anymore!): Next issue after upgrade to PVE8 was Telmate plugin not handling changed data types: See https://github.com/Telmate/terraform-provider-proxmox/issues/863. Switched to fork by TheGameProfi: https://registry.terraform.io/providers/TheGameProfi/proxmox/2.9.15 Needs some additional permissions in the pve role: `vm.migrate pool.allocate sys.audit sys.console sys.modify` as per https://github.com/Orange-Cyberdefense/GOAD/issues/159   
And finally switched back to the original telmate provider with a later version (3.0.1-rc4).

(to be fixed in conjunction with error below): VMs do get created but terraforming hangs at IP verfication. Turns out, VMs didn't boot (so the first few got created but were stuck in a boot loop -> ip verification failed). Problem was with a boot disk mixup, see https://github.com/Telmate/terraform-provider-proxmox/issues/704

Fixed in main.tf: Error: error updating VM: 500 invalid bootorder: device 'scsi0' does not exist', error status:. We now need to explicitly state the disks that are to be created. Seems like PVE8 implemented some better parameter verfification for boot disk/boot order setting. Included `disks` block in terraform configuration file.

---
[Wiki home](Home) · [GNS3 troubleshooting and appliances](GNS3-Troubleshooting) · [VM troubleshooting](VM-Troubleshooting)
