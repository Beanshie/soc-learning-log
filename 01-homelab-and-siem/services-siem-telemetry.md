# SOC Home Lab — Services, SIEM & Telemetry Deployment

**Project Status:** Phase 2 (Wazuh SIEM/XDR, Active Directory, Sysmon & Endpoint Telemetry) — **COMPLETED & VERIFIED** (All 3 endpoint agents active and shipping telemetry).  
**Next Phase:** Attack simulation (MITRE ATT&CK scenarios), custom detection rules, and alert triage workflows.

---

## 1. Service & Telemetry Architecture Overview

Building on the Layer 3 routed network from Phase 1, Phase 2 deploys the core defensive monitoring stack (`Wazuh SIEM`), enterprise identity infrastructure (`Active Directory` + `DNS`), deep Windows endpoint visibility (`Sysmon`), and a Linux web application target (`Nginx` + `auditd`).

| Node | IP Address | OS | Deployed Services & Agents | Telemetry Shipped to SIEM |
| :--- | :--- | :--- | :--- | :--- |
| **rocky-hyper** | `10.10.20.10` | Rocky Linux 9 | `wazuh-manager` (`v4.9.2-1`), `wazuh-indexer`, `wazuh-dashboard` | Central SIEM ingestion, indexing & alerting |
| **winser** | `10.10.10.20` | Windows Server | `AD DS` (`NTDS`), `DNS`, `Netlogon`, `Sysmon64`, `Wazuh Agent` | Security Event Log, AD/Kerberos auth, Sysmon (`eventchannel`) |
| **win11** | `10.10.20.20` | Windows 11 | Domain-joined (`SOCLAB`), `Sysmon64`, `Wazuh Agent` | Security Event Log, PowerShell/Process creation, Sysmon (`eventchannel`) |
| **rocky-pve** | `10.10.10.10` | Rocky Linux 9 | `nginx` (HTTP), `auditd`, `Wazuh Agent` | `/var/log/nginx/access.log`, `/var/log/nginx/error.log`, `auditd`, `auth` logs |

---

## 2. Central SIEM Stack (`rocky-hyper` — `10.10.20.10`)

The all-in-one Wazuh SIEM stack (`v4.9.2-1`) runs on `rocky-hyper` and receives encrypted agent telemetry across both `10.10.10.0/24` and `10.10.20.0/24` subnets.

### Firewall & Listening Ports (`firewalld`)

| Port / Protocol | Service | Purpose |
| :--- | :--- | :--- |
| `443/tcp` | `wazuh-dashboard` | Web UI access (`https://10.10.20.10`) |
| `1514/tcp` | `wazuh-remoted` | Encrypted agent event ingestion |
| `1515/tcp` | `wazuh-authd` | Automatic agent enrollment & key exchange |
| `55000/tcp` | `wazuh-apid` | Wazuh Server REST API |

### Verification Command

```bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
/var/ossec/bin/agent_control -l
```

Expected agent inventory:
* `ID: 000` — `rocky-hyper` (`server`, `127.0.0.1`) — `Active/Local`
* `ID: 001` — `rocky` (`10.10.10.10`) — `Active`
* `ID: 002` — `winser` (`10.10.10.20`) — `Active`
* `ID: 003` — `win11` (`10.10.20.20`) — `Active`

---

## 3. Active Directory & DNS Infrastructure (`winser` & `win11`)

### Domain Controller Configuration (`winser` — `10.10.10.20`)

1. **Forest Promotion & DNS Forwarder:**
   * Promoted to primary Domain Controller for forest **`soclab.local`** (NetBIOS: **`SOCLAB`**).
   * Configured upstream DNS forwarder (`1.1.1.1`) so domain-joined clients using `10.10.10.20` as their sole DNS server can resolve external domains:
```powershell
Add-DnsServerForwarder -IPAddress 1.1.1.1 -PassThru
```

2. **Organizational Units & Standard User Provisioning:**
   * Created a dedicated OU (`OU=LabUsers,DC=soclab,DC=local`) and a standard non-privileged domain user (`j.kowalski`) to simulate realistic workstation activity without operating as `Domain Admin`:
```powershell
New-ADOrganizationalUnit -Name "LabUsers" -Path "DC=soclab,DC=local"

New-ADUser `
  -Name "Jan Kowalski" `
  -SamAccountName "j.kowalski" `
  -UserPrincipalName "j.kowalski@soclab.local" `
  -Path "OU=LabUsers,DC=soclab,DC=local" `
  -AccountPassword (ConvertTo-SecureString "<LAB_USER_PASSWORD>" -AsPlainText -Force) `
  -Enabled $true
```

### Workstation Domain Join (`win11` — `10.10.20.20`)

1. **DNS Pinning & MTU Alignment:**
   * Pinned `10.10.10.20` as the sole DNS server to ensure `_ldap._tcp.dc._msdcs.soclab.local` SRV record resolution.
   * Lowered interface MTU to `1280` to prevent Kerberos/LDAP packet fragmentation over the `tun0` (`MTU 1300`) Site-to-Site tunnel:
```powershell
$ifIndex = (Get-NetIPConfiguration | Where-Object {$_.IPv4Address.IPAddress -eq "10.10.20.20"}).InterfaceIndex
$ifAlias = (Get-NetIPConfiguration | Where-Object {$_.IPv4Address.IPAddress -eq "10.10.20.20"}).InterfaceAlias

Set-DnsClientServerAddress -InterfaceIndex $ifIndex -ServerAddresses ("10.10.10.20")
netsh interface ipv4 set subinterface "$ifAlias" mtu=1280 store=persistent
Clear-DnsClientCache
```

2. **Domain Join & Secure Channel Verification:**
   ```powershell
   Add-Computer -DomainName "soclab.local" -Credential "SOCLAB\Administrator" -Restart
   # Post-reboot verification:
   nltest /sc_verify:soclab.local
   ```

---

## 4. Windows Endpoint Telemetry: Sysmon + Wazuh Agent (`winser` & `win11`)

Both Windows nodes run **Sysmon (`Sysmon64.exe`)** configured with the community-standard **SwiftOnSecurity** modular rule set to capture process creation (`Event ID 1`), network connections (`Event ID 3`), registry modifications (`Event ID 12/13`), and DNS queries (`Event ID 22`).

### Deployment Procedure (PowerShell as Administrator)

```powershell
# 1. Install Sysmon with SwiftOnSecurity configuration
New-Item -ItemType Directory -Force -Path C:\Tools\Sysmon | Out-Null
Invoke-WebRequest -Uri "[https://download.sysinternals.com/files/Sysmon.zip](https://download.sysinternals.com/files/Sysmon.zip)" -OutFile "C:\Tools\Sysmon\Sysmon.zip"
Expand-Archive -Path "C:\Tools\Sysmon\Sysmon.zip" -DestinationPath "C:\Tools\Sysmon" -Force
Invoke-WebRequest -Uri "[https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml](https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml)" -OutFile "C:\Tools\Sysmon\sysmonconfig.xml"
C:\Tools\Sysmon\Sysmon64.exe -accepteula -i C:\Tools\Sysmon\sysmonconfig.xml

# 2. Install Wazuh Agent (v4.9.2-1) synchronously
Invoke-WebRequest -Uri "[https://packages.wazuh.com/4.x/windows/wazuh-agent-4.9.2-1.msi](https://packages.wazuh.com/4.x/windows/wazuh-agent-4.9.2-1.msi)" -OutFile "$env:TEMP\wazuh-agent.msi"
Start-Process msiexec.exe -ArgumentList '/i', "$env:TEMP\wazuh-agent.msi", '/qn', 'WAZUH_MANAGER="10.10.20.10"', 'WAZUH_AGENT_NAME="<NODE_HOSTNAME>"' -Wait

# 3. Forward Sysmon Operational event channel to Wazuh
$confPath = "C:\Program Files (x86)\ossec-agent\ossec.conf"
$sysmonBlock = "`n  <localfile>`n    <location>Microsoft-Windows-Sysmon/Operational</location>`n    <log_format>eventchannel</log_format>`n  </localfile>`n</ossec_config>"
(Get-Content $confPath -Raw) -replace '</ossec_config>', $sysmonBlock | Set-Content $confPath

Restart-Service WazuhSvc
Get-Service WazuhSvc, Sysmon64
```

---

## 5. Linux Target & Web Telemetry (`rocky-pve` — `10.10.10.10`)

`rocky-pve` serves as an internal application server and attack target running `nginx` and `auditd`, shipping web access/error logs and system audit events to Wazuh.

### Deployment & Log Ingestion Configuration

```bash
# 1. Install and enable Nginx + Auditd
dnf install -y nginx audit
systemctl enable --now nginx auditd
firewall-cmd --permanent --add-service=http
firewall-cmd --reload

# 2. Add Wazuh repository and install matching agent version
rpm --import [https://packages.wazuh.com/key/GPG-KEY-WAZUH](https://packages.wazuh.com/key/GPG-KEY-WAZUH)
cat << 'EOF' > /etc/yum.repos.d/wazuh.repo
[wazuh]
gpgcheck=1
gpgkey=[https://packages.wazuh.com/key/GPG-KEY-WAZUH](https://packages.wazuh.com/key/GPG-KEY-WAZUH)
enabled=1
name=EL-$releasever - Wazuh
baseurl=[https://packages.wazuh.com/4.x/yum/](https://packages.wazuh.com/4.x/yum/)
protect=1
EOF

WAZUH_MANAGER="10.10.20.10" dnf install -y wazuh-agent-4.9.2-1
systemctl daemon-reload
systemctl enable --now wazuh-agent
```

### Added `<localfile>` Blocks in `/var/ossec/etc/ossec.conf`

```xml
  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/nginx/access.log</location>
  </localfile>
  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/nginx/error.log</location>
  </localfile>
```

Configuration syntax validated via `/var/ossec/bin/wazuh-agentd -t` before restarting `wazuh-agent`.

---

## 6. Deployment Troubleshooting & Lessons Learned

* **AD Domain Join Failure Over Layer 3 Tunnel (`tun0`):** `Resolve-DnsName` succeeded when querying `10.10.10.20` explicitly, but `Add-Computer` failed with *"The specified domain either does not exist or could not be contacted"*. Root causes were a secondary public DNS resolver (`1.1.1.1`) intercepting `_ldap._tcp` SRV queries and default `1500` MTU packets fragmenting across the `MTU 1300` `tun0` interface. Fixed by setting `10.10.10.20` as the sole DNS server and clamping `win11` interface MTU to `1280`.
* **Asynchronous `msiexec` Execution in PowerShell:** Invoking `msiexec.exe /i ... /q` directly in PowerShell returns immediately while installation continues in the background, causing subsequent `ossec.conf` edits to fail with `PathNotFound`. Resolved by wrapping the installer in `Start-Process msiexec.exe ... -Wait`.
* **Active Directory Password Complexity Policy:** Attempting to create a test user with a simple password (`New-ADUser`) created the disabled user object in AD before throwing `ADPasswordComplexityException`. Resolved by resetting the password with a compliant complex passphrase (`Set-ADAccountPassword ... -Reset`) and enabling the account (`Enable-ADAccount`).
* **XML Validation in `ossec.conf`:** Appending `<localfile>` blocks via stream editors (`sed`) can leave duplicate `</ossec_config>` closing tags, causing `wazuh-execd` to fail with `Error reading XML file 'etc/ossec.conf': (line 0)`. Always validate changes with `/var/ossec/bin/wazuh-agentd -t` prior to restarting the service.