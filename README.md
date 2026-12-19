# Setting Up an Elasticsearch Cluster Using Ansible

Automate provisioning of a multi-node **Elasticsearch** cluster (1 dedicated master node + 2 data nodes) from an Ansible control node.

## Architecture Overview

![Elasticsearch Cluster Architecture](https://user-images.githubusercontent.com/77440761/203608648-f1577d12-2ce9-44a7-a336-1bcd36f366c0.png)

This setup uses four Linux VMs:
- **3 Elasticsearch nodes:** 1 master node (`node1`) and 2 data nodes (`node2`, `node3`)
- **1 Ansible control VM** managing the cluster over passwordless SSH

## Setup Requirements

![Setup Requirements](https://user-images.githubusercontent.com/77440761/203624486-ac0b6555-8ef3-4478-9cb0-ea1b3957e2ec.png)

## Project Structure

```text
.
├── elk.yml            # Ansible playbook configuring master and data Elasticsearch nodes
├── hosts              # Example Ansible inventory (update IPs for your VMs)
└── requirements.yml   # Ansible Galaxy role dependency (elastic.elasticsearch v7.13.3)
```

## Step-by-Step Deployment

### 1. Prepare the VMs

Create an Ubuntu VM with OpenSSH Server enabled, clone it to create the remaining nodes, and configure passwordless SSH key authentication from the control VM to all target nodes (`ssh-copy-id`).

### 2. Install Ansible on the Control VM (Ubuntu)

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
ansible --version
```

### 3. Clone the Repository & Install the Elasticsearch Role

```bash
git clone https://github.com/AHMEDBEL529/setting_up_es_cluster_using_ansible.git
cd setting_up_es_cluster_using_ansible

ansible-galaxy install -r requirements.yml
```

### 4. Update Inventory and Playbook IPs

Edit `hosts` with your node IP addresses:

```ini
[servers]
node1 ansible_host=10.5.5.12
node2 ansible_host=10.5.3.115
node3 ansible_host=10.5.0.101

[elk_master_nodes]
node1

[elk_data_nodes]
node2
node3
```

Update `cluster.initial_master_nodes` and `discovery.seed_hosts` in `elk.yml` to match your node IPs.

### 5. Verify SSH Connectivity

```bash
ansible all -m ping -u nodes -i hosts
```

### 6. Run the Playbook

```bash
ansible-playbook -i hosts elk.yml -u nodes --ask-become-pass
```

## Verification Demo

Watch the cluster health check walkthrough on YouTube:

[![Elasticsearch Cluster Verification Demo](https://img.youtube.com/vi/gUAATvQJu3E/0.jpg)](https://www.youtube.com/watch?v=gUAATvQJu3E)
