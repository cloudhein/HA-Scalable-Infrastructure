## Why does the bootcamp deliberately do this with the console before Terraform? What would change if you did it with Terraform from day one?

```bash
It is crucial to manually connect services via the console first to truly understand the underlying architecture. If we started with Infrastructure as Code (Terraform) from day one, the abstraction would hide these foundational concepts, making it significantly harder to troubleshoot complex issues when they arise.
```

## In your own words, what is the difference between the EC2 health check and the ELB health check on an ASG? Which one would have replaced an instance with a hung gunicorn process?

```bash
The core difference is the level of monitoring. EC2 health checks verify instance availability (ensuring the instance is powered on & up and running), whereas ELB health checks verify application availability. A hung gunicorn process leaves the EC2 instance technically "healthy," so it relies entirely on the ELB health check to detect the application failure and replace the unresponsive instance.
```

## The ALB security group allows 0.0.0.0/0 on 443, but the ASG security group only allows 8000 from the ALB security group. Walk through what this restriction actually protects against.

```bash
ALB is the public phasing endpoint so it will accept any ip from the public and route the traffic to application inside the ASG while ASG security group must only allow the traffic from ALB security group to reduce the attack surface & follow least privilege access principals.
```

## A teammate proposes putting the database in a private subnet of the same route table as the app tier (skipping the dedicated rds-1/rds-2 subnets). What's lost? Reference NACLs in your answer.

```bash
By placing the database in a private subnet of the same route table as the app tier, we lose the ability to apply more granular security controls using NACLs. With dedicated subnets for RDS, we can create specific NACL and attach to it so that we can restrict traffic to and from the database, providing an additional layer of security.
```