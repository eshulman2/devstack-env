# DevStack Development Environment

Automated Vagrant setup for deploying OpenStack DevStack on a libvirt/KVM virtual machine.

## Prerequisites

- Vagrant
- libvirt/KVM
- vagrant-libvirt plugin

Install the required Vagrant plugin:
```bash
vagrant plugin install vagrant-libvirt
```

## Quick Start

Start the VM and automatically provision DevStack:
```bash
vagrant up
```

The initial provisioning takes 15-60 minutes to complete. At the end of the deployment the clouds.yaml would be copied to hosts machine ~/.config/openstack/clouds.yaml

## VM Configuration

- **Name**: devstack
- **OS**: Ubuntu 24.04 LTS
- **Memory**: 6GB
- **CPUs**: 4

