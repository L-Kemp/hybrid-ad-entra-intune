# Microsoft Intune — Endpoint Security, Compliance & Application Deployment

## 1. Project Objective

Deploy, monitor, and validate Microsoft Intune security configurations on a hybrid Microsoft Entra joined Windows 11 Enterprise virtual machine.

The objective was to demonstrate practical endpoint administration, including:

- Configuration policy deployment
- Device compliance monitoring
- BitLocker encryption and recovery-key management
- Windows Defender Firewall configuration
- Microsoft Defender SmartScreen
- Win32 application deployment
- PowerShell-based security verification

The exercises emphasized independently validating device security settings rather than relying exclusively on successful deployment indicators in the Intune admin center.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation |
| Domain Controller | Windows Server 2022 |
| Client OS | Windows 11 Enterprise |
| Device | DESKTOP-90FTT4M |
| On-premises directory | Active Directory Domain Services |
| Cloud identity | Microsoft Entra ID |
| Device registration | Hybrid Microsoft Entra joined |
| Endpoint management | Microsoft Intune |
| Licensing | Microsoft 365 Business Premium trial |
| Administration | Intune admin center and Windows PowerShell |

The Windows 11 VM was managed through Microsoft Intune while remaining joined to the on-premises Active Directory domain.

## 3. Device Enrollment and Management

Configured automatic MDM enrollment using Active Directory Group Policy and Microsoft Entra integration.

The managed Windows 11 device appeared in Microsoft Intune with the following properties:

| Property | Verified result |
|---|---|
| Ownership | Corporate |
| Management platform | Microsoft Intune |
| Device compliance | Compliant |
| Configuration policies | 3 succeeded |
| Compliance policies | 2 compliant |
| Managed applications | 1 installed |

### Hybrid Join Validation

Executed:

`dsregcmd /status`

Verified:

- `AzureAdJoined : YES`
- `DomainJoined : YES`
- `DeviceAuthStatus : SUCCESS`

**Result:** The Windows 11 Enterprise VM was successfully hybrid joined and enrolled in Microsoft Intune.

## 4. Device Configuration Policies

Created and deployed security configuration profiles through Microsoft Intune.

### Deployment results

| Configuration profile | Policy type | Deployment status |
|---|---|---|
| Grindzik-Win11-Firewall-Baseline | Settings Catalog | Succeeded |
| WIN11 - BitLocker Encryption - Test | BitLocker | Succeeded |
| WIN11 - Security Baseline - Test | Settings Catalog | Succeeded |

All three policies reported successful deployment to the managed Windows 11 endpoint.

The results were verified under the device's **Device configuration** reporting section.

## 5. BitLocker Drive Encryption

### Objective

Deploy BitLocker encryption through Intune and independently verify encryption status on the managed endpoint.

### Implementation

Configured and assigned a BitLocker encryption policy through Microsoft Intune.

Validated that the policy reported successful deployment.

### PowerShell verification

Executed on the Windows 11 VM:

```powershell
Get-BitLockerVolume -MountPoint "C:" |
    Select-Object MountPoint, VolumeStatus, ProtectionStatus, EncryptionPercentage
```

### Results

| Property | Verified value |
|---|---|
| Mount point | C: |
| Volume status | FullyEncrypted |
| Protection status | On |
| Encryption percentage | 100% |

### Recovery-Key Escrow

Inspected the device's **BitLocker recovery keys** section in Microsoft Intune.

Verified:

- A recovery-key record existed for the operating system drive.
- The key had been backed up to Microsoft Entra.
- The backup timestamp was available.
- The actual recovery key remained concealed during documentation.

**Result:** BitLocker protection was active, the operating system volume was fully encrypted, and a recovery-key record was available through cloud administration.

## 6. Windows Defender Firewall

### Objective

Deploy firewall configuration through Microsoft Intune and verify the effective firewall settings on the Windows 11 endpoint.

### Implementation

Deployed the configuration profile:

`Grindzik-Win11-Firewall-Baseline`

Confirmed that Intune reported successful policy deployment.

### Initial PowerShell verification

Executed:

```powershell
Get-NetFirewallProfile |
    Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

The Domain, Private, and Public profiles returned `Enabled : True`.

The initial output displayed `NotConfigured` for the default inbound and outbound actions.

### Effective Policy Verification

To inspect effective firewall settings, executed:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

### Results

| Network profile | Enabled | Default inbound | Default outbound |
|---|---|---|---|
| Domain | True | Block | Allow |
| Private | True | Block | Allow |
| Public | True | Block | Allow |

### Interpretation

All three Windows Defender Firewall profiles were enabled.

The effective policy showed:

- Inbound traffic blocked by default
- Outbound traffic allowed by default
- Individual firewall rules able to override default traffic handling where applicable

The difference between the initial output and `ActiveStore` demonstrated the importance of examining effective policy rather than relying only on locally reported configuration values.

**Result:** Firewall protection was active across all three profiles, with the expected default inbound and outbound behavior.

## 7. Microsoft Defender SmartScreen

### Objective

Configure Microsoft Defender SmartScreen through Intune and validate deployment to the managed Windows 11 device.

### Implementation

Created the Settings Catalog profile:

`WIN11 - Security Baseline - Test`

Configured:

**Microsoft Edge → SmartScreen settings → Configure Microsoft Defender SmartScreen: Enabled**

The policy was assigned to the `Intune-Test-Devices` security group.

### Validation

Inspected the policy's configuration settings and the device's per-setting deployment results.

Verified:

| Property | Result |
|---|---|
| Configured setting | Configure Microsoft Defender SmartScreen |
| Configured value | Enabled |
| Deployment status | Succeeded |
| Setting errors | None reported |

The profile contained one configured SmartScreen setting. It was not intended to represent Microsoft's complete Windows security baseline.

**Result:** The SmartScreen setting was configured as Enabled and Intune reported successful deployment.

## 8. Device Compliance

### Objective

Monitor compliance policy evaluation for the managed Windows 11 endpoint.

### Compliance results

| Policy | Status |
|---|---|
| Default Device Compliance Policy | Compliant |
| WIN11 - Compliance Policy - Test | Compliant |

Intune's device overview reported:

**2 of 2 compliance policies — Compliant**

The compliance reports reflected the device's most recent reported check-in.

### Evidence collection

Exported device compliance results and preserved screenshots of the successful evaluations.

**Result:** Both assigned compliance policies reported a compliant device state.

## 9. Win32 Application Deployment

### Objective

Validate application distribution and installation reporting through Microsoft Intune.

### Implementation

Deployed 7-Zip as a managed application using Intune.

Configured the installation assignment as a required deployment.

### Deployment results

| Property | Result |
|---|---|
| Application | 7-Zip |
| Version | 26.06 |
| Architecture | x64 |
| Assignment intent | Required install |
| Deployment status | Installed |
| Managed device | DESKTOP-90FTT4M |

The deployment was verified under:

**Devices → Windows devices → Managed device → Managed apps**

Intune reported one managed application successfully installed.

**Result:** Application deployment completed successfully and the managed endpoint reported the application as installed.

## 10. Verification and Troubleshooting Techniques

The project used multiple verification methods to distinguish successful deployment reporting from actual endpoint configuration.

| Verification method | Purpose |
|---|---|
| `dsregcmd /status` | Confirm hybrid Microsoft Entra join |
| `Get-BitLockerVolume` | Verify operating system drive encryption |
| `Get-NetFirewallProfile` | Inspect firewall profile configuration |
| `Get-NetFirewallProfile -PolicyStore ActiveStore` | Inspect effective firewall policy |
| Intune device configuration reports | Review policy deployment status |
| Intune device compliance reports | Review compliance evaluation |
| BitLocker recovery-key metadata | Verify recovery-key escrow |
| Intune managed application reports | Validate application installation |

### Key Findings

- Successful policy deployment reporting does not replace device-level verification.
- Effective firewall settings can differ from locally reported configuration properties.
- BitLocker encryption and recovery-key escrow should be verified separately.
- Device compliance and policy deployment are distinct management signals.
- Application installation status provides evidence of successful endpoint software deployment.

## 11. Evidence Collection and Security

The following evidence was preserved:

- Device configuration status exports
- Device compliance reports
- BitLocker encryption verification screenshots
- BitLocker recovery-key escrow metadata
- Windows Defender Firewall PowerShell results
- SmartScreen configuration and deployment screenshots
- 7-Zip installation status
- Intune managed-device overview

Original reports and screenshots were retained privately.

Any evidence selected for public GitHub documentation should be sanitized to remove sensitive identifiers, authentication details, internal addresses, and recovery information.

No BitLocker recovery secrets are required for public project documentation.

## 12. Skills Demonstrated

- Microsoft Intune administration
- Windows 11 Enterprise endpoint management
- Hybrid Microsoft Entra device registration
- Automatic MDM enrollment
- Windows configuration policy deployment
- Device compliance monitoring
- BitLocker encryption and recovery-key management
- Windows Defender Firewall administration
- Microsoft Defender SmartScreen configuration
- Win32 application deployment
- Windows PowerShell troubleshooting
- Endpoint security verification
- Technical documentation and evidence collection

## 13. Conclusion

Successfully deployed and validated endpoint-security configurations on a hybrid Microsoft Entra joined Windows 11 Enterprise virtual machine managed through Microsoft Intune.

The project demonstrated the ability to configure, monitor, and verify device security policies, including BitLocker encryption, Windows Defender Firewall, Microsoft Defender SmartScreen, compliance evaluation, and application deployment.

Independent PowerShell verification confirmed important device-side security controls beyond the success indicators displayed in the Microsoft Intune admin center.

The completed exercises provide practical experience applicable to IT support, desktop administration, endpoint management, junior systems administration, and cybersecurity operations.
