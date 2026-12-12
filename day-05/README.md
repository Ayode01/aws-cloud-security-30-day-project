# Day 5 — AWS Lab Architecture and Risks

## Objective

Draw a simple diagram of my planned AWS lab and identify three risks to address before deployment.

**Baseline**
- Lab region: United States (N. Virginia) `us-east-1`
- IAM user permissions: `AdministratorAccess` policy

## Lab Architecture

![Fig 1: AWS lab architecture diagram](evidence/01-aws-lab-architecture-diagram.png)

*Fig 1: The current AWS lab architecture.*

Legend used in the diagram:
- **[Existing]** = confirmed in console today
- **[Planned]** = designed, not yet built
- **[Not verified]** = believed true, not yet checked

**Existing:** the AWS account, the IAM identity (admin/lab user) with MFA on it, and managing resources from the AWS console.

**Planned:** Region `us-east-1`, a VPC (`10.0.0.0/16`), a subnet (`10.0.1.0/24`), a security group (inbound: SSH only from my IP), an EC2 instance, and a private S3 bucket with Block Public Access ON. The S3 bucket sits outside the VPC but inside the Region.

**Evidence**

![Fig 2: IAM permissions policy attached to the IAM identity](evidence/02-iam-user-permissions-administratoraccess.png)

*Fig 2: The permissions policy attached to the IAM identity (`AdministratorAccess`).*

![Fig 3: MFA device assigned to the IAM identity](evidence/03-iam-user-mfa-virtual-device.png)

*Fig 3: The MFA device assigned to the IAM identity.*

## Risk Assessment

| Area | What could go wrong | Observed or hypothetical | Proposed control | How I would verify it |
|---|---|---|---|---|
| **IAM permissions** (protecting the IAM identity that manages every Planned resource) | MFA protects against a stolen password, but it cannot limit what the identity can do once signed in. With broad permissions like `AdministratorAccess`, a hijacked session could give an attacker control of the whole account: launching instances, reading S3 buckets, opening security groups, or deleting resources. | **Observed.** Fig 2 shows the `AdministratorAccess` policy attached, and Fig 3 shows the MFA device assigned. | Replace the policy so the identity has only the permissions it needs to complete its tasks. | Check the Permissions tab and confirm the attached policy matches what I intended. |
| **Network access** (protecting the EC2 instance and the security group around it) | If the security group allowed inbound SSH from `0.0.0.0/0`, anyone on the internet could connect. If the instance were compromised, the attacker could do anything the IAM policy allows, including reaching the S3 bucket. | **Hypothetical.** The VPC, subnet, security group and EC2 instance are all Planned. | Restrict inbound SSH (port 22) to my IP. | Check the Inbound rules tab: the source is my IP and not `0.0.0.0/0`. Then try connecting from another IP address and confirm it is refused. |
| **S3 access** (protecting the private S3 bucket) | S3 is a regional service and not part of the VPC, so security groups do not protect it. If the bucket policy is misconfigured or public access is not blocked, objects could be exposed to the internet. An over-permissive IAM policy could also let an attacker read or delete data. | **Hypothetical.** The S3 bucket is Planned. | Turn on Block Public Access at the bucket level, make sure ACLs are disabled, and grant access only through scoped IAM policies. | On the bucket's Permissions tab, confirm all four Block Public Access settings show "On" and the bucket is not labelled "Public". |

## Priority Finding

**IAM permissions.** This is the risk I would address first before deployment. If the identity is given only the permissions it needs, an attacker who compromises the account can do much less. This is also the only one of the three risks that is observed (Fig 2 and Fig 3) rather than hypothetical.

## Analyst Questions and Answers

**1. Which risk would you address first before deployment, and why?**

I would address the IAM permissions risk first. Assigning the identity only the permissions it needs restricts what an attacker could do if the account were compromised.

**2. Which control is already supported by evidence, and which still needs verification?**

MFA has been assigned to the IAM identity, and this is supported by evidence (Fig 3). The IAM permissions still need to be verified, because the policy attached to the identity is `AdministratorAccess` (Fig 2).

**3. What would you need to see before saying the planned EC2 instance is reachable from the internet?**

I would need to see the security group's inbound settings. If they allow SSH from `0.0.0.0/0`, meaning anyone on the internet could attempt to connect, then I can conclude the EC2 instance is reachable from the internet.

## What I Learned

- MFA protects against a stolen password, but it does not limit what an identity can do once signed in.
- Labelling components as Existing or Planned shows which risks are observed and which are hypothetical.
- Security groups do not protect S3 buckets. S3 is a regional service, so it depends on bucket-level settings and IAM policies.
- I cannot say the EC2 instance is reachable from the internet until I have seen the security group's inbound rules.

## Limitations

- Only the IAM permissions policy and the MFA device are supported by screenshots. The network and S3 risks are hypothetical because those resources are Planned and not yet built.
- The verification steps above describe what I would check later. I have not carried them out.
