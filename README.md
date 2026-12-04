# AWS Terraform Lab: Break It, Fix It, Document It

A hands-on lab for building cloud support and operations skills. I build a small AWS environment with Terraform, deliberately break it, and write an incident note for each issue.

**Status: in progress.** Nothing below is finished until it is checked off.

## Planned environment
- [ ] VPC with a public subnet, internet gateway, and route table
- [ ] One small EC2 instance running a simple web server, behind a security group
- [ ] CloudWatch alarm with an SNS email notification

## Planned break/fix scenarios
Each scenario gets its own runbook in the `runbooks/` folder.
- [ ] Security group blocks port 80
- [ ] Missing route to the internet gateway
- [ ] Web server service stopped on the instance

## Runbook format
Every incident note follows the same structure:
1. **Symptom:** what the user or alarm reported
2. **Investigation:** the steps and checks I ran, in order
3. **Root cause:** what was actually wrong
4. **Fix:** what I changed
5. **Prevention:** how to avoid or catch it earlier

## Tools
AWS (VPC, EC2, CloudWatch, SNS), Terraform, Linux

## Cost and safety
- Resources are small and destroyed with `terraform destroy` after each session.
- No credentials, account IDs, or state files are committed to this repo.

## Production pattern (design only, not built)
- This lab keeps costs down with a single public subnet. In production I would place the server in a private subnet behind a load balancer, with WAF on the load balancer.

```mermaid
flowchart TB
    internet([Internet]) --> waf["AWS WAF web ACL<br/>(attaches to the ALB)"]
    waf --> alb["Application Load Balancer<br/>public subnets, 2 AZs"]
    subgraph vpc["VPC"]
        subgraph pub["Public subnets"]
            alb
            nat["NAT gateway<br/>(or SSM VPC endpoints)"]
        end
        subgraph priv["Private subnet"]
            ec2["EC2 web server<br/>no public IP"]
        end
        alb -->|"SG allows port 80 from ALB only"| ec2
        ec2 -->|"outbound updates and SSM"| nat
    end
    nat --> igw["Internet gateway"]
    ec2 -.-> cw["CloudWatch alarm → SNS email"]

    note["Not built in this lab: cost.<br/>Lab version = single public subnet,<br/>EC2 with public IP, no ALB, NAT or WAF."]
    style note fill:none,stroke-dasharray: 5 5
```
