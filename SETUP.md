# Setup Guide

This guide walks you through setting up the Ditch the Drift demo environment from scratch.

## Prerequisites Checklist

Before starting, ensure you have:

- [ ] Control node with Ansible 2.14+ installed
- [ ] RHEL 9+ build host with Podman
- [ ] Fedora/RHEL KVM host with libvirt
- [ ] RHEL 10 ISO downloaded
- [ ] Valid RHEL subscription
- [ ] Network connectivity between all hosts
- [ ] SSH access configured to all hosts

## Step-by-Step Setup

### Step 1: Repository Setup

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Ditch_the_Drift.git
cd Ditch_the_Drift

# Copy example configuration files
cp inventory/hosts.yaml.example inventory/hosts.yaml
cp inventory/group_vars/all.yaml.example inventory/group_vars/all.yaml
cp ansible.cfg.example ansible.cfg
cp roles/vm_provisioner/files/kickstart-traditional.cfg.example \
   roles/vm_provisioner/files/kickstart-traditional.cfg
cp roles/vm_provisioner/files/kickstart-imagemode-bootc.cfg.example \
   roles/vm_provisioner/files/kickstart-imagemode-bootc.cfg
```

### Step 2: Configure Inventory

Edit `inventory/hosts.yaml`:

```yaml
registry:
  hosts:
    YOUR_REGISTRY_HOST.DOMAIN:  # Replace with your KVM host FQDN
      ansible_host: 192.168.X.X  # Replace with actual IP
      ansible_user: YOUR_USERNAME  # Replace with your SSH username

builder:
  hosts:
    YOUR_BUILD_HOST.DOMAIN:  # Replace with your build host FQDN
      ansible_host: 192.168.X.X  # Replace with actual IP
      ansible_user: YOUR_USERNAME  # Replace with your SSH username
```

### Step 3: Configure Global Variables

Edit `inventory/group_vars/all.yaml`:

```yaml
# Registry configuration
registry_host: YOUR_REGISTRY_HOST.DOMAIN
registry_ip: 192.168.X.X  # Must match inventory

# VM IPs
vm_traditional_ip: 192.168.X.X
vm_imagemode_ip: 192.168.X.X

# RHSM credentials
rhsm_org: "YOUR_ORG_ID"
rhsm_activation_key: "YOUR_ACTIVATION_KEY"

# Network settings
network_gateway: 192.168.X.X
network_dns: 192.168.X.X

# ISO path on KVM host
rhel_iso_path: /path/to/rhel-10.x-x86_64-dvd.iso
```

### Step 4: Configure Vault

```bash
# Create vault password file
mkdir -p ~/.ansible
echo "your-secure-vault-password" > ~/.ansible/.vault_password
chmod 600 ~/.ansible/.vault_password

# Create and edit vault file
cp inventory/group_vars/vault.yaml.example inventory/group_vars/vault.yaml
vim inventory/group_vars/vault.yaml
```

Edit `vault.yaml` with your credentials:

```yaml
vault_demo_password: your_demo_password
vault_root_password: your_root_password
vault_ssh_public_keys:
  - "ssh-ed25519 AAAA... user@hostname"
```

Encrypt the vault:

```bash
ansible-vault encrypt inventory/group_vars/vault.yaml \
  --vault-id cloud@~/.ansible/.vault_password
```

### Step 5: Configure Kickstart Files

Generate encrypted passwords:

```bash
# Either of these commands will output an encrypted password hash
openssl passwd -6 -salt "random_characters" "your_password"
# or
python3 -c 'import crypt; print(crypt.crypt("your_password", crypt.mksalt(crypt.METHOD_SHA512)))'
```

Edit both kickstart files and replace:
- `$6$REPLACE_WITH_YOUR_ENCRYPTED_PASSWORD` with your encrypted password
- `192.168.X.` IP addresses with your network range
- `YOUR_ORG_ID` and `YOUR_ACTIVATION_KEY` with your RHSM details
- `YOUR_REGISTRY_IP` with your registry host IP
- Optionally add SSH public keys

```bash
vim roles/vm_provisioner/files/kickstart-traditional.cfg
vim roles/vm_provisioner/files/kickstart-imagemode-bootc.cfg
```

### Step 6: Prepare KVM Host

```bash
# Copy RHEL 10 ISO to KVM host
scp ~/Downloads/rhel-10.*.iso user@kvm-host:/var/lib/libvirt/images/

# SSH to KVM host and verify
ssh user@kvm-host
ls -lh /var/lib/libvirt/images/rhel-10.*.iso

# Check libvirt network (should have a bridge)
virsh net-list --all
virsh net-info default  # Or your bridge network

# Verify storage pool
virsh pool-list --all
```

### Step 7: Prepare Build Host

```bash
# SSH to build host
ssh user@build-host

# Verify RHEL subscription
sudo subscription-manager status
sudo subscription-manager list

# If not registered:
sudo subscription-manager register --auto-attach

# Login to Red Hat registry
sudo podman login registry.redhat.io
# Enter your RHSM credentials

# Test access to RHEL 10 bootc images
sudo podman search registry.redhat.io/rhel10
```

### Step 8: Test Ansible Connectivity

```bash
# From your control node, test connectivity to all hosts
ansible all -m ping --vault-id cloud@~/.ansible/.vault_password

# Should see SUCCESS for all hosts:
# - registry host (KVM host)
# - builder host
```

### Step 9: Run the Demo

```bash
# Option 1: Run complete demo (30-45 minutes)
ansible-playbook playbooks/08-full-demo.yaml \
  --vault-id cloud@~/.ansible/.vault_password

# Option 2: Run stage by stage
ansible-playbook playbooks/00-setup-infrastructure.yaml --vault-id cloud@~/.ansible/.vault_password
ansible-playbook playbooks/01-build-images.yaml --vault-id cloud@~/.ansible/.vault_password
ansible-playbook playbooks/02-provision-vms.yaml --vault-id cloud@~/.ansible/.vault_password
# ... and so on
```

## Verification

After setup is complete, verify:

```bash
# Check registry
curl http://YOUR_REGISTRY_IP:5000/v2/_catalog

# Check VMs are running
ssh user@kvm-host 'virsh list --all'

# Check web servers
curl http://192.168.X.X  # Traditional VM
curl http://192.168.X.X  # Imagemode VM

# SSH to VMs
ssh demo@192.168.X.X  # Password: your_demo_password
ssh demo@192.168.X.X  # Password: your_demo_password

# Check bootc status on imagemode VM
ssh demo@192.168.X.X 'sudo bootc status'
```

## Troubleshooting

### Ansible Cannot Connect
- Verify SSH keys or passwords are correct
- Check firewall rules allow SSH (port 22)
- Verify hostnames resolve or IPs are correct

### Build Fails with Subscription Error
```bash
# On build host
sudo subscription-manager status
sudo subscription-manager attach --auto
sudo podman login registry.redhat.io
```

### VM Provisioning Fails
- Verify ISO path is correct on KVM host
- Check libvirt network is configured
- Ensure enough resources (RAM, disk) available
- Check kickstart files have correct syntax

### Registry Not Accessible
```bash
# On registry host
sudo podman ps | grep registry
sudo podman restart registry
sudo firewall-cmd --add-port=5000/tcp --permanent
sudo firewall-cmd --reload
```

### Bootc Image Pull Fails
- Verify registry IP in kickstart matches actual registry
- Check registry is configured as insecure in all locations
- Verify firewall allows port 5000

## Next Steps

Once setup is complete:
1. Review the [README.md](README.md) for usage examples
2. Try the update demos (playbooks 05 and 06)
3. Test rollback functionality
4. Explore workload discovery features
5. Customize roles for your environment

## Getting Help

- Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common issues
- Review Ansible output carefully for error messages
- Open an issue on GitHub with detailed error information
