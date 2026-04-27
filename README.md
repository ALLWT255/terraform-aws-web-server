# 🚀 Terraform AWS Web Server (DevOps Project)

## 📌 Overview

This project provisions a complete AWS infrastructure using Terraform to deploy a publicly accessible web server running Nginx.

The goal was to simulate a real-world DevOps workflow: provisioning infrastructure as code, troubleshooting deployment issues, and ensuring external connectivity.

---

## 🏗️ Architecture
![Architecture](images/architecture.png)

* VPC with custom CIDR block
* Public Subnet
* Internet Gateway (IGW)
* Route Table with public routing (0.0.0.0/0)
* Security Group (HTTP + SSH access)
* EC2 Instance (Nginx installed via user_data)

---

## ⚙️ Technologies Used

* Terraform
* AWS (EC2, VPC, Networking)
* Linux (Amazon Linux)
* Nginx

---

## 🚀 Deployment Steps

```bash
terraform init
terraform plan
terraform apply
```

---

## 🔍 Verification

* SSH into instance:

```bash
ssh -i key.pem ec2-user@<public-ip>
```

* Test locally:

```bash
curl localhost
```

* Confirm port is open:

```bash
ss -tulnp | grep :80
```

* Access via browser:

```
http://<public-ip>
```

---

## ⚠️ Challenges & Debugging

* Fixed `InvalidAMIID.NotFound` by selecting a region-specific AMI
* Resolved external access issue by correcting security group inbound rules (port 80)
* Verified networking using route tables and Internet Gateway
* Confirmed web server health using `curl localhost`

---

## 🧠 Key Takeaways

* Infrastructure must be correctly routed (IGW + route table) for public access
* Security groups are critical for controlling traffic
* Debugging requires validating both application and networking layers
* Terraform state and provider plugins must be properly managed

---

## 📈 Future Improvements

* Add variables for reusable configurations
* Implement remote backend (S3 + DynamoDB)
* Introduce Load Balancer (ALB)
* Automate deployment with CI/CD (GitHub Actions)

---
