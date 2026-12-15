<div align="center">

# Jargon-Deploy

**Bootstrap repository cloned onto HPC clusters to automate Team Jargon's provisioning, configuration and benchmarking process**

![Ansible](https://img.shields.io/badge/Ansible-playbooks-ee0000?style=for-the-badge&logo=ansible&logoColor=white)
![HPL](https://img.shields.io/badge/HPL-benchmarking-1f6feb?style=for-the-badge)
![Netbird](https://img.shields.io/badge/Netbird-VPN-f68e5f?style=for-the-badge)
![Make](https://img.shields.io/badge/Make-shortcuts-6d8086?style=for-the-badge)

[About](#about) · [Quick start](#quick-start) · [Make targets](#make-targets) · [Repository layout](#repository-layout) · [Typical workflow](#typical-workflow)

</div>

---

## About

Setting up a cluster by hand is slow and easy to get wrong, especially when nodes get rebuilt. Jargon-Deploy is the repository we clone onto every new node so that the first hour of setup is the same each time.

It does three jobs:

1. **Provision:** installs the tools a node needs and applies our base configuration.
2. **Configure:** creates users, sets hostnames, synchronises time, applies firewall rules, and joins the node to the cluster VPN.
3. **Benchmark:** builds HPL (High Performance Linpack) against ATLAS or OpenBLAS and runs it, saving the results to named output files.

Once a node is prepared, the same scripts are reused for application deployment and quick benchmarking.

It was built by Team Jargon (University of the Western Cape) while preparing for the 2026 CHPC Student Cluster Competition.

---

## Quick start

```bash
# 1. Clone onto the new node
git clone <this-repo-url> Jargon-deploy
cd Jargon-deploy

# 2. Run the bootstrap script
./scripts/Bootstrap.sh

# 3. Move into the scripts folder and see what is available
cd scripts
make help
```

> The Makefile calls `ansible-playbook` with relative paths, so run `make` from inside the `scripts/` folder.
> Edit `inventory.ini` first so it matches the headnode and compute nodes of the cluster you are working on.

---

## Make targets

Every target runs one playbook with `--ask-become-pass`, so you will be prompted for the sudo password.

| Command | What it does |
|---------|--------------|
| `make help` | Lists the available commands |
| `make user` | Creates a user and group |
| `make add-hostname` | Configures the hostname and the cluster hosts file |
| `make chrony-head` | Configures time synchronisation on the headnode |
| `make chrony-compute` | Configures time synchronisation on the compute nodes |
| `make vpn` | Installs Netbird and gets the VPN running |
| `make hpl` | Installs HPL (ATLAS build) |
| `make hpl-openblas` | Installs HPL with OpenBLAS |
| `make run` | Runs the HPL benchmark and saves the output |

---

## Repository layout

```text
Jargon-deploy/
├── firewall/
│   └── hn.nft                 nftables firewall rules
├── scripts/
│   ├── Bootstrap.sh           First-run setup for a fresh node
│   ├── Makefile               Shortcuts for every playbook below
│   ├── inventory.ini          Ansible inventory (headnode and compute nodes)
│   ├── create-user.yml        Creates a user and group
│   ├── makeUser.yml           Additional user creation playbook
│   ├── add-hostname.yml       Hostname and cluster hosts file
│   ├── chrony-head.yml        Time sync, headnode
│   ├── chrony-compute.yml     Time sync, compute nodes
│   ├── setup-vpn.yml          Netbird VPN installation
│   ├── setup-hpl.yml          HPL with ATLAS
│   ├── hpl-openblas.yml       HPL with OpenBLAS
│   └── run-hpl.yml            Runs xhpl and saves the output
└── README.md
```

---

## Typical workflow

A fresh node usually goes through the steps below, in roughly this order.

```mermaid
flowchart LR
    A[Clone repo] --> B[Bootstrap.sh]
    B --> C[make user]
    C --> D[make add-hostname]
    D --> E[make chrony-head / chrony-compute]
    E --> F[make vpn]
    F --> G[make hpl or hpl-openblas]
    G --> H[make run]
```

1. Clone the repo and run `Bootstrap.sh`.
2. Create the cluster user and set hostnames.
3. Synchronise time across the nodes.
4. Bring the node onto the VPN.
5. Build HPL, then run it and collect the results.

---

## Related

Team Jargon's progress, guides, and benchmark evidence live in the main Jargon repository. This repo is the automation side of that work.
