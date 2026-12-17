# Highly available WordPress on a three-tier AWS architecture

A classic web / app / data architecture for WordPress on AWS, built entirely in CloudFormation and deployed from GitHub Actions with short-lived OIDC credentials.

## Architecture

![Architecture diagram](docs/architecture.png)

*Diagram generated as code with the Python [diagrams](https://diagrams.mingrammer.com/) library.*

| Tier | Services | Purpose |
| --- | --- | --- |
| Edge | CloudFront | HTTPS delivery and caching in front of the ALB |
| Web / app | Application Load Balancer, EC2 Auto Scaling across two AZs | Stateless WordPress servers that scale and survive an AZ failure |
| Shared storage | Amazon EFS | One `wp-content/uploads` folder mounted on every instance |
| Data | RDS MySQL with a read replica, ElastiCache | Private database, read scaling and caching |
| Operations | AWS Backup, CloudWatch dashboard | Backups and visibility |

## Design decisions

- **The ALB only accepts traffic from CloudFront.** Its security group uses the AWS-managed CloudFront origin-facing prefix list, so nobody can bypass CloudFront by hitting the load balancer directly.
- **Shared state lives off the servers.** Uploads go to EFS and data to RDS, so any EC2 instance can be replaced at any time.
- **The database sits in private subnets** with no route from the internet.
- **WAF removed to cut cost.** An AWS WAF web ACL originally sat in front of CloudFront for SQL-injection and XSS protection. It was removed to save ongoing cost, and the stack is ready to re-add it if edge protection is needed again. CloudFront-scoped WAF must live in us-east-1, which is why this stack is deployed there.
- **No stored AWS keys.** GitHub Actions assumes an IAM role through OIDC for each run.

## How it was built

The template grew in stages, which you can see in its description:

1. VPC with public and private subnets in one AZ
2. RDS MySQL in the private subnet
3. A single EC2 WordPress server connected to RDS
4. An ALB and Auto Scaling group across two AZs
5. EFS for shared uploads, then caching, backups and CloudFront (WAF added, later removed to cut cost)

## Deploy

Pushing to `master` runs `.github/workflows/deploy.yml`, which:

1. Gets temporary AWS credentials through OIDC
2. Looks up the CloudFront origin-facing prefix list
3. Deploys `vpc.yaml` (network, compute and data) in eu-west-2
4. Deploys `cloudfront-waf.yaml` (the CloudFront stack) in us-east-1, pointed at the ALB

Required GitHub secrets: `DB_MASTER_PASSWORD`, `EC2_KEY_PAIR_NAME`.

## Clean up

Delete the `project2-cloudfront-waf` stack (us-east-1) first, then `project2-vpc` (eu-west-2). The two RDS instances, ElastiCache and the EC2 instances are the main costs while it is running.
