# Ansible Inventory Example for Proxmox Homelab

This document shows a recommended YAML inventory structure for a Proxmox node (`proxbox`) that runs both LXC containers and QEMU VMs. The structure is designed to be:

- Clean and maintainable
- Easy to query programmatically (for diagram generation)
- Useful for both Ansible and diagram tooling

Addresses use RFC 5737 documentation ranges and are not real lab IPs.

---

## Recommended Structure

```yaml
---
all:
  children:
    # The hypervisor itself
    proxmox:
      hosts:
        proxbox:
          ansible_host: 192.0.2.10
          proxmox_node: true
          proxmox_type: qemu_host

    # All LXC containers
    lxc:
      children:
        infrastructure:
          hosts:
            forgejo:
              ansible_host: 192.0.2.100
              proxmox_vmid: 100
              proxmox_type: lxc
            dashy:
              ansible_host: 192.0.2.101
              proxmox_vmid: 101
              proxmox_type: lxc
            ntfy:
              ansible_host: 192.0.2.102
              proxmox_vmid: 102
              proxmox_type: lxc
            wireguard:
              ansible_host: 192.0.2.114
              proxmox_vmid: 114
              proxmox_type: lxc

        monitoring:
          hosts:
            prometheus:
              ansible_host: 192.0.2.109
              proxmox_vmid: 109
              proxmox_type: lxc
            grafana:
              ansible_host: 192.0.2.110
              proxmox_vmid: 110
              proxmox_type: lxc
            influxdb:
              ansible_host: 192.0.2.113
              proxmox_vmid: 113
              proxmox_type: lxc
            loki:
              ansible_host: 192.0.2.121
              proxmox_vmid: 121
              proxmox_type: lxc

        services:
          hosts:
            homebox:
              ansible_host: 192.0.2.103
              proxmox_vmid: 103
              proxmox_type: lxc
            trilium:
              ansible_host: 192.0.2.104
              proxmox_vmid: 104
              proxmox_type: lxc
            # ... more services

    # All QEMU virtual machines
    qemu:
      children:
        kubernetes:
          hosts:
            k3s-master:
              ansible_host: 192.0.2.105
              proxmox_vmid: 105
              proxmox_type: qemu

        home_assistant:
          hosts:
            haos:
              ansible_host: 192.0.2.112
              proxmox_vmid: 112
              proxmox_type: qemu

        jenkins:
          hosts:
            debian-jenkins-agent:
              ansible_host: 192.0.2.118
              proxmox_vmid: 118
              proxmox_type: qemu

    # Optional: logical grouping for diagram purposes
    network:
      hosts:
        edge_gateway:
          ansible_host: 192.0.2.1
          device_type: router
          proxmox_type: physical

    clients:
      hosts:
        laptop:
          ansible_host: dynamic
          connection: local
          proxmox_type: client
```

---

## Key Design Decisions

| Choice                        | Reason |
|-------------------------------|--------|
| `proxmox_type: lxc \| qemu \| physical \| client` | Makes it trivial to filter for diagrams |
| `proxmox_vmid`                | Easy lookup back to Proxmox |
| Separate `lxc` and `qemu` top-level groups | Clear separation for diagram icons |
| Functional children (`infrastructure`, `monitoring`, `services`) | Useful for both Ansible roles and diagram grouping |
| `edge_gateway` and `laptop` included | Complete network picture for diagrams |

---

## How This Helps Diagram Generation

A diagram script can do something like:

```python
# Pseudo-code
inventory = load_yaml("inventory.yml")
for group in ["lxc", "qemu"]:
    for host, vars in inventory["all"]["children"][group]["hosts"].items():
        if vars.get("proxmox_type") == "lxc":
            add_lxc_node(host, vars["ansible_host"])
        elif vars.get("proxmox_type") == "qemu":
            add_vm_node(host, vars["ansible_host"])
```

This keeps your single source of truth (Ansible inventory) driving both automation and visualization.

---

## Alternatives Considered

1. **Flat structure** — Simpler but loses the ability to group by function or type easily.
2. **Using Proxmox dynamic inventory plugin** — Powerful, but adds complexity. Only worth it if you're already heavily invested in the Proxmox plugin.
3. **Separate inventory per node** — Not recommended for a small homelab.
