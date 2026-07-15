# Home AD + SOC Lab

A self-hosted Active Directory + Security Operations Center (SOC) lab built entirely on a single laptop using VirtualBox. The lab stands up a Windows domain, forwards Windows Security and Sysmon logs to a centralized Splunk instance, and includes simulated attacks with corresponding detection dashboards.

## Overview

This project was built to gain hands-on experience with the full loop of enterprise IT/security operations: standing up a Windows domain (AD DS, DNS, DHCP), configuring endpoint logging (Sysmon), centralizing logs with Splunk, simulating common attacker behaviors, and building detections for them. It's a practical demonstration of systems administration, log pipeline engineering, and blue-team fundamentals — all self-hosted on modest hardware (16GB RAM laptop).

## Architecture

![Network architecture diagram](docs/architecture.png)

**Host:** HP EliteBook G8, i5-1135G7, 16GB RAM
**Hypervisor:** VirtualBox 7.2.12 + Extension Pack

| VM | Role | OS | IP | Notes |
|---|---|---|---|---|
| DC01 | Domain Controller | Windows Server 2022 Standard | 192.168.26.10 (static) | AD DS domain `lab.local`, DNS, DHCP scope 192.168.26.100–200 |
| CLIENT01 | Domain-joined client | Windows 11 | 192.168.26.101 (static) | Sysmon + Splunk Universal Forwarder, RDP enabled |
| SPLUNK1 | Log server | Ubuntu Server 26.04 | 192.168.26.20 (static, + NAT for internet) | Splunk Enterprise, web UI on :8000 |

## What Was Built

- **Active Directory domain** (`lab.local`) with DNS and DHCP running on DC01
- **Domain-joined Windows 11 client** with Sysmon (SwiftOnSecurity config) for detailed process/network telemetry
- **Centralized logging pipeline**: Splunk Universal Forwarder on CLIENT01 shipping Security and Sysmon event logs to Splunk Enterprise on SPLUNK1, over port 9997
- **Simulated attacks** across four categories: brute-force logon attempts, PowerShell execution, RDP access, and account creation/privilege escalation
- **A four-panel Splunk dashboard** ("SOC Detection Dashboard") built to detect each of the simulated attack categories from the raw log data

## Log Pipeline

- CLIENT01 forwards `Microsoft-Windows-Sysmon/Operational` and `Security` event logs to `192.168.26.20:9997`, both landing in `index=main`
- SPLUNK1 receives on port 9997 and indexes into `main`
- Verified end-to-end with 224+ Security events and 116+ Sysmon events (EventCode=1, full `CommandLine` field captured) at last check

## Attack Simulation

| Category | Method | Detected via |
|---|---|---|
| Failed logons (brute force) | 6x wrong password attempts at login screen | EventCode=4625 |
| PowerShell execution | `Get-Process`, `Get-LocalUser`, `whoami /all`, `Invoke-WebRequest` | Sysmon EventCode=1 |
| RDP access | RDP from host (192.168.26.1) to CLIENT01 as `labuser` | EventCode=4624/4625, Logon_Type=10 |
| Account creation + privilege escalation | Created `backdoor_acct`, added to local Administrators | EventCode=4720 + 4732 |

## Dashboard

**SOC Detection Dashboard** (Splunk Classic Dashboard) — four panels, each mapped to one attack category:

**1. Failed Logon Attempts (Brute Force Indicator)** — Column Chart
```spl
index=main host=CLIENT01 sourcetype="WinEventLog:Security" EventCode=4625
| timechart span=1m count
```

**2. PowerShell Execution Events** — Statistics Table
```spl
index=main host=CLIENT01 sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 CommandLine="*powershell*" NOT CommandLine="*SplunkUniversalForwarder*"
| table _time, User, CommandLine
| sort -_time
```

**3. RDP Logon Activity** — Statistics Table
```spl
index=main host=CLIENT01 sourcetype="WinEventLog:Security" (EventCode=4624 OR EventCode=4625) Logon_Type=10
| table _time, EventCode, Account_Name, Source_Network_Address
| sort -_time
```

**4. Account Creation & Privilege Escalation** — Statistics Table
```spl
index=main host=CLIENT01 sourcetype="WinEventLog:Security" (EventCode=4720 OR EventCode=4732)
| table _time, EventCode, Account_Name, Group_Name
| sort -_time
```

![SOC Detection Dashboard — all four panels](docs/screenshots/soc-dashboard-full.png)

See [`dashboards/soc_detection_dashboard.xml`](dashboards/soc_detection_dashboard.xml) for the dashboard definition (reconstructed Simple XML matching the panels and queries above), and [`docs/screenshots/`](docs/screenshots/) for additional captures, including the config file contents pulled directly from CLIENT01 and SPLUNK1.

## Challenges & Troubleshooting

The setup wasn't a straight line — most of what was learned came from diagnosing failures:

- **Missing shared library on Splunk startup**: `libmongoc-1.0.so.0` was missing from the environment, which prevented Splunk from starting cleanly. Resolved by adding `LD_LIBRARY_PATH=/opt/splunk/lib` to `splunk-launch.conf` so Splunk could locate the library at boot.
- **`sudo -E` doesn't preserve environment variables on this system**: Running Splunk via `sudo -E` silently dropped needed env vars. The fix was to always start Splunk as the `splunk` user directly rather than elevating as root:
  ```bash
  sudo su - splunk -s /bin/bash -c "/opt/splunk/bin/splunk start"
  ```
  Running Splunk as root creates root-owned files that break permissions for the `splunk` service account on subsequent starts.
- **LVM hadn't claimed the full disk**: The Ubuntu root filesystem showed only 12GB usable out of a 23GB virtual disk, because LVM never extended the logical volume to the full physical volume. Fixed with:
  ```bash
  sudo lvextend -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv
  sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
  ```
- **Sysmon went missing after a VM rebuild**: Discovered post-rebuild that Sysmon wasn't running; reinstalled with the SwiftOnSecurity config and confirmed the `Sysmon64` service was active.
- **Splunk Universal Forwarder must run inside the VM, not the host**: An early attempt to forward from the host machine directly didn't work — the forwarder has to live on the endpoint being monitored (CLIENT01), not on the hypervisor host.
- **RDP needed a reboot to actually listen**: Setting `fDenyTSConnections=0` and enabling the firewall rules wasn't enough on its own — port 3389 didn't start listening until after a reboot.
- **Splunk's "All time (real-time)" search doesn't show historical data**: Only streams new events going forward. Using plain "All time" was needed to see events that had already been indexed.

## Skills Demonstrated

- Windows Server administration: Active Directory Domain Services, DNS, DHCP
- Windows domain join and endpoint configuration
- Endpoint telemetry with Sysmon (SwiftOnSecurity configuration)
- Log forwarding and centralization with Splunk Universal Forwarder / Splunk Enterprise
- Linux systems administration (Ubuntu Server): service accounts, environment/permissions troubleshooting, LVM disk management
- Splunk Search Processing Language (SPL) and dashboard construction
- Attack simulation and detection engineering (brute force, RDP abuse, PowerShell execution, privilege escalation)
- Network segmentation with host-only virtual networking
- Structured technical documentation

## Repository Structure

```
home-ad-soc-lab/
├── README.md
├── docs/
│   ├── architecture.png          # network diagram
│   └── screenshots/               # dashboard, terminal outputs
├── configs/
│   ├── inputs.conf
│   └── splunk-launch.conf
└── dashboards/
    └── soc_detection_dashboard.xml
```

---

*Lab built for hands-on learning; not exposed to the internet, all traffic confined to a host-only virtual network.*
