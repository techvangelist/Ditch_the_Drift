# Ditch the Drift: RHEL Image-Based Management Demo

**A simplified, role-based demonstration of RHEL 10's traditional vs. image-based update approaches.**

## Overview

This project demonstrates the dramatic speed and reliability improvements of RHEL 10's bootc (image-based) updates compared to traditional DNF package management:

- **Traditional Updates**: 5-15 minutes, non-atomic, manual rollback
- **Bootc Updates**: 5-30 seconds, atomic, automatic rollback

Built with Ansible roles for maximum reusability and minimal duplication.

## Infrastructure Requirements

### Deployment Topologies

**Best Practice: Three Separate Hosts**

The recommended deployment uses three distinct hosts for optimal performance and isolation:

1. **Control Node** (your workstation) - Runs Ansible
2. **Build Host** (RHEL 9+) - Builds bootc container images
3. **KVM Host** (Fedora/RHEL) - Runs VMs and container registry

**Alternative: Consolidated Deployment**

If you have limited hardware, you can consolidate roles:

- **Two Hosts**: Combine build host + KVM host (requires 12+ CPU cores, 48+ GB RAM, 200+ GB storage)
- **One Host**: Run everything on a single powerful system (requires 16+ CPU cores, 64+ GB RAM, 250+ GB storage)

Note: Consolidated deployments require significantly more resources and may impact performance.

### Hardware Requirements

#### 1. Control Node (your workstation)
- **OS**: Any system with Ansible 2.14+
- **Software**: 
  - Ansible 2.14 or later
  - SSH client
  - Git (for cloning this repository)
- **Network**: SSH access to all other hosts

#### 2. Build Host (RHEL 9+ system)
- **OS**: RHEL 9.x or later
- **CPU**: 2+ cores (4+ recommended)
- **RAM**: 4 GB minimum, 8 GB recommended
- **Storage**: 50 GB free space
- **Software**:
  - Podman installed
  - Valid RHEL subscription
  - Authentication to registry.redhat.io
- **Network**: 
  - Outbound HTTPS access to registry.redhat.io
  - Access to registry host on port 5000
  - SSH access from control node

#### 3. KVM Host (Fedora/RHEL system with virtualization)
- **OS**: Fedora or RHEL with KVM/libvirt support
- **CPU**: 8+ cores (must support virtualization - Intel VT-x/AMD-V)
- **RAM**: 32 GB minimum (to run 2 VMs with 8 GB each + host OS)
- **Storage**: 100 GB free space
  - Space for RHEL 10 ISO (~10 GB)
  - Space for VM disk images (30 GB × 2 VMs)
  - Space for container registry storage
- **Software**:
  - libvirt/KVM installed and configured
  - virt-install
  - virsh CLI tools
  - Podman (for container registry)
  - Network bridge configured
- **Network**:
  - Bridge network interface for VMs
  - Static IP recommended (for registry)
  - SSH access from control node
  - Firewall allowing ports: 5000 (registry), 22 (SSH)
- **Files**:
  - RHEL 10 ISO image (rhel-10.x-x86_64-dvd.iso)

### Network Requirements

- All hosts must be on the same network or have routing between them
- Static IPs recommended for:
  - Registry host
  - Demo VMs (traditional and imagemode)
- Firewall rules must allow:
  - SSH (port 22) between all hosts
  - HTTP (port 80) to demo VMs for web access
  - Registry (port 5000) from build host and demo VMs to registry host

### Red Hat Subscription

You need access to:
- RHEL 10 Beta/GA ISO
- Valid RHEL subscription with entitlements
- Option 1: RHSM activation key (recommended for automation)
- Option 2: RHSM username and password

Get these from [Red Hat Customer Portal](https://access.redhat.com).

## Initial Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Ditch_the_Drift.git
cd Ditch_the_Drift
```

### 2. Configure Ansible Inventory

```bash
# Copy example files
cp inventory/hosts.yaml.example inventory/hosts.yaml
cp inventory/group_vars/all.yaml.example inventory/group_vars/all.yaml
cp ansible.cfg.example ansible.cfg

# Edit with your environment details
vim inventory/hosts.yaml  # Update hostnames and IPs
vim inventory/group_vars/all.yaml  # Update network settings, IPs, RHSM info
```

### 3. Configure Vault (Credentials)

```bash
# Create vault password file
echo "your-vault-password" > ~/.ansible/.vault_password
chmod 600 ~/.ansible/.vault_password

# Copy and edit vault file
cp inventory/group_vars/vault.yaml.example inventory/group_vars/vault.yaml
vim inventory/group_vars/vault.yaml  # Add your passwords

# Encrypt the vault
ansible-vault encrypt inventory/group_vars/vault.yaml --vault-id cloud@~/.ansible/.vault_password
```

### 4. Configure Kickstart Files

```bash
# Copy kickstart templates
cp roles/vm_provisioner/files/kickstart-traditional.cfg.example \
   roles/vm_provisioner/files/kickstart-traditional.cfg
   
cp roles/vm_provisioner/files/kickstart-imagemode-bootc.cfg.example \
   roles/vm_provisioner/files/kickstart-imagemode-bootc.cfg

# Generate encrypted passwords for kickstart
python3 -c 'import crypt; print(crypt.crypt("YOUR_PASSWORD", crypt.mksalt(crypt.METHOD_SHA512)))'

# Edit kickstart files - update:
# - Encrypted passwords
# - Network settings (IPs, gateway, DNS)
# - RHSM organization and activation key
# - Registry IP address
# - SSH public keys (optional)
vim roles/vm_provisioner/files/kickstart-traditional.cfg
vim roles/vm_provisioner/files/kickstart-imagemode-bootc.cfg
```

### 5. Prepare KVM Host

```bash
# Copy RHEL 10 ISO to KVM host
scp rhel-10.*.iso user@kvm-host:/path/to/storage/

# SSH to KVM host and verify
ssh user@kvm-host
ls -lh /path/to/storage/rhel-10.*.iso
virsh list --all
virsh net-list --all
```

### 6. Prepare Build Host

```bash
# SSH to build host
ssh user@build-host

# Register with Red Hat Subscription Manager
sudo subscription-manager register --auto-attach

# Login to Red Hat registry
sudo podman login registry.redhat.io
# Username: your-rhsm-username
# Password: your-rhsm-password

# Verify access
sudo podman search registry.redhat.io/rhel10-beta/rhel-bootc
```

### 7. Test Ansible Connectivity

```bash
# Test all hosts are reachable
ansible all -m ping

# If using vault
ansible all -m ping --vault-id cloud@~/.ansible/.vault_password
```

## Quick Start

```bash
# Setup infrastructure (registry + client config)
ansible-playbook playbooks/00-setup-infrastructure.yaml

# Build bootc images (on build host)
ansible-playbook playbooks/01-build-images.yaml

# Provision VMs (on KVM host)
ansible-playbook playbooks/02-provision-vms.yaml

# Deploy traditional web server
ansible-playbook playbooks/03-deploy-traditional.yaml

# Verify imagemode deployment
ansible-playbook playbooks/04-verify-imagemode.yaml

# Run full demo (all steps combined)
ansible-playbook playbooks/08-full-demo.yaml
```

## Architecture

### Infrastructure Components

- **Build Host** - RHEL 9+ system that builds bootc container images
- **KVM Host** - Fedora/RHEL system running VMs and container registry
- **Registry** - HTTP container registry (insecure for demo purposes)
- **Traditional VM** - Standard RHEL 10 with DNF package management
- **Imagemode VM** - RHEL 10 deployed via bootc container image

All hostnames, IPs, and network settings are configured in `inventory/hosts.yaml` and `inventory/group_vars/all.yaml`.

### Demo Flow

```
Registry Setup → Image Build → VM Provision → Traditional Update (slow) → Bootc Update (fast) → Compare
```

## Project Structure

```
.
├── ansible.cfg                       # Ansible configuration
├── inventory/
│   ├── hosts.yaml                    # Inventory
│   └── group_vars/
│       ├── all.yaml                  # Global variables
│       └── vault.yaml                # Encrypted credentials
├── roles/
│   ├── registry/                     # Container registry server
│   ├── registry_client/              # Registry client configuration
│   ├── bootc_builder/                # Build bootc images
│   ├── vm_provisioner/               # Provision VMs
│   ├── webserver/                    # Deploy web server
│   ├── firewall/                     # Configure firewalld
│   ├── bootc_updater/                # Bootc upgrade/rollback
│   ├── system_updater/               # DNF updates
│   └── workload_discovery/           # 5-step blueprint discovery
└── playbooks/
    ├── 00-setup-infrastructure.yaml  # Registry setup
    ├── 01-build-images.yaml          # Build bootc images
    ├── 02-provision-vms.yaml         # Create VMs
    ├── 03-deploy-traditional.yaml    # Traditional setup
    ├── 04-verify-imagemode.yaml      # Verify bootc
    ├── 05-update-traditional.yaml    # DNF update demo
    ├── 06-update-imagemode.yaml      # Bootc update demo
    ├── 07-discover-workloads.yaml    # Workload discovery
    ├── 08-full-demo.yaml             # Complete workflow
    └── 99-cleanup.yaml               # Cleanup VMs
```

## Modular Usage

### Run Individual Stages

```bash
# Just setup infrastructure
ansible-playbook playbooks/00-setup-infrastructure.yaml

# Just build images
ansible-playbook playbooks/01-build-images.yaml

# Just update demos
ansible-playbook playbooks/05-update-traditional.yaml
ansible-playbook playbooks/06-update-imagemode.yaml
```

### Use Tags for Selective Execution

```bash
# Only infrastructure setup
ansible-playbook playbooks/08-full-demo.yaml --tags infrastructure

# Only updates (skip provisioning)
ansible-playbook playbooks/08-full-demo.yaml --tags update

# Build and provision only
ansible-playbook playbooks/08-full-demo.yaml --tags build,provision
```

### Provision Specific VMs

```bash
# Traditional VM only
ansible-playbook playbooks/02-provision-vms.yaml -e "vm_type=traditional"

# Imagemode VM only
ansible-playbook playbooks/02-provision-vms.yaml -e "vm_type=imagemode"
```

### Rollback Demo

```bash
# Rollback to previous bootc image
ansible-playbook playbooks/06-update-imagemode.yaml -e "perform_rollback=true"
```

## Roles

### Infrastructure Roles

- **registry**: Run container registry on KVM host
- **registry_client**: Configure insecure registry access
- **firewall**: Configure firewalld services

### Build and Provisioning Roles

- **bootc_builder**: Build and push bootc images
- **vm_provisioner**: Provision VMs via virt-install

### Application Roles

- **webserver**: Deploy Apache with templated content
- **system_updater**: Traditional DNF updates
- **bootc_updater**: Atomic bootc updates

### Discovery Role

- **workload_discovery**: 5-step blueprint discovery

## Configuration

All configuration centralized in `inventory/group_vars/all.yaml`:

- Registry settings (host, port)
- VM specifications (memory, vcpus, IPs)
- Image names and tags
- Firewall services
- Package lists

Encrypted credentials in `inventory/group_vars/vault.yaml` (vault ID: cloud).

## System Requirements Summary

### Build Host
- RHEL 9 or later
- Valid RHEL subscription
- Podman installed
- Authenticated to registry.redhat.io

### KVM Host
- Fedora or RHEL with virtualization support
- libvirt/KVM installed
- virsh access
- Network bridge configured

### Control Node
- Ansible 2.14+
- Vault password file (path configured in ansible.cfg)

## Verification

After running the demo (replace with your actual IPs/hostnames):

```bash
# Check registry
curl http://YOUR_REGISTRY_IP:5000/v2/_catalog

# Check VMs
ssh user@kvm-host 'virsh list --all'

# Check traditional web server
curl http://YOUR_TRADITIONAL_VM_IP

# Check imagemode web server
curl http://YOUR_IMAGEMODE_VM_IP

# Check bootc status on imagemode VM
ssh demo@YOUR_IMAGEMODE_VM_IP 'sudo bootc status'
```

## Cleanup

```bash
# Destroy VMs and cleanup
ansible-playbook playbooks/99-cleanup.yaml
```

## Comparison to Summit2026_Demo

This project simplifies the original Summit2026_Demo by:

- **75% reduction** in registry configuration duplication
- **67% reduction** in firewall setup duplication
- **~95% reduction** in web content duplication (templated vs. inline HTML)
- **80% reduction** in variable duplication (centralized in group_vars)
- Role-based organization for reusability
- Converted shell scripts to Ansible playbooks

Same functionality, cleaner code, easier maintenance.

## License

Created for Red Hat Summit 2026 Lightning Talk demonstration.
