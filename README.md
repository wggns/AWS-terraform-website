# HoopersBlueprint — Production Website on AWS with Terraform

Designed, built and deployed the production website for a real client: a one-on-one basketball training business in Brooklyn, NY. All infrastructure is defined as code with **Terraform** and runs on **AWS** (S3, CloudFront, ACM, Route 53, AWS Budgets).

**Live site:** [hoopersblueprint.com](https://hoopersblueprint.com)

![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC) ![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900) ![DNS](https://img.shields.io/badge/DNS-Route%2053-8C4FFF) ![HTTPS](https://img.shields.io/badge/TLS-ACM%20%2B%20CloudFront-2E7D32)

---

## Table of contents

1. [Architecture](#architecture)
2. [What I built](#what-i-built)
3. [Security decisions](#security-decisions)
4. [Deployment walkthrough](#deployment-walkthrough)
5. [Problems I hit and how I solved them](#problems-i-hit-and-how-i-solved-them)
6. [Results](#results)
7. [Updating the site](#updating-the-site)
8. [Skills demonstrated](#skills-demonstrated)

---

## Architecture

```mermaid
flowchart LR
    V[Visitor's browser] -->|DNS lookup| R53[Route 53<br/>hosted zone]
    REG[Namecheap<br/>domain registrar] -.->|NS delegation| R53
    R53 -->|A / AAAA alias| CF[CloudFront CDN<br/>HTTPS · HTTP/2 · IPv6<br/>security headers]
    ACM[ACM certificate<br/>us-east-1] --> CF
    CF -->|Origin Access Control<br/>SigV4-signed requests| S3[(S3 bucket<br/>private · versioned · encrypted)]
    TF[Terraform] -.->|provisions| R53
    TF -.-> CF
    TF -.-> ACM
    TF -.-> S3
    TF -.-> B[AWS Budgets<br/>cost alerts]
```

**Request flow:** the visitor's browser resolves the domain through Route 53, which aliases it to CloudFront. CloudFront terminates TLS with the ACM certificate, redirects HTTP to HTTPS, adds security headers, and fetches content from a **private** S3 bucket through Origin Access Control. The bucket can't be reached directly from the internet.

---

## What I built

| Component | Purpose | Key configuration |
|---|---|---|
| **S3** | Stores site files | All public access blocked, versioning on, SSE-S3 encryption, bucket-owner-enforced |
| **CloudFront** | Global CDN and HTTPS endpoint | HTTP→HTTPS redirect, HTTP/2, IPv6, compression, managed caching policy, PriceClass_100 |
| **Origin Access Control** | Lets only CloudFront read the bucket | SigV4 signing; bucket policy scoped to this distribution's ARN |
| **ACM** | Free TLS certificate | Apex + `www`, DNS-validated, auto-renewing |
| **Response headers policy** | Browser hardening | HSTS (2 yrs, preload), CSP, X-Frame-Options DENY, nosniff, strict referrer policy |
| **Route 53** | Authoritative DNS | Hosted zone, A + AAAA alias records for apex and `www`, cert validation records |
| **AWS Budgets** | Cost control | Alerts at 80% actual and 100% forecasted monthly spend |

**18 resources**, all created and managed by Terraform. See [`terraform/`](terraform/).

---

## Security decisions

- **Private origin.** The S3 bucket has every public-access block turned on. Only the CloudFront distribution can read it, enforced by a bucket policy with an `AWS:SourceArn` condition.
- **HTTPS everywhere.** TLS 1.2+ minimum, automatic HTTP→HTTPS redirect, and HSTS with preload.
- **Security headers** applied at the edge: Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Referrer-Policy.
- **No secrets in code.** Settings like alert emails live in a git-ignored `terraform.tfvars`; Terraform state is never committed.
- **MFA on the account,** and the client owns the AWS account and the domain, not the developer.
- **Cost guardrails** with budget alerts so a misconfiguration can't run up a surprise bill.
- **Chose not to activate AWS Organizations / "advanced features"** on a single-site account: it's irreversible and unnecessary at this scale.

---

## Deployment walkthrough

> Screenshots are redacted to remove the account ID, emails, names, IP addresses and sign-in tokens.

### 1. Account setup and MFA

Started from a new-style AWS account (single home region, free-tier credits).

![AWS console home](/01-aws-console-home.png)

Enabled a TOTP authenticator for MFA before building anything.

![MFA enabled](/03-mfa-enabled.png)

The console offered "advanced features" (AWS Organizations). I reviewed it and **did not activate it**: it's irreversible, ends free-tier credits, and adds multi-account complexity a one-site business doesn't need.

![Advanced features page, not activated](/02-advanced-features-not-activated.png)

### 2. Domain

Searched and selected the domain in Route 53.

![Route 53 get started](/04-route53-get-started.png)
![Route 53 domain search](05-route53-domain-search.png)

Registration was blocked by a new-account restriction (see [Problems](#problems-i-hit-and-how-i-solved-them)), so I registered the domain at Namecheap instead and **delegated DNS to Route 53**.

### 3. Tooling

Installed the AWS CLI and Terraform with `winget`, then authenticated the CLI with `aws login`.

![Install AWS CLI](/06-install-aws-cli.png)
![aws login](/07-aws-login.png)
![Install Terraform](/08-install-terraform.png)

### 4. Terraform: configure and initialize

![terraform.tfvars](/09-terraform-tfvars.png)
![terraform init](/10-terraform-init.png)

### 5. Two-pass apply

Because the domain lives at an outside registrar, the build happens in two passes.

**Pass 1:** create only the hosted zone, then copy its four nameservers into Namecheap:

```powershell
terraform apply '-target=aws_route53_zone.main'
terraform output name_servers
```

Verified delegation with Google's public resolver:

```powershell
nslookup -type=NS hoopersblueprint.com 8.8.8.8
```

![DNS delegation verified](/12-dns-delegation-verified.png)

**Pass 2:** build everything else. The ACM certificate validates through the new DNS records, then CloudFront is created:

```powershell
terraform plan    # Plan: 18 to add, 0 to change, 0 to destroy
terraform apply
```

### 6. Deploy content

```powershell
aws s3 sync ..\site s3://<bucket-name> --delete
aws cloudfront create-invalidation --distribution-id <distribution-id> --paths "/*"
```

---

## Problems I hit and how I solved them

| Problem | Root cause | Fix |
|---|---|---|
| Route 53 domain registration failed: *"We can't finish registering your domain"* | New AWS accounts are often held from registering domains until account verification completes | Registered at Namecheap and **delegated DNS** to a Terraform-managed Route 53 hosted zone. Rewrote the Terraform to create the zone instead of looking it up. |
| Avoided Cloudflare Registrar | It only allows Cloudflare's own nameservers, which would break delegation to Route 53 | Chose a registrar that supports custom nameservers |
| Region restrictions | New-style accounts are locked to one home region (us-east-2), but CloudFront requires ACM certs in **us-east-1** | Set the main region to us-east-2 and used a second, aliased provider for ACM in us-east-1. Global services and their regional helpers are allowed, so it validated successfully. |
| Terraform: *"No valid credential sources found"* | The AWS provider version didn't support the CLI's newer `aws login` session format | Exported temporary credentials to the shell session: `aws configure export-credentials --format powershell \| Invoke-Expression` |
| `-target` argument misparsed | Windows PowerShell 5.1 splits arguments that start with `-` and contain a `.` | Quoted the whole argument: `'-target=aws_route53_zone.main'` |
| Contact-email typo in config | Caught by reviewing `terraform.tfvars` before planning | Verified with `type terraform.tfvars` before every apply |
| Security software blocked the new domain on one PC | Many tools flag **newly registered domains** by default | Confirmed it loaded on other networks/devices; allow-listed locally. Reputation builds over time. |

![Credential troubleshooting](/11-credentials-troubleshooting.png)

---

## Results

- ✅ **18 resources** created by Terraform: *Apply complete! 18 added, 0 changed, 0 destroyed*
- ✅ DNS delegated and verified from a public resolver
- ✅ ACM certificate issued and auto-renewing
- ✅ Site served over HTTPS from CloudFront, with the S3 origin private
- ✅ Monthly cost of a few dollars (Route 53 hosted zone plus minimal S3/CloudFront usage), with budget alerts in place

---

## Updating the site

The site is updated frequently by the business, so content changes are separate from infrastructure:

- **Content changes:** edit the site files, then run `aws s3 sync` and a CloudFront invalidation.
- **Infrastructure changes:** edit Terraform, then run `terraform plan` and `terraform apply`.

---


---

## Skills demonstrated

**Cloud:** AWS S3, CloudFront, ACM, Route 53, AWS Budgets, IAM / account security, MFA  
**Networking:** DNS delegation (NS records), A/AAAA alias records, IPv6, TLS/HTTPS, CDN edge caching, DNS troubleshooting with `nslookup`  
**Infrastructure as Code:** Terraform providers and aliases, `for_each`, data sources, targeted applies, outputs, variables  
**Security:** private origins with OAC, least-exposure bucket policies, security headers, secrets hygiene  
**Tooling:** AWS CLI, PowerShell, winget, VS Code  
**Soft skills:** working with a real client, cost awareness, documenting decisions and trade-offs

---

## Repository contents

```
.
├── README.md
├── images/                     # redacted screenshots of the build
└── terraform/
    ├── main.tf                 # S3, CloudFront, OAC, ACM, Route 53, Budgets
    ├── variables.tf
    ├── outputs.tf
    └── terraform.tfvars.example
```

> Site source code isn't included here; this repository documents the infrastructure and deployment.
