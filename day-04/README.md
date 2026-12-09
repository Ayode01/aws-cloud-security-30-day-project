# Day 4 — AWS Lab Security Baseline

## Objective
Create a record of my AWS lab's security settings using the evidence from Days 1–3. This gives me a starting point for spotting changes later.

## Environment
A free tier AWS account.

## Review Steps
1. Reviewed the Day 1 evidence: account plan, lab Region, and billing alerts.
2. Reviewed the Day 2 evidence: MFA and access keys on the root user.
3. Reviewed the Day 3 evidence: the IAM user's policy and group membership.
4. Recorded each setting in the baseline table below, with the screenshot that supports it.

## Baseline Findings

| Check | What I observed | Status | Last verified | Evidence |
|---|---|---|---|---|
| AWS plan | The account is on the free plan. The Free Tier page states that a free plan account does not get charged, and shows $129.82 in credits remaining. | Free plan | 2026-12-09 | [01-free-plan-free-tier.png](evidence/01-free-plan-free-tier.png) |
| Lab Region | The default Region is United States (N. Virginia) us-east-1. | Set | 2026-12-09 | [02-default-region-us-east-1.png](evidence/02-default-region-us-east-1.png) |
| Billing alerts | AWS Free Tier alerts are delivered to the root user email address, and CloudWatch billing alerts are delivered. | Configured | 2026-12-09 | [03-billing-alert-preferences.png](evidence/03-billing-alert-preferences.png) |
| Root MFA | One virtual MFA device is assigned, created on Tue Aug 25 2026. | Enabled | 2026-12-09 | [04-root-mfa-virtual-device.png](evidence/04-root-mfa-virtual-device.png) |
| Root access keys | There are no access keys (0). | None present | 2026-12-09 | [05-root-access-keys-none.png](evidence/05-root-access-keys-none.png) |
| IAM user policy | AdministratorAccess policy is attached directly to the user. | Attached directly | 2026-12-01 | [06-iam-user-administratoraccess-policy.png](evidence/06-iam-user-administratoraccess-policy.png) |
| IAM user group membership | The user does not belong to any groups. | No groups | 2026-12-01 | [07-iam-user-no-groups.png](evidence/07-iam-user-no-groups.png) |

## Priority Finding and Next Step
The first thing I would review is the account plan I am running on. Knowing the plan helps me manage the account properly, because I know what I can and cannot access.

Next step: after confirming the plan, set up budgets and billing alerts so I can manage the free credits I was given.

## Analyst Questions and Answers

**1. Why is a security baseline useful?**
A security baseline is the minimum level of security that should be implemented on a system, on data, or around processes. It gives a consistent set of procedures for how a system should be secured.

**2. What did you verify, and what is still unknown?**
I verified the AWS account plan, the lab Region, the billing alerts, MFA and access keys on the root user, and the IAM user's policy and group membership. All of this is verified with evidence.

**3. If you review the lab next week, what would you compare to tell whether anything changed?**
I would repeat the same seven checks and compare them against the baseline table above: the account plan, the default Region, the billing alerts, root MFA, root access keys, and the IAM user's attached policy and group membership. Any difference in the new screenshots would show that something changed.

## What I Learned
I learnt that setting up budgets, billing alerts, an IAM user, MFA on all users, and the necessary permissions and policies for users all serve as the security baseline when creating and configuring an AWS account.

## Limitations
- The baseline is based on screenshots, so it only shows each setting at the time it was captured.
- It only covers the seven checks in the table. Anything not listed was not reviewed.
- The "Last verified" dates are taken from the screenshot file names.
- The account identifier in the MFA screenshot is redacted.
