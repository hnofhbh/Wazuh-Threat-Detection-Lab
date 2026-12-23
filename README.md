# Wazuh Threat Detection Lab

A hands-on SOC lab: a Windows 10 endpoint monitored by **Wazuh** (open-source SIEM/XDR) and a
**Kali Linux** machine that simulates attacks. The goal is to see how raw Windows events become
Wazuh alerts, map them to **MITRE ATT&CK**, and investigate them the way a SOC analyst would.

> **Status: complete.** All six steps are done, and each step's evidence (screenshots, rule IDs,
> notes) is in this repository.

## Lab setup

| Machine | Role |
|---|---|
| Wazuh server (official OVA) | Wazuh manager, indexer, and dashboard |
| Windows 10 | Monitored endpoint with the Wazuh agent |
| Kali Linux | Attack simulation |

All machines are virtual machines that I own, running in VMware Workstation on a private lab network.

## Progress

| # | Step | Status |
|---|---|---|
| 1 | Deploy the Wazuh server from the OVA ([notes](docs/01-wazuh-server.md)) | **Done**: deployed, verified, dashboard reachable |
| 2 | Install the Wazuh agent on Windows 10 ([notes](docs/02-windows-agent.md)) | **Done**: agent `Windows10` (ID 001) shows **Active** on the manager |
| 3 | Enable logon auditing, add a target account, enable RDP ([notes](docs/03-auditing-and-target.md)) | **Done**: `Logon` audit = Success+Failure, `Testuser` created, RDP (3389) listening |
| 4 | Simulate the attack: recon + RDP brute-force from Kali ([notes](docs/04-attack-bruteforce.md)) | **Done**: NetExec RDP guessed `Password123` (3 fails + success) |
| 5 | Detect the attack in Wazuh and map it to MITRE ATT&CK | **Done**: rule **60204** (level 10) fired; mapped to T1046/T1110/T1078 |
| 6 | Investigate and write the incident report ([IR-2026-001](incidents/IR-2026-001-rdp-brute-force.md)) | **Done**: full NIST report with IOCs and timeline |

## Scenario: Windows RDP brute-force

| Field | Value |
|---|---|
| MITRE ATT&CK | [T1110 Brute Force](https://attack.mitre.org/techniques/T1110/) |
| Key Windows events | 4625 (failed logon), 4624 (successful logon), 4740 (account locked out) |
| Incident report | [IR-2026-001](incidents/IR-2026-001-rdp-brute-force.md) |

## Repository layout

| Path | Contents |
|---|---|
| [docs/](docs/) | Notes for each build step |
| [incidents/](incidents/) | Incident report template and the completed report |
| [screenshots/](screenshots/) | Evidence from the lab |

## References

- Wazuh documentation — https://documentation.wazuh.com/
- MITRE ATT&CK, T1110 – Brute Force — https://attack.mitre.org/techniques/T1110/
- NIST SP 800-61 Rev. 2, *Computer Security Incident Handling Guide* — https://csrc.nist.gov/pubs/sp/800/61/r2/final
- Microsoft, Windows Security audit events (4624 / 4625) — https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4625

## Safety

Attacks run only against virtual machines I own, inside my own lab network. The passwords used in
this lab are throwaway test values, and none appear in this repository.

## License

[MIT](LICENSE)
