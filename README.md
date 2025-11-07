# 🚀 SRE Terraform AWS Pipeline

### Automated Infrastructure Deployment using Terraform and GitHub Actions

This project demonstrates a **fully automated Infrastructure as Code (IaC) pipeline** that provisions and manages **AWS cloud resources** (VPC, Subnet, Security Group, EC2, IAM) using **Terraform**, with **CI/CD automation powered by GitHub Actions**.

It is designed to showcase **Site Reliability Engineering (SRE)** and **DevOps automation practices**, focusing on reliability, scalability, and security in modern cloud deployments.

---

## 🧩 Key Highlights

- 🏗️ **Infrastructure as Code (IaC):** Infrastructure defined, versioned, and deployed using Terraform.  
- ⚙️ **Continuous Integration & Deployment:** Terraform plan and apply automated via GitHub Actions workflows.  
- 🔐 **Secure Authentication:** GitHub Actions uses **OIDC-based IAM Role assumption** (no long-lived AWS credentials).  
- 🧱 **Reusable Architecture:** Modular and extensible — supports adding new resources easily (EKS, ECS, RDS, etc.).  
- 🧠 **SRE Practices:** Uses concurrency controls, environment approvals, and automated validation to ensure safe rollouts.  

---

## 🏗️ Architecture Overview

![Architecture Diagram](A_section_of_a_README_file_for_a_project_titled_"🚀.png)

```
Developer Push → GitHub Actions (CI/CD)
       |
       |--- Terraform Init → Validate → Plan (artifact upload)
       |
       |--- [Manual Approval via Environment Protection]
       |
       └── Terraform Apply → AWS Infrastructure Deployment

AWS Resources Created:
- VPC and Subnet
- Security Group (SSH + HTTP)
- EC2 Instance (Amazon Linux 2)
- IAM Role and Instance Profile
- S3 (Terraform state) + DynamoDB (state locking)
```

---

## 🧠 Workflow Summary

| Workflow | Purpose | Trigger |
|-----------|----------|----------|
| **`terraform-ci.yml`** | Validate, lint, and generate Terraform Plan | On push or pull request |
| **`terraform-cd.yml`** | Apply Terraform Plan (with manual approval) | Manual trigger (`workflow_dispatch`) |
| **`terraform-destroy.yml`** | Tear down AWS infrastructure (protected) | Manual trigger (`workflow_dispatch`) |

Each workflow uses **GitHub Actions OIDC** for AWS authentication — ensuring **temporary, short-lived credentials** instead of static keys.

---

## 🧱 Infrastructure Components

| Component | Description |
|------------|-------------|
| **Terraform** | Manages AWS resources declaratively |
| **AWS S3** | Stores Terraform state file |
| **AWS DynamoDB** | Locks state to prevent concurrent operations |
| **AWS VPC + Subnet** | Creates an isolated networking environment |
| **AWS EC2** | Launches a demo instance |
| **AWS IAM** | Manages access control and OIDC role trust |
| **GitHub Actions** | CI/CD automation engine for plan/apply/destroy |

---

## ⚙️ Repository Structure

```
sre-terraform-aws-pipeline/
├── .github/
│   └── workflows/
│       ├── terraform-ci.yml         # Validate + Plan
│       ├── terraform-cd.yml         # Apply (requires approval)
│       └── terraform-destroy.yml    # Destroy resources
├── terraform/
│   ├── backend.tf                   # S3 + DynamoDB backend
│   ├── providers.tf                 # AWS provider and backend setup
│   ├── vpc.tf                       # Network layer
│   ├── security_groups.tf           # Security groups
│   ├── ec2.tf                       # EC2 instance
│   ├── iam.tf                       # IAM role and instance profile
│   ├── variables.tf                 # Variable definitions
│   ├── outputs.tf                   # Outputs like instance IP
│   └── terraform.tfvars             # Environment-specific values
└── README.md
```

---

## 🔐 Security Highlights

- **OIDC Authentication:** GitHub Actions assumes an AWS IAM Role securely using OpenID Connect.
- **No Static Keys:** Eliminates hard-coded AWS credentials.
- **Protected Environments:** `terraform apply` and `destroy` workflows require manual approval.
- **State Locking:** DynamoDB ensures only one Terraform run can modify the state at a time.
- **Scoped IAM Permissions:** Least privilege policy for the GitHub OIDC role.

---

## 🚀 How It Works

1. **Developer commits code** to the `main` or `feature/*` branch.
2. The **CI workflow** (`terraform-ci.yml`) runs automatically:
   - Formats and validates Terraform code.
   - Runs `terraform plan` and uploads the plan as an artifact.
3. The **CD workflow** (`terraform-cd.yml`) can then be **manually triggered**:
   - Applies the saved plan after approval (environment protection).
4. The **infrastructure is created on AWS** and the public IP is output.

---

## 🧰 Prerequisites

- AWS Account (non-production)
- S3 Bucket and DynamoDB Table for Terraform backend
- IAM Role with OIDC trust for GitHub Actions
- GitHub repository with:
  - `AWS_ROLE_TO_ASSUME`
  - `AWS_REGION`  
  stored as encrypted secrets

---

## 🧾 Example Output

After successful apply, GitHub Actions workflow will print Terraform outputs like:

```bash
Outputs:

instance_id = "i-0f1abcd2345e6f789"
instance_public_ip = "54.210.xxx.xxx"
```

You can SSH or connect via AWS Systems Manager Session Manager if enabled.

---

## 🧹 Cleanup

To avoid unnecessary AWS charges:
- Run the **`terraform-destroy.yml`** workflow after testing.
- Or destroy locally with:
  ```bash
  cd terraform
  terraform destroy -auto-approve
  ```

---

## 🧭 Future Enhancements

- Integrate **EKS cluster provisioning** with Terraform.  
- Add **tfsec** / **checkov** for Terraform security scanning.  
- Include **Slack notifications** for pipeline events.  
- Expand to **multi-environment deployment (dev/stage/prod)**.  
- Add **GitHub Actions caching** for faster runs.

---

## 🧠 What This Project Demonstrates

- Your understanding of **Infrastructure as Code (IaC)** and Terraform.  
- Ability to build **CI/CD pipelines** for infrastructure using GitHub Actions.  
- Use of **secure, credential-free authentication (OIDC)** for AWS.  
- Emphasis on **SRE principles** — reliability, automation, and observability.  
- Real-world AWS deployment experience.

---

## 👨‍💻 Author

**Ujjwal Kumar**  
Senior SRE | Cloud & Container Specialist | AWS | Terraform | GitHub Actions  
🔗 [LinkedIn](https://linkedin.com/in/your-profile) • 🌐 [GitHub](https://github.com/your-github)

---

> _“Automation is not just about saving time — it’s about creating consistency, security, and reliability.”_  
> — Ujjwal Kumar
