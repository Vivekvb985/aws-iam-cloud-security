<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Cloud Security with AWS IAM

**Project Link:** [View Project](https://nextwork.ai/projects/51a5fd24-7458-58a6-8653-9b90119a0e4a)  
**Author:** Vivek V B  
**Time Taken:** ~1.5 hours  

---

## Overview

This project demonstrates how to control access in AWS using **IAM policies, users, user groups, resource tags, and an account alias**. The goal is to practice foundational cloud security by giving a new intern restricted access to a development Amazon EC2 instance while blocking access to production resources, and verifying those permissions both in the AWS Management Console and with the **AWS IAM Policy Simulator**.

### Services & Concepts Used
- **AWS Services:** Amazon EC2, AWS IAM
- **Key Concepts:** Resource tags, JSON IAM policies (`Effect`, `Action`, `Resource`, tag-based conditions), AWS account alias, IAM users and user groups, and the IAM Policy Simulator

---

## Implementation Steps

### 1. Launch & Tag EC2 Instances
Two Amazon EC2 instances were launched and organized using `Name` and `Env` tags for resource filtering and access control:

| Instance `Name` | `Env` Tag | Purpose |
| :--- | :--- | :--- |
| `nextwork-prod-vivek` | `production` | Production instance (restricted) |
| `nextwork-dev-vivek` | `development` | Development instance (accessible to intern) |

![Tags](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_2e0e5a5d)

---

### 2. Create a Tag-Based IAM Policy (`NextWorkDevEnvironmentPolicy`)
A custom JSON IAM policy (`NextWorkDevEnvironmentPolicy`) was created to enforce least-privilege access for the intern:
- **Effect, Action, and Resource:** `Effect` allows or denies an operation, `Action` defines the permitted or blocked API operation, and `Resource` specifies which AWS resources the rule applies to.
- **Policy Behavior:**
  - Allows EC2 actions on resources tagged with `Env=development`.
  - Allows viewing instance information for any EC2 instance.
  - Explicitly denies creating or deleting tags on any instance.

![My JSON Policy](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_1c864649)

---

### 3. Configure an AWS Account Alias
An **account alias** was configured in the IAM dashboard (taking ~30 seconds) so the AWS Management Console sign-in URL uses a readable nickname instead of the numeric AWS account ID.

![Account Alias](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_0eb4439b)

---

### 4. Set Up IAM User Group & IAM User
- Created the **`nextwork-dev-group`** IAM user group and attached `NextWorkDevEnvironmentPolicy` so all group members inherit the same permissions from one place.
- Created a dedicated **IAM user** for the intern instead of sharing root or full-access credentials.
- Sign-in details for an IAM user can be shared either by emailing sign-in instructions or by downloading the `.csv` credentials file.

---

### 5. Test Access as the Intern IAM User
After signing into the AWS Management Console as the intern's IAM user:
- **Console Dashboard:** Access was denied to unrelated panels on the main AWS Console dashboard because permissions were scoped strictly to the development EC2 environment.

![Logging in as an IAM User](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_6f2ab446)

- **Stopping the Production Instance (`nextwork-prod-vivek`):** Blocked with a red *"You are not authorized to perform this operation"* banner, leaving the `Env=production` instance running.

![Testing IAM Policies - Production Denied](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_0e7a9d6a)

- **Stopping the Development Instance (`nextwork-dev-vivek`):** Succeeded, with the instance state transitioning from `stopping` to `stopped`.

![Testing IAM Policies - Development Allowed](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_1811801c)

---

### 6. Verify Permissions with the IAM Policy Simulator
To safely test policy rules without affecting live EC2 instances, the **AWS IAM Policy Simulator** was run against `nextwork-dev-group` for `StopInstances` and `DeleteTags`:
1. **All Resources (`*`):** Both `StopInstances` and `DeleteTags` were initially denied because `StopInstances` requires the `Env=development` tag condition and `DeleteTags` is explicitly denied.
2. **Scoped to `development` Tag:** Adding `development` in the `StopInstances` instance tag parameter changed `StopInstances` to **Allowed**, while `DeleteTags` remained **Denied** as intended.

![IAM Policy Simulator](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_069d8a621)

---

## Reflection
- **Key Challenge:** Understanding how JSON policy conditions restrict access based on resource tags, and why the Policy Simulator initially denied `StopInstances` until the `development` tag condition was specified.
- **Takeaway:** Hands-on testing by signing in as the restricted IAM user confirmed that production access was blocked while development operations worked as expected.
- **Future Idea:** Exploring debugging techniques for common IAM permission errors and multi-condition policies (such as requiring MFA).
