# PRJ007 - Enable Versioning and MFA Delete on an S3 Bucket

## Overview
[This project](https://medium.com/@jayfrenchcloud/how-to-use-mfa-delete-with-aws-s3-b77a468b1e98) demonstrates how to create an Amazon S3 bucket with versioning enabled and MFA delete configured. Versioning keeps every change to an object, allowing you to recover from accidental overwrites or deletions. MFA delete adds an extra layer of protection by requiring multi factor authentication for permanent deletes and changes to versioning settings. Together, they turn a basic S3 bucket into a secure, resilient storage solution.

## AWS Services Used
- **Amazon S3**: Stores the objects and supports versioning and MFA delete.
- **IAM**: Manages identities and permissions for normal read/write access.
- **Root Account with MFA**: Required to enable MFA delete.
- **AWS Config** *(optional)*: Monitors that versioning remains enabled and optionally enforces MFA delete.
- **AWS CloudTrail** *(optional)*: Records access and changes for auditing.

## Architecture
The architecture is simple and focused on security:
1. An Amazon S3 bucket with versioning turned on.
2. MFA delete enabled at the bucket level via the API or CLI, requiring the root account with MFA.
3. IAM users and roles granted least privilege for day to day operations.
4. Optional AWS Config rule to ensure versioning and MFA delete remain enabled.
5. Optional CloudTrail logging for visibility into all object and bucket changes.

**Mental Model**: Imagine S3 as a filing cabinet with a built-in time machine. Versioning stores every past draft of your files. MFA delete locks the shredder so only someone with the right key (MFA) can permanently remove a version.

## Key Learning Outcomes
- Understanding how S3 versioning works and when to use it.
- Learning the purpose and process of enabling MFA delete.
- Recognizing the importance of building recovery and security features into storage from day one.
- Applying IAM best practices by separating daily-use permissions from high-privilege actions.

## Testing
- Upload a file, modify it, and verify multiple versions appear in the S3 console.
- Attempt to permanently delete a version without MFA (should fail).
- Use the API or CLI with MFA parameters to delete a version (should succeed).

## Cleanup
- Delete all object versions and delete markers from the bucket.
- Remove the bucket after confirming it is empty to avoid storage charges.
- Consider disabling or removing MFA delete only if this bucket is no longer required for secure storage.

## Optional Enhancements
- Enable S3 Object Lock for compliance-grade retention.
- Set up CloudWatch alarms for attempted deletes or versioning changes.
- Add a documented “break glass” procedure for the root MFA device holder.

---

*Part of the 52 AWS Projects in 52 Weeks challenge.*


