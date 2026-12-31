# Proxmox VE homelab

I run Linux services in virtual machines and LXC containers on Proxmox VE. This repository documents the decisions behind my home infrastructure and the checks I use to reason about failures.

```mermaid
flowchart LR
    A[Fibre] --- F[OPNsense]
    B[Cable] --- F
    F --- V[Segmented network]
    V --- P[Proxmox VE]
    P --- L[Linux containers]
    P --- M[Virtual machines]
    P --- Z[Local ZFS mirror]
    V --- N[NAS over SMB]
    L --- D[DNS services]
```

The diagram shows logical relationships. OPNsense runs on a separate mini PC. This lets me work on the virtualization host while the router continues to handle traffic.

## Operating decisions

| Area | Design | What to check when something breaks |
| --- | --- | --- |
| Compute | VMs for separate guest kernels, LXC for lightweight Linux services | Guest state, resource pressure and service logs |
| Network | VLANs and OPNsense policies | VLAN assignment, gateway reachability, then DNS |
| Storage | Local ZFS mirror and NAS shares over SMB | Pool health, mount availability and permissions |
| Recovery | Scheduled backups | Latest successful job, readable archive and isolated restore |

## Field notes

- [Dual-WAN troubleshooting with OPNsense](docs/opnsense.md)
- [Restore verification checklist](docs/restore.md)
- [DNS filtering and forwarding in LXC](https://github.com/Shanomac88/dns-adguard-unbound-dnscrypt-tor)
