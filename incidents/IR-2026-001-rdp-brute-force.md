# IR-2026-001 – RDP brute-force against WIN10-LAB (successful)

Structured on the NIST SP 800-61 incident response lifecycle.

## 1. Summary

| Field | Value |
|---|---|
| Incident ID | IR-2026-001 |
| Date detected | 2026-12-15 (UTC) |
| Detected by | Wazuh rule **60204** – *Multiple Windows Logon Failures* (level 10) |
| Severity | **High** (brute-force succeeded; account compromised) |
| Classification | True positive |
| Affected hosts | `WIN10-LAB` (192.168.92.139) |
| Affected accounts | `Testuser` (standard, non-admin) |
| MITRE ATT&CK | T1046, **T1110**, T1078 |
| Status | Closed (lab exercise) |

**One-paragraph summary:** From the Kali attack host (`192.168.92.128`), after confirming RDP was
exposed with an Nmap scan, an automated password-guessing attack (NetExec, RDP module) was run against
the `Testuser` account on `WIN10-LAB`. The repeated failures produced a burst of Windows **4625** events
that Wazuh flagged individually (rule `60122`, level 5) and then correlated into a brute-force alert
(rule **`60204`, level 10**). The attack **succeeded** — the weak password `Password123` was guessed —
and Wazuh also recorded the resulting **successful logon**. In production this would be a confirmed
account compromise.

## 2. Detection

| Signal | Wazuh rule | Level |
|---|---|---|
| Each failed sign-in | `60122` – Logon Failure, unknown user or bad password | 5 |
| The burst correlated as an attack | **`60204` – Multiple Windows Logon Failures** | **10** |
| The attacker's successful sign-in | *Windows Workstation Logon Success* | 6 |

- **Failed-logon (4625) events detected:** 26 across the session's runs; the final NetExec RDP run was
  3 failures (`wrong1`/`wrong2`/`wrong3`) followed by 1 success (`Password123`).
- The jump from `60122` (level 5) to `60204` (level 10) is the core result: Wazuh distinguishes a single
  mistyped password from a deliberate brute-force.
- Screenshots: `screenshots/` — NetExec run, Wazuh events list showing 60122 + 60204, the 4625 event.

## 3. Triage

- **Real or false positive?** Real — a deliberate brute-force from the lab attack host. The pattern
  (many 4625 from one source in a short window, then a success) is a textbook brute-force leading to
  compromise.
- **Targeted account:** `Testuser` — a **standard** account, no admin rights, so the compromise grants
  limited privilege. (Impact would be far higher against an admin account.)
- **Attempts / window:** multiple failed attempts in under a minute from a single source.
- **Source:** `192.168.92.128` — the Kali attack host (internal lab address).
- **Successful logon after the failures?** **Yes** — `Password123` was guessed and a successful logon
  was recorded. The account must be treated as compromised.
- **Severity decision:** **High** — a brute-force that succeeded is an actual breach, even though the
  account is non-privileged.

## 4. Analysis

### Timeline (2026-12-15, UTC)

| Time | Host | Event | Source |
|---|---|---|---|
| ~05:34 | Kali | Nmap scan confirms `3389/tcp open` on the target | Kali |
| 06:19 – 06:33 | WIN10-LAB | Repeated bursts of **4625** failed logons for `Testuser`, Logon Type 3, from `192.168.92.128` | Windows Security log |
| 06:33:06 | wazuh-server | After 8 failures, rule **`60204` – Multiple Windows Logon Failures** (level 10) raised | Wazuh manager |
| 06:49:24.432 – .451 | WIN10-LAB | Four more **4625** failures in the same second (automated guessing) | Windows Security log |
| **06:49:24.465** | WIN10-LAB | **Successful Remote Logon** for `Testuser` from the same source `192.168.92.128` — `Password123` guessed | Windows Security log |

The successful logon arriving from the **same source IP** as the failures, immediately after them, is
what turns this from "attempted" into a **confirmed compromise**.

### How we determined this was an attack (not a mistyped password)

| Indicator | Evidence |
|---|---|
| Too fast for a human | 4 failures within the **same second** (06:49:24.432 → .451) — automated tooling |
| Remote, not local | `Logon Type 3` (network) from `192.168.92.128`, not the console user |
| Same account, repeated | all attempts targeted `Testuser` |
| Failure → success pattern | a run of 4625 failures immediately followed by a 4624/remote-logon success |
| Confirmed by the SIEM | Wazuh escalated the cluster to rule `60204` (level 10), vs a lone failure which is only `60122` (level 5) |

### Indicators of Compromise (IOCs)

| Type | Value | Context |
|---|---|---|
| IP address | `192.168.92.128` | Source of the brute-force (Kali attack host) |
| Account | `Testuser` | Targeted and compromised account |
| Logon type | 3 (network) | From the 4625 event data |
| Compromised credential | `Testuser` / `Password123` | Weak password guessed by the attack |

### Threat intelligence enrichment

The source IP is a private, RFC 1918 lab address, so public reputation services have no record of it.
That is recorded as **"N/A: private address"** rather than skipped. In a real incident the public source
IP would be looked up in AbuseIPDB and the result recorded with a screenshot.

| IOC | Source | Result | Screenshot |
|---|---|---|---|
| `192.168.92.128` | AbuseIPDB | N/A: private address | — |

### Queries used

```text
agent.name: Windows10 and rule.id: (60122 or 60204)
```

### MITRE ATT&CK mapping

| Tactic | Technique | Evidence |
|---|---|---|
| Discovery | [T1046 – Network Service Discovery](https://attack.mitre.org/techniques/T1046/) | Nmap scan of port 3389 before the attack |
| Credential Access | [T1110 – Brute Force](https://attack.mitre.org/techniques/T1110/) | Repeated 4625 failed logons for one account from one source → rule 60204 |
| Initial Access / Persistence | [T1078 – Valid Accounts](https://attack.mitre.org/techniques/T1078/) | Successful logon after the guessed password |

## 5. Containment

In production: block the source IP `192.168.92.128` at the firewall and immediately disable/lock the
`Testuser` account. In the lab: stop the NetExec process on Kali.

## 6. Eradication

Reset the `Testuser` password to a strong value; restrict RDP (allow-list of source IPs, require it only
over VPN, keep NLA on); add an **account-lockout policy** so repeated failures lock the account and raise
Event 4740.

## 7. Recovery

Confirm no further unauthorized logons remain, review what the account accessed after compromise, then
return the endpoint to its baseline (revert to a clean VM snapshot) and verify normal operation.

## 8. Lessons learned

- **Worked:** once `Logon` auditing (Success + Failure) was enabled, the agent's Security-channel
  collection plus Wazuh's built-in correlation surfaced the brute-force quickly, and cleanly separated a
  single failure (`60122`) from an attack (`60204`).
- **Gap found:** there was **no account-lockout policy**, so the attack could run unthrottled until the
  password was guessed. Adding a lockout policy (and alerting on Event 4740) is the main hardening
  action.
- **Detection note:** a plain Hydra RDP run did not reliably generate 4625; NetExec's RDP module (NLA)
  did. Tooling choice affects whether the telemetry you rely on is actually produced.
