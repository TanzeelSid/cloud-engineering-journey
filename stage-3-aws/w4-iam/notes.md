# AWS IAM notes (Stage 3)

Read through "Security best practices in IAM" and skimmed "Policies and permissions in IAM" on the AWS docs. Writing down the main terms so I don't forget them.

## The basics

**User**
A single identity for a real person or an app. It has long-term credentials, so a password, access keys, or both. These don't expire on their own, which is why they need more care.

**Group**
Just a bundle of users. Instead of giving the same permissions to ten people one by one, I attach them to the group once and everyone in it gets them.

**Role**
Kind of like a user, but with no password or access keys of its own. Something trusted (an AWS service like EC2 or Lambda, for example) *assumes* the role and gets temporary credentials that expire. That's the safer option for services.

**Policy**
A JSON document that says what is allowed or denied, and on which AWS resources. Policies are what actually carry the permissions. Users, groups and roles just have them attached.

**Least privilege**
Only give the permissions that are needed for the task. Nothing extra. Easy to skip when I'm in a hurry, but it's the main security habit AWS keeps pushing.

## Mnemonic: P-A-R

Every statement in a policy answers three things:

- **P**rincipal: who is it for?
- **A**ction: what are they allowed (or not allowed) to do? (the API call)
- **R**esource: on which thing? (identified by its ARN)

If I'm ever stuck reading a policy, I'll go through it as P, A, R.

## Quick recap

- user = person/app with long-term credentials
- group = many users, one set of permissions
- role = temporary credentials, assumed by a trusted service
- policy = JSON permissions document
- least privilege = only what's needed, nothing more
