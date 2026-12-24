# Day 23 – Advent of Cyber 2026

## Challenge overview

**Room:** IAM Home Alone

**Topic:** Cloud - AWS

**Difficulty:** easy

**Date completed:** 24 December 2026

## Objectives ##
- Enumerate IAM users, policies, and roles from the AWS Console
- Understand what IAM role assumption ("Switch Role") does and perform it
- Read objects out of an S3 bucket
- Use the Lambda console Test feature to run a function
# Study notes
## Core AWS IAM concepts
IAM (Identity and Access Management) controls who (identities) can do what (actions) on which resources in an AWS account.
Key identity types:
Users — long-term credentials for a person or service.
Roles — temporary credentials assumed by a user, service, or another account.
Groups — collections of users sharing the same policies.
Policies (JSON documents) define permissions: Effect (Allow/Deny), Action (e.g. s3:GetObject), Resource (what it applies to), optionally Condition.
Policies can be:
Managed (AWS-managed or customer-managed, attached/detached reusable documents), or
Inline (embedded directly on one user/group/role).
Switching users / assuming roles: sts:AssumeRole lets an identity temporarily become another role if trust policy allows it — this is central to privilege escalation paths, since a low-privilege user who can assume a more privileged role effectively becomes that role.
## Enumeration-first methodology (same pattern as Linux privesc)
Who am I?
aws sts get-caller-identity

Confirms the account ID, user/role ARN, and access key currently in use.

What can I do?
aws iam list-attached-user-policies --user-name <name>
aws iam list-user-policies --user-name <name>
aws iam get-user-policy --user-name <name> --policy-name <policy>

Enumerate attached managed policies and inline policies to see exactly which actions are allowed.

What roles exist, and can I assume any of them?
aws iam list-roles
aws iam get-role --role-name <name>

Check each role's trust policy (who is allowed to assume it) for an overly permissive principal (e.g. your user, or "*").

What other users/groups exist?
aws iam list-users
aws iam list-groups
aws iam list-groups-for-user --user-name <name>

## Common IAM privilege escalation patterns
iam:CreatePolicyVersion — if you can create a new version of a policy attached to yourself, you can set a version granting full admin access.
iam:SetDefaultPolicyVersion — if an older, more permissive policy version exists, you can roll back to it.
iam:AttachUserPolicy / AttachGroupPolicy / AttachRolePolicy — directly attach an admin-level managed policy (e.g. AdministratorAccess) to your own user, a group you're in, or a role you can assume.
iam:PutUserPolicy / PutGroupPolicy / PutRolePolicy — write a new inline policy granting broader access.
iam:CreateAccessKey — if you can create access keys for another (more privileged) user, you gain their effective permissions.
iam:AddUserToGroup — add yourself to a more privileged group.
sts:AssumeRole — if you can assume a role with broader permissions (overly permissive trust policy), you inherit that role's permissions for the session.
iam:UpdateAssumeRolePolicy — modify a role's trust policy to let your own user assume it, then assume it.
ec2:RunInstances / lambda / other services with an attached instance/execution role — launch a resource with a highly-privileged role attached, then extract/use its credentials.
iam:PassRole combined with a privileged action (e.g. passing a privileged role to a new Lambda function or EC2 instance you control) — a very common and realistic real-world misconfiguration.
Practical pattern: "switch users / practical" style room
