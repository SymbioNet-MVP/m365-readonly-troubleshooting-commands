# 🛡️ M365 & Entra ID Read-Only Troubleshooting Commands

A curated collection of **safe, read-only PowerShell and CLI diagnostic commands** for 1st- and 2nd-level IT support engineers and system administrators.

Every command in this repository is strictly **non-destructive** (read-only / `-WhatIf` safe) and designed for rapid root-cause analysis during live incidents without risking tenant or endpoint configuration changes.

> 💡 **Free Interactive Browser Tools (No Login Required):**
> * 🔎 **[Microsoft & Entra ID Error Code Decoder](https://itsupportworkspace.com)** – Instant lookup & 1-click ticket fixes for `AADSTS*`, `0x8018*` Intune MDM, OAuth, and HTTP `429` errors.
> * 🛠️ **[IT Support Workspace Incident Resolver](https://itsupportworkspace.com)** – Structured root-cause diagnostics, destructive-verb safety checks, and audit-ready PDF reports.

---

## 📋 Table of Contents
1. [Entra ID (Azure AD) & Sign-In Diagnostics](#-entra-id-azure-ad--sign-in-diagnostics)
2. [Microsoft Intune & Endpoint Compliance](#-microsoft-intune--endpoint-compliance)
3. [Exchange Online & Mail Flow](#-exchange-online--mail-flow)
4. [Windows Networking, DNS & Hybrid Join](#-windows-networking-dns--hybrid-join)
5. [Full Playbooks & SOPs](#-full-playbooks--sops)

---

## 🔐 Entra ID (Azure AD) & Sign-In Diagnostics

### 1. Investigate Account Lockouts & Failed Sign-Ins (`AADSTS50053`)
Check recent failed sign-in events and Conditional Access status using Microsoft Graph (Read-Only):

```powershell
# Requires: AuditLog.Read.All, Directory.Read.All
Connect-MgGraph -Scopes "AuditLog.Read.All", "Directory.Read.All" -NoWelcome

Get-MgAuditLogSignIn -Filter "userPrincipalName eq 'user@contoso.com' and status/errorCode ne 0" -Top 10 |
    Select-Object CreatedDateTime, AppDisplayName, IpAddress, @{N='ErrorCode';E={\(_.Status.ErrorCode}}, @{N='FailureReason';E={\)_.Status.FailureReason}}
```
👉 **Step-by-step guide:** [Fix AADSTS50053 Smart Lockout & Sign-In Loops](https://itsupportworkspace.com)

### 2. Verify User MFA & Authentication Methods
Inspect registered MFA methods without resetting or modifying user security settings:

```powershell
Get-MgUserAuthenticationMethod -UserId "user@contoso.com" |
    Select-Object Id, @{N='MethodType';E={\$_.AdditionalProperties['@odata.type']}}
```

---

## 💻 Microsoft Intune & Endpoint Compliance

### 1. Check Hybrid Entra ID / Device Join Status (Local Endpoint)
Run locally in Command Prompt or PowerShell (no admin rights required for basic status):

```cmd
dsregcmd /status
```
*Key fields to verify:* `AzureAdJoined : YES`, `DomainJoined : YES`, and `AzureAdPrt : YES` under SSO State.

👉 **Full troubleshooting guide:** [Resolve Intune Device Not Compliant Issues](https://itsupportworkspace.com)

### 2. Force Intune Policy Sync (Safe Client Trigger)
Trigger an immediate MDM policy check-in on a Windows 10/11 client:

```powershell
Get-ScheduledTask | Where-Object {\$_.TaskName -eq 'PushLaunch'} | Start-ScheduledTask
```

---

## 📧 Exchange Online & Mail Flow

### 1. Trace Missing or Delayed Emails (Last 48 Hours)
Read-only message trace to verify delivery status, quarantine, or transport rule blocks:

```powershell
Connect-ExchangeOnline -ShowBanner:\$false

Get-MessageTrace -RecipientAddress "user@contoso.com" -StartDate (Get-Date).AddHours(-48) -EndDate (Get-Date) |
    Select-Object Received, SenderAddress, Subject, Status, ToIP
```

### 2. Inspect Mailbox Forwarding & Inbox Rules (Compromise Check)
Audit suspicious forwarding rules safely without altering mailbox settings:

```powershell
Get-Mailbox -Identity "user@contoso.com" | Select-Object UserPrincipalName, ForwardingAddress, ForwardingSmtpAddress, DeliverToMailboxAndForward
Get-InboxRule -Mailbox "user@contoso.com" | Select-Object Name, Enabled, ForwardTo, RedirectTo, DeleteMessage
```

---

## 🌐 Windows Networking, DNS & Hybrid Join

### 1. Test TCP Port Connectivity & TLS Handshake
Verify firewall rules and endpoint reachability for M365/VPN services:

```powershell
Test-NetConnection -ComputerName "login.microsoftonline.com" -Port 443
```

### 2. Flush & Verify Local DNS Resolution
Compare local OS resolver cache against an authoritative DNS server:

```powershell
Resolve-DnsName -Name "autodiscover.contoso.com" -Type CNAME
```

---

## 📚 Full Playbooks, PowerShell Library & Enterprise SOPs

Looking for complete incident runbooks, syntax checks, or standardized IT documentation?

* 🔍 **[Free Incident Resolver](https://itsupportworkspace.com)** – Paste any error code or ticket text for instant root-cause steps.
* 🔎 **[Free Error Code Decoder (AADSTS / Intune / OAuth)](https://itsupportworkspace.com)** – Decode Microsoft error prefixes and copy instant ticket summaries.
* 📖 **[138 Troubleshooting Playbooks](https://itsupportworkspace.com)** – Structured diagnostics for Entra ID, Intune, Exchange, VPN, and Windows.
* ⚡ **[120+ Vetted PowerShell & CLI Commands](https://itsupportworkspace.com)** – Searchable command reference with destructive-action warnings.
* 📋 **[Enterprise IT SOP Library](https://itsupportworkspace.com)** – Audit-ready Standard Operating Procedures for IT teams.
* 🔐 **[Guide: Fix AADSTS50126 Invalid Username or Password](https://itsupportworkspace.com)** – Diagnose PHS, PTA, AD Sync, and credential cache loops.
* 💻 **[Guide: Fix Intune MDM Enrollment Error 0x8018002A](https://itsupportworkspace.com)** – Verify MFA and Primary Refresh Token (`dsregcmd /status`).

---

## ⚠️ Disclaimer
All commands in this repository are read-only diagnostic queries intended for authorized IT administrators. Always test commands in a non-production environment first and follow your organization's change management policies.
