<p align="center">
  <img src="banner.png" alt="Terminal window running Get-PrivilegedLogic -Automate: sessions secured, credentials vaulted, audit trail logged" />
</p>

I secure privileged access and automate the work around it. I have spent more than 20 years in IT, most recently with CyberArk, Conjur, Ansible and PowerShell, plus AWS and Terraform on my own time.

I don't click what I can script, and I build dashboards that scare execs (in a good way).

My day job involves other people's credentials, so none of that work is here. That is rather the point of the job. These are the things I can show you:

## Projects

**[Secrets Vending Machine](https://github.com/Get-PrivilegedLogic/terraform-aws-secrets-vending-machine)**: insert request, receive AWS credentials that expire in 15 minutes. Callers are authenticated with IAM, each set of credentials is limited to one S3 prefix, and every request is logged. This was a one-time build that I don't maintain, but the design is worth a look.
<br>`Terraform` `Python` `Lambda` `API Gateway` `STS`

**[Cloud Resume](https://github.com/Get-PrivilegedLogic/Cloud-Resume)**: a serverless resume site that deploys itself. It is a lot of infrastructure for one page, which was the exercise. The repo has the architecture diagram and a write-up of what I learned.
<br>`S3` `CloudFront` `Lambda` `DynamoDB` `GitHub Actions`

**[Sleuthwork](https://github.com/Get-PrivilegedLogic/Sleuthwork)**: a daily murder mystery you solve with a logic grid. [Play it here](https://sleuthwork.app). It is the only place I approve of unauthorized access.
<br>`React` `TypeScript` `Vite` `AWS` `GitHub Actions`

**[Openframe Studios Capstone](https://github.com/Get-PrivilegedLogic/Openframe-Studios-Capstone)**: a simulated company network with a firewall, separate VLANs and a site-to-site VPN into AWS. Built for my degree in network operations and security.
<br>`GNS3` `VyOS` `VLANs` `IPsec` `AWS VPC`

## What I work with

| Area | Tools |
|---|---|
| Privileged access | CyberArk, Active Directory, AWS IAM |
| Secrets management | CyberArk Conjur, AWS STS |
| Automation | Ansible, PowerShell, Python, Terraform, GitHub Actions |
| Reporting | CyberArk REST API |
| Platforms | Windows Server, AWS, Kubernetes, OpenShift |

---

Because "it works" isn't the same as "it's secure."
