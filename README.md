# Elastic Web App: VM Scale Set with Autoscale on Azure

A web server farm that grows and shrinks with CPU load. Ubuntu VMs running nginx sit in a VM Scale Set behind an Azure Load Balancer, and Azure Monitor autoscale adds or removes instances. Everything is built with Terraform; a PowerShell script generates load to test it.

Based on the cloud labs from [mzazon/cloud-projects](https://github.com/mzazon/cloud-projects).

![Architecture](screenshots/scheme.jpeg)

## How it works

- `networking.tf`: virtual network, private subnet for the instances, NSG that allows port 80 from the internet and lets the Load Balancer health probe in. There is no rule for SSH.
- `compute.tf`: VM Scale Set (Ubuntu 22.04, `Standard_D2s_v3`, 2 instances to start). nginx is installed at boot through `custom_data`.
- `load_balancer.tf`: public Load Balancer with a health probe, so traffic only goes to healthy instances. Only the Load Balancer has a public IP.
- `monitor.tf`: autoscale between 2 and 10 instances. Scale out by 2 when average CPU is above 0.2% for 1 minute, scale in by 1 when it is below 30% for 5 minutes, 5 minute cooldown. The scale-out threshold is set very low on purpose, because my test load could not push the VMs much higher. There is also an alert at 80% CPU and Application Insights.
- `scripts/test-scaling.ps1`: reads the outputs from Terraform, sends a few test requests to the Load Balancer, then starts 20 background jobs that keep sending requests to create load.

## Run it

You need the Azure CLI (`az login`), Terraform, PowerShell and an RSA SSH key pair (the azurerm provider version used here accepts only RSA keys).

```bash
cd code/terraform
export TF_VAR_ssh_public_key="$(cat ~/.ssh/id_rsa.pub)"
terraform init
terraform plan
terraform apply
pwsh ../../scripts/test-scaling.ps1     # run from the folder with the Terraform state
```

Watch the instance count and the autoscale run history in the Azure portal. Remove everything with `terraform destroy`.

![Autoscale run history](screenshots/azure-vmss-autoscale-run-history.png)

## Security choices

I reviewed this repo again in December 2026 without deploying it, so this section is based on the code only.

This is a cloud lab, not a certified or audited system. I used CIS Controls v8.1, NIST CSF 2.0 and ISO/IEC 27001:2022 (Annex A) as a checklist, starting with basic cyber hygiene (CIS IG1). In NIST terms this project is about Protect.

| What I did | Why this way | Based on |
|---|---|---|
| Only the Load Balancer has a public IP. The VMs sit in a private subnet without their own public addresses | Every VM with its own public IP would be one more machine that the whole internet can reach | CIS 12.2, NIST PR.IR-01, ISO A.8.22 |
| The NSG on the subnet allows only port 80 and the Load Balancer health probe. There is no SSH rule, so the Azure default rule blocks port 22 | The web page is the only thing that has to be public. SSH is not needed in this lab, so it is not reachable at all | CIS 4.4, NIST PR.IR-01, ISO A.8.20 |
| Login only with an SSH key. The code sets no password, and password login stays off (provider default) | A password can be guessed, a key cannot | CIS 5.2, NIST PR.AA-01, ISO A.5.17 |
| Autoscale keeps 2 to 10 instances, the health probe sends traffic only to instances that answer, and there is an alert at 80% CPU | A single VM under load would slow down or stop the site. With at least 2 instances one can fail and the page still works | NIST PR.IR-04, ISO A.8.6 |
| The whole setup is in Terraform, and every push and pull request to `main` runs `terraform fmt` and `terraform validate` | A change clicked in the portal is easy to forget. A change in code is visible in git | CIS 4.1, NIST PR.PS-01, ISO A.8.9 |

**Not covered here:** HTTPS (the test page is plain HTTP on port 80, open to the whole internet on purpose because it is a public page; a real site would need a certificate); notifications for the CPU alert (it has no action group, so nobody gets an email); collecting nginx and VM logs (the Application Insights resource is created, but nothing in the code sends data to it).

## Problems I ran into

- **Health probe marked every instance as unhealthy.** The NSG blocked port 80 from the Load Balancer. I allowed it from the `AzureLoadBalancer` service tag.
- **No VM size available in my first regions.** I tried several sizes and regions before `Standard_D2s_v3` in North Europe worked.
- **Autoscale never triggered.** My load test could not raise CPU enough, so I lowered the threshold and shortened the time window to prove that scaling works.

## What I learned

- How a Load Balancer health probe decides where traffic goes.
- How autoscale rules, time windows and cooldowns interact.
- Cleaning up between deployments avoids errors from leftover resources.
