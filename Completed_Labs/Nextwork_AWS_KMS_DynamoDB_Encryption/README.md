# Encryption at Rest with AWS KMS: Customer-Managed Key for DynamoDB

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![AWS KMS](https://img.shields.io/badge/AWS_KMS-DD344C?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Amazon DynamoDB](https://img.shields.io/badge/Amazon_DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![IAM](https://img.shields.io/badge/AWS_IAM-DD344C?style=for-the-badge&logo=amazoniam&logoColor=white)
**Key Policies** · **Encryption at Rest** · **Key Lifecycle**

> Guided hands-on cloud project (NextWork, "Encrypt Data with AWS KMS"), completed Dec 2026. Built in a personal AWS Free Tier account.

## Scenario & Objective
Encrypted a DynamoDB table at rest with a customer-managed KMS key, then showed that an IAM user with full DynamoDB permissions still cannot read the data until the key policy names them as a key user.

## Architecture
| Resource | Name / Value | Purpose |
|----------|--------------|---------|
| KMS key | `nextwork-kms-key` (symmetric, Encrypt and decrypt) | Customer-managed key (CMK) protecting the table |
| Key administrator | IAM admin user | Manages the key's policy and lifecycle |
| DynamoDB table | `nextwork-kms-table`, partition key `id` (String) | Data store encrypted with the CMK |
| IAM user | `nextwork-kms-user` + `AmazonDynamoDBFullAccess` | Test identity with database rights but no key rights |

## Execution Methodology

### Phase 1: Create the customer-managed key
- In KMS, created a **symmetric** key with usage **Encrypt and decrypt**, alias `nextwork-kms-key`.
- Assigned the IAM admin user as both **key administrator** (manages lifecycle and policy) and **key user** (runs cryptographic operations).
- Reviewed the generated **key policy**: the console wizard turns the admin and user choices into JSON policy statements.

### Phase 2: Create and encrypt the DynamoDB table
- Created `nextwork-kms-table` with a String partition key `id` and waited for status **Active**.
- Under *Additional settings → Encryption → Manage encryption*, switched from the AWS-owned default to **"Stored in your account, and owned and managed by you"** and selected `nextwork-kms-key`.

| DynamoDB encryption option | Who controls the key | Visibility / audit |
|----------------------------|----------------------|--------------------|
| Owned by Amazon DynamoDB | AWS | None |
| AWS managed key (`aws/dynamodb`) | AWS, in your account | Visible, not configurable |
| **Customer managed key** (used here) | You | Full: key policy, rotation, disable, delete |

### Phase 3: Write data and confirm transparent decryption
- Created an item (`id = 1`) and viewed it in *Explore items* as the admin user.
- The item reads back in plaintext because DynamoDB decrypts on the caller's behalf when the caller is allowed to use the key (**transparent data encryption**).

### Phase 4: Test access with an unauthorized identity
- Created IAM user `nextwork-kms-user` with console access and the `AmazonDynamoDBFullAccess` managed policy, but **no** grant on the KMS key.
- As this user, *Explore items* on `nextwork-kms-table` fails with an access-denied error for **`kms:Decrypt`**: full DynamoDB rights do not let the user read the table.

### Phase 5: Grant key access through the key policy (secret mission)
- As key administrator, used **Add key users** on `nextwork-kms-key` to add `nextwork-kms-user`. This appends the user's ARN to the key policy's key-user statement:

```json
{
  "Sid": "Allow use of the key",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::<account-id>:user/nextwork-kms-user" },
  "Action": [
    "kms:Encrypt",
    "kms:Decrypt",
    "kms:ReEncrypt*",
    "kms:GenerateDataKey*",
    "kms:DescribeKey"
  ],
  "Resource": "*"
}
```

| Identity | DynamoDB permission | KMS key permission | Can read items |
|----------|---------------------|--------------------|----------------|
| IAM admin user | Yes | Key admin + key user | Yes ✅ |
| `nextwork-kms-user` (before) | `AmazonDynamoDBFullAccess` | None | No ❌ (`kms:Decrypt` denied) |
| `nextwork-kms-user` (after) | `AmazonDynamoDBFullAccess` | Key user | Yes ✅ |

### Phase 6: Teardown
- **Disabled** `nextwork-kms-key` to stop all cryptographic operations at once, then scheduled deletion (KMS enforces a 7 to 30 day waiting period).
- Deleted `nextwork-kms-table` and `nextwork-kms-user`, and removed the downloaded credentials CSV locally.

## Finding (RCA)
- **Symptom:** A user with `AmazonDynamoDBFullAccess` gets "access denied" when opening items in the encrypted table.
- **Investigation:** The console error names the missing action: `kms:Decrypt` on `nextwork-kms-key`.
- **Root Cause:** Reading a CMK-encrypted table needs two separate authorizations: the DynamoDB permission (IAM policy) **and** permission to use the key (KMS key policy). The user had only the first.
- **Fix:** The key administrator added the user as a key user, updating the key policy. Access is controlled at the key, not only at the database.

## Enterprise Remediation / Best Practices
- Use **customer-managed keys** for regulated data so key access, rotation and deletion stay under your control and every key use is logged in **CloudTrail**.
- **Separate duties:** key administrators manage the key, key users use it. In production one identity should not hold both roles.
- Grant key use to **roles** for applications and to groups of people, not to individual IAM users.
- Enable **automatic key rotation** on symmetric CMKs.
- **Disable before deleting:** disable the key and watch CloudTrail for failed `Decrypt` calls during the waiting period. Deleting a key makes all data encrypted under it unrecoverable.
- In production, keep **"require password reset at next sign-in"** and **MFA** on console users, and delete credential CSV files once used.

## Lessons Learned
- Encryption at rest with a CMK adds a second access-control layer: database permissions alone are not enough to read the data.
- Transparent encryption leaves the workflow unchanged for authorized users. The protection comes from the key policy, not from extra steps.
- The KMS console wizard writes the key policy for you. Reading the generated JSON shows exactly which principals can administer or use a key.
- Key deletion is deliberately slow (7 to 30 days) because it cannot be undone. Disabling the key first is the reversible test.

## Skills & Technologies
AWS, AWS KMS, Customer Managed Keys, Key Policies, Symmetric Encryption, Encryption at Rest, Transparent Data Encryption, Amazon DynamoDB, IAM, Least Privilege, Separation of Duties, Key Lifecycle Management, Cloud Security, Data Protection, AWS Free Tier
