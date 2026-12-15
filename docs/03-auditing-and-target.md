# Step 3 – Prepare the endpoint: auditing, a target account, and RDP

Before simulating an attack, the Windows endpoint has to (a) actually **log** the events we want to
detect and (b) expose something to attack. This step was done in an elevated PowerShell on
`WIN10-LAB` (`192.168.92.139`).

> All credentials here are deliberately weak, disposable **lab-only** values on an isolated VM. They
> exist to be brute-forced in the next step — they are not real secrets.

## 3.1 Confirm logon auditing is on

Windows only writes logon events (4624/4625) if the **Logon** audit subcategory is enabled for both
success and failure. Checked with:

```powershell
auditpol /get /subcategory:"Logon"
```

```
System audit policy
Category/Subcategory          Setting
Logon/Logoff
  Logon                       Success and Failure
```

`Success and Failure` is exactly what we need — failed sign-ins now generate **Event ID 4625**, which
is the signal the brute-force detection relies on. If it had shown `No Auditing`, it would be enabled
with:

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

## 3.2 Create a target account

A standard user to act as the victim of the brute-force:

```powershell
net user Testuser "Password123" /add
# The command completed successfully.
```

| Field | Value |
|---|---|
| Username | `Testuser` |
| Password | `Password123` (intentionally weak, lab-only) |

The real password is placed inside the attack wordlist later, so the brute-force eventually
"succeeds" and we can also observe the successful logon (4624) that follows the failures.

## 3.3 Confirm RDP is listening

The attack targets RDP, so port **3389** must be open and listening:

```powershell
Get-NetTCPConnection -LocalPort 3389 -State Listen
```

```
LocalAddress   LocalPort   State    ...
::             3389        Listen
0.0.0.0        3389        Listen
```

RDP is listening on all interfaces. (If it is not, enable it with
`Set-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0`
and allow it through the firewall with `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`.)

## 3.4 Endpoint facts for the attack

| Field | Value |
|---|---|
| Target host (`WIN10-LAB`) | `192.168.92.139` |
| Target service | RDP, `3389/tcp` |
| Target account | `Testuser` |
| Wazuh manager | `192.168.92.137` |

## 3.5 Next

Run an RDP brute-force from Kali against `Testuser@192.168.92.139`, then confirm the resulting **4625**
failures (and the final **4624** success) appear in Wazuh and raise an alert (Step 4).
