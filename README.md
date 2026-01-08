# Raspberry Pi Portainer Setup

This Ansible playbook automates the installation of Portainer on a fresh Raspberry Pi OS installation.

## Prerequisites

- A Raspberry Pi running Raspberry Pi OS (Debian-based)
- SSH access to the Raspberry Pi
- Ansible installed on your control machine (the machine running the playbook)

### Installing Ansible (on your control machine)

**macOS:**
```bash
brew install ansible
```

**Linux:**
```bash
sudo apt update
sudo apt install ansible
```

## Configuration

1. Edit the `inventory.ini` file and update the following:
   - Replace `192.168.1.100` with your Raspberry Pi's IP address
   - Replace `pi` with your username (default is usually `pi`)
   - Replace `raspberry` with your password (or use SSH key authentication)

### Using SSH Keys (Recommended)

For better security, use SSH keys instead of passwords:

```bash
ssh-copy-id pi@192.168.1.100
```

Then remove the `ansible_ssh_pass` line from `inventory.ini`.

## Usage

Run the playbook with:

```bash
ansible-playbook -i inventory.ini portainer-setup.yml
```

If you're using password authentication and didn't specify it in the inventory file:

```bash
ansible-playbook -i inventory.ini portainer-setup.yml --ask-pass
```

If you need to elevate privileges with a sudo password:

```bash
ansible-playbook -i inventory.ini portainer-setup.yml --ask-become-pass
```

## What the Playbook Does

1. Updates the system package cache
2. Installs Docker and its dependencies
3. Adds the default user (`pi`) to the docker group
4. Pulls the Portainer CE image
5. Creates a Docker volume for Portainer data persistence
6. Runs Portainer container on port 9000 (HTTP) and 9443 (HTTPS)
7. Configures Portainer to restart automatically

## Accessing Portainer

After the playbook completes successfully, access Portainer at:

```
http://YOUR_RASPBERRY_PI_IP:9000
```

On first access, you'll be prompted to create an admin account.

## Customization

You can customize the Portainer port by editing the `portainer_port` variable in `portainer-setup.yml`:

```yaml
vars:
  portainer_port: 9000  # Change this to your desired port
```

## Troubleshooting

- **Connection issues:** Verify SSH access with `ssh pi@YOUR_RASPBERRY_PI_IP`
- **Permission errors:** Use `--ask-become-pass` flag when running the playbook
- **Docker group:** You may need to log out and back in for docker group changes to take effect
- **Port conflicts:** Ensure port 9000 is not already in use on your Raspberry Pi
