# Day 23 - IAM Home Alone 

## Setup
A locked-down AWS account, and one old temporary IAM user that still works. Learning objectives: enumerate IAM users, policies and roles; understand role assumption; read objects from S3; run a Lambda from the console Test tab.

## Evidence
- IAM users in the account: 6
- Temp user's group: LabReadOnly
- Temp user's policy: TempUserPolicy - iam:ListUsers, iam:GetUser, and sts:AssumeRole scoped to one role
- First role: PowerPlantAuditRole (trusts the temp user; s3:ListAllMyBuckets, s3:GetBucketLocation, s3:ListBucket and s3:GetObject on the one vault bucket)
- Bucket: wareville-powerplant-vault-<account>, four objects: ops-access.txt, password.txt, powerplant-status.txt, techo-notes.txt
- password.txt: TechoWasHere99
- ops-access.txt: PowerPlantOpsRole
- Second role: PowerPlantOpsRole (lambda:ListFunctions, lambda:GetFunction, lambda:GetFunctionConfiguration, lambda:InvokeFunction)
- Function: PowerPlantUnlock, input {"password": "..."}

## Analysis
A user is an identity with credentials. A role is an identity with permissions but no password; its trust policy names who may become it. Switch Role is the console form of sts:AssumeRole: your active permissions are swapped for the role's until you switch back or the session expires.

Nothing was exploited. Every hop was a permission someone granted:
1. The temp policy allowed assuming one role.
2. That role's trust policy named the temp user.
3. The audit role could read one bucket.
4. The bucket held the access code and the name of the next role.
5. The ops role could invoke the one function.
6. The function accepted the password from the same bucket.

The concentration is the finding: a secret and the pointer to the next identity sat in the same place the first role could read. An "audit" role with GetObject on a vault is already a naming mismatch.

## MITRE ATT&CK (my mapping, not the room's)
- T1078.004 Valid Accounts: Cloud Accounts
- T1087.004 Account Discovery: Cloud Account
- T1069.003 Permission Groups Discovery: Cloud Groups
- T1548.005 Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access
- T1098.003 Account Manipulation: Additional Cloud Roles
- T1530 Data from Cloud Storage
- T1648 Serverless Execution

## Verdict
Privilege escalation in cloud is usually identity configuration, not a code bug. Temporary credentials limit how long a session lasts, not how far it reaches.

## Solution
1. Enumerated IAM users: 6.
2. Read TempUserPolicy, found sts:AssumeRole scoped to PowerPlantAuditRole.
3. Assumed PowerPlantAuditRole and listed the vault bucket.
4. Read password.txt (TechoWasHere99) and ops-access.txt (PowerPlantOpsRole).
5. Assumed PowerPlantOpsRole and listed Lambda functions.
6. Invoked PowerPlantUnlock with the access code: ACCESS GRANTED.
7. Flag: THM{th3_f1n4l_sh0wd0wn}

## What I learned
- A role is not a user: no password, only a trust policy.
- Escalation can be entirely legitimate configuration.
- One readable bucket is enough when it holds a secret and the next identity.
- Detection lives in identity logs: AssumeRole chains, first-time role use, vault reads, function invocations.
- Naming is not a control.

## Appendix - the sequence
- aws sts get-caller-identity - confirm the account
- aws iam list-users - 6 users
- aws iam list-groups-for-user - LabReadOnly
- aws iam get-policy-version TempUserPolicy - ListUsers, GetUser, AssumeRole
- aws iam list-roles --query "Roles[?starts_with(RoleName,'PowerPlant')]" - PowerPlantAuditRole
- aws sts assume-role --role-arn .../PowerPlantAuditRole - session one
- aws s3 ls s3://wareville-powerplant-vault-<account>/ - four objects
- aws s3 cp .../password.txt - - TechoWasHere99
- aws s3 cp .../ops-access.txt - - PowerPlantOpsRole
- aws sts assume-role --role-arn .../PowerPlantOpsRole - session two
- aws lambda invoke --function-name PowerPlantUnlock --payload '{"password":"TechoWasHere99"}' - ACCESS GRANTED and the flag
