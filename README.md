# AWS-IAM-Security

## Project Overview

This project demonstrates AWS Identity and Access Management (IAM) security practices by creating users, groups, policies, and roles.

The objective was to implement **role-based access control (RBAC)** and follow the AWS **least privilege security principle**.

---

# Architecture Diagram

![IAM Architecture](architecture/iam-architecture.png)

---

# AWS Services Used

- AWS IAM
- Amazon EC2
- Amazon S3
- AWS CLI

---

# Implementation Steps

## 1. IAM Groups Created

### Developers Group

Purpose:
Provide developers with read-only access to S3 resources.

Attached Policy:


AmazonS3ReadOnlyAccess


Permissions:

✅ View S3 buckets  
✅ Read S3 objects  

Restrictions:

❌ Cannot delete objects  
❌ Cannot create buckets  
❌ Cannot modify permissions  


---

### Admins Group

Purpose:
Provide administrative access for AWS management.

Attached Policy:


AdministratorAccess


Permissions:

Full AWS access.

---

# 2. IAM Users Created

## developer-user

Assigned Group:


Developers


Access:


AmazonS3ReadOnlyAccess


---

## admin-user

Assigned Group:


Admins


Access:


AdministratorAccess


---

# 3. IAM Role Implementation

Created IAM Role:


EC2-S3-ReadOnly-Role


Trusted Entity:


AWS EC2 Service


Attached Policy:


AmazonS3ReadOnlyAccess


Purpose:

Allow EC2 instances to access S3 securely without storing AWS access keys.

---

# Secure Access Flow


EC2 Instance

  |
  |
  v

IAM Role
EC2-S3-ReadOnly-Role

  |
  |
  v

AmazonS3ReadOnlyAccess

  |
  |
  v

Amazon S3 Bucket
s3bucket-2026


---

# Validation Test

Connected to EC2 instance:

```bash
ssh ec2-user@<public-ip>

Executed:

aws s3 ls

Result:

2026-06-17  s3bucket-2026
