# Tempo Node Setup (Testnet)

![OS](https://img.shields.io/badge/OS-Ubuntu_22.04%2B-blue)
![Rust](https://img.shields.io/badge/Rust-Stable-orange)
![Service](https://img.shields.io/badge/Service-systemd-green)
![Security](https://img.shields.io/badge/Security-Firewall_Ready-red)

Production-oriented setup guide for running a **Tempo** node on Ubuntu using `systemd`, with snapshot sync, basic security and operational checks.

Maintained by **Xibz** — infrastructure operator focused on monitoring, reliability and security-first deployments.

---

## Table of Contents

- [System Requirements](#system-requirements)
- [Variables](#0-variables)
- [Install Dependencies](#1-install-dependencies)
- [Install Rust](#2-install-rust)
- [Install Tempo Binary](#3-install-tempo-binary)
- [Generate Keys](#4-generate-keys)
- [Download Snapshot](#5-download-snapshot)
- [Run with systemd](#6-run-with-systemd-recommended)
- [Firewall (UFW)](#7-firewall-ufw)
- [Post-install Checks](#8-post-install-checks)
- [Monitoring Integration](#monitoring-integration)
- [Architecture](#architecture)
- [Notes](#notes)
- [Disclaimer](#disclaimer)

---

## System Requirements

| Component | Minimum | Recommended |
|---|---:|---:|
| CPU | 8 cores | 8–16 cores |
| RAM | 16 GB | 32 GB |
| Disk | 400 GB SSD | 400+ GB NVMe |
| OS | Ubuntu 22.04+ | Ubuntu 24.04 |

---

## 0) Variables

Set these once:

```bash
export TEMPO_HOME="$HOME/tempo"
export TEMPO_DATA="$TEMPO_HOME/data"
export TEMPO_KEYS="$TEMPO_HOME/keys"
export TEMPO_CHAIN="testnet"

# Networking
export TEMPO_PORT=30303
export TEMPO_DISCOVERY_ADDR="0.0.0.0"
export TEMPO_DISCOVERY_PORT=30303

# Replace with your actual address
export FEE_RECIPIENT_ADDRESS="<YOUR_WALLET_ADDRESS>"
```

---

## 1) Install Dependencies

```bash
sudo apt update -y
sudo apt install -y curl jq git build-essential pkg-config libssl-dev ca-certificates ufw
```

---

## 2) Install Rust

Tempo is installed via Cargo. The recommended method is rustup.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
rustc --version
cargo --version
```

---

## 3) Install Tempo Binary

```bash
sudo mkdir -p /usr/local/bin
sudo chown -R $USER:$USER /usr/local
cargo install --git https://github.com/tempoxyz/tempo.git tempo --root /usr/local --force
```

Verify:

```bash
export PATH=/usr/local/bin:$PATH
hash -r
which tempo
tempo --help
```

---

## 4) Generate Keys

```bash
mkdir -p "$TEMPO_KEYS"
tempo consensus generate-private-key --output "$TEMPO_KEYS/signing.key"
tempo consensus calculate-public-key --private-key "$TEMPO_KEYS/signing.key"
```

Make sure the public key command prints `OK` outputs.

---

## 5) Download Snapshot

```bash
mkdir -p "$TEMPO_DATA"
tempo download --datadir "$TEMPO_DATA"
```

---

## 6) Run with systemd (Recommended)

### Create service file

```bash
sudo nano /etc/systemd/system/tempo.service
```

Paste:

```ini
[Unit]
Description=Tempo Node
After=network-online.target
Wants=network-online.target

[Service]
User=root
WorkingDirectory=/root
Environment=PATH=/usr/local/bin:/usr/bin:/bin
ExecStart=/usr/local/bin/tempo node --datadir /root/tempo/data --chain testnet --port 30303 --discovery.addr 0.0.0.0 --discovery.port 30303 --consensus.signing-key /root/tempo/keys/signing.key --consensus.fee-recipient <YOUR_WALLET_ADDRESS>
Restart=on-failure
RestartSec=5
LimitNOFILE=65535

NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

⚠ Replace `<YOUR_WALLET_ADDRESS>` with your address (same as `FEE_RECIPIENT_ADDRESS`).

### Enable and start

```bash
sudo systemctl daemon-reload
sudo systemctl enable tempo
sudo systemctl restart tempo
sudo journalctl -u tempo -f --no-hostname
```

---

## 7) Firewall (UFW)

Open P2P port:

```bash
sudo ufw allow ssh
sudo ufw allow ${TEMPO_PORT}/tcp
sudo ufw enable
sudo ufw status verbose
```

---

## 8) Post-install Checks

Service status:

```bash
systemctl status tempo --no-pager
```

Logs:

```bash
journalctl -u tempo -n 100 --no-hostname
```

Port listening:

```bash
ss -lntp | grep ":${TEMPO_PORT}"
```

Explorer (sync / height):

- https://explorer.tempo.xyz/

---

# Monitoring Integration

Tempo is not Cosmos SDK, so the monitoring approach differs from jailed/slashing checks.

## Minimal production monitoring (recommended)

- systemd service health (`systemctl is-active tempo`)
- port check (`ss -lntp | grep :30303`)
- disk usage alert (`df -h`)
- log tail on failures (`journalctl -u tempo`)

## Optional: integrate with my monitoring suite

If you want a single unified alert channel across multiple nodes, you can extend `validator-monitoring-suite` with a custom Tempo check that verifies:

- service health (`tempo.service`)
- port 30303 listening
- disk usage threshold

(Tempo does not expose Tendermint RPC, so height-lag checks are not applicable here.)

---

# Architecture

```mermaid
flowchart TB
  subgraph VPS["VPS / Host"]
    SVC[tempo.service<br/>systemd]
    BIN[/tempo binary/]
    KEYS[(signing.key)]
    DATA[(data dir)]
    P2P[(P2P :30303)]
    LOGS[(journalctl logs)]
  end

  INTERNET((Peers))

  INTERNET --> P2P
  SVC --> BIN
  BIN --> KEYS
  BIN --> DATA
  BIN --> LOGS
  BIN --> P2P
```

---

## Notes

- There is no web dashboard; track status via logs + explorer.
- Validator set participation is permissioned: contact `partners@tempo.xyz`.
- Activation may take time (commonly 48–72h depending on their process).

---

## Disclaimer

Use at your own risk. Always verify the latest parameters and requirements from official Tempo documentation.