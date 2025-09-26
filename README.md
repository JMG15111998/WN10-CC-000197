# WN10-CC-000197
# Windows 10 Vulnerability Management Lab: WN10-CC-000197

## Overview

This lab report documents the complete lifecycle of identifying, replicating, and remediating the Windows 10 STIG vulnerability **WN10-CC-000197 – Microsoft consumer experiences must be turned off**. It includes the Azure VM provisioning, vulnerability simulation, Tenable authenticated scanning, PowerShell remediation, and final verification.

---

## Table of Contents

1. [Lab Setup](#lab-setup)
2. [Vulnerability Simulation](#vulnerability-simulation)
3. [Tenable Scan Configuration](#tenable-scan-configuration)
4. [Vulnerability Discovery](#vulnerability-discovery)
5. [Remediation](#remediation)
6. [Post-Remediation Verification](#post-remediation-verification)
7. [Security Rationale](#security-rationale)
8. [Screenshots](#screenshots)
9. [Cleanup Recommendations](#cleanup-recommendations)

---

## Lab Setup

### Azure VM Provisioning

- **OS**: Windows 10 (latest supported image)
- **Resource Group**: Place all assets under a dedicated resource group for easier cleanup.
- **VM Size**: At least `Standard B2s` for responsiveness.
- **Admin Credentials**: Use strong, unique credentials (avoid `labuser/Cyberlab123!`).
- **NSG Configuration**:
  - Allow RDP (TCP/3389)
  - Allow Tenable scanner IP (custom rule)
  - Deny all unnecessary inbound ports

### VM Configuration

#### Disable Windows Firewall (for scanning purposes only)
```shell
wf.msc
```

#### Enable Remote Access for Local Account Scanning

```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
-Name "LocalAccountTokenFilterPolicy" -Value 1 -Type DWord -Force
```

---

## Vulnerability Simulation

### Vulnerability: WN10-CC-000197

**Microsoft consumer experiences must be turned off**

#### Vulnerable Configuration (Simulated)

By default or in a misconfigured environment, Windows may enable cloud-based consumer experiences like OneDrive sync and app promotions.

#### PowerShell Code to Ensure the Vulnerability Exists:

To simulate this vulnerability, ensure the registry key is missing or set incorrectly:

```powershell
Remove-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\OneDrive" `
-Name "DisableFileSyncNGSC" -ErrorAction SilentlyContinue
```

---

## Tenable Scan Configuration

### Template: Advanced Network Scan

#### Basic Settings

- Enable: Remote Registry, Admin Shares, Server Service

#### Discovery

- Ping remote host
- Fast network discovery
- TCP full port range

#### Assessment

- Credentialed scan using admin credentials
- Thorough tests enabled

#### Compliance

- Select compliance audit: **DISA STIG – Microsoft Windows 10**

---

## Vulnerability Discovery

After running the scan:

- Locate the plugin for **WN10-CC-000197**
- Confirm that Tenable reports: `Microsoft consumer experiences are enabled`

📸 *Screenshot Placeholder: `1_discovery_tenable_scan_result.png`*

---

## Remediation

### PowerShell Remediation Command

```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\OneDrive" `
-Name "DisableFileSyncNGSC" -Value 1
```

- No restart required.
- Policy change takes effect immediately on modern Windows versions.

📸 *Screenshot Placeholder: `2_remediation_registry_edit.png`*

---

## Post-Remediation Verification

1. **Rerun the Tenable scan**
2. Confirm the vulnerability is no longer reported
3. Optionally inspect registry key manually:

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\OneDrive" `
-Name "DisableFileSyncNGSC"
```

📸 *Screenshot Placeholder: `3_verification_scan_result.png`*

---

## Security Rationale

Allowing consumer experiences increases the risk of:

- Data leakage via cloud sync
- App store bloatware or telemetry collection
- Uncontrolled software in enterprise environments

Disabling these features is in line with STIG and HIPAA compliance recommendations for hardened baselines.

---

## Screenshots

| Step                 | Screenshot Placeholder                |
| -------------------- | ------------------------------------- |
| Vulnerability Scan   | `1_discovery_tenable_scan_result.png` |
| Registry Fix Applied | `2_remediation_registry_edit.png`     |
| Rescan After Fix     | `3_verification_scan_result.png`      |

---

## Cleanup Recommendations

- Delete the resource group in Azure to remove the VM, NSG, and disk.
- Review role assignments and access logs to ensure lab credentials are not reused.
- Reset scanning credentials.

---

## Notes

- **Vulnerability ID**: WN10-CC-000197
- **Category**: STIG – Consumer Experience Hardening
- **Remediation Time**: <1 minute
- **Risk if Unpatched**: Privacy exposure, user distraction, cloud policy violations

---
