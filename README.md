# 🚀 Terraform Static Website on AWS

![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20CloudFront-orange?logo=amazon-aws)
![Terraform](https://img.shields.io/badge/Terraform-v1.6+-purple?logo=terraform)
![License](https://img.shields.io/badge/license-MIT-blue)

A static website hosted on **AWS S3**, delivered securely with **CloudFront**, and fully automated using **Terraform**.

---

## 🏗️ Overview

This project demonstrates **Infrastructure as Code (IaC)** by deploying a static website on AWS.

**Features:**

* 🌐 S3 for static hosting
* ⚡ CloudFront for CDN + HTTPS
* 🔒 Origin Access Control (OAC)
* 🔁 Versioning enabled
* 🧩 Fully automated with Terraform

---

## 🧩 Architecture

```
User → CloudFront (CDN + HTTPS)
               ↓
          S3 Bucket (Private)
```

---

## ⚙️ Requirements

* AWS Account
* Terraform ≥ 1.6
* AWS CLI configured (`aws configure`)

---

## 📂 Structure

```
terraform-static-website/
├── main.tf
├── variables.tf
├── outputs.tf
├── website/
│   ├── index.html
│   └── styles.css

```

---

## 🚀 Deployment

```bash
terraform init
terraform apply
```

After apply, get your site URL:

```bash
terraform output website_url
```

---

## 🔄 Update Website

```bash
aws s3 sync website/ s3://$(terraform output -raw s3_bucket_name)
aws cloudfront create-invalidation \
  --distribution-id $(terraform output -raw cloudfront_distribution_id) \
  --paths "/*"
```

---

## 🧹 Cleanup

```bash
terraform destroy -auto-approve
```

---

## 📸 Screenshots

### 🌍 CloudFront Dashboard

<img width="1571" height="359" alt="image" src="https://github.com/user-attachments/assets/e6aaf9b5-c7f3-4fd7-9c28-276e3a31d1df" />


### 🪣 S3 Bucket

<img width="1271" height="622" alt="image" src="https://github.com/user-attachments/assets/1ab48a3e-8f42-4003-9411-ac4a7203b3e7" />


### 💻 Live Website

<img width="1901" height="974" alt="Screenshot 2025-10-25 211945" src="https://github.com/user-attachments/assets/55df5697-12ef-45b8-9a5f-dd9e606212a8" />


---

## 📜 License

MIT License © 2025 — **Riddhesh Ramesh Sutar**

