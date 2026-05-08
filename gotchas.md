## RDS Connection Timeout from Bastion

```bash
Running `psql -h $DB_HOST...` from the jump host failed with a `Connection timed out` error on port 5432. The connection dropped because the RDS Security Group was missing a firewall rule. Fixed by updating the RDS SG to allow inbound TCP traffic on port 5432 for Bastion Host's Security Group as the source.
```

## ALB Target Group Health Check Failure

```bash
Instances in the ASG were failing health checks from the load balancer. The issue was traced to a protocol misconfiguration in the Application Load Balancer's Security Group, which was set to allow UDP traffic on port 8000 instead of TCP. Fixed by modifying the ALB SG inbound rule to explicitly allow TCP on port 8000.
```
