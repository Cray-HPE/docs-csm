# CFS Ansible Configuration Restoration Fails with a warning

## Description

On a System being upgraded to `CSM-1.7.1-patch.2`, during management nodes rollout stage of IUF,
the IUF pre-hook reports a **warning** message during restoration of Ansible configuration from the ConfigMap (`cfs-default-ansible-cfg`).

(`ncn-m001`)

Example output:

```console
2026-11-30T06:43:10.915864Z DBG  [call-hook-script                                         ]       2026-11-30T06:43:10.807133490Z for: "/etc/cray/upgrade/csm/csm-1.7.1-patch.2/cfs-default-ansible-cfg.yaml": error when patching "/etc/cray/upgrade/csm/csm-1.7.1-patch.2/cfs-default-ansible-cfg.yaml": Operation cannot be fulfilled on configmaps "cfs-default-ansible-cfg": the object has been modified; please apply your changes to the latest version and try again 
2026-11-30T06:43:10.916316Z WARN [call-hook-script                                         ]       Failed to restore cfs-default-ansible-cfg from /etc/cray/upgrade/csm/csm-1.7.1-patch.2/cfs-default-ansible-cfg.yaml
2026-11-30T06:43:10.916757Z WARN [call-hook-script                                         ]       Restore manually with: kubectl apply -f /etc/cray/upgrade/csm/csm-1.7.1-patch.2/cfs-default-ansible-cfg.yaml
```

## Symptoms

During the CSM upgrade to `CSM-1.7.1-patch.2`, the backed up Ansible configuration in the ConfigMap (`cfs-default-ansible-cfg`) is not restored and the upgrade of the CFS Operator chart restores the Ansible configuration to its default values in the ConfigMap.

## Solution

Run these commands on `ncn-m001`.

1. (`ncn-m001`) Restore the Ansible configuration from the backed up ConfigMap.

   ```bash
   . /etc/cray/upgrade/csm/myenv
   kubectl apply -f /etc/cray/upgrade/csm/${CSM_REL_NAME}/cfs-default-ansible-cfg.yaml --force
   ```

   Example output:

   ```console
   configmap/cfs-default-ansible-cfg configured
   ```

1. (`ncn-m#`) Verify the old Ansible configurations have been restored in the ConfigMap.

   ```bash
   kubectl get cm -n services cfs-default-ansible-cfg -o yaml
   ```

    The old values before the CFS Operator upgrade should be reflected in the Ansible Configuration.
