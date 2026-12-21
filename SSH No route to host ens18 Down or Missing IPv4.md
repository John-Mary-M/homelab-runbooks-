
# INC 03: Cant access ubuntu server via ssh
## Summary
**Date:** 2026-12-21
- **Affected Host:** `ubuntusrv` (Ubuntu Server VM, interface `ens18`)
- **Client Host:** `debian` (Debian 13 workstation)
- **Target Address:** `192.168.100.30` (SSH port `22`)

### **Symptom:** 
`ssh lux@192.168.100.30` fails immediately with:
```
ssh: connect to host 192.168.100.30 port 22: No route to host
```

### **Root Cause:** 
The SSH daemon (`ssh.service` / `ssh.socket`) was healthy and listening on `0.0.0.0:22` and `[::]:22`, but the primary network interface `ens18` was `DOWN` and had no IPv4 address or default route assigned. Bringing the link up manually restored Layer 2 carrier (`fe80::.../64`), but IPv4 remained unconfigured until `netplan` reapplied the interface configuration.

## Diagnostic Findings

1. **SSH Service (Healthy):**
    - `ssh.socket` and `ssh.service` were active and listening on port `22` (`0.0.0.0:22` and `[::]:22`).

2. **Interface State (Fault):**
    - Running `ip -br addr` on `ubuntusrv` showed `ens18` in state `DOWN` with no IP address.
    
    - Only loopback (`lo`), Docker bridge interfaces (`172.17.0.1/16`–`172.20.0.1/16`), `veth*` pairs, and a link-local `tailscale0` address were present.

3. **Link Up Without IPv4:**
    
    - After `sudo ip link set ens18 up`, `ens18` moved to `UP` with only a link-local IPv6 address (`fe80::be24:11ff:fe8a:23bd/64`).
    - `ip route` contained only local Docker/bridge routes and no `default` route.

## Resolution Steps

### Step 1: Verify Interface & Routing State (On `ubuntusrv`)

```
ip -br addr
ip route
```

Confirm whether `ens18` is `DOWN` or missing an IPv4 address/default route.

### Step 2: Bring Up the Interface (On `ubuntusrv`)

```
sudo ip link set ens18 up
ip -br addr show ens18
```

Expected: `ens18` transitions from `DOWN` to `UP`.

### Step 3: Inspect & Reapply Netplan Configuration (On `ubuntusrv`)

```
cat /etc/netplan/*.yaml
systemctl is-active systemd-networkd NetworkManager
sudo netplan try
```

Accept the prompt once connectivity is confirmed (or run `sudo netplan apply` if the configuration is already validated).

### Step 4: Verify IPv4 and Default Route (On `ubuntusrv`)

```
ip -br addr show ens18
ip route show default
```

Expected:

- `ens18` holds the expected IPv4 address (`192.168.100.30/24` or valid DHCP lease).
- A `default via <gateway> dev ens18` route is present.


### Step 5: Verify SSH Connectivity (On `debian`)

```
ssh lux@192.168.100.30
```

Expected: SSH connects cleanly to `ubuntusrv`.

## If It Recurs

- **Check network daemon logs:**
    
```
    journalctl -u systemd-networkd -n 30 --no-pager
```

- **Check VM NIC state (Proxmox/KVM):** Confirm the virtual NIC mapped to `ens18` is connected (not unplugged/disconnected) and attached to the bridge carrying the `192.168.100.0/24` subnet.
    
- **Out-of-band check:** If `tailscale0` is active, inspect `sudo systemctl status tailscaled` and `tailscale ip -4` for temporary access while troubleshooting `ens18.