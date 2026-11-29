# Stage 3 — Week 3: Amazon S3 Static Website Hosting, Versioning & Lifecycle Management

## Overview
This week focused on building and deploying a serverless personal portfolio on Amazon S3 in `us-east-1` (N. Virginia), automating deployments via the AWS CLI (`aws s3 sync`), protecting content against accidental overwrites with Bucket Versioning, and controlling storage costs with S3 Lifecycle rules.

## Live Portfolio & Architecture Details
- **Bucket Name:** `tz-portfolio-tanzeel-2026`
- **Region:** `us-east-1` (N. Virginia)
- **Bucket Website Endpoint:** `http://tz-portfolio-tanzeel-2026.s3-website-us-east-1.amazonaws.com`
- **Local Site Source:** [`./site/`](./site/) (`index.html` and `error.html`)

## Key Tasks Completed
- **Static Website Hosting:** Disabled "Block all public access" at the bucket level and configured S3 Static Website Hosting with `index.html` as the index document and `error.html` as the custom error document.
- **Least-Privilege Public Read Policy:** Attached a bucket policy allowing anonymous `s3:GetObject` reads on `arn:aws:s3:::tz-portfolio-tanzeel-2026/*` while keeping bucket-level listing (`s3:ListBucket`) denied to the public.
- **Responsive Single-Page Portfolio:** Built a clean, mobile-friendly HTML/CSS portfolio page showcasing current cloud, language, and tooling skills alongside project repositories.
- **CLI Deployment (`aws s3 sync`):** Automated publishing from local disk to S3 using:
  ```bash
  aws s3 sync ~/portfolio s3://tz-portfolio-tanzeel-2026 --delete
  ```
- **Versioning & Lifecycle Rule:** Enabled Bucket Versioning to retain object history across updates and created a lifecycle rule (`tz-expire-old-versions`) to permanently delete noncurrent versions after 30 days and clean up incomplete multipart uploads after 7 days.
- **IAM Billing Visibility & Teardown Verification:** Enabled IAM user/role billing access from the root account so `tz-admin` can audit month-to-date spend, and verified zero running EC2, RDS, or NAT Gateway resources.

## Bucket Policy (`PublicReadForWebsite`)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::tz-portfolio-tanzeel-2026/*"
    }
  ]
}
```

## Key Takeaways & Concepts
- **Objects & Keys:** An S3 object consists of the file data plus metadata, uniquely identified inside a bucket by its key (path/filename).
- **Object Read vs. Bucket Listing:** Granting `s3:GetObject` on `bucket-name/*` allows visitors to load specific web pages, whereas visiting the root REST endpoint (`http://tz-portfolio-tanzeel-2026.s3.amazonaws.com/`) returns `AccessDenied` because `s3:ListBucket` is not granted publicly.
- **HTTP vs. HTTPS:** S3 static website endpoints serve traffic over unencrypted HTTP only; custom domains with HTTPS require placing Amazon CloudFront in front of the bucket.
- **Versioning & Lifecycle Cost Control:** With versioning enabled, overwriting or deleting a file preserves previous versions (or inserts a delete marker). A 30-day noncurrent expiration rule prevents old versions from accumulating storage charges indefinitely.

## Evidence & Verification

### 1. Live S3 Static Portfolio
![Live S3 Portfolio](./screenshots/01-s3-live-portfolio.png)

### 2. S3 Bucket Policy (`s3:GetObject`)
![S3 Bucket Policy](./screenshots/02-s3-bucket-policy.png)

### 3. S3 Object Versioning Enabled
![S3 Object Versions](./screenshots/03-s3-object-versions.png)

### 4. S3 Lifecycle Rule (`tz-expire-old-versions`)
![S3 Lifecycle Rule](./screenshots/04-s3-lifecycle-rule.png)