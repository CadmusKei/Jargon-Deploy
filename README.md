# Jargon-Deploy

![Ansible](https://img.shields.io/badge/Ansible-playbooks-ee0000?style=for-the-badge&logo=ansible&logoColor=white)
![HPL](https://img.shields.io/badge/HPL-benchmarking-1f6feb?style=for-the-badge)
![Netbird](https://img.shields.io/badge/Netbird-VPN-f68e5f?style=for-the-badge)
![Make](https://img.shields.io/badge/Make-shortcuts-6d8086?style=for-the-badge)
![CHPC](https://img.shields.io/badge/CHPC-SCC26-8957e5?style=for-the-badge)

Bootstrap repository cloned onto HPC clusters to automate Team Jargon's provisioning, configuration and benchmarking process.

Team Jargon (University of the Western Cape) used this repository for the CHPC 2026 Student Cluster Competition (selection round).

## Purpose

When a new node is created, this repository is cloned onto it to automate the initial setup. It installs the required tools, applies base configuration, and prepares the node for use in the cluster. After that, the same playbooks are used for application deployment and quick benchmarking.

Setup is done with Ansible playbooks, wrapped in a Makefile so each task is a single `make` target. The playbooks cover:

- User and group creation
- Hostname and `/etc/hosts` configuration
- Time synchronisation with chrony (headnode and compute nodes)
- Netbird VPN installation
- nftables firewall rules
- HPL (High Performance Linpack) builds against ATLAS or OpenBLAS, and benchmark runs

## Requirements

- Ansible
- GNU Make
- sudo access on the target nodes (playbooks run with `--ask-become-pass`)
- SSH access from the headnode to the compute nodes

## Usage

Clone the repository onto the node and run the bootstrap script:

```bash
git clone <repo-url> Jargon-deploy
cd Jargon-deploy/scripts
./Bootstrap.sh
```

Edit `inventory.ini` to match the headnode and compute nodes of the cluster, then list the available targets:

```bash
make help
```

The Makefile uses relative playbook paths, so `make` must be run from inside `scripts/`.

## Make targets

| Target | Playbook | Description |
|--------|----------|-------------|
| `make user` | `create-user.yml` | Create a user and group |
| `make add-hostname` | `add-hostname.yml` | Configure hostname and cluster hosts file |
| `make chrony-head` | `chrony-head.yml` | Configure headnode time sync |
| `make chrony-compute` | `chrony-compute.yml` | Configure compute node time sync |
| `make vpn` | `setup-vpn.yml` | Install Netbird and bring the VPN up |
| `make hpl` | `setup-hpl.yml` | Install HPL (ATLAS) |
| `make hpl-openblas` | `hpl-openblas.yml` | Install HPL with OpenBLAS |
| `make run` | `run-hpl.yml` | Run the HPL benchmark and save the output |

## Layout

```text
Jargon-deploy/
├── firewall/
│   └── hn.nft              nftables rules
└── scripts/
    ├── Bootstrap.sh        initial node setup
    ├── Makefile            targets for the playbooks below
    ├── inventory.ini       Ansible inventory
    ├── create-user.yml
    ├── makeUser.yml
    ├── add-hostname.yml
    ├── chrony-head.yml
    ├── chrony-compute.yml
    ├── setup-vpn.yml
    ├── setup-hpl.yml
    ├── hpl-openblas.yml
    └── run-hpl.yml
```
