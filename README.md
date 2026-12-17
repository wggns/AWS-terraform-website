# HoopersBlueprint Website on AWS Using Terraform
 
I built and deployed the website for a real client, a private basketball training business in Brooklyn, NY. Everything runs on **AWS** (S3, CloudFront, ACM, Route 53 and AWS Budgets), and all of the infrastructure is written as code with **Terraform**.
 
**Live site:** [hoopersblueprint.com](https://hoopersblueprint.com)
 
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC) ![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900) ![DNS](https://img.shields.io/badge/DNS-Route%2053-8C4FFF) ![HTTPS](https://img.shields.io/badge/TLS-ACM%20%2B%20CloudFront-2E7D32)
 
## Table of contents
 
1. [Architecture](#architecture)
2. [What I built](#what-i-built)
3. [Security](#security)
4. [How I deployed it](#how-i-deployed-it)
5. [Problems I ran into](#problems-i-ran-into)
6. [Results](#results)
7. [Updating the site](#updating-the-site)
8. [Skills](#skills)
 
## Architecture
 
```mermaid
flowchart LR
    V[Visitor's browser] -->|DNS lookup| R53[Route 53<br/>hosted zone]
    REG[Namecheap<br/>domain registrar] -.->|NS delegation| R53
    R53 -->|A and AAAA alias| CF[CloudFront CDN<br/>HTTPS, HTTP/2, IPv6<br/>security headers]
    ACM[ACM certificate<br/>us-east-1] --> CF
    CF -->|Origin Access Control<br/>SigV4 signed requests| S3[(S3 bucket<br/>private, versioned, encrypted)]
    TF[Terraform] -.->|provisions| R53
    TF -.-> CF
    TF -.-> ACM
    TF -.-> S3
    TF -.-> B[AWS Budgets<br/>cost alerts]
```
 
When someone visits the site, their browser looks up the domain in Route 53, which points it to CloudFront. CloudFront handles HTTPS using the ACM certificate, redirects any HTTP traffic to HTTPS, adds security headers, and pulls the files from a private S3 bucket using Origin Access Control. Nobody can reach the bucket directly from the internet.
 
## What I built
 
| Component | Purpose | Configuration |
|---|---|---|
| **S3** | Stores the site files | All public access blocked, versioning on, SSE-S3 encryption, bucket owner enforced |
| **CloudFront** | CDN and HTTPS endpoint | Redirects HTTP to HTTPS, HTTP/2, IPv6, compression, managed caching policy, PriceClass_100 |
| **Origin Access Control** | Only lets CloudFront read the bucket | SigV4 signing, with a bucket policy limited to this distribution's ARN |
| **ACM** | Free TLS certificate | Covers the root domain and www, validated through DNS, renews automatically |
| **Response headers policy** | Browser security | HSTS (2 years, preload), CSP, X-Frame-Options DENY, nosniff, strict referrer policy |
| **Route 53** | DNS | Hosted zone, A and AAAA alias records for the root domain and www, certificate validation records |
| **AWS Budgets** | Cost control | Emails at 80% of the monthly budget and when spending is forecast to pass 100% |
 
Terraform creates and manages all **18 resources**. The code is in the [`terraform`](terraform/) folder.
 
## Security
 
- The S3 bucket is fully private. Every public access block is on, and the bucket policy only allows the CloudFront distribution to read from it.
- The site only works over HTTPS. It uses TLS 1.2 or higher, redirects HTTP to HTTPS, and sends HSTS with preload.
- CloudFront adds security headers to every response, including Content Security Policy, X-Frame-Options, X-Content-Type-Options and Referrer Policy.
- No secrets are in the code. Values like alert emails go in `terraform.tfvars`, which is kept out of git along with the Terraform state.
- The AWS account has MFA turned on, and the client owns both the AWS account and the domain.
- Budget alerts are set so a mistake can't turn into a surprise bill.
- I decided not to turn on AWS Organizations ("advanced features"). It can't be undone, and a business with one website doesn't need it.
 
## How I deployed it
 
> I blurred the account ID, emails, names, IP addresses and login tokens in these screenshots.
 
### 1. Account setup and MFA
 
I started with a brand new AWS account, which comes with free tier credits and is limited to one home region.
 
![AWS console home](01-aws-console-home.png)
 
Before building anything, I set up MFA with an authenticator app.
 
![MFA enabled](03-mfa-enabled.png)
 
AWS offered to turn on "advanced features" (AWS Organizations). I looked into it and skipped it because it can't be reversed, it ends the free tier credits, and it adds a lot of complexity this project doesn't need.
 
![Advanced features page, not activated](02-advanced-features-not-activated.png)
 
### 2. Domain
 
I searched for the domain in Route 53 and tried to register it there.
 
![Route 53 get started](04-route53-get-started.png)
![Route 53 domain search](05-route53-domain-search.png)
 
AWS blocked the registration because the account was new (more on that in [Problems I ran into](#problems-i-ran-into)). I registered the domain at Namecheap instead and pointed its nameservers to Route 53.
 
### 3. Tools
 
I installed the AWS CLI and Terraform using `winget`, then signed in to the CLI with `aws login`.
 
![Install AWS CLI](06-install-aws-cli.png)
![aws login](07-aws-login.png)
![Install Terraform](08-install-terraform.png)
 
### 4. Setting up Terraform
 
![terraform.tfvars](09-terraform-tfvars.png)
![terraform init](10-terraform-init.png)
 
### 5. Applying in two steps
 
Since the domain is registered outside of AWS, I had to build things in two steps.
 
**Step one:** create just the hosted zone, then copy its four nameservers into Namecheap.
 
```powershell
terraform apply '-target=aws_route53_zone.main'
terraform output name_servers
```
 
Then I confirmed the nameservers had switched over by checking with Google's public DNS.
 
```powershell
nslookup -type=NS hoopersblueprint.com 8.8.8.8
```
 
![DNS delegation verified](12-dns-delegation-verified.png)
 
**Step two:** build everything else. The certificate gets validated through the new DNS records, and then CloudFront is created.
 
```powershell
terraform plan    # Plan: 18 to add, 0 to change, 0 to destroy
terraform apply
```
 
### 6. Uploading the site
 
```powershell
aws s3 sync ..\site s3://<bucket-name> --delete
aws cloudfront create-invalidation --distribution-id <distribution-id> --paths "/*"
```
 
## Problems I ran into
 
| Problem | Cause | How I fixed it |
|---|---|---|
| Route 53 wouldn't register the domain: *"We can't finish registering your domain"* | AWS often holds new accounts back from buying domains until verification is finished | Bought the domain at Namecheap and pointed its nameservers to a Route 53 hosted zone. I changed the Terraform so it creates the hosted zone itself instead of looking for an existing one. |
| Couldn't use Cloudflare as the registrar | Cloudflare Registrar only allows Cloudflare's own nameservers, so I couldn't point the domain to Route 53 | Used Namecheap, which allows custom nameservers |
| Region limits on the new account | The account is locked to one home region (us-east-2), but CloudFront needs its certificate in us-east-1 | Kept the main region as us-east-2 and added a second Terraform provider for the certificate in us-east-1. AWS allows this for global services like CloudFront, so it worked. |
| Terraform error: *"No valid credential sources found"* | The Terraform AWS provider didn't support the newer `aws login` sign in method yet | Passed the temporary credentials to Terraform with `aws configure export-credentials --format powershell \| Invoke-Expression` |
| PowerShell broke the `-target` argument | Windows PowerShell 5.1 splits arguments that start with a dash and contain a period | Put quotes around the whole argument: `'-target=aws_route53_zone.main'` |
| Typo in an alert email | I caught it while reviewing `terraform.tfvars` | Now I check the file with `type terraform.tfvars` before every apply |
| Security software blocked the new site on my PC | A lot of security tools block newly registered domains by default | Checked that the site loaded on other devices and networks, then added it to the allow list on my PC |
 
![Credential troubleshooting](11-credentials-troubleshooting.png)
 
## Results
 
- Terraform created all 18 resources: *Apply complete! 18 added, 0 changed, 0 destroyed*
- The nameservers were confirmed through a public DNS server
- The ACM certificate was issued and renews on its own
- The site is served over HTTPS through CloudFront, and the S3 bucket stays private
- It costs a few dollars a month (mostly the Route 53 hosted zone), and budget alerts are in place
 
## Updating the site
 
The client changes the site often, so I keep content updates separate from infrastructure changes.
 
- **Content:** edit the site files, run `aws s3 sync`, then create a CloudFront invalidation.
- **Infrastructure:** edit the Terraform files, then run `terraform plan` and `terraform apply`.
 
## Skills
 
- **Cloud:** AWS S3, CloudFront, ACM, Route 53, AWS Budgets, account security and MFA
- **Networking:** DNS delegation with NS records, A and AAAA alias records, IPv6, TLS and HTTPS, CDN caching, troubleshooting DNS with `nslookup`
- **Infrastructure as code:** Terraform providers and provider aliases, `for_each`, variables, outputs and targeted applies
- **Security:** private S3 origin with OAC, a bucket policy limited to CloudFront, security headers, keeping secrets out of the repo
- **Tools:** AWS CLI, PowerShell, winget, VS Code
- **Working with a client:** keeping costs low and documenting my decisions
 
## What's in this repo
 
- `README.md`: this write up
- `01` to `12` `.png` files: screenshots of the build, with private info blurred
- `terraform/main.tf`: S3, CloudFront, OAC, ACM, Route 53 and Budgets
- `terraform/variables.tf`, `terraform/outputs.tf` and `terraform/terraform.tfvars.example`
 
The website's source code isn't included. This repo covers the infrastructure and how I deployed it.
 
