<!-- roles/ansible_role_routeros_hardening/README.md -->

# ansible_role_routeros_hardening

[![Molecule](https://github.com/ceso/ansible_role_routeros_hardening/actions/workflows/molecule.yml/badge.svg)](https://github.com/ceso/ansible_role_routeros_hardening/actions/workflows/molecule.yml)

Hardens a MikroTik RouterOS device: management services, SSH, IP settings, neighbor discovery and the layer 2 filter of the management port.

> [!WARNING]
> A wrong management entry cuts the connection; the LocalOOB port is then the way back in.

# Requirements

- RouterOS 7.24 or later, set up with `ansible_role_routeros_bootstrap`
- The collections in `requirements.yml` and the Python packages in `requirements.txt`

# Role variables

## Services

| Name | Description | Default |
|------|-------------|---------|
| `routeros_hardening_allowed_addresses` | Prefixes allowed to reach the services, comma-separated, required | `""` |
| `routeros_hardening_services` | `/ip service` entries of `api-ssl`, `ssh` and `winbox`, all three required | All three on, ports 8729, 22 and 8291 |
| `routeros_hardening_ssh_ciphers` | `aes-gcm` or `aes-ctr` | `"aes-gcm"` |
| `routeros_hardening_ssh_forwarding_enabled` | `no`, `local`, `remote` or `both` | `"no"` |

## MikroTik cloud

| Name | Description | Default |
|------|-------------|---------|
| `routeros_hardening_ip_cloud` | One `/ip cloud` entry | DDNS `auto`, clock not set from the cloud |

On ARM, ARM64 and TILE devices add `back-to-home-vpn`:

```yaml
routeros_hardening_ip_cloud:
  - ddns-enabled: "auto"
    ddns-update-interval: "none"
    update-time: false
    back-to-home-vpn: "revoked-and-disabled"
```

## Network

| Name | Description | Default |
|------|-------------|---------|
| `routeros_hardening_configure_ipv6` | Turn IPv6 on | `false` |
| `routeros_hardening_configure_mac_ping` | Answer MAC pings | `false` |
| `routeros_hardening_neighbor_discovery_mode` | `tx-and-rx`, `tx-only` or `rx-only` | `"tx-and-rx"` |
| `routeros_hardening_neighbor_discovery_protocol` | `cdp`, `lldp` and `mndp`, comma-separated | `"mndp"` |
| `routeros_hardening_neighbor_discovery_discover_interval` | Time between announcements | `"30s"` |
| `routeros_hardening_neighbor_discovery_lldp_mac_phy_config` | Announce MAC/PHY details | `false` |
| `routeros_hardening_neighbor_discovery_lldp_max_frame_size` | Announce the maximum frame size | `false` |
| `routeros_hardening_neighbor_discovery_lldp_med_net_policy_vlan` | VLAN ID or `disabled` | `"disabled"` |
| `routeros_hardening_neighbor_discovery_lldp_vlan_info` | Announce VLANs | `false` |

## Management port

All required. A host has the same `comment` in the four lists, and both filters end with a drop rule.

| Name | Description | Default |
|------|-------------|---------|
| `routeros_hardening_mgmt_port` | Port in the bridge `BR_MGMT` | `""` |
| `routeros_hardening_mgmt_bridge_hosts` | `/interface bridge host` entries | `[]` |
| `routeros_hardening_mgmt_arp` | `/ip arp` entries | `[]` |
| `routeros_hardening_mgmt_filter_input` | `/interface bridge filter` rules for incoming traffic | `[]` |
| `routeros_hardening_mgmt_filter_output` | `/interface bridge filter` rules for outgoing traffic | `[]` |

# Dependencies

None.

# Example Playbook

```yaml
- name: Harden RouterOS device
  hosts: routers
  connection: local
  gather_facts: false
  module_defaults:
    group/community.routeros.api:
      hostname: "{{ ansible_host }}"
      username: "{{ api_username }}"
      password: "{{ api_password }}"
      tls: true
  roles:
    - role: ansible_role_routeros_hardening
      routeros_hardening_allowed_addresses: "192.168.3.1/32,192.168.4.2/32"
      routeros_hardening_mgmt_port: "ether8"
      routeros_hardening_mgmt_bridge_hosts:
        - comment: "Bastion"
          mac-address: "4A:5B:6C:7D:8E:9F"
          bridge: "BR_MGMT"
          interface: "ether8"
      routeros_hardening_mgmt_arp:
        - comment: "Bastion"
          address: "192.168.3.1"
          mac-address: "4A:5B:6C:7D:8E:9F"
          interface: "BR_MGMT"
      routeros_hardening_mgmt_filter_input:
        - comment: "Bastion"
          chain: "input"
          action: "accept"
          in-interface: "ether8"
          src-mac-address: "4A:5B:6C:7D:8E:9F/FF:FF:FF:FF:FF:FF"
        - chain: "input"
          action: "drop"
          in-interface: "ether8"
      routeros_hardening_mgmt_filter_output:
        - comment: "Bastion"
          chain: "output"
          action: "accept"
          out-interface: "ether8"
          dst-mac-address: "4A:5B:6C:7D:8E:9F/FF:FF:FF:FF:FF:FF"
        - chain: "output"
          action: "drop"
          out-interface: "ether8"
```

# Tags

`hardening`, `services`, `ip_settings`, `layer2`.

# License

MIT

<!-- eof -->
