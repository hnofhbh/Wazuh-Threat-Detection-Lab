# Step 2 – Enroll the Windows endpoint (Wazuh agent)

The Windows 10 Pro VM (`WIN10-LAB`, local account `analyst`) is the monitored endpoint. It runs the
Wazuh agent, which forwards Windows Security/Sysmon events to the manager at `192.168.92.137`.

## 2.1 Network check first

Before installing anything, I confirmed the endpoint could reach the manager. The first attempt failed
and the reply came from the **wrong host** (`192.168.92.139`, "Destination host unreachable"), which
showed the endpoint had no route to the manager yet — the VM's network adapter had been left
disconnected after the clean install. After reconnecting the NAT adapter, the ping was clean:

```powershell
ping 192.168.92.137
# Reply from 192.168.92.137: bytes=32 time=1ms TTL=127
# Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Lesson:** when a ping is answered by a *different* IP than the one you asked for, you are not talking
to the target at all — fix the route/adapter before blaming the service.

## 2.2 Install the agent (elevated PowerShell)

Downloaded the official MSI and installed it unattended, passing the manager IP, group and a readable
agent name so it is easy to find in the dashboard:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi `
  -OutFile $env:tmp\wazuh-agent
msiexec.exe /i $env:tmp\wazuh-agent /q `
  WAZUH_MANAGER='192.168.92.137' `
  WAZUH_AGENT_GROUP='default' `
  WAZUH_AGENT_NAME='Windows10'

NET START WazuhSvc
```

| Parameter | Value | Why |
|---|---|---|
| `WAZUH_MANAGER` | `192.168.92.137` | Where the agent reports (enrollment 1515/TCP, events 1514/TCP) |
| `WAZUH_AGENT_NAME` | `Windows10` | Friendly name shown on the manager |
| `WAZUH_AGENT_GROUP` | `default` | Group whose config the agent pulls |

## 2.3 Verify on the endpoint

```powershell
Get-Service wazuhSvc
# Status  Name       DisplayName
# Running wazuhSvc   Wazuh
```

The Windows **Services** console also shows `Wazuh – Wazuh Windows Agent – Running – Automatic`, so the
agent starts on boot.

## 2.4 Verify on the manager (the part that matters)

An agent service "Running" on the endpoint only proves the process started — not that it enrolled and
connected. I confirmed the connection from the manager side:

```bash
sudo /var/ossec/bin/agent_control -l
```

```
Wazuh agent_control. List of available agents:
   ID: 000, Name: wazuh-server (server), IP: 127.0.0.1, Active/Local
   ID: 001, Name: Windows10,            IP: any,       Active
```

`ID: 001, Windows10 … Active` confirms the endpoint registered and is sending keep-alives. The lab now
has a monitored Windows host reporting to Wazuh.

## 2.5 Understanding and editing the agent configuration (`ossec.conf`)

The agent's config lives at `C:\Program Files (x86)\ossec-agent\ossec.conf`. It defines **which logs the
agent collects and forwards** — it does **not** hold detection rules (those live on the manager; see
below). The important block for this lab collects the Windows **Security** log:

```xml
<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
  <query>Event/System[EventID != 5145 and EventID != 5156 and EventID != 5447 and
    EventID != 4656 and EventID != 4658 and EventID != 4663 and EventID != 4660 and
    EventID != 4670 and EventID != 4690 and EventID != 4703 and EventID != 4907 and
    EventID != 5152 and EventID != 5157]</query>
</localfile>
```

| Element | Meaning |
|---|---|
| `<localfile>` | One log source the agent monitors |
| `<location>Security</location>` | **What** to read — the Windows **Security** channel (holds logon events 4624/4625, lockout 4740) |
| `<log_format>eventchannel</log_format>` | **How** to read it — via the Windows Event Channel API (the native, structured way) |
| `<query>…</query>` | A filter: collect everything **except** the listed `EventID != …` values (noisy file/handle/firewall events), to keep the manager from drowning in noise |

The events this lab relies on — **4625, 4624, 4740, 4720, 4732, 1102** — are **not** in the exclusion
list, so they are collected. The default config is left unchanged for the lab.

### How to change and apply the config

1. Open `ossec.conf` in Notepad **as Administrator** (the file is in a protected folder; a normal
   Notepad cannot save it).
2. Edit and **save** (`Ctrl+S`).
   - To exclude another event, add `and EventID != <id>` inside the `[...]`.
   - To collect only specific events instead, use `EventID=<id> or EventID=<id>`.
3. Apply the change by restarting the agent in an elevated PowerShell:
   ```powershell
   Restart-Service WazuhSvc
   Get-Service  WazuhSvc   # expect: Running
   ```

### Rules vs. collection — a key distinction

| | Where | Purpose |
|---|---|---|
| **Collection** (this file) | agent `ossec.conf` | decides which logs are sent to the manager |
| **Detection rules** | manager `/var/ossec/etc/rules/local_rules.xml` | decides which of those logs raise alerts, their level, and MITRE mapping |

So a custom detection rule is written on the **server**, not on the endpoint. The agent only feeds it
the raw events.

## 2.6 Next

- Enable Windows logon auditing and PowerShell logging so the events we want to detect are actually
  generated (Step 3).
- Confirm those events arrive in the dashboard, then run the attack simulations (Step 4).
