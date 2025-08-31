# 🚀 Apache Installation on Rocky Linux with Ansible

This project automates the installation and configuration of Apache (`httpd`) on a Rocky Linux server using Ansible.

## 🔧 Prerequisites

- Ansible installed on your control node
- SSH access to the target Rocky Linux server
- Passwordless `sudo` configured for the remote user
- SSH key authentication set up

## 📂 Files

- `hosts.ini`: Inventory file with target host
- `install_apache.yml`: Ansible playbook
- `files/index.html`: Custom homepage
- `.gitignore`: Ignore sensitive or generated files

## 🚀 Usage

```bash
ansible-playbook -i hosts.ini install_apache.yml

