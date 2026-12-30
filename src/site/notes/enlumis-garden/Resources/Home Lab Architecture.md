---
{"dg-publish":true,"dg-path":"Resources/Home Lab Architecture.md","permalink":"/resources/home-lab-architecture/","noteIcon":"","updated":"2026-12-28T01:17:27.000-06:00","dg-note-properties":{}}
---

# Home Lab Architecture

My home lab is a self-hosted network environment built for everyday utility, giving reclaimed e-waste a second life. My household and friends actually use it, so when it breaks, I have to fix it.

## How It Fits Together

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontSize":"18px","primaryTextColor":"#111827","lineColor":"#64748b"}}}%%
flowchart TB
    REMOTE["Laptop and phone<br/>away from home"]
    VPN["Tailscale<br/>private VPN"]
    PVE["Proxmox server<br/>virtual machines<br/>and containers"]
    NAS["TrueNAS server<br/>files, snapshots,<br/>backups"]
    DESK["Fedora desktop<br/>daily work,<br/>local AI models"]
    REMOTE --> VPN
    VPN --> PVE
    VPN --> NAS
    PVE -->|"scheduled backups"| NAS
    DESK -->|"files and backups"| NAS
    classDef blue fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
    classDef amber fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef teal fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#0f172a
    classDef purple fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#0f172a
    class REMOTE,VPN blue
    class PVE amber
    class NAS teal
    class DESK purple
```

## What Each Machine Does

| Machine | Job |
| :--- | :--- |
| **Proxmox server** | Runs a password manager, smart home hub, budgeting app, and a game server for friends |
| **TrueNAS server** | Stores files on mirrored drives, takes daily snapshots, and holds the backups |
| **Fedora desktop** | My daily machine, photo editing, local AI models, and the attacker VM for my security lab |

## Decisions I Made, and Why

- **Mirrored drives.** Old drives fail. When one in the Proxmox server died, I replaced it and the mirror rebuilt from the surviving drive.
- **Backups on a different machine.** My virtual machines used to run from the same storage that held their backups. I moved them onto the Proxmox server's own drives, so one failure can't take out both.
- **Limited file shares.** Only the machines that need the network shares can connect to them.
- **A private VPN for remote access.** I reach my own services through Tailscale.

## What's Next

- Finish redesigning the backups, then test a full restore. A backup isn't proven until you've restored from it.

For the problems I've hit along the way, see [[enlumis-garden/Projects/IT Projects\|IT Projects]].
