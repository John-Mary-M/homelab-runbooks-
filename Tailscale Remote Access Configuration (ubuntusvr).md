## 1. Summary

**Date:** 2026-12-21
- **Affected Host:** `ubuntusrv` (Ubuntu Server 26.04 LTS)
    
- **Service:** `tailscaled` (interface `tailscale0`, UDP port `41641`)
    
- **Objective:** Enable reliable, secure remote access outside the LAN via Tailscale (WireGuard data plane) while preventing unexpected lockouts on an unattended server.
    
- **Actions Completed:**
    
    1. Added UFW firewall rules allowing traffic on `tailscale0` and UDP port `41641`.
        
    2. Disabled Tailscale key expiry for `ubuntusrv` in the Tailscale Admin Console.

---
## 2. Operations & Rationale

### A. Firewall Rules (UFW)

**Commands Executed:**

```
sudo ufw allow in on tailscale0
sudo ufw allow 41641/udp
```

**Rationale:**

- **`allow in on tailscale0`:** Permits inbound traffic (such as SSH and lab services) arriving over the encrypted WireGuard tunnel managed by Tailscale, without exposing those ports on the public network or LAN interface (`ens18`).
    
- **`allow 41641/udp`:** Allows direct peer-to-peer WireGuard connections between your client devices (tablet, `debian` laptop) and `ubuntusrv`. Without this port open, connections may fall back to Tailscale DERP relay servers, adding latency and lowering throughput.
    

### B. Disable Key Expiry (Tailscale Admin Console)

**Action Performed:**

- In the Tailscale Admin Console → **Machines** → `ubuntusrv` → **Disable key expiry**.
    

**Rationale:**

- By default, Tailscale node keys expire periodically (typically every 180 days) and require interactive browser re-authentication.
    
- For an **unattended server**, an expired key silently disconnects the node from the tailnet—locking you out remotely after a reboot or lease cycle. Disabling key expiry ensures `ubuntusrv` stays reachable continuously.
    

---

## 3. Verification Steps

1. **Confirm UFW rules are active:**
    
    ```
    sudo ufw status verbose
    ```
    
    _Expected:_ Both `Anywhere on tailscale0` (`ALLOW IN`) and `41641/udp` (`ALLOW IN`) are listed.
    
2. **Confirm `tailscaled` is running and connected:**
    
    ```
    systemctl status tailscaled --no-pager
    tailscale status
    ```
    
    _Expected:_ `tailscaled` is `active (running)` and `ubuntusrv` shows peer connectivity without any key-expiry warnings.
    
3. **Confirm remote connectivity from outside LAN:**
    
    - From your tablet or `debian` laptop, test SSH using the Tailscale IP or MagicDNS hostname:
```
ssh lux@<tailscale-ip-or-hostname>
```


---
