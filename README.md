# 🔐 AWS IAM — Creating User Groups, Users & Permissions

> **A complete, step-by-step guide to setting up Identity and Access Management (IAM) on AWS — with screenshots at every stage.**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Key Concepts](#key-concepts)
- [Phase A — Sign In & Navigate to IAM](#phase-a--sign-in--navigate-to-iam)
- [Phase B — Create IAM User Groups](#phase-b--create-iam-user-groups)
- [Phase C — Create IAM Users](#phase-c--create-iam-users)
- [Phase D — First Login & Password Reset](#phase-d--first-login--password-reset)
- [Verification](#verification)
- [Security Best Practices](#security-best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

This guide walks through setting up a secure, role-based access structure on AWS using IAM. By the end, you will have:

- ✅ Two IAM **User Groups** with scoped permissions (`SOC-Analysts`, `Developers`)
- ✅ Two IAM **Users** assigned to their respective groups (`Analyst1`, `Developer1`)
- ✅ Verified that each user can **only access** what their role permits

> **Why does this matter?**  
> Using the AWS Root User for daily operations is a critical security risk. IAM lets you follow the **Principle of Least Privilege** — giving each person only the access they need, nothing more.

---

## Prerequisites

Before starting, ensure you have:

| Requirement | Details |
|---|---|
| AWS Root User credentials | Email + password + MFA device |
| MFA enabled on Root User | Mandatory for security |
| Planned usernames | e.g., `Analyst1`, `Developer1` |
| Strong passwords ready | Min. 8 chars, uppercase, lowercase, numbers, symbols |
| Target permission policies identified | e.g., SecurityHub, EC2, S3 |

---

## Key Concepts

| Term | Definition |
|---|---|
| **Root User** | The original account owner. Has unrestricted access. Use only for account-level tasks. |
| **IAM User** | An identity representing a person or application within AWS. |
| **User Group** | A collection of IAM users sharing the same permissions. |
| **Policy** | A JSON document defining what actions are allowed or denied on AWS resources. |
| **MFA** | Multi-Factor Authentication — a second layer of login security. |
| **Least Privilege** | Grant only the minimum permissions needed to perform a task. |

---

## Phase A — Sign In & Navigate to IAM

### Step A.1 — Open the AWS Sign-In Page

Navigate to [https://aws.amazon.com](https://aws.amazon.com) and click **Sign In to the Console**.

On the sign-in screen, select **Root user**, enter your account email address, and click **Next**.

![AWS Sign-In Page](assets/screenshots/0.png)

> **What you see:** Two user type options — `Root user` (account owner with unrestricted access) and `IAM user` (for day-to-day tasks). Select **Root user** for this initial setup.

---

### Step A.2 — Open the IAM Dashboard

After signing in, type **`IAM`** in the top AWS search bar and select **IAM** from the results.

![IAM Dashboard](assets/screenshots/1.png)

> **What you see:** The IAM Dashboard displaying:
> - **Security recommendations** — confirms Root user has MFA ✅ and no active access keys ✅
> - **IAM resources** — current count of User Groups, Users, Roles, Policies
> - **AWS Account panel** — your Account ID and the IAM sign-in URL (save this — you'll need it to share with new users)

---

## Phase B — Create IAM User Groups

User Groups let you manage permissions centrally. Assign policies to the **group**, then users inherit those permissions automatically.

In this guide, we create two groups:

| Group | Policies Attached | Purpose |
|---|---|---|
| `SOC-Analysts` | `AWSSecurityHubReadOnlyAccess`, `AmazonGuardDutyReadOnlyAccess` | Security monitoring team |
| `Developers` | `AmazonEC2FullAccess`, `AmazonS3FullAccess` | Development team |

---

### Step B.1 — Navigate to User Groups

In the IAM left-hand sidebar, under **Access Management**, click **User groups**.

---

### Step B.2 — Create the SOC-Analysts Group

Click the orange **Create group** button (top-right).

On the Create User Group page:

1. **User group name:** Enter `SOC-Analysts`
2. **Attach permissions policies:** Search for and select:
   - `AWSSecurityHubReadOnlyAccess`
   - `AmazonGuardDutyReadOnlyAccess`
3. Click **Create group**

![SOC-Analysts Group Created](assets/screenshots/2.png)

> **What you see:** A green success banner — *"SOC-Analysts user group created."*  
> The group appears in the list with **Users: 0** and **Permissions: Defined**, confirming policies were attached correctly.

---

### Step B.3 — Create the Developers Group

Repeat the same steps for the second group.

Click **Create group** again and fill in:

1. **User group name:** Enter `Developers`
2. **Attach permissions policies:** Search for and select:
   - `AmazonEC2FullAccess`
   - `AmazonS3FullAccess`

![Create Developers Group](assets/screenshots/9.png)

> **What you see:** The Create User Group form. The **Attach permissions policies** section (7/1146 shown) lists all available AWS managed policies. You can filter by type and search by name to find the exact policies needed.

---

## Phase C — Create IAM Users

With groups ready, create individual IAM users and assign them to their groups.

---

### Step C.1 — Navigate to Users & Initiate Creation

In the IAM left sidebar, click **Users**. The Users page will initially be empty.

Click the orange **Create user** button.

![IAM Users Page — Empty](assets/screenshots/3.png)

> **What you see:** The Users page showing `Users (0)` — no users exist yet. The red arrow highlights the **Create user** button to click.

---

### Step C.2 — Specify User Details for Analyst1 (Step 1 of 4)

The Create User wizard opens at **Step 1: Specify user details**.

Fill in the following:

| Field | Value |
|---|---|
| **User name** | `Analyst1` |
| **Provide AWS Management Console access** | ✅ Checked |
| **Console password** | Custom password (enter a strong password) |
| **Users must create a new password at next sign-in** | ✅ Checked (Recommended) |

![Specify User Details — Analyst1](assets/screenshots/4.png)

> **What you see:** The user details form. Note that enabling *"Users must create a new password at next sign-in"* automatically attaches the `IAMUserChangePassword` policy — this allows the user to change their own password without needing admin access.

Click **Next**.

---

### Step C.3 — Set Permissions for Analyst1 (Step 2 of 4)

On the **Set permissions** page, choose **Add user to group** (the recommended option).

Tick the checkbox next to **SOC-Analysts**.

![Set Permissions — Add to SOC-Analysts](assets/screenshots/6.png)

> **What you see:** The User Groups table shows `SOC-Analysts` with its attached policies (`AWSSecurityHubReadOnlyAccess`, `AmazGuardDutyReadOnlyAccess`) visible inline. The group checkbox is selected (highlighted in blue).

Click **Next**.

---

### Step C.4 — Review and Create Analyst1 (Step 3 of 4)

The **Review and create** page shows a complete summary.

![Review and Create — Analyst1](assets/screenshots/7.png)

> **What you see:**
> - **User details** — Username: `Analyst1`, Console password type: Custom password, Require password reset: Yes
> - **Permissions summary** — `IAMUserChangePassword` (AWS managed policy) + `SOC-Analysts` (Group)
>
> Verify everything is correct, then click **Create user**.

---

### Step C.5 — Retrieve Password for Analyst1 (Step 4 of 4)

After creation, the **Retrieve password** screen appears.

![Retrieve Password — Analyst1](assets/screenshots/8.png)

> ⚠️ **Critical:** This is the **only time** the initial password is displayed. Either:
> - Click **Download .csv file** to save credentials securely, or
> - Click **Email sign-in instructions** to send login details to the user
>
> The **Console sign-in URL** shown here (`https://367213325880.signin.aws.amazon.com/console`) is what the user will use to log in. Share this with them.

---

### Step C.6 — Create Developer1 User

Repeat Steps C.2–C.5 for the second user.

**Step 1 — Specify user details:**

![Specify User Details — Developer1](assets/screenshots/10.png)

> **User name:** `Developer1` | Console access: ✅ | Custom password: ✅ | Password reset required: ✅

---

**Step 2 — Set permissions:**

![Set Permissions — Add to Developers](assets/screenshots/11.png)

> Select **Developers** group. Note both groups are now visible (`SOC-Analysts` with 1 user, `Developers` with 0). Select only **Developers** for this user.

---

**Step 4 — Retrieve password:**

![Retrieve Password — Developer1](assets/screenshots/12.png)

> User created successfully. Console sign-in details are shown for `Developer1`. Download or email the credentials before leaving this screen.

---

## Phase D — First Login & Password Reset

When a new IAM user signs in for the first time, AWS enforces an immediate password reset.

---

### Step D.1 — IAM User Sign-In

The user navigates to the IAM sign-in URL and enters:
- **Account ID:** `367213325880`
- **IAM username:** `developer1`
- **Password:** (initial password provided by admin)

![IAM User Sign-In Page](assets/screenshots/13.png)

> **What you see:** The **IAM user sign in** page — distinct from the Root User sign-in page. It includes the Account ID field at the top, confirming which AWS account the user is signing into.

---

### Step D.2 — Complete the Mandatory Password Reset

Immediately after login, AWS redirects to the **Password reset** screen.

![Password Reset Screen](assets/screenshots/14.png)

> **What you see:** AWS notifies the user that their password *"has expired or requires a reset"*. The user must:
> 1. Enter their **Old Password** (the initial admin-set password)
> 2. Enter a **New Password** (must meet AWS complexity requirements)
> 3. **Confirm New Password** — a green `Matches` indicator appears when both entries are identical
> 4. Click **Confirm Password Change**

---

### Step D.3 — Access the Console with Scoped Permissions

After the password reset, the user lands on the AWS Console dashboard.

![Developer1 Console — Scoped Permissions](assets/screenshots/15.png)

> **What you see:** The console loads for `Developer1`, but several sections show **"Access denied"** errors:
> - ❌ Cost and usage — Access denied
> - ❌ AWS Health — No permissions
> - ❌ servicecatalog:ListApplications — Access denied
>
> **This is expected and correct.** The `Developers` group only has EC2 and S3 permissions. Any service outside that scope is blocked. This confirms least-privilege access is working as intended.

---

## Verification

Return to IAM as the Root User and confirm the final state:

### Users List

Navigate to **IAM → Users** to see all created users:

![Users List — Both Users Created](assets/screenshots/16.png)

> **What you see:**
> | Username | Groups | Password Age | Status |
> |---|---|---|---|
> | `Analyst1` | 1 (SOC-Analysts) | 22 minutes | ✅ Created |
> | `Developer1` | 1 (Developers) | Now | ✅ Created |

Both users are confirmed created, each assigned to exactly one group.

---

### Verification Checklist

Run through this before considering the setup complete:

- [ ] Root User MFA is enabled
- [ ] Root User has no active access keys
- [ ] `SOC-Analysts` group exists with correct policies attached
- [ ] `Developers` group exists with correct policies attached
- [ ] `Analyst1` is a member of `SOC-Analysts` only
- [ ] `Developer1` is a member of `Developers` only
- [ ] Both users have been forced to reset their passwords on first login
- [ ] IAM user sign-in URL has been shared with both users
- [ ] Credentials CSV has been stored securely or deleted after delivery

---

## Security Best Practices

| Practice | Why It Matters |
|---|---|
| **Never use Root User for daily tasks** | Root has unrestricted access — compromise = total account loss |
| **Enable MFA for all users** | Prevents account takeover even if passwords are leaked |
| **Assign permissions via Groups, not directly** | Easier to manage, audit, and scale |
| **Enforce password rotation** | Reduces risk from stolen or stale credentials |
| **Enable AWS CloudTrail** | Logs every IAM action for auditing and compliance |
| **Use Access Analyzer** | Identifies over-permissioned users and unused access |
| **Tag all IAM resources** | Supports governance, cost allocation, and auditing |
| **Review permissions quarterly** | Remove access no longer needed as roles change |

---

## Troubleshooting

| Issue | Resolution |
|---|---|
| **IAM user cannot sign in** | Verify the sign-in URL is account-specific. Check username spelling. Reset password from IAM → Users → Security credentials. |
| **"Access denied" errors in console** | Expected for services outside the group's policies. Update group permissions if broader access is genuinely needed. |
| **Password reset page appears on login** | Expected when "Users must create new password" is enabled. User completes the reset and gains full access. |
| **Cannot find a specific policy** | Use the search bar in the policy list. Filter by "AWS managed". For custom needs, go to IAM → Policies → Create policy. |
| **User not appearing in the correct group** | Go to IAM → User groups → [group name] → Users tab → Add users. |
| **Group shows no policies attached** | Click the group → Permissions tab → Add permissions → Attach policies. |

---

## Resources

- 📖 [AWS IAM Documentation](https://docs.aws.amazon.com/iam/index.html)
- 📖 [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- 📖 [AWS Managed Policies Reference](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/policy-list.html)
- 📖 [IAM Policy Simulator](https://policysim.aws.amazon.com/)

---

## Author

**Grace Emmanuel** — Cloud & Cybersecurity  
GitHub: [@CyberGracie](https://github.com/CyberGracie/CyberGracie)

---

> *This guide is part of a hands-on AWS security lab series. All screenshots are from a live AWS environment.*
