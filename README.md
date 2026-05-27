# TaskMaster Pro — Full Stack Task Management on AWS

> Project implementasi full-stack task management berbasis cloud menggunakan AWS Console, React, DynamoDB, S3, CloudFront, Amplify, dan GitHub Actions.

---

# Deskripsi Project

TaskMaster Pro merupakan aplikasi task management sederhana berbasis cloud yang dibangun menggunakan pendekatan modern full-stack architecture di AWS.

Project ini berfokus pada:

- AWS Infrastructure Setup
- Cloud Deployment
- Frontend Hosting
- CI/CD Automation
- Static Web Hosting
- Object Storage
- CDN Distribution
- NoSQL Database Management

Frontend dibangun menggunakan React dan dideploy secara otomatis menggunakan GitHub Actions ke AWS S3 serta didistribusikan melalui CloudFront CDN.

---

# Tujuan Pembelajaran

Project ini dibuat untuk mempelajari implementasi layanan cloud AWS secara langsung menggunakan kombinasi AWS Console dan automation sederhana.

Beberapa materi yang dipelajari:

- IAM Roles & Policies
- DynamoDB Table Design
- S3 Static Website Hosting
- CloudFront CDN Distribution
- AWS Amplify
- GitHub Actions CI/CD
- Frontend Deployment Workflow
- React Application Deployment
- Cloud Infrastructure Management

---

# Arsitektur Sistem

```text
GitHub Repository
        │
        │ Push Code
        ▼
GitHub Actions CI/CD
        │
        │ AWS CLI Deploy
        ▼
┌─────────────────────────────────────────────┐
│                AWS Cloud                    │
│                                             │
│  ┌──────────────┐    ┌──────────────────┐   │
│  │     S3       │    │   DynamoDB       │   │
│  │ Static Host  │    │  Tasks Database  │   │
│  └──────┬───────┘    └──────────────────┘   │
│         │                                   │
│         ▼                                   │
│  ┌──────────────────────┐                   │
│  │     CloudFront       │                   │
│  │   Global CDN Layer   │                   │
│  └──────────┬───────────┘                   │
│             │                               │
│             ▼                               │
│        End Users                            │
│                                             │
└─────────────────────────────────────────────┘
```

---

# Teknologi yang Digunakan

| Teknologi | Fungsi |
|---|---|
| React.js | Frontend application |
| AWS S3 | Static website hosting |
| AWS CloudFront | CDN distribution |
| AWS DynamoDB | NoSQL database |
| AWS IAM | Access management |
| AWS Amplify | Frontend deployment |
| GitHub Actions | CI/CD automation |
| AWS CLI | Deployment automation |

---

# Struktur Project

```bash
taskmaster-pro/
│
├── public/
├── src/
│   ├── App.js
│   ├── App.css
│   └── index.js
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── deploy.sh
├── package.json
├── README.md
└── assets/
```

---

# AWS Infrastructure Overview

## Services yang Digunakan

| Service | Kegunaan |
|---|---|
| IAM | Authentication & permissions |
| DynamoDB | Task database |
| S3 | Frontend hosting & attachments |
| CloudFront | CDN & HTTPS delivery |
| Amplify | Frontend application management |
| GitHub Actions | Automatic deployment |

---

# Phase 1 — IAM Setup

## Membuat IAM User

Buka:

```text
AWS Console → IAM → Users → Create User
```

### Konfigurasi

| Parameter | Value |
|---|---|
| Username | taskmaster-github-actions |
| Access Type | Programmatic Access |

---

## Permissions

Attach policy berikut:

```text
AmazonS3FullAccess
AmazonDynamoDBFullAccess
CloudFrontFullAccess
AWSAmplifyFullAccess
```

---

## Output Credentials

Download file CSV dan simpan:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

Credentials ini akan digunakan untuk GitHub Actions Secrets.

---

# Phase 2 — DynamoDB Setup

## Tasks Table

Buka:

```text
AWS Console → DynamoDB → Create Table
```

### Konfigurasi

| Parameter | Value |
|---|---|
| Table Name | TaskMaster-Tasks |
| Partition Key | userId |
| Sort Key | taskId |
| Capacity Mode | On-Demand |

---

## Global Secondary Index

### StatusIndex

| Parameter | Value |
|---|---|
| Partition Key | userId |
| Sort Key | status |

---

### DateIndex

| Parameter | Value |
|---|---|
| Partition Key | userId |
| Sort Key | createdAt |

---

## Users Table

| Parameter | Value |
|---|---|
| Table Name | TaskMaster-Users |
| Partition Key | userId |

### Additional GSI

| Index Name | Partition Key |
|---|---|
| EmailIndex | email |

---

# Phase 3 — S3 Setup

## Frontend Bucket

| Parameter | Value |
|---|---|
| Bucket Name | taskmaster-frontend-[id] |
| Region | us-east-1 |
| Versioning | Enabled |

---

## Attachments Bucket

| Parameter | Value |
|---|---|
| Bucket Name | taskmaster-attachments-[id] |
| Region | us-east-1 |
| Versioning | Enabled |

---

# Static Website Hosting

Buka:

```text
S3 → Properties → Static Website Hosting
```

### Konfigurasi

| Parameter | Value |
|---|---|
| Index Document | index.html |
| Error Document | error.html |

---

# S3 CORS Configuration

Gunakan konfigurasi berikut pada attachments bucket:

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "PUT", "POST", "DELETE"],
    "AllowedOrigins": ["*"],
    "MaxAgeSeconds": 3000
  }
]
```

---

# Lifecycle Policy

Lifecycle digunakan untuk menghemat storage cost.

## Rules

| Time | Storage Tier |
|---|---|
| 30 Days | Standard-IA |
| 90 Days | Glacier Flexible Retrieval |

---

# Phase 4 — CloudFront Setup

## Create Distribution

Buka:

```text
AWS Console → CloudFront → Create Distribution
```

---

## Origin Configuration

| Parameter | Value |
|---|---|
| Origin Domain | S3 Website Endpoint |
| Protocol | HTTP Only |

---

## Cache Behavior

| Parameter | Value |
|---|---|
| Viewer Protocol Policy | Redirect HTTP to HTTPS |
| Allowed Methods | GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE |

---

## Additional Settings

| Parameter | Value |
|---|---|
| Price Class | Use All Edge Locations |
| Default Root Object | index.html |

---

# Phase 5 — Amplify Setup

## Create Amplify App

Buka:

```text
AWS Console → Amplify → Create App
```

---

## Konfigurasi

| Parameter | Value |
|---|---|
| App Name | TaskMaster-Pro |
| Environment | dev |

---

# Manual Deployment

Upload file frontend sederhana untuk testing deployment awal.

Frontend sementara digunakan untuk memastikan:

- Amplify berjalan normal
- S3 hosting aktif
- CloudFront terhubung
- Deployment pipeline bekerja

---

# Phase 6 — GitHub Actions Setup

## Inisialisasi Repository

```bash
mkdir taskmaster-pro

cd taskmaster-pro

git init
```

---

## Create React Application

```bash
npx create-react-app .

npm install aws-amplify @aws-amplify/ui-react
```

---

## Push ke GitHub

```bash
git add .

git commit -m "Initial commit"

git branch -M main

git remote add origin https://github.com/username/taskmaster-pro.git

git push -u origin main
```

---

# GitHub Secrets

Buka:

```text
GitHub Repository → Settings → Secrets and Variables → Actions
```

Tambahkan secrets berikut:

| Secret Name | Value |
|---|---|
| AWS_ACCESS_KEY_ID | IAM Access Key |
| AWS_SECRET_ACCESS_KEY | IAM Secret Key |
| AWS_REGION | us-east-1 |
| S3_BUCKET_NAME | taskmaster-frontend-[id] |
| CLOUDFRONT_DISTRIBUTION_ID | CloudFront Distribution ID |

---

# GitHub Actions Workflow

Lokasi file:

```text
.github/workflows/deploy.yml
```

Workflow ini digunakan untuk:

- Install dependencies
- Build React application
- Upload build ke S3
- Invalidate CloudFront cache
- Automated deployment

---

# Frontend Features

TaskMaster Pro memiliki fitur sederhana:

- Create Task
- Update Task Status
- Task Priority
- Responsive Layout
- AWS Services Status Indicator

---

# Frontend Architecture

```text
React Frontend
      │
      ├── Task Form
      ├── Task List
      ├── Status Management
      └── AWS Service Dashboard
```

---

# Deployment Script

File deployment:

```text
deploy.sh
```

Fungsi script:

- Build React app
- Upload build ke S3
- Invalidate CloudFront cache
- Trigger deployment manual

---

# Menjalankan Deployment

## Permission Script

```bash
chmod +x deploy.sh
```

---

## Execute Deployment

```bash
./deploy.sh
```

---

# Testing Checklist

## AWS Infrastructure

- [ ] IAM User berhasil dibuat
- [ ] DynamoDB tables aktif
- [ ] S3 buckets berhasil dibuat
- [ ] CloudFront distribution deployed
- [ ] Amplify app aktif

---

## CI/CD Pipeline

- [ ] GitHub Secrets configured
- [ ] Workflow GitHub Actions berhasil
- [ ] Push ke branch main memicu deployment
- [ ] Build upload ke S3 berhasil
- [ ] CloudFront invalidation berjalan

---

## Frontend Application

- [ ] React app berhasil diakses
- [ ] Task creation berjalan
- [ ] Task status update berjalan
- [ ] Responsive layout berjalan
- [ ] AWS status indicator tampil

---

# Monitoring dan Logging

## AWS Services Monitoring

Gunakan service berikut:

| Service | Fungsi |
|---|---|
| CloudWatch | Logs & monitoring |
| CloudFront Monitoring | CDN analytics |
| S3 Metrics | Bucket monitoring |
| DynamoDB Metrics | Database performance |

---

# Security Improvements

Beberapa improvement yang dapat ditambahkan:

- IAM Least Privilege Policy
- CloudFront WAF
- S3 Bucket Policy Restriction
- HTTPS Enforcement
- API Authentication
- Environment Variable Encryption

---

# Pengembangan Selanjutnya

## Future Improvements

- [ ] Integrasi backend API
- [ ] Authentication dengan Cognito
- [ ] Real-time sync
- [ ] File attachment upload
- [ ] Task collaboration
- [ ] Notification system
- [ ] Dark mode
- [ ] Mobile responsive optimization

---

# Production Ready Improvements

- Infrastructure as Code menggunakan Terraform
- CI/CD multi environment
- Domain custom + SSL
- Monitoring dashboard
- Backup automation
- Cost optimization
- Auto scaling architecture

---

# Author

Sean / Plutohxm  
Cloud & Network Enthusiast  
Electronic Engineering Student @ PENS

---

# Penutup

TaskMaster Pro merupakan project pembelajaran implementasi cloud infrastructure modern menggunakan layanan AWS.

Project ini membantu memahami bagaimana proses deployment aplikasi modern dilakukan menggunakan kombinasi frontend framework, object storage, CDN distribution, database cloud, serta automation deployment menggunakan GitHub Actions.
