# Stage 3 — Pre-Midterm Infrastructure State (Dec 3, 2026)

## Active Resources (Retained)
- **Amazon S3 Bucket:** `tz-portfolio-tanzeel-2026` (`us-east-1`) — Static portfolio website with Bucket Versioning enabled and 30-day noncurrent version expiration lifecycle rule (`tz-expire-old-versions`). Cost: < $0.01/month.
- **IAM User & Guardrails:** `tz-admin` (with MFA), root MFA enabled, monthly cost budget `tz-monthly-10usd` (80% alert threshold, credits excluded).
- **IAM Policy & Role:** `tz-s3-portfolio-rw` (least-privilege S3 policy) and `tz-ec2-s3-role` (EC2 service role).
- **EC2 Key Pair:** `tz-key` (`~/.ssh/tz-key.pem`, free to retain).

## Deleted / Terminated Resources (Zero Ongoing Compute/DB Cost)
- **EC2 Instances:** `tz-web-1`, `tz-web-2`, and `tz-web-3` all **Terminated**.
- **Security Groups:** `tz-web-sg` deleted.
- **Databases & Networking:** Zero RDS instances, zero Elastic IPs, and zero NAT gateways active.

## Next Step & Post-Midterm Restart Checklist
- **Target Restart Date:** **Wed 16 Dec 2026 — Week 6: RDS MySQL and Python**
- **Re-Entry Reminders:**
  1. Run `aws sts get-caller-identity` to verify CLI credentials and region (`us-east-1`).
  2. Check **Billing & Cost Management → Credits** and month-to-date spend before launching RDS.
  3. Check your current public IPv4 address (and account for PTCL CGNAT routing) before configuring security group inbound rules (`My IP`).
