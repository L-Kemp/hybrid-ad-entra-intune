# Microsoft Entra ID — RBAC, Least Privilege & Conditional Access

## 1. Project Objective

Configure and validate role-based access control (RBAC), delegated administration, audit logging, and Conditional Access within a Microsoft Entra ID lab environment.

The objective was to demonstrate how administrative privileges can be granted, tested, monitored, and revoked while maintaining access to other authorized administrative services.

Additional testing evaluated how security-group membership affects Conditional Access policy applicability.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Cloud identity platform | Microsoft Entra ID |
| Licensing | Microsoft 365 Business Premium trial |
| Administration | Microsoft Entra admin center |
| Authentication security | Multifactor authentication |
| Conditional Access | Report-only policies |
| Audit and monitoring | Microsoft Entra audit and sign-in logs |

### Test accounts

- **Gus Meyer:** Global Administrator
- **Tezca Vector:** Delegated administrator and Exchange Administrator
- **RBAC Test User:** Cloud-only standard test account
- **Emergency Access Administrator:** Emergency-access account excluded from the organization-wide Conditional Access policy

The lab used dedicated test identities to validate administrative operations without affecting production users.

## 3. Role-Based Access Control

### Objective

Demonstrate how a delegated administrator can perform a specific administrative operation without requiring Global Administrator privileges.

### Implementation

Assigned the built-in **Password Administrator** role to Tezca Vector.

Created a cloud-only user account named RBAC Test User to serve as the target for administrative testing.

Using Tezca's account:

1. Signed in to the Microsoft Entra admin center.
2. Located RBAC Test User.
3. Initiated an administrative password reset.
4. Generated temporary credentials.
5. Verified that the target user could authenticate and complete the password-change process.

### Result

**Passed:** Tezca successfully reset RBAC Test User's password using delegated administrative privileges.

Global Administrator access was not required for the delegated operation.

## 4. Administrative Audit Log Investigation

### Objective

Verify that Microsoft Entra recorded the administrative action and identified the responsible administrator.

### Procedure

Navigated to:

**Microsoft Entra admin center → Audit logs**

Located the password-reset event and inspected its activity and target details.

### Findings

| Audit property | Result |
|---|---|
| Activity | Reset password (by admin) |
| Date | December 7, 2026 |
| Category | UserManagement |
| Initiating administrator | Tezca Vector |
| Target identity | RBAC Test User |
| Operation status | Success |

The audit entry identified Tezca as the initiating user and RBAC Test User as the target.

### Result

**Passed:** Administrative accountability was verified using Microsoft Entra audit logs.

The relevant audit records were exported for private lab documentation.

## 5. Privileged Role Revocation

### Objective

Verify that removing an administrative role also removes its associated privileges.

### Implementation

Using the Global Administrator account:

1. Opened Microsoft Entra roles and administrators.
2. Located the Password Administrator role.
3. Removed Tezca Vector from its assignments.
4. Opened a fresh administrative session as Tezca.
5. Attempted to access the password-reset function for RBAC Test User.

### Result

**Passed:** Microsoft Entra denied the operation because Tezca no longer had sufficient permissions.

The administration portal displayed a message indicating that the current permissions did not allow the user's password to be reset.

### Separation-of-Duties Verification

After revoking Password Administrator, Tezca successfully accessed the Exchange Admin Center and viewed the organization's mailbox list.

This demonstrated that the removal of one administrative role restricted its corresponding permissions without removing unrelated, authorized Exchange access.

## 6. Conditional Access Policy Configuration

### Objective

Evaluate multifactor authentication requirements using Microsoft Entra Conditional Access without enforcing potentially disruptive access restrictions.

Two Conditional Access policies were configured in **Report-only** mode.

| Policy | Intended assignment | Grant requirement |
|---|---|---|
| CA001 – SOC Analysts – Require MFA | GRP-SOC-Analysts security group | Require multifactor authentication |
| CA002 – All Users – Require MFA | All users, excluding the emergency-access account | Require multifactor authentication |

Both policies targeted all cloud resources.

### Safety Controls

- Both policies remained in Report-only mode.
- CA002 excluded the Emergency Access Administrator account.
- Conditional Access policies were not enabled for enforcement.
- Microsoft Security Defaults remained enabled during testing.

Report-only mode allowed policy evaluations to be observed without enforcing the custom policies' grant controls.

## 7. Group-Based Conditional Access Testing

### Objective

Demonstrate how security-group membership affects Conditional Access policy applicability.

### Initial configuration

Tezca Vector was the only member of the `GRP-SOC-Analysts` security group.

A successful interactive sign-in was generated and inspected using the Microsoft Entra sign-in logs.

The Report only tab showed:

| Policy | Initial evaluation |
|---|---|
| CA001 – SOC Analysts – Require MFA | Report-only: Success |
| CA002 – All Users – Require MFA | Report-only: Success |

### Membership change

Removed Tezca Vector from `GRP-SOC-Analysts`.

Verified that the security group contained zero members.

Generated a new interactive sign-in and examined the updated Report-only evaluation.

### Results

| Policy | Before removal | After removal |
|---|---|---|
| CA001 – SOC Analysts – Require MFA | Report-only: Success | Report-only: Not applied |
| CA002 – All Users – Require MFA | Report-only: Success | Report-only: Success |

### Result

**Passed:** Removing the account from the targeted security group caused the group-based Conditional Access policy to stop applying.

The broader organization-wide MFA policy continued to evaluate successfully.

This demonstrated policy scoping through Microsoft Entra security-group membership.

### Conditional Access Validation Screenshots

**Before removing the user from the SOC Analysts group:**

![Conditional Access evaluation before group removal](../screenshots/entra-conditional-access-before.png)

**After removing the user from the SOC Analysts group:**

![Conditional Access evaluation after group removal](../screenshots/entra-conditional-access-after.png)

The results demonstrate that CA001 stopped applying after the user was removed from the targeted security group, while CA002 continued to evaluate successfully. Both policies remained in Report-only mode.

## 8. Security Defaults and MFA

During sign-in analysis, Microsoft Entra reported:

- Security Defaults
- Grant control: MFA
- Result: Success

The Conditional Access Report only tab independently showed successful simulated evaluations for the applicable custom MFA policies.

These results were interpreted separately because Security Defaults and report-only Conditional Access policies have different enforcement behavior.

No changes were made to Security Defaults during the exercises.

## 9. Evidence and Validation

The following evidence was collected:

- Administrative password-reset audit logs
- Initiating administrator and target-account details
- Password-reset permission denial after role revocation
- Exchange mailbox visibility after Password Administrator removal
- Conditional Access report-only sign-in evaluations
- Security-group membership changes
- Conditional Access policy JSON exports
- Interactive sign-in and authentication-detail CSV exports

Original audit exports and policy configuration files were retained privately.

Public documentation should use sanitized screenshots and descriptions rather than exposing authentication records, internal identifiers, recovery secrets, or other sensitive administrative data.

## 10. Skills Demonstrated

- Microsoft Entra ID administration
- Role-based access control (RBAC)
- Principle of least privilege
- Delegated password administration
- Privileged role assignment and revocation
- Administrative audit-log investigation
- Authentication and sign-in analysis
- Conditional Access policy scoping
- Security-group management
- Multifactor authentication policy evaluation
- Separation of administrative duties
- Security configuration documentation

## 11. Conclusion

Successfully demonstrated the lifecycle of delegated administrative access within Microsoft Entra ID.

Administrative permissions were assigned, exercised, audited, revoked, and tested for effective removal.

Conditional Access exercises additionally demonstrated how security-group membership determines policy applicability while preserving organization-wide MFA coverage.

The completed lab provides practical experience relevant to IT support, Microsoft 365 administration, identity and access management, and junior cybersecurity roles.
