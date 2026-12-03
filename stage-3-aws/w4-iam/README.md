# Stage 3 — Week 4: IAM Least-Privilege Roles, CloudTrail & Pre-Midterm Shutdown

## Overview
This module demonstrates replacing long-term static credentials on EC2 with an **IAM Instance Profile (Role)** scoped to least-privilege S3 permissions, auditing API calls in **AWS CloudTrail**, and executing a full cost-control teardown ahead of 5th-semester midterms.

## Architecture & Security Design
- **Custom Policy (`tz-s3-portfolio-rw`):** Defined in [`policy.json`](./policy.json), granting `s3:ListBucket` on `arn:aws:s3:::tz-portfolio-tanzeel-2026` and `s3:GetObject` / `s3:PutObject` exclusively on `arn:aws:s3:::tz-portfolio-tanzeel-2026/*`.
- **EC2 Service Role (`tz-ec2-s3-role`):** Configured with a trust policy allowing `ec2.amazonaws.com` to assume the role and fetch temporary credentials via the Instance Metadata Service (IMDS), eliminating `~/.aws/credentials` on the server.
- **Pre-Midterm State:** Tracked in [`STATE.md`](./STATE.md) to verify zero running compute or database resources during exam week.

## Verification Tests (`tz-web-3`)
1. **No Stored Credentials:** `ls ~/.aws` returned `No such file or directory`.
2. **Scoped Bucket Access (`aws s3 ls s3://tz-portfolio-tanzeel-2026`):** Succeeded and listed `index.html` and `error.html`.
3. **Least-Privilege Boundary (`aws s3 ls`):** Failed with `AccessDenied` (`ListAllMyBuckets`), confirming the role cannot enumerate other buckets in the account.
4. **Assumed Role Identity (`aws sts get-caller-identity`):** Returned `arn:aws:sts::<account-id>:assumed-role/tz-ec2-s3-role/<instance-id>`.
5. **CloudTrail Audit:** Verified the `RunInstances` event in CloudTrail Event History attributed `tz-web-3` creation to `tz-admin`.

## Evidence & Screenshots

### 1. IAM Role Attached Permissions (`tz-s3-portfolio-rw`)
![IAM Role Permissions](./screenshots/01-iam-role-permissions.png)

### 2. IAM Role Trust Relationship (`ec2.amazonaws.com`)
![IAM Role Trust Policy](./screenshots/02-iam-role-trust.png)

### 3. EC2 CLI Verification (Least Privilege & Assumed Role)
![EC2 Role S3 Tests](./screenshots/03-ec2-role-s3-tests.png)

### 4. CloudTrail `RunInstances` Audit Event (`tz-admin`)
![CloudTrail RunInstances](./screenshots/04-cloudtrail-runinstances.png)
