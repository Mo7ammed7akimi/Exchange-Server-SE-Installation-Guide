# Exchange Server Subscription Edition (SE) CU1 Installation Guide

A step-by-step guide for a **new installation of the Mailbox role** on Windows Server.

> Last reviewed: December 2026 (Exchange SE CU1, KB5086984). Always check Microsoft's documentation for newer updates, and test in a lab before production.

## Contents

1. [Lab values](#1-lab-values)
2. [Requirements](#2-requirements)
3. [Prepare the server](#3-prepare-the-server)
4. [Install prerequisites](#4-install-prerequisites)
5. [Prepare Active Directory](#5-prepare-active-directory)
6. [Install Exchange SE](#6-install-exchange-se)
7. [Post-installation](#7-post-installation)
8. [Verify](#8-verify)
9. [Troubleshooting](#9-troubleshooting)
10. [References](#10-references)

---

## 1. Lab values

Replace these example values with your own.

| Item | Example |
|---|---|
| AD domain | `contoso.com` |
| Exchange server | `EXCH01` |
| Exchange organization name | `Contoso` |
| Client namespace | `mail.contoso.com` |
| Autodiscover namespace | `autodiscover.contoso.com` |
| Mounted Exchange ISO | `E:\` |

## 2. Requirements

### Software and directory

| Component | Requirement |
|---|---|
| Operating system | Windows Server 2025 or 2022 recommended (check the supportability matrix before using 2019) |
| Edition | Standard or Datacenter |
| Forest functional level | Windows Server 2012 R2 or higher |
| Server | Domain member. Installing on a domain controller is not recommended |
| Licensing | Exchange SE subscription entitlement and a **CU1 product key** |

### Hardware (production guidance)

| Resource | Requirement |
|---|---|
| Memory | 128 GB recommended minimum for the Mailbox role (labs can use less, but expect poor performance) |
| Page file | Fixed size, 25% of installed memory |
| Exchange install drive | At least 30 GB free, plus space for databases, logs and growth |
| File system | NTFS for system and binaries; NTFS or ReFS for database volumes |

### Permissions

The installing account needs to be a member of:

- **Schema Admins** (schema extension)
- **Enterprise Admins** (AD preparation)
- **Local Administrators** on the Exchange server

> If you already run Exchange, read Microsoft's upgrade and coexistence guidance first. This guide assumes a new organization.

## 3. Prepare the server

1. Set a static IP address and point DNS to your domain controllers.
2. Set the computer name. It cannot be changed after Exchange is installed.
3. Join the domain.
4. Install all Windows updates and reboot.
5. Set the **Remote Registry** service to Automatic.

Run in an elevated PowerShell:

```powershell
Rename-Computer -NewName "EXCH01" -Restart

# After the reboot
Add-Computer -DomainName "contoso.com" -Credential (Get-Credential) -Restart

# After the reboot
Set-Service -Name RemoteRegistry -StartupType Automatic
Start-Service -Name RemoteRegistry

powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c   # High performance
```

## 4. Install prerequisites

### 4.1 Software packages

| Package | Notes |
|---|---|
| .NET Framework 4.8 / 4.8.1 | Included in Windows Server 2022 and 2025 |
| [Visual C++ v14 Redistributable (x64)](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) | Required from SE CU1 |
| [IIS URL Rewrite Module 2.1](https://www.iis.net/downloads/microsoft/url-rewrite) | Install after IIS is present |

**UCMA 4.0 is no longer required** for SE CU1. Older guides that list it, or Visual C++ 2012/2013 as the runtime, apply to earlier builds.

### 4.2 Windows features

The simplest method is to let Exchange Setup install them: select the option in the wizard, or use `/InstallWindowsComponents` (step 6). Install the AD tools now:

```powershell
Install-WindowsFeature RSAT-ADDS
```

Install IIS so that URL Rewrite can be added:

```powershell
Install-WindowsFeature Web-Server, Web-Mgmt-Console
```

Then install the Visual C++ and URL Rewrite packages, and reboot:

```powershell
Restart-Computer
```

## 5. Prepare Active Directory

Download the Exchange SE CU1 ISO (`ExchangeServerSE-x64-cu1.iso`) from the [Microsoft Download Center](https://www.microsoft.com/en-us/download/details.aspx?id=108945).

Verify the file against the SHA256 hash published in KB5086984, then mount it:

```powershell
Get-FileHash "C:\Install\ExchangeServerSE-x64-cu1.iso" -Algorithm SHA256
Mount-DiskImage -ImagePath "C:\Install\ExchangeServerSE-x64-cu1.iso"
```

Run from an elevated prompt. Keep the `.\` in front of `Setup.exe`; without it, Setup can report success without doing anything.

```powershell
E:
.\Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOFF /PrepareSchema
.\Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOFF /PrepareAD /OrganizationName:"Contoso"
.\Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOFF /PrepareAllDomains
```

Use `DiagnosticDataON` if you want to send diagnostic data to Microsoft. Wait for AD replication to finish before continuing:

```powershell
repadmin /replsummary
```

## 6. Install Exchange SE

Choose **one** method.

### Option A: Unattended (PowerShell)

```powershell
E:
.\Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOFF /Mode:Install /Roles:Mailbox /InstallWindowsComponents
```

### Option B: Setup wizard

1. Run `Setup.exe` as Administrator.
2. Choose whether to check for updates.
3. Accept the license terms.
4. Choose the recommended or manual settings.
5. Select **Mailbox role** and **Automatically install Windows Server roles and features**.
6. Choose the installation path.
7. Configure malware scanning.
8. Resolve any readiness check errors, then select **Install**.

Reboot when Setup finishes:

```powershell
Restart-Computer
```

## 7. Post-installation

Run these in the **Exchange Management Shell**.

### 7.1 Install the latest Security Update

CU1 only includes security fixes up to October 2026. Install the latest SU **for CU1** (December 2026: KB5133456, build 15.02.2956.6, or newer), then reboot. Check the [build numbers page](https://learn.microsoft.com/exchange/new-features/build-numbers-and-release-dates#exchange-server-se).

### 7.2 Enter the product key

```powershell
Set-ExchangeServer -Identity EXCH01 -ProductKey "XXXXX-XXXXX-XXXXX-XXXXX-XXXXX"
Restart-Service MSExchangeIS
```

Old Exchange 2019 and SE RTM Standard/Enterprise keys do not work for a new CU1 installation.

### 7.3 Configure virtual directories

```powershell
$server = "EXCH01"
$url    = "https://mail.contoso.com"

Get-OwaVirtualDirectory -Server $server | Set-OwaVirtualDirectory -InternalUrl "$url/owa" -ExternalUrl "$url/owa"
Get-EcpVirtualDirectory -Server $server | Set-EcpVirtualDirectory -InternalUrl "$url/ecp" -ExternalUrl "$url/ecp"
Get-WebServicesVirtualDirectory -Server $server | Set-WebServicesVirtualDirectory -InternalUrl "$url/EWS/Exchange.asmx" -ExternalUrl "$url/EWS/Exchange.asmx"
Get-ActiveSyncVirtualDirectory -Server $server | Set-ActiveSyncVirtualDirectory -InternalUrl "$url/Microsoft-Server-ActiveSync" -ExternalUrl "$url/Microsoft-Server-ActiveSync"
Get-OabVirtualDirectory -Server $server | Set-OabVirtualDirectory -InternalUrl "$url/OAB" -ExternalUrl "$url/OAB"
Get-MapiVirtualDirectory -Server $server | Set-MapiVirtualDirectory -InternalUrl "$url/mapi" -ExternalUrl "$url/mapi"

Get-OutlookAnywhere -Server $server | Set-OutlookAnywhere -InternalHostname "mail.contoso.com" -ExternalHostname "mail.contoso.com" -InternalClientsRequireSsl $true -ExternalClientsRequireSsl $true -ExternalClientAuthenticationMethod Negotiate

Set-ClientAccessService -Identity $server -AutoDiscoverServiceInternalUri "https://autodiscover.contoso.com/Autodiscover/Autodiscover.xml"
```

### 7.4 Configure DNS

| Record | Type | Points to |
|---|---|---|
| `mail.contoso.com` | A | Exchange server or load balancer |
| `autodiscover.contoso.com` | A or CNAME | Same as above |
| `contoso.com` | MX | `mail.contoso.com` |
| `contoso.com` | TXT (SPF) | Your authorized sending hosts |

Also configure DKIM (through your mail gateway) and DMARC.

### 7.5 Install a trusted certificate

Create the request:

```powershell
$csr = New-ExchangeCertificate -GenerateRequest -SubjectName "CN=mail.contoso.com" -DomainName mail.contoso.com,autodiscover.contoso.com -PrivateKeyExportable $true
Set-Content -Path "C:\Install\exch01.req" -Value $csr
```

Submit it to your certificate authority, then import and enable the certificate:

```powershell
$cert = Import-ExchangeCertificate -FileData ([System.IO.File]::ReadAllBytes("C:\Install\mail.cer"))
Enable-ExchangeCertificate -Thumbprint $cert.Thumbprint -Services IIS,SMTP
```

### 7.6 Configure mail flow

```powershell
New-AcceptedDomain -Name "Contoso" -DomainName "contoso.com" -DomainType Authoritative   # Skip if it already exists

New-SendConnector -Name "Internet" -Usage Internet -AddressSpaces "*" -SourceTransportServers EXCH01 -DNSRoutingEnabled $true
```

Allow inbound TCP 25 and 443 through your firewall as needed. Do not expose the Exchange admin center to the internet.

### 7.7 Create a database and test mailbox

```powershell
New-MailboxDatabase -Name "DB01" -Server EXCH01 -EdbFilePath "D:\ExchangeDB\DB01\DB01.edb" -LogFolderPath "L:\ExchangeLogs\DB01"
Restart-Service MSExchangeIS
Mount-Database "DB01"

New-Mailbox -Name "Test User" -UserPrincipalName "testuser@contoso.com" -Database "DB01" -Password (Read-Host "Password" -AsSecureString)
```

## 8. Verify

```powershell
Get-ExchangeServer | Format-List Name, Edition, AdminDisplayVersion
Test-ServiceHealth
Get-MailboxDatabase -Status | Format-Table Name, Mounted
Get-Queue
```

Then:

- Sign in to OWA: `https://mail.contoso.com/owa`
- Sign in to the admin center: `https://mail.contoso.com/ecp`
- Send and receive internal and external test messages.
- Run the [Exchange Health Checker](https://aka.ms/ExchangeHealthChecker) and resolve its findings.
- Set up Exchange-aware backups and monitoring.

## 9. Troubleshooting

| Problem | What to check |
|---|---|
| Setup fails | `C:\ExchangeSetupLogs\ExchangeSetup.log` |
| Setup "succeeds" but nothing changes | Run it as `.\Setup.exe`, not `Setup.exe` |
| Readiness check reports a pending reboot | Reboot and run Setup again |
| AD preparation fails | Group membership, DNS and `repadmin /replsummary` |
| Server shows trial edition | Enter the CU1 key and restart the Information Store |
| Certificate warnings in Outlook | Certificate names, virtual directory URLs and Autodiscover SCP |

## 10. References

- [Exchange Server prerequisites](https://learn.microsoft.com/Exchange/plan-and-deploy/prerequisites)
- [Exchange Server system requirements](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/system-requirements)
- [Supportability matrix](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/supportability-matrix)
- [Prepare Active Directory and domains](https://learn.microsoft.com/exchange/plan-and-deploy/prepare-ad-and-domains)
- [CU1 release announcement](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076)
- [SE CU1 product key](https://learn.microsoft.com/Exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1)

---

*This is a community guide and is not affiliated with or endorsed by Microsoft.*
