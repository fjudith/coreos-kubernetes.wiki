Initial disk size of the CoreOS Container Linux Vagrant box is 16Gb.
This size can be increase using the `vmware-vdiskmanager` command line tool shipped with VMware Workstation and VMware Phusion.

```bash
COREOS_VERSION=1632.3.0
cd ~/.vagrant/boxes/coreos-stable/${COREOS_VERSION}/vmware_fusion/
vmware-vdiskmanager -x 25Gb coreos_production_vagrant_vmware_fusion.vmx
```