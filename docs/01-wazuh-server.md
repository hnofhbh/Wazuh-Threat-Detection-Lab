# Step 1 – Deploy the Wazuh server (OVA)

## 1.1 Download and verify the OVA

| Field | Value |
|---|---|
| File | `wazuh-4.14.11.ova` (5,717,852,160 bytes) |
| Source | Official Wazuh package server, `packages.wazuh.com/4.x/vm/` |
| Date | 2026-12-09 |

Before importing the appliance, I checked its integrity against the official SHA512 checksum file
(`wazuh-4.14.11.ova.sha512`) that Wazuh publishes next to the download:

```powershell
certutil -hashfile wazuh-4.14.11.ova SHA512
```

| | SHA512 |
|---|---|
| Expected (official) | `407652ecb7505cb6cf91df076d1257f33038f6dfb6b867bcad491b109c26bedc2ebda880acda5ea1252d9b29b68e83b722ab64de41cbc7869807a3b87918b6c8` |
| Computed | `407652ecb7505cb6cf91df076d1257f33038f6dfb6b867bcad491b109c26bedc2ebda880acda5ea1252d9b29b68e83b722ab64de41cbc7869807a3b87918b6c8` |
| Result | **Match**: the file is intact and unmodified |

## 1.2 Import into VMware

Imported with VMware's `ovftool` as the VM `WAZUH-SRV`. The OVA's manifest validated during import.

| Setting | OVA default | Lab value | Why |
|---|---|---|---|
| Memory | 8 GB | 6 GB | The host has 16 GB in total and must also run Windows 10 and Kali |
| vCPUs | 4 | 4 | Kept as recommended |
| Network | Bridged | NAT | Keeps the lab off the home network; VMs reach each other on the NAT subnet |

```powershell
ovftool --acceptAllEulas --name=WAZUH-SRV wazuh-4.14.11.ova "<VM folder>"
```

## 1.3 Troubleshooting: the dashboard would not load

After the first boot the VM was reachable (ping and SSH worked), but the dashboard at
`https://<wazuh-ip>` never responded.

| # | What I checked | Finding |
|---|---|---|
| 1 | `systemctl is-active` on the three Wazuh services | `wazuh-indexer` **failed**; `wazuh-manager` and `wazuh-dashboard` inactive because they depend on it |
| 2 | `systemctl status wazuh-indexer` | `Result: timeout`: systemd killed the indexer before it finished starting |
| 3 | `/var/log/wazuh-indexer/wazuh-cluster.log` | No errors. Startup was progressing, but several minutes passed between steps |
| 4 | Host memory | Only about 1.2 GB free on the host while the Wazuh and Kali VMs both ran, so the host was swapping |

**Root cause:** host memory pressure made the indexer (an OpenSearch JVM) start so slowly that it
exceeded the systemd start timeout. The manager then hit the same timeout.

**Fixes applied:**

| Change | Before | After |
|---|---|---|
| VM hardware compatibility (`virtualhw.version`) | 7 | 20 |
| Indexer JVM heap (`/etc/wazuh-indexer/jvm.options`) | `-Xms2964m -Xmx2964m` | `-Xms1536m -Xmx1536m` |
| systemd start timeout for `wazuh-indexer` and `wazuh-manager` | default | `TimeoutStartSec=0` (drop-in under `/etc/systemd/system/<service>.service.d/`) |
| VMs running while Wazuh starts | Wazuh + Kali | Wazuh only; others started after the dashboard is up |

With these changes the indexer reached `active` after about 6 minutes. The manager and dashboard
services were also not enabled at boot, so they were enabled with `systemctl enable`. After a restart,
the dashboard took several more minutes before it answered on port 443 (first a `503`, then the
login page).

The VM still shows high I/O wait (`vmstat` `wa` column at 60–80%) with low disk throughput, so the
lab disk is the main bottleneck. It is still usable; this is a known limitation of running the whole
stack on one laptop.

**Lessons learned:** "the dashboard does not load" was a symptom. The real cause was a dependency,
the indexer, failing on a resource limit. Checking service state, then the service log, then host
resources found it faster than reinstalling would have.

### 1.3a Operating the server on a single laptop

Two more findings turned the fragile setup into a repeatable one:

| Finding | Evidence | Practice adopted |
|---|---|---|
| The indexer needs **~15 minutes** to reach `active` on this disk | `wazuh-cluster.log` advances one phase every 20–60 s | Wait it out; never hard-reset a VM that is still `activating` |
| **Hard power-offs make it worse** | After forced resets, the dashboard's node process sat in **`D` (uninterruptible disk sleep)** and never bound port 443; `top` showed 80–90% `wa` (I/O wait) | **Always shut down the guest cleanly** (`sudo shutdown -h now`). A clean shutdown logs `Node … closed`; the next boot skips index recovery |
| The host was starved of RAM | `Get-MpComputerStatus` ruled out antivirus; free host RAM was ~1.3 GB with Splunk + extra VMs running | Stop the host **Splunk** service and any VM not in use before starting Wazuh, so the indexer's memory-mapped files stay in cache instead of faulting to disk |

Root cause of the recurring hang: the whole OpenSearch + OpenSearch-Dashboards + manager stack is
memory-mapped and I/O-heavy, so on a resource-tight host it stalls on disk rather than CPU. Freeing
host RAM and shutting down cleanly — not any Wazuh config change — is what made it start reliably.

### Side note: SSH keys and FIPS mode

The OVA runs with FIPS mode enabled. Its `sshd` rejects Ed25519 keys, as `sshd -T` shows: only ECDSA
and RSA appear in `pubkeyacceptedalgorithms`. A temporary ECDSA key was used for administration during
setup. It will be removed once setup is finished.

## 1.4 First sign-in to the dashboard

_Filled in after the first sign-in: dashboard screenshot._
