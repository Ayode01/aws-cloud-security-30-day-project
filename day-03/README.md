# Day 3: AWS IAM Permissions and Least Privilege

## Objective

Understand how AWS controls what an IAM user is allowed to do, and investigate the permissions assigned to my existing IAM user.

## Environment

A free tier AWS account

## Investigation Steps

### Part 1: Investigate My IAM User

I signed in to my IAM user, navigated to the IAM section, and then to the IAM Users section.

![Fig 1: AWS console homepage](evidence/01-console-home.png)

**Fig 1** shows the AWS console homepage of the IAM user.

![Fig 2: IAM dashboard](evidence/02-iam-dashboard.png)

**Fig 2** shows the IAM dashboard page.

![Fig 3: IAM users page](evidence/03-iam-users-list.png)

**Fig 3** shows the IAM users page.

After navigating to the IAM users page, I selected the existing IAM user, went to the Permissions tab and viewed the existing permissions.

![Fig 4: Permissions attached to the IAM user](evidence/04-user-permissions-administratoraccess.png)

**Fig 4** shows the permissions that have been created and attached to the IAM user.

According to Fig 4, there is a permission policy (AdministratorAccess) attached directly to the IAM user.

![Fig 5: User groups tab](evidence/05-user-groups-none.png)

**Fig 5** shows the User groups tab.

According to Fig 5, there are no user groups or attached policies.

### Part 2: Understand the Permissions

In the Permissions tab of the IAM user, I opened one of the policies attached to the user and inspected its permissions.

![Fig 6: AdministratorAccess policy attached directly to the IAM user](evidence/04-user-permissions-administratoraccess.png)

**Fig 6** shows the policy (AdministratorAccess) that is directly attached to the IAM user.

![Fig 7: AdministratorAccess policy summary showing 492 of 492 services](evidence/06-administratoraccess-policy-summary-492-services.png)

**Fig 7** shows the number of permissions that have been enabled in the AdministratorAccess policy; that is, the user is allowed to access all the AWS services.

I also needed to identify:

- Effect: Allow or Deny
- Action: Which AWS operations are covered?
- Resource: Which resources are covered?

To answer these, in the Permissions tab of the selected policy I viewed the permissions in JSON format.

![Fig 8: AdministratorAccess policy in JSON format](evidence/07-administratoraccess-policy-json.png)

**Fig 8** shows the Effect, Action, and Resource sections of the policy selected.

Interpreting Fig 8, the AdministratorAccess policy allows the user to access all the AWS services and carry out any operations on them.

As shown in Fig 8, the "*" symbol in the Action and Resource sections indicates the user has full access to all AWS services.

## Observed Permissions

- Abuse Signal API
- Account
- EC2
- EC2 instance connect
- CloudTrail
- S3 and the rest of the 492 AWS services

## Part 3: Least Privilege Assessment

**Does this user have more permissions than necessary?**

For an IAM user, it depends on what the role of the user is. It is only by knowing the role of the user that we can determine if the permissions are more than necessary. However, as this is lab work, I will need to be able to access any service, so based on that, the permissions are necessary.

**Is AdministratorAccess present?**

Yes, it is. That is the policy that the IAM user is working on.

**Could a compromised IAM user misuse these permissions?**

Yes, he could. These permissions have given the IAM user full access to all AWS services, so if the user is compromised, the attacker could do anything as per the permissions.

**What permissions would actually be necessary for my current lab work?**

For my current lab work, I would only need permission to be able to view the IAM section of the AWS account.

## Part 4: Analyst Thinking

**1. What is an IAM policy?**

An IAM policy is what tells a user what he or she can do in an AWS account. It is based on this policy that the user can operate in an AWS account.

**2. What is the difference between authentication and authorization?**

Authentication has to do with verifying the identity of a user, whether the user is an authorised person or not. Authorization has to do with the particular things the user is allowed to do, whether the user is allowed to access a particular service or not. They are not the same thing, but they work together.

**3. What does AdministratorAccess allow?**

AdministratorAccess policy allows the user to be able to fully access and operate any AWS service.

**4. What does least privilege mean?**

Least privilege is a principle in cybersecurity that states that a user, an identity or a system should only be permitted to do what they need to do for their role and nothing more.

**5. Why is attaching AdministratorAccess to every IAM user dangerous?**

Because the IAM user will be able to access any service or resource and will be able to operate in that service or resource beyond what he should be able to. The AdministratorAccess policy gives the IAM user the capacity to do more than he is expected to do and if the user is then compromised, the attacker will inherit the permissions and he will be able to cause more harm than normal if the IAM user had been assigned a policy that was just related to his role.

**6. If an attacker compromises an IAM user with administrative permissions, what could the attacker potentially do?**

The attacker could change certain settings that shouldn't be changed. For example, he could access S3 buckets that only users with administrative privileges can access, and such buckets hold very critical information, like API keys, secret credentials and various other information that is critical to the operations of the business.

The attacker could also turn off logging and monitoring settings and thus be able to perform certain malicious actions which now cannot be tracked.

**7. What permissions did I actually observe on my IAM user?**

- Abuse Signal API
- Account
- EC2
- EC2 instance connect
- CloudTrail
- S3 and the rest of the 492 AWS services

## What I Learned

- A normal IAM user should not carry an AdministratorAccess policy because the policy has very broad permissions. Instead that user should have a policy that permits him to use the services and resources that are related to his role.
- AdministratorAccess policy by default enables whatever identity it is attached to to operate on an administrative level.
- Attaching AdministratorAccess to an identity poses critical risks.

## Evidence

All screenshots are in the [`evidence`](evidence/) folder.
