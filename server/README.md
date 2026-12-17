# Setup guide for servers

## Naming conventions

- App data: `<CATEGORY>/<SERVICE>/<FOLDER>` E.g. `nextcloud/mariadb/data`

## Installation

### Debian

1. Download latest version from <https://www.debian.org/distrib/netinst>
2. Install with following settings:
   - Bare metal
     - Partition disks: Guided - use entire disk and set up encrypted LVM => Add backup passphrase!!!
     - Partition scheme: Separate /var and /srv, swap < 1GB (for servers)
     - Amount of volume group: 50%
   - VM
     1. At boot menu of installer => Advanced options => Graphical automated install
     2. Provide URL to preseed file (e.g. `cd setup-private/server && python3 -m http.server` from local machine)
     3. Wait for the install to finish
     4. Use `Force shutdown` as the VM might not reboot automatically after installation. Also, manually remove the cdrom device in this case.
     5. Set CPU cores to 4
     6. After restarting the VM, update the password and authorize SSH keys

### VM clone

```bash
clone-vm <FROM> <TO>
```

### VPS / VM from ISO

```bash
# Login as root to VPS
# You might have to set "PermitRootLogin yes" in /etc/ssh/sshd_config and restart ssh(d) service
ssh root@...

# Create personal admin user
PERS_USER=""
adduser --comment "" ${PERS_USER:?}
apt-get install -y sudo
usermod -aG sudo ${PERS_USER:?}

# Impersonate new user (ensures sudo works correctly)
sudo -iu ${PERS_USER:?}

# Lock the root account
sudo passwd -l root
```

## Setup

Download the latest version of [Debian](https://www.debian.org/distrib/netinst).
Next, run following steps:

```bash
# Set authorized SSH keys
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys

# Update system
sudo apt-get update
sudo apt-get dist-upgrade -y

# Reboot to enable latest kernel
sudo reboot
```

## Run playbook

As a failsafe, it's mandatory to use `--limit` option.
Without this option, the playbook will fail.

```bash
# Install Ansible and Python requirements
sudo apt install pipx
pipx install ansible-core
pipx inject -r requirements.txt ansible-core

# Install roles and collections
ansible-galaxy role install --force -r requirements.yml
ansible-galaxy collection install --force -r requirements.yml

# Run complete setup
ansible-playbook vm_host.yml
# OR
ansible-playbook docker_host.yml

# To only run Docker steps for a specific host
ansible-playbook docker_host.yml --tags docker --limit <HOSTNAME>
```

## Special purpose VM's

- Home Assistant: https://www.home-assistant.io/installation/alternative/
- TrueNAS: https://www.truenas.com/docs/scale/25.10/gettingstarted/install/

## Service specific configuration

See [instructions for configuring services](./docs/how-to/General%20-%20Setup%20services.md)
