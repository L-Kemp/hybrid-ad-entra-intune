# Hybrid Active Directory, Microsoft Entra ID & Intune Deployment

## Project Overview

I wanted to see how a Windows PC could stay connected to a local Active Directory domain while being managed through Microsoft Intune. I set up Windows Server 2022 and a Windows 11 Enterprise VM in VMware Workstation, then connected them to Microsoft Entra ID and Intune.

I synced identities from Active Directory, set up automatic Intune enrollment, and tested security settings for Edge SmartScreen, Windows Firewall, and BitLocker. I used PowerShell and the Intune admin center to check what was actually working on the VM.

## Technologies Used

- Windows Server 2022, Active Directory Domain Services (AD DS), DNS, and Group Policy
- Microsoft Entra ID and Entra Connect Sync
- Microsoft Intune for device enrollment, configuration, and compliance
- Windows 11 Enterprise and VMware Workstation Pro
- Microsoft Edge SmartScreen and Windows Firewall
- BitLocker, virtual TPM 2.0, PowerShell, and `manage-bde`

## What I Did

1. Set up Active Directory and DNS on Windows Server 2022.
2. Used Entra Connect Sync to sync identities from my local domain to Microsoft Entra ID.
3. Set up hybrid join so the Windows 11 VM could be joined to both Active Directory and Entra ID.
4. Used Group Policy to enroll the VM in Intune automatically.
5. Created and assigned Intune policies for device configuration and compliance.
6. Enabled Edge SmartScreen through Intune and verified that the VM met the Windows Firewall requirement.
7. Set up a BitLocker policy in Intune. I added TPM and recovery-password protectors, backed up the recovery information to Active Directory, and encrypted the Windows drive.
8. Checked BitLocker on the VM and verified that Intune also reported the device as encrypted.

## How I Checked It

| What I checked | How I checked it | What I found |
|---|---|---|
| Hybrid join | `dsregcmd /status` | The VM was joined to both Active Directory and Entra ID. |
| Intune enrollment | Intune device overview | Intune showed the VM as corporate-owned, managed, and compliant. |
| Edge SmartScreen | `edge://policy` | `SmartScreenEnabled` was `true` and marked mandatory. |
| Windows Firewall | PowerShell and Intune compliance | The Domain, Private, and Public profiles were enabled, and the device passed the compliance check. |
| BitLocker encryption | `manage-bde -status C:` | Used-space-only encryption reached 100% with XTS-AES 256, and protection was on. |
| BitLocker protectors | `Get-BitLockerVolume` | The drive had a TPM protector and a recovery-password protector. |
| Recovery password backup | BitLocker Recovery tab in Active Directory Users and Computers | I found the recovery record for the active protector. |
| Intune encryption report | Intune device details | Intune showed `Encrypted: Yes`. |

## Hybrid Join Verification

I ran `dsregcmd /status` on the Windows 11 VM. `DomainJoined` and `AzureAdJoined` both showed `YES`, and `DeviceAuthStatus` showed `SUCCESS`. That confirmed the VM was hybrid joined and could authenticate to Entra ID.


![Hybrid Join Verification](screenshots/hybrid-join-verification.png)

## Intune Enrollment and Compliance Verification

I enrolled my Windows 11 Enterprise VM in Microsoft Intune and checked its status in the Intune admin center. It showed up as corporate-owned and compliant.

The screenshot shows what Intune reported when I first checked. When I checked again later, Intune showed that **two configuration policies had applied successfully** and the VM had **passed two compliance policies**.

![Intune Enrollment and Compliance Verification](screenshots/intune-enrollment-compliance.png)

## Microsoft Edge SmartScreen Policy Verification

I used Intune to turn on Microsoft Defender SmartScreen in Edge. To check that the policy reached my Windows 11 VM, I opened Edge on the VM and went to `edge://policy`.

- **Policy:** `SmartScreenEnabled`
- **Value:** `true`
- **Source:** Platform
- **Applies to:** Device
- **Level:** Mandatory
- **Status:** OK

Edge showed that SmartScreen was enabled and that the setting was required for everyone using the VM.

![Edge SmartScreen Policy Verification](screenshots/edge-smartscreen-policy.png)

## Windows Firewall Compliance Verification

I set up an Intune compliance policy that checks whether Windows Firewall is on. On my Windows 11 VM, I used PowerShell to check that all three firewall profiles were enabled: **Domain**, **Private**, and **Public**. Then I checked Intune and saw that the VM passed the firewall requirement.

![Windows Firewall Verification](screenshots/windows-firewall-verification.png)

## BitLocker Encryption and Recovery Key Management

### Setting up the policy

In Intune, I went to **Endpoint security → Disk encryption** and created a policy called `WIN11 - BitLocker Encryption - Test`. I assigned it to my `Intune-Test-Devices` group.

I set the policy to require BitLocker on the Windows drive using **XTS-AES 256-bit** and **used-space-only encryption**. I also configured TPM protection at startup, required a 48-digit recovery password, and set the policy to require a backup to my local Active Directory (AD DS) before encryption could start. I configured recovery password rotation for Entra-joined and hybrid-joined devices.

### Troubleshooting

Intune showed that the policy had applied, but when I checked the VM, the drive was still fully decrypted. Protection was off, and the drive had no key protectors.

- I checked the drive with `Get-BitLockerVolume` and `manage-bde -status C:`.
- I looked through the BitLocker and device management event logs for errors.
- I checked `HKLM:\SOFTWARE\Microsoft\PolicyManager\current\device\BitLocker` for the Intune settings and ran `gpresult` to look for a Group Policy conflict.
- I verified that the TPM was ready, UEFI Secure Boot was on, and the VM met the automatic encryption requirements. I also checked hybrid join, the connection to Active Directory, and the recovery settings.

I couldn’t confirm why encryption didn’t start automatically. I added the TPM and recovery-password protectors myself, backed up the recovery password to AD DS, and verified the backup in **Active Directory Users and Computers** before starting encryption.

I used these commands to start encryption with the existing protectors and check the result.

```powershell
manage-bde -on C: -em xts_aes256 -usedspaceonly
manage-bde -status C:
```

### How I verified encryption

| What I checked | What I found |
|---|---|
| Windows drive | `C:` |
| Conversion status | Used Space Only Encrypted |
| Encryption progress | 100% |
| Encryption method | XTS-AES 256 |
| Protection status | On |
| Active protectors | TPM and recovery password |

![BitLocker Encryption Status](screenshots/bitlocker-encryption-status.png)

### Recovery-password backup and protector replacement

I opened my Windows 11 computer’s properties in **Active Directory Users and Computers** and used the **BitLocker Recovery** tab to check that the recovery password was backed up to AD DS.

The first recovery password was exposed while I was troubleshooting, so I created a new recovery-password protector and backed it up. Once I confirmed the new protector was active and its backup was in Active Directory, I removed the old protector from the VM and deleted its old backup record.

**Keep recovery passwords private.** For public screenshots, cover the recovery password and show only the redacted record or its password ID.
![BitLocker Recovery in Active Directory](screenshots/bitlocker-ad-recovery.png)

### Intune encryption reporting

Immediately after local encryption completed, Intune still displayed `Encrypted: No`. After device synchronization and a subsequent check-in, Intune reported **`Encrypted: Yes`** while the device remained compliant. This demonstrated the distinction between **policy application**, **actual disk encryption**, and **cloud reporting**.

![Intune Encryption Verification](screenshots/intune-bitlocker-verification.png)

## Project Outcome

I connected my local Active Directory to Microsoft Entra ID, enrolled my Windows 11 VM in Intune, and set up security and compliance policies for it. I encrypted the Windows drive with BitLocker and verified that the recovery password was backed up to Active Directory. I checked the encryption status on the VM and confirmed that Intune showed **Encrypted: Yes**.

**Skills I practiced:** Active Directory, Microsoft Entra ID, Entra Connect Sync, Intune, Group Policy, Windows Server, Windows 11, PowerShell, endpoint security, TPM-based BitLocker protection, recovery-key management, and troubleshooting.

**BitLocker verification completed on November 5, 2026.**

## Security and Documentation Notes

- Keep recovery passwords, credentials, and tokens out of public repositories.
- Cover tenant, user, and device details in screenshots before uploading them.
- I verified the recovery password backup in Active Directory (AD DS). Recovery-key backup to Microsoft Entra ID remains unverified.
- The screenshot links point to files in the repository’s `screenshots/` folder. Use the filenames shown in the links when uploading redacted images.

## Win32 App Deployment with Intune

I packaged **7-Zip 26.06 (x64)** as an `.intunewin` file and assigned it as a required app for my Windows 11 Enterprise VM. I set it up to install silently and used a file-based detection rule so Intune could check whether it was installed.

While checking the deployment, I found that my VM was still using the domain controller’s old VMware NAT address for DNS. I switched it to the domain controller’s host-only IP and verified that the VM could resolve Active Directory records and reach Microsoft over HTTPS. I confirmed 7-Zip was present on the VM and that Intune showed **Installed** under **Device install status**.

## Win32 Application Lifecycle Management

I used Microsoft Intune to manage the installation and removal of 7-Zip 26.06 on my Windows 11 Enterprise VM.

After the first successful deployment, I removed the Required assignment and assigned the application for uninstallation. Intune removed 7-Zip from the VM.

I then removed the Uninstall assignment, restored the Required assignment, and verified that Intune installed 7-Zip again.

**Results:**
- Initial installation: Successful
- Remote uninstallation: Successful
- Redeployment: Successful
- Final Intune device status: Installed

![Successful 7-Zip redeployment through Microsoft Intune](screenshots/intune-7zip-reinstallation-notification.png)

## Remote PowerShell Script Deployment

I created a PowerShell script called `WIN11 - Endpoint Health Check` and deployed it through Intune to check the health of my Windows 11 Enterprise VM.

The script checked whether 7-Zip was installed, whether all three Windows Firewall profiles were enabled, and whether the Intune Management Extension service was running.

I configured the script to run using the SYSTEM account with 64-bit PowerShell.

**Results:**
- Intune script execution: Succeeded
- Device: `DESKTOP-90FTT4M`
- 7-Zip: Installed
- Domain, Private, and Public Firewall: Enabled
- Intune Management Extension: Running

![Successful remote PowerShell execution through Microsoft Intune](screenshots/intune-powershell-health-check.png)

The script also saved a report locally, which I opened in PowerShell to verify the results.

**Completed:** November 23, 2026.

## Microsoft Teams Administration and Policy Management

I used the Microsoft Teams admin center to practice managing teams, users, channel permissions, messaging policies, and meeting policies in my Grindzik IT Lab Microsoft 365 tenant.

I worked with three existing Entra ID accounts to configure different access levels and verify how administrative policies affect the Teams user experience.

### Team creation and membership management

I created a private team named **Grindzik IT Support Lab** and configured the following roles:

| User | Team role |
|---|---|
| Gus Meyer | Owner |
| Tezca Vector | Member |
| Entra Test User | Member |

I created two additional channels:

- **Help Desk:** A standard channel accessible to all team members.
- **IT Administration:** A private channel restricted to selected members.

I added Tezca Vector to the private channel while leaving Entra Test User outside its membership.

I verified that Tezca Vector could see IT Administration in Teams, while Entra Test User could access General and Help Desk but could not see the private channel.

**Authorized access — Tezca Vector:**

![Tezca Vector authorized private channel access](screenshots/teams-private-channel-authorized.webp)

**Restricted access — Entra Test User:**

![Entra Test User restricted private channel access](screenshots/teams-private-channel-restricted.webp)

### Microsoft Teams licensing troubleshooting

When I initially attempted to sign in to Teams using Tezca Vector, Microsoft displayed an organization access error.

I investigated the account in **Microsoft 365 admin center → Users → Active users → Licenses and apps**.

I discovered that Microsoft Teams was not enabled for the account under its assigned license. After enabling the Teams service, Tezca Vector successfully accessed Teams.

This exercise demonstrated the importance of verifying service licensing when troubleshooting application access rather than assuming a team membership or authentication problem.

### Custom messaging policy

I created a messaging policy named `IT Support - Restricted Messaging` and assigned it to Entra Test User.

I configured the policy to allow regular communication while restricting message modification:

| Setting | Configuration |
|---|---|
| Chat | On |
| Group chat | On |
| Edit sent messages | Off |
| Delete sent messages | Off |
| Delete chat | Off |

I tested the policy in the Help Desk channel.

Entra Test User could successfully post messages, but Edit and Delete were not available in the message controls I inspected.

For comparison, Gus Meyer retained the Global messaging policy and could edit his own messages. I also verified that his team-owner permissions exposed additional message management controls.

### Custom meeting policy

I created a second policy named `IT Support - Restricted Meetings` and assigned it to Entra Test User.

The policy was configured with:

| Meeting feature | Restricted policy |
|---|---|
| Screen sharing | Not enabled |
| Meeting recording | Off |
| Transcription | Off |
| Meeting chat | On for everyone |

I verified the effective policy assignment in the Teams admin center and then organized a test meeting using Entra Test User.

During the meeting, recording and transcription were locked. The screen-sharing panel did not offer the normal desktop, window, or browser-tab sharing option. Meeting chat remained operational, and I successfully sent a test message.

**Restricted recording and transcription:**

![Restricted Teams recording and transcription controls](screenshots/teams-restricted-recording-transcription.png)

**Restricted screen sharing:**

![Restricted Teams screen-sharing controls](screenshots/teams-restricted-screen-sharing.png)

### Global meeting policy comparison

I started a separate meeting using Gus Meyer, whose account retained the Global meeting policy.

I verified that recording and transcription controls were available, successfully started live transcription, and confirmed that Teams recognized my spoken test phrases.

I also checked the Share menu and confirmed that Gus Meyer could access the normal screen, window, or tab sharing option.

**Successful live transcription:**

![Teams live transcription under Global meeting policy](screenshots/teams-global-transcription.png)

**Global screen-sharing permissions:**

![Teams screen sharing available under Global meeting policy](screenshots/teams-global-screen-sharing.png)

### Results and skills demonstrated

Through these exercises, I configured and tested Microsoft Teams administration using multiple user accounts with different permissions.

**Results:**

- Created a private Microsoft Teams workspace with owner and member roles.
- Verified standard and private channel access using different accounts.
- Diagnosed and resolved a Teams service licensing problem.
- Created and assigned custom messaging and meeting policies.
- Verified message editing restrictions through the Teams interface.
- Confirmed recording, transcription, and screen-sharing restrictions in an actual meeting.
- Successfully tested live transcription using an unrestricted account.

**Skills practiced:** Microsoft Teams administration, Microsoft 365 licensing, Microsoft Entra ID user management, collaboration permissions, Teams messaging policies, meeting policies, access control, service troubleshooting, and policy verification.

**Completed:** December 1, 2026.

## Intune Configuration Conflict Troubleshooting — Microsoft Defender SmartScreen

**Lab completed:** December 2, 2026  
**Environment:** Microsoft Intune, Microsoft Entra ID, Windows 11 Enterprise, VMware Workstation  
**Managed device:** `DESKTOP-90FTT4M`  
**Status:** Endpoint enforcement verified; final Intune reporting reconciliation pending

### Objective

Simulate and troubleshoot an Intune configuration conflict by deploying two Windows Settings Catalog profiles that assign opposing values to the same Microsoft Edge SmartScreen setting.

The exercise focused on identifying conflicting policy assignments, examining device configuration reports, verifying effective policy enforcement on the Windows endpoint, and restoring the intended configuration.

### Initial configuration

![Original SmartScreen policy](screenshots/intune-smartscreen-original-policy.png)

The Windows 11 Enterprise VM was enrolled in Intune and assigned to the `Intune Test Devices` group.

The existing configuration profile, `WIN11 - Security Baseline - Test`, enforced Microsoft Defender SmartScreen.

Initial verification through `edge://policy` confirmed:

| Property | Observed value |
|---|---|
| Policy | SmartScreenEnabled |
| Value | true |
| Source | Platform |
| Applies to | Device |
| Level | Mandatory |
| Status | OK |

The original profile initially reported one successful device with no configuration conflicts.

### Simulating the configuration conflict

I created a temporary Settings Catalog profile named:

`WIN11 - SmartScreen Conflict Lab`

The policy was configured to disable Microsoft Defender SmartScreen, directly opposing the existing profile.

| Configuration | Original profile | Test profile |
|---|---|---|
| Setting | Configure Microsoft Defender SmartScreen | Configure Microsoft Defender SmartScreen |
| Value | Enabled | Disabled |
| Policy category | Microsoft Edge / SmartScreen settings | Microsoft Edge / SmartScreen settings |
| Assignment | Intune Test Devices | Intune Test Devices |

During configuration, I identified and corrected an important difference between Microsoft Edge mandatory policies and recommended settings that users can override.

I also removed additional settings unintentionally selected from the catalog, retaining only the single SmartScreen setting needed for the test.

### Conflict detection

![Intune SmartScreen policy conflict](screenshots/intune-smartscreen-conflict.png)

After assigning the temporary policy, Intune reported:

| Deployment status | Devices |
|---|---:|
| Succeeded | 0 |
| Error | 0 |
| Conflict | 1 |
| In progress | 0 |

Both the existing Security Baseline and the temporary SmartScreen policy subsequently reported a configuration conflict.

This confirmed that Intune recognized the competing configuration instructions.

### Endpoint verification

![SmartScreen enabled during conflict](screenshots/intune-smartscreen-endpoint-verification.png)

I opened Microsoft Edge on the managed Windows 11 VM and navigated to:

`edge://policy`

Despite the cloud-side configuration conflict, the effective browser policy continued to report:

`SmartScreenEnabled = true`

The policy remained mandatory, device-scoped, and showed a status of `OK`.

This demonstrated that a reported Intune configuration conflict does not, by itself, establish which setting is being enforced on the endpoint.

### Remediation

![Intune successful policy synchronization](screenshots/intune-smartscreen-sync-success.png)

To resolve the competing assignments, I removed the `Intune Test Devices` group from the temporary SmartScreen Conflict Lab profile.

I preserved the original Security Baseline configuration and left the BitLocker encryption profile unchanged.

I then initiated a remote synchronization from the Intune admin center.

**Synchronization results:**

| Component | Result |
|---|---|
| Device notification | Completed |
| Policies | 3 of 3 succeeded |
| Applications | Completed |
| Scripts | Completed; no updates |
| Device compliance | Compliant |

The earlier synchronization had reported only 2 of 4 policy operations succeeded.

Following the assignment removal, the next synchronization reported 3 of 3 successful policy operations.

### Post-remediation verification

![SmartScreen remains enabled](screenshots/intune-smartscreen-post-remediation.png)

I returned to `edge://policy` and verified that Microsoft Defender SmartScreen remained enabled.

The endpoint continued to report:

- Policy value: `true`
- Source: `Platform`
- Scope: `Device`
- Enforcement level: `Mandatory`
- Status: `OK`

The original Security Baseline's detailed Intune report continued to display a conflict at the time of the final check. Its recorded device status predated the successful synchronization, indicating that delayed reporting was a possible explanation.

**Outstanding reporting status:**

![Intune delayed conflict report](screenshots/intune-smartscreen-reporting-delay.png)

**Final reporting status:** Pending verification. Successful synchronization and endpoint enforcement were confirmed, but clearance of the detailed conflict report had not yet been observed.

### Results and skills demonstrated

This exercise provided practical experience in:

- Creating and assigning Windows Settings Catalog profiles.
- Understanding mandatory versus user-overridable Microsoft Edge policies.
- Diagnosing conflicting Intune configuration assignments.
- Using device and per-setting reports to investigate policy status.
- Verifying effective policy enforcement through `edge://policy`.
- Removing conflicting group assignments without modifying the original baseline.
- Initiating remote device synchronization.
- Distinguishing cloud reporting delays from endpoint configuration state.
- Preserving a VMware snapshot before making controlled configuration changes.

**Key takeaway:** Successful troubleshooting requires comparing Intune's reported configuration state with the actual settings enforced on the managed endpoint, rather than relying on a single dashboard status.

**Exercise date:** December 2, 2026.

## Technical Documentation

Detailed implementation procedures, security configuration results, and validation exercises are available below.

| Documentation | Description |
|---|---|
| [Hybrid AD, Entra ID & Intune Implementation](docs/implementation.md) | Windows Server 2022 Active Directory, Entra Connect synchronization, hybrid device join, and automatic Intune enrollment. |
| [Entra RBAC & Conditional Access](docs/entra-rbac-conditional-access.md) | Delegated administration, password-reset auditing, least-privilege enforcement, role revocation, and Conditional Access policy evaluation. |
| [Intune Endpoint Security & Application Deployment](docs/intune-endpoint-security.md) | BitLocker encryption, Defender Firewall, SmartScreen, device compliance, and Win32 application deployment. |

**Validation approach:** Configuration and deployment results were verified using Microsoft administration portals, audit and sign-in logs, and Windows PowerShell. All Conditional Access policies remained in Report-only mode during testing.
